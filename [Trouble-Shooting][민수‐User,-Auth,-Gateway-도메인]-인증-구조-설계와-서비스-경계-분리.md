# 인증 구조 적용과 서비스 경계 분리

> 담당: 민수 · User / Auth / Gateway  
> 관련 작업: `refactor/auth-user-dep-v2`, PR #45

## 1. 배경

B2B 물류 시스템에서는 MASTER가 사용자 역할을 변경하고, HUB_MANAGER는 허브 운영 기능을 수행합니다. 여러 서비스가 역할 정보를 사용하므로 인증 정보와 권한 판단이 서비스마다 달라지면 권한 우회나 중복 인증 로직이 발생할 수 있었습니다.

따라서 다음 두 가지를 함께 해결해야 했습니다.

1. Auth와 User의 책임·빌드 경계를 분리할 것
2. Gateway에서 검증한 역할 정보를 downstream 서비스까지 일관되게 전달할 것

---

## 2. Problem

### Auth → User 컴파일 타임 결합

초기 `auth/build.gradle`에는 다음 의존성이 존재했습니다.

```gradle
implementation project(':user')
```

Auth가 User의 `UserRole`, 권한 어노테이션, Feign DTO를 직접 import해 서비스는 나뉘었지만 빌드·배포 단위는 함께 묶였습니다.

### 허브 관리자 권한 검증 경로 누락

통합 테스트에서 다음 문제가 발견됐습니다.

- Gateway `excludedRoutes`의 `/api/v1/users`가 전체 User API의 JWT 검증과 `X-User-*` 헤더 전달을 건너뜀
- User 서비스에 `MasterRoleAspect`가 없어 `@RequiresMasterRole`이 실제 권한을 검증하지 못함
- `GlobalExceptionHandler`가 없어 권한 예외가 403이 아닌 500으로 응답될 수 있음

즉, JWT를 발급하는 기능은 있었지만 **Gateway → 헤더 → User AOP → HTTP 상태코드**로 이어지는 권한 경로가 완성되지 않은 상태였습니다.

---

## 3. Thinking

### 서비스 경계 방식 비교

| 방식 | 장점 | 한계 | 판단 |
|---|---|---|---|
| Auth가 User 모듈 직접 참조 | 구현과 타입 공유가 간단 | 인증 정책 변경이 User 빌드·배포까지 확산 | 제외 |
| 공통 계약 없이 서비스별 DTO 복제 | 모듈 빌드는 분리 | 계약 변경 누락과 중복 관리 발생 | 제외 |
| common 계약 + Feign 단방향 통신 | 컴파일 경계 분리, 계약 위치 명확 | 공통 계약 버전 관리 필요 | 선택 |

### 사용자 권한 컨텍스트 전달 방식 비교

| 방식 | 장점 | 한계 |
|---|---|---|
| 매 요청 User 재조회 | role 변경 즉시 반영 | User 장애가 인증 경로 전체에 영향, 네트워크 호출 증가 |
| Gateway 로컬 캐시 | User 호출 감소 | 스케일아웃 시 캐시 불일치와 무효화 관리 필요 |
| JWT에 userId·role 포함 | 일반 요청에서 User 재조회 없이 Gateway가 권한 판단 | 토큰 만료 전 role 변경·탈퇴 즉시 반영 불가 |

User 서비스 장애가 일반 요청의 인증 경로 전체를 막지 않도록 JWT claim 방식을 적용했습니다. 이는 사용자 조회 자체를 없앤 성능 개선이 아니라, **일반 권한 판단과 추가 사용자 정보 조회를 분리한 인증 구조 적용**입니다. 최신 사용자 정보가 필요한 API는 User 서비스를 선택 호출하며, role 변경·탈퇴의 즉시 반영은 명시적인 한계로 남겼습니다.

---

## 4. Solution

### 1단계 — 서비스 경계 분리 적용

1. Auth의 dead import 제거
2. `RequiresAuth`, `RequiresMasterRole`을 common으로 이동
3. `UserRole`을 common의 공유 계약으로 통합
4. Feign 요청·응답 DTO를 common으로 이동
5. `auth/build.gradle`의 `implementation project(':user')` 제거

Auth는 common의 계약만 참조하고, User와는 FeignClient 기반 런타임 HTTP 호출로만 통신하도록 변경했습니다.

### 2단계 — Gateway 중심 인증 컨텍스트 전달 적용

```text
Client
  → Gateway JwtAuthFilter
    → JWT 검증
    → X-User-Id / X-User-Role 헤더 추가
      → User 서비스
        → MasterRoleAspect가 HUB_MANAGER / MASTER 권한 판단
```

