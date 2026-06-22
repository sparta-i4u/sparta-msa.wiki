# [Test Report] Auth / User / Gateway 통합 테스트 결과 보고서

> 작성자: 민수 | 테스트 일자: 2026-06-12  
> 목적: `refactor/auth-user-dep-v2` 브랜치 PR #45 머지 후 서비스 간 실제 호출 정상 동작 여부 검증

---

## 테스트 환경

| 항목 | 내용 |
|------|------|
| 실행 환경 | 로컬 macOS (Darwin 25.5.0) |
| DB | H2 in-memory (Auth, User 각각 독립) |
| Cache | Redis (localhost:6379) |
| Service Discovery | Eureka (localhost:19090) |

### 서비스 포트

| 서비스 | 포트 | 상태 |
|--------|------|------|
| Eureka | 19090 | UP |
| User-Service | 19092 | UP |
| Auth-Service | 19093 | UP |
| Gateway | 19091 | UP (WebFlux reactive) |

---

## 테스트 계정

| 계정 | email | role | 비고 |
|------|-------|------|------|
| MASTER | master@example.com | MASTER | 회원가입으로 생성 |
| HUB_MANAGER | hub_manager1@i4u.com | HUB_MANAGER | AuthDataInitializer 초기 데이터 |

---

## 테스트 결과 요약

| TC | 항목 | 결과 | 비고 |
|----|------|------|------|
| TC-1 | 회원가입 (Auth 저장 + Feign User 생성) | ✅ PASS | |
| TC-2 | 로그인 + JWT 발급 (userId + role 포함) | ✅ PASS | |
| TC-3 | Gateway → X-User-Id/Role 헤더 전달 | ✅ PASS | Redis Serializable 수정 필요했음 |
| TC-4 | @RequiresMasterRole AOP 동작 | ✅ PASS | MasterRoleAspect 추가 + GlobalExceptionHandler 추가로 수정 완료 |
| TC-5 | User 조회 Redis 직렬화·캐시 저장 | ✅ PASS | User 프로세스가 실행 중인 조회 캐시 범위 |
| TC-6 | role 변경 후 기존 토큰 미반영 | ✅ PASS | Auth/User DB 분리로 동기화 지연 확인 |

---

## 상세 테스트 내용

### TC-1: 회원가입

```bash
POST /api/v1/auth/sign-up (Gateway: 19091 → Auth: 19093)
Body: { username, password, nickname, email, slackId, role: "MASTER" }
```

**결과**: 200 OK  
**동작**: Auth 서비스가 `AuthUser`를 저장하고, Feign을 통해 User 서비스에 `createUser` 호출 → User 서비스도 동기 생성  
**확인 포인트**: Auth → User Feign 호출 시 `UserCreateRequestDto` (common 모듈)을 통해 의존성 없이 통신

---

### TC-2: 로그인 및 JWT 발급

```bash
POST /api/v1/auth/sign-in (Auth: 19093)
Body: { email, password }
```

**결과**: 200 OK  
**JWT payload 확인**:
```json
{
  "sub": "master@example.com",
  "userId": "b070460f-a8be-44f5-ae10-25036e217b25",
  "role": "MASTER",
  "iat": 1781232895,
  "exp": 1781236495
}
```

**설계 포인트**: JWT에 `userId`와 `role`을 담아 매 요청마다 User 서비스 재조회 없이 인가 처리 가능

---

### TC-3: Gateway → X-User-* 헤더 전달

```bash
GET /api/v1/users/{userId} (Gateway: 19091 → User: 19092)
Header: Authorization: Bearer <JWT>
```

**결과**: 200 OK  
```json
{
  "userId": "b070460f-a8be-44f5-ae10-25036e217b25",
  "role": "MASTER",
  "username": "testmaster"
}
```

**동작 흐름**:
1. Gateway가 JWT에서 `userId`, `role` 추출
2. 요청에 `X-User-Id`, `X-User-Role` 헤더 추가 후 downstream 전달
3. User 서비스는 `@RequestHeader`로 수신 → 추가 토큰 검증 불필요

**발생한 이슈 및 수정**:  
`UserDetailResponseDto`가 `Serializable`을 구현하지 않아 Redis 직렬화 실패 (500)  
→ `implements Serializable` + `serialVersionUID = 1L` 추가로 해결

---

### TC-4: @RequiresMasterRole 권한 어노테이션

```bash
PUT /api/v1/users/{adminUserId}/role/{targetUserId}?newRole=HUB_MANAGER
```

**결과**: ✅ PASS

| 케이스 | HTTP | 메시지 |
|--------|------|--------|
| MASTER 계정 호출 | 200 | 사용자 역할 변경 성공 |
| HUB_MANAGER 계정 호출 | 403 | 권한이 없습니다. |
| 인증 없음 (토큰 미포함) | 401 | Authorization 헤더가 없습니다. |

**수정 내용**:

1. **`MasterRoleAspect` 신규 추가** (`user/infrastructure/security/aop/`)  
   User 서비스는 Gateway에서 `X-User-Role` 헤더로 인증 정보를 받으므로,  
   `RequestContextHolder`로 `HttpServletRequest`를 가져와 헤더를 직접 읽어 MASTER 여부 검증

2. **`GlobalExceptionHandler` 신규 추가** (`user/presentation/`)  
   User 서비스에 `@RestControllerAdvice`가 없어 `UserException(FORBIDDEN)`이 500으로 응답됨  
   → `CustomException`을 캐치해 `e.getStatus()`에 맞는 HTTP 상태코드로 응답하도록 수정

