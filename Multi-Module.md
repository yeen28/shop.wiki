# Multi Module

## Structure
```
com.shop
┣ core             ← 핵심 도메인 엔티티, 리포지토리
┃ ┣ domain
┃ ┗ repository
┣ api              ← 웹 계층, 컨트롤러, API 응답/요청 DTO
┣ auth             ← 인증 관련 모듈
┗ common           ← 유틸, 공통 예외, Enum, 공통 DTO
```

## 각 모듈 역할
|         모듈         | 역할                                         |
|:------------------:|--------------------------------------------|
| `core` 또는 `domain` | **비즈니스 로직 중심** 모듈 (엔티티, 리포지토리 포함)          |
|      `common`      | 재사용 가능한 Enum, Exception, Response 형식, 유틸 등 |
|       `api`        | REST API 컨트롤러, API 요청/응답 DTO, 서비스 계층       |
|       `auth`       | 인증, 인가 관련 클래스들 (필터, 토큰 발급 등)               |

## 주의사항
- 절대 domain(또는 core)을 api 모듈에 두지 마세요 → 다른 모듈이 api를 참조하지 못합니다.
- common은 util/DTO 중심이라 JPA 관련 코드를 두는 건 권장되지 않습니다.