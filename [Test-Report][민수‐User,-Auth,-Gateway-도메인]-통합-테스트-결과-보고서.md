# [Test Report] Auth / User / Gateway 통합 테스트 결과 보고서

> 작성자: 민수 | 테스트 일자: 2026-06-12  
> 목적: `refactor/auth-user-dep-v2` 브랜치 PR #45 머지 후 서비스 간 실제 호출 정상 동작 여부 검증

---

## 테스트 환경

| 항목 | 내용 |
|------|------|
| 실행 환경 | 로컬 macOS (Darwin 25.5.0) |
| DB | H2 in-memory (Auth, User 각각 독립) |
| Cache | 인증 테스트 범위에 캐시 미사용 (Redis는 Delivery 배정 순번 관리용) |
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
| TC-3 | Gateway → X-User-Id/Role 헤더 전달 | ✅ PASS | |
| TC-4 | @RequiresMasterRole AOP 동작 | ✅ PASS | MasterRoleAspect 추가 + GlobalExceptionHandler 추가로 수정 완료 |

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

## 테스트 중 발견·수정한 이슈

| 우선순위 | 이슈 | 영향 범위 | 권장 조치 |
|----------|------|-----------|-----------|
| ~~HIGH~~ | ~~User 서비스에 MasterRoleAspect 없음~~ | ~~권한 우회 가능~~ | ✅ 수정 완료 (MasterRoleAspect 추가) |

---

## 결론

| 항목 | 결과 |
|------|------|
| 서비스 기동 (Eureka + Auth + User + Gateway) | ✅ 정상 |
| Auth → User Feign 호출 (컴파일 타임 의존 제거 후) | ✅ 정상 |
| Gateway JWT 파싱 + 헤더 전달 | ✅ 정상 |
| AOP 권한 어노테이션 | ✅ MasterRoleAspect 추가 후 정상 동작 |

`refactor/auth-user-dep-v2` 리팩토링 목표(컴파일 타임 의존 제거)는 달성됨.  
통합 테스트에서 발견한 Gateway 제외 경로와 AOP 누락을 수정해 인증·권한 경로를 완성했습니다.

Redis는 Delivery 도메인의 배송 담당자 배정 순번 관리에 사용하며, 현재 Auth·User·Gateway 통합 테스트 범위에는 포함하지 않습니다.