3. **Gateway `JwtAuthFilter.excludedRoutes` 수정**  
   기존 `/api/v1/users`가 통째로 제외되어 모든 User 서비스 경로에서 JWT 검증 + 헤더 추가가 스킵됨  
   → `/api/v1/users` 제거 (sign-in, sign-up만 제외)

4. **`spring-boot-starter-aop` 의존성 추가** (`user/build.gradle`)

**AOP 동작 흐름**:
```
Gateway (JwtAuthFilter)
  → JWT 검증 + X-User-Id, X-User-Role 헤더 추가
  → User 서비스 전달
    → MasterRoleAspect (@Around @RequiresMasterRole)
      → X-User-Role 헤더 읽기
      → MASTER면 proceed(), 아니면 UserException(PERMISSION_DENIED) → 403
```

---

### TC-5: User 조회 Redis 캐시 범위

**검증 범위**:
1. User 서비스가 실행 중인 상태에서 사용자 상세 조회
2. `UserDetailResponseDto` Redis 직렬화
3. 동일 조회의 Redis 캐시 사용

**설계 확인**: `@Cacheable` + Redis는 User 서비스 내부의 반복 DB 조회를 줄입니다.

**정정**: User 프로세스 자체를 종료하면 User API는 Redis에 접근할 실행 주체도 함께 사라지므로 캐시 응답을 제공할 수 없습니다. Redis 캐시는 DB 조회 감소 수단이며 User 서비스 장애 대응 수단이 아닙니다. Gateway의 JWT 권한 판단이 User 재조회 없이 동작하는 것과 User 조회 캐시는 서로 다른 범위입니다.

---

### TC-6: role 변경 후 기존 JWT 미반영

**시나리오**:
1. `hub_manager1` (HUB_MANAGER)로 로그인 → 토큰 발급 (role: HUB_MANAGER)
2. MASTER 권한으로 hub_manager1의 role을 DELIVERY로 변경 (User DB 업데이트)
3. hub_manager1 재로그인 시 토큰 role 확인

**결과**: 재로그인 후에도 role = HUB_MANAGER (DELIVERY 미반영)

**원인**:
```
Auth DB (p_auth_user)  ← JWT 발급 시 role 참조
User DB (p_user)       ← role 변경 API로 업데이트됨
```
두 DB가 **독립적으로 관리**되어 User DB 변경이 Auth DB에 동기화되지 않음

**설계 한계**:
- User 서비스에서 role 변경 → Auth 서비스에 동기화 이벤트 없음
- 현재 구조에서는 role 변경이 JWT에 반영되려면 Auth DB도 함께 업데이트해야 함
- 또는 Feign/이벤트로 Auth ↔ User role 동기화 필요

**기존 JWT 미반영**:  
JWT payload에 role이 박혀 있으므로, 토큰 유효기간(1시간) 동안 변경 이전 role 유지  
→ 즉각 반영 필요 시 토큰 무효화(블랙리스트) + 재로그인 강제 필요

---

## 발견된 이슈 및 후속 과제

| 우선순위 | 이슈 | 영향 범위 | 권장 조치 |
|----------|------|-----------|-----------|
| ~~HIGH~~ | ~~User 서비스에 MasterRoleAspect 없음~~ | ~~권한 우회 가능~~ | ✅ 수정 완료 (MasterRoleAspect 추가) |
| MEDIUM | Auth↔User role 동기화 없음 | role 변경이 즉시 JWT에 미반영 | Feign/이벤트로 Auth DB 동기화 |
| LOW | UserDetailResponseDto Serializable 누락 | Redis 캐시 실패 (500) | ✅ 이미 수정 완료 |
| LOW | 로그아웃 블랙리스트 미구현 | 강제 로그아웃 불가 | Redis blacklist 구현 |

---

## 수정 사항 (테스트 중 발견 및 수정 완료)

### UserDetailResponseDto Serializable 추가

```java
// common/src/main/java/com/i4u/common/application/dtos/response/UserDetailResponseDto.java
public class UserDetailResponseDto implements Serializable {
    @Serial
    private static final long serialVersionUID = 1L;
    // ...
}

// user/src/main/java/com/i4u/user/application/dtos/response/UserDetailResponseDto.java
public class UserDetailResponseDto implements Serializable {
    @Serial
    private static final long serialVersionUID = 1L;
    // ...
}
```

**이유**: Spring Cache + Redis JDK 직렬화는 `Serializable` 구현 필수  
JDK `DefaultSerializer`가 `Serializable`이 아닌 객체를 직렬화하려 하면 `IllegalArgumentException` 발생

---

## 결론

| 항목 | 결과 |
|------|------|
| 서비스 기동 (Eureka + Auth + User + Gateway) | ✅ 정상 |
| Auth → User Feign 호출 (컴파일 타임 의존 제거 후) | ✅ 정상 |
| Gateway JWT 파싱 + 헤더 전달 | ✅ 정상 |
| User 상세 조회 Redis 캐시 | ✅ 직렬화·캐시 저장 확인 |
| AOP 권한 어노테이션 | ✅ MasterRoleAspect 추가 후 정상 동작 |
| role 동기화 | ⚠️ Auth↔User DB 독립 → 지연 발생 |

`refactor/auth-user-dep-v2` 리팩토링 목표(컴파일 타임 의존 제거)는 달성됨.  
추가로 2가지 운영 리스크(AOP 누락, role 동기화)가 발견되어 별도 이슈로 관리 필요.
