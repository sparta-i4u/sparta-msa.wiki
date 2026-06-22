MSA설계에 따른 역할분리

## 🧑‍💼 User 모듈

**사용자 정보 관리 및 비즈니스 로직 처리**

이 모듈은 사용자와 관련된 핵심 데이터와 로직을 담당합니다. 데이터베이스와 직접 연결되어 사용자 엔티티를 관리하며, 인증된 사용자에 대해 다양한 비즈니스 기능을 제공합니다.

### 주요 기능
- **사용자 정보 저장, 조회, 수정, 삭제**  
  기본적인 CRUD 작업을 수행하여 사용자 정보를 효율적으로 관리합니다.
  
- **사용자 역할(Role) 업데이트**  
  일반 사용자, 관리자 등 다양한 권한 레벨을 지정할 수 있습니다.
  
- **관리자 권한에 따른 조건 분기 처리**  
  권한에 따라 접근 가능 기능을 제어함으로써 보안을 강화합니다.
  
- **DB와 직접 연결되어 사용자 엔티티 관리**  
  실제 사용자 정보를 DB에 저장하고 관리하는 중심적인 역할을 합니다.

---

## 🔐 Auth 모듈

**사용자 인증 및 권한 처리 담당**

이 모듈은 사용자의 인증 절차와 보안 관련 기능을 전담합니다. 사용자가 로그인하거나 회원가입할 때, 인증을 처리하고 JWT 토큰을 발급하여 사용자의 신원을 보장합니다.

### 주요 기능
- **회원가입 및 로그인 기능 제공**  
  새로운 사용자 등록 및 기존 사용자 인증을 처리합니다.
  
- **비밀번호 암호화 및 검증**  
  사용자 비밀번호는 안전하게 암호화되어 저장되며, 로그인 시 검증됩니다.
  
- **JWT 토큰 생성 및 발급**  
  인증된 사용자에게 토큰을 발급하여, 서비스 간 인증 정보를 전달합니다.
  
- **사용자 인증 후 User 모듈로 정보 전달 (via FeignClient)**  
  인증이 완료된 사용자의 정보를 User 서비스로 전달하여 추가 처리를 가능하게 합니다.
  
- **유저 권한(Role) 체크 (@RequiresMasterRole 등)**  
  어노테이션 기반 권한 제어로, 특정 기능 접근을 제한할 수 있습니다.

---

## 🌐 Gateway 모듈

**외부 요청 진입점 및 라우팅 처리**

Gateway는 클라이언트와 서버 간의 **프론트 도어 역할**을 합니다. 외부의 모든 요청은 이 모듈을 통해 들어오며, 각 서비스로 안전하게 라우팅됩니다.

### 주요 기능
- **클라이언트로부터 모든 요청 수신**  
  서비스 접근의 유일한 진입점으로 동작합니다.
  
- **요청을 각 서비스로 라우팅**  
  내부 서비스(User, Auth 등)로 요청을 적절히 분배합니다.
  
- **필터를 통한 요청 및 응답 로깅 처리**  
  요청 흐름을 추적하고 디버깅을 위한 로그를 기록합니다.
  
- **토큰 인증 필터 (JWT 검증)**  
  요청에 포함된 JWT 토큰의 유효성을 검사하여 인증되지 않은 접근을 차단합니다.

---

## 🔑 JWT Payload 전략

Gateway의 JwtAuthFilter는 JWT 검증 후 `userId`, `email`, `role` 클레임을 추출해 `X-User-Id`, `X-User-Email`, `X-User-Role` 헤더로 downstream 서비스에 전달합니다.

### 매 요청마다 User 서비스를 조회하지 않는 이유

인증 방식으로 세 가지를 비교했습니다:

| 방식 | 장점 | 단점 |
|---|---|---|
| 매 요청 User 서비스 재조회 | role 변경 즉시 반영 | User 서비스가 인증 경로의 SPOF가 됨 |
| 로컬 캐시 (Gateway) | User 호출 횟수 감소 | 캐시 만료 전까지 role 변경 미반영, 무효화 복잡 |
| **JWT claim 포함** (채택) | 일반 권한 판단에서 User 호출 없음, 수평 확장 용이 | role 변경·탈퇴가 토큰 만료(최대 1시간)까지 미반영 |

JWT claim 방식을 채택한 핵심 이유는 **일반 권한 판단 경로의 런타임 결합 제거**입니다. 최신 사용자 상세 정보가 필요한 요청은 User 서비스를 선택 호출합니다. User의 Redis 캐시는 이 상세 조회의 DB 접근을 줄이는 별도 기능이며 Gateway 인증에는 사용하지 않습니다.

### 한계
- role을 변경해도 기존 토큰이 만료(access token 기준 약 1시간)되기 전까지는 변경된 권한이 적용되지 않습니다.
- 로그아웃 블랙리스트가 구현되지 않아 토큰 탈취 시 만료 전까지 사용 가능합니다.

---

## ⚠️ Auth → User 컴파일 타임 의존성 문제 및 해결

### 발견된 문제

초기 설계에서 `auth/build.gradle`에 `implementation project(':user')`가 포함되어 있었습니다. MSA에서 서비스는 런타임에 HTTP/Feign으로 통신해야 하는데, 컴파일 타임에 상대 모듈 소스를 직접 참조하면 배포 독립성이 어렵고 단일 빌드 단위로 묶이게 됩니다.

구체적인 컴파일 타임 의존 항목은 다음과 같았습니다:

| 항목 | 위치 | 문제 |
|---|---|---|
| `UserRole` enum | `user.domain.UserRole` | auth에서 직접 import |
| `RequiresAuth`, `RequiresMasterRole` | `user.infrastructure.security.aop` | auth Aspect에서 참조 |
| `UserCreateRequestDto` | `user.application.dtos.request` | Feign 요청 타입 |
| `UserDetailResponseDto` | `user.application.dtos.response` | Feign 응답 타입 |
| `UserRepository`, `User`, `UserException` | `user.domain`, `user.application` | dead import (실제 미사용) |

### 해결 방법 (5 커밋)

1. **dead import 제거**: `AuthService`에서 사용하지 않는 `UserRepository`, `User`, `UserException`, `UserRole` import 삭제
2. **어노테이션 이동**: `RequiresAuth`, `RequiresMasterRole`을 `common.security.aop`로 이동, auth Aspect의 `@Around` pointcut 문자열 업데이트
3. **UserRole 통합**: 동일한 값을 가진 `AuthUserRole`/`UserRole` 중 `UserRole`을 `common.domain`으로 이동, `AuthUserRole.toUserRole()` 제거
4. **Feign 계약 DTO 이동**: `UserCreateRequestDto`, `UserDetailResponseDto`를 `common.application.dtos`로 이동
5. **의존성 제거**: `auth/build.gradle`에서 `implementation project(':user')` 삭제

### 결과

- auth 모듈은 `implementation project(':common')`만 참조
- user 서비스와의 통신은 FeignClient를 통한 런타임 HTTP 호출로만 이루어짐
- common 모듈은 두 서비스가 공유하는 계약(DTO, 열거형, 어노테이션)만 포함

---

> ✅ **요약**:  
> `User`, `Auth`, `Gateway`는 각기 독립적인 역할을 가지며, 함께 연동되어 보안성 높은 사용자 인증 및 정보 관리 시스템을 구성합니다.  
> Auth → User 컴파일 타임 의존성을 제거하여 각 서비스가 독립적으로 빌드·배포될 수 있는 구조로 개선했습니다.