- Gateway의 User 전체 제외 경로를 제거하고 sign-in·sign-up만 인증 제외
- User 서비스에 `MasterRoleAspect` 추가
- `@RequiresMasterRole` 호출 시 `X-User-Role`을 읽어 MASTER 여부 검증
- `GlobalExceptionHandler`를 추가해 인증 없음 401, 권한 부족 403으로 응답

---

## 5. Result

### 서비스 경계

- UserService → Auth 도메인 결합도(CBO) 0건
- Auth → User는 common DTO를 사용하는 Feign 단방향 참조
- 순환 의존 없음
- Auth와 User의 독립 빌드·배포 경계 확보

`CBO 0건`은 User 모듈 소스의 import를 정적 분석해 Auth 패키지 참조가 없음을 확인한 값입니다. 런타임 HTTP 호출까지 0이라는 의미는 아닙니다.

### Redis 적용 범위

- User 상세 조회에는 `@Cacheable` + Redis가 적용되어 반복 DB 조회를 줄입니다.
- 사용자 정보·역할 변경과 삭제 시 User 캐시를 무효화합니다.
- Gateway의 JWT 검증과 권한 판단에는 Redis를 사용하지 않습니다.
- 따라서 Redis를 “실시간 인증”이나 “권한 변경 즉시 반영”의 근거로 사용하지 않습니다.

### 권한 통합 테스트

| 호출 주체 | 기대 권한 | 결과 |
|---|---|---|
| MASTER | 사용자 역할 변경 가능 | 200 PASS |
| HUB_MANAGER | MASTER 전용 역할 변경 차단 | 403 PASS |
| 인증 없음 | 요청 차단 | 401 PASS |

---

## 6. 검증 근거

| 주장 | 코드·테스트 근거 |
|---|---|
| Auth/User 컴파일 경계 분리 | `auth/build.gradle`의 `project(':user')` 제거, common 계약 참조 |
| Gateway 사용자 컨텍스트 전달 | `JwtAuthFilter`에서 JWT claim을 `X-User-Id`, `X-User-Role`로 전달 |
| MASTER 권한 통합 | User의 `MasterRoleAspect`와 `@RequiresMasterRole` 적용 |
| 상태코드 일관성 | MASTER 200, HUB_MANAGER 403, 인증 없음 401 통합 검증 |

- [Auth/User 컴파일 타임 의존성 제거 커밋](https://github.com/sparta-i4u/sparta-msa/commit/487ed39864757f08ead7c55a9ce08bbaf1222437)
- [Gateway 우회 경로·MASTER AOP 수정 커밋](https://github.com/sparta-i4u/sparta-msa/commit/e8cb29aa145506fdff564f0d35a53e48599a7da8)
- [서비스 경계 분리 PR #45](https://github.com/sparta-i4u/sparta-msa/pull/45)
- [루트 Gradle 잔존 의존 제거·User 캐시 무효화·README 범위 정정](https://github.com/sparta-i4u/sparta-msa/commit/da886c4)
- [Auth·User·Gateway 통합 테스트 결과 보고서](%5BTest-Report%5D%5B%EB%AF%BC%EC%88%98%E2%80%90User,-Auth,-Gateway-%EB%8F%84%EB%A9%94%EC%9D%B8%5D-%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC-%EB%B3%B4%EA%B3%A0%EC%84%9C)

---

## 7. 회고

처음에는 JWT를 발급하고 모듈을 나누면 인증 구조가 분리됐다고 생각했습니다. 하지만 통합 테스트에서 User API 전체가 Gateway 인증 제외 경로에 포함되고 권한 AOP도 빠진 사실을 확인했습니다.

이후에는 인증 기능의 존재만 확인하지 않고, **Gateway 필터 → 사용자 컨텍스트 전달 → 서비스 권한 판단 → HTTP 응답**까지 전체 경로를 테스트하는 방식으로 바꿨습니다.

---

## 8. 남은 한계

- JWT에 포함된 role은 access token 만료 전까지 즉시 갱신되지 않음
- 탈퇴한 사용자의 기존 access token도 만료 전까지 Gateway 검증을 통과할 수 있음
- Auth DB와 User DB의 role 동기화 이벤트 미구현
- 즉시 권한 회수가 필요하면 Redis blacklist와 토큰 재발급 전략 필요

즉시 권한 회수가 필요한 운영 정책이라면 현재 JWT claim 방식만으로는 충분하지 않습니다. 토큰 수명 단축, refresh token 재발급 정책, Redis blacklist 또는 role 변경 이벤트 동기화를 함께 설계해야 합니다.
