# 3M-B2B GitHub Wiki

I4U 팀의 B2B 물류 관리 및 배송 시스템 설계·구현 기록입니다.

## ✅ 성과 요약

| 영역 | 개선·해결한 문제 | 효과 |
|---|---|---|
| 서비스 경계 | Auth → User 직접 Entity 참조와 컴파일 타임 결합 제거 | UserService → Auth CBO 0건, 순환 의존 없음 |
| 인증 컨텍스트 전달 | Gateway에서 JWT 검증 후 `X-User-*` 헤더로 사용자 정보 전달 | 매 요청 User 재조회 없이 일반 권한 판단 가능 |
| 권한 검증 | `@RequiresMasterRole` 기반 AOP 권한 검사와 예외 응답 정리 | MASTER 200, HUB_MANAGER 403, 미인증 401로 응답 기준 통일 |
| 로컬 인프라 | Docker Compose로 Gateway·Eureka·각 서비스·관측 도구 통합 | 서비스 간 연동과 테스트 재현 비용 감소 |

문서는 `문제 → 설계 판단 → 구현 근거 → 검증 → 개선 효과` 흐름으로 구성. 인증 정책 변경이 User 배포로 확산되는 문제를 줄이고, Gateway부터 User 서비스까지 동일한 권한 판단을 유지하는 구조 확인 가능.

## 📌 추천 읽는 순서

| 순서 | 문서 | 확인할 강점 |
|---|---|---|
| 1 | [민수 담당 작업 모음](민수-담당-작업) | 담당 범위, 핵심 문제, 결과 요약 |
| 2 | [[Trouble Shooting] 인증 구조 설계와 서비스 경계 분리]([Trouble-Shooting][민수‐User,-Auth,-Gateway-도메인]-인증-구조-설계와-서비스-경계-분리) | 문제 정의, 대안 비교, 구현 근거, 검증 결과 |
| 3 | [[Discussion] User·Auth·Gateway 역할 분리]([Discussion][민수‐User,-Auth,-Gateway-도메인]-MSA설계에-따른-역할분리) | 서비스 책임 경계와 JWT 기반 인증 컨텍스트 설계 |
| 4 | [[Discussion] Docker Compose 기반 인프라 구성]([Discussion][민수‐전체-도메인]-🐳-Docker-Compose-기반-인프라-구성) | 로컬 MSA 실행 환경과 서비스 연동 구조 |
| 5 | [[Test Report] Auth·User·Gateway 통합 테스트 결과]([Test-Report][민수‐User,-Auth,-Gateway-도메인]-통합-테스트-결과-보고서) | MASTER/HUB_MANAGER/미인증 응답 검증 |

## 페이지 구성

| 페이지 | 설명 |
|---|---|
| [민수 담당 작업 모음](민수-담당-작업) | User·Auth·Gateway, 인증/권한 흐름, Docker Compose 인프라 담당 문서 모음 |
| [[Trouble Shooting] 인증 구조 설계와 서비스 경계 분리]([Trouble-Shooting][민수‐User,-Auth,-Gateway-도메인]-인증-구조-설계와-서비스-경계-분리) | Auth → User 직접 참조 제거, Gateway 인증 컨텍스트 전달, AOP 권한 검증 |
| [[Discussion] User·Auth·Gateway 역할 분리]([Discussion][민수‐User,-Auth,-Gateway-도메인]-MSA설계에-따른-역할분리) | 서비스 책임 경계와 JWT payload 전달 방식 검토 |
| [[Discussion] Docker Compose 기반 인프라 구성]([Discussion][민수‐전체-도메인]-🐳-Docker-Compose-기반-인프라-구성) | Eureka·Gateway·서비스·PostgreSQL·Redis·Zipkin 통합 실행 환경 |
| [[Test Report] Auth·User·Gateway 통합 테스트 결과]([Test-Report][민수‐User,-Auth,-Gateway-도메인]-통합-테스트-결과-보고서) | MASTER 200, HUB_MANAGER 403, 미인증 401 응답 검증 |

## 프로젝트 공통 문서

- [[Discussion] MSA Project 초기 구조]([Discussion][전체‐전체-도메인]-MSA-Project-초기-구조)
- [[Discussion] 프로젝트 관리 및 협업 - JIRA]([Discussion][전체‐프로젝트]-프로젝트-관리-및-협업-‐-JIRA)
- [[Trouble Shooting] MSA Project 초기 구조 구성 문제]([Trouble-Shooting][전체‐전체-도메인]-MSA-Project-초기-구조-구성-문제)

## 📝 각 페이지 작성 항목

담당 작업 문서는 아래 항목을 기준으로 읽히도록 정리합니다.

- **문제** — 서비스 경계, 인증 컨텍스트, 권한 검증에서 발생한 문제
- **설계 판단** — 검토한 대안과 선택 이유
- **구현 근거** — 실제 모듈, 필터, AOP, Docker Compose 구성
- **검증** — 통합 테스트와 응답 코드 기준
- **개선 효과** — 결합도 감소, 권한 판단 일관성, 테스트 재현성 향상
