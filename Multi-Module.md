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

### 각 모듈 역할
|         모듈         | 역할                                         |
|:------------------:|--------------------------------------------|
| `core` 또는 `domain` | **비즈니스 로직 중심** 모듈 (엔티티, 리포지토리 포함)          |
|      `common`      | 재사용 가능한 Enum, Exception, Response 형식, 유틸 등 |
|       `api`        | REST API 컨트롤러, API 요청/응답 DTO, 서비스 계층       |
|       `auth`       | 인증, 인가 관련 클래스들 (필터, 토큰 발급 등)               |

## 주의사항
- 절대 domain(또는 core)을 api 모듈에 두지 마세요 → 다른 모듈이 api를 참조하지 못합니다.
- common은 util/DTO 중심이라 JPA 관련 코드를 두는 건 권장되지 않습니다.

<br/>

---

<br/>

## Trouble Shooting
### 하위(core)가 상위(api)를 참조하고 있음
> core는 비즈니스 핵심 계층이기 때문에 모든 다른 모듈의 기초(base)가 되어야 합니다.

하위(core)가 상위(api)를 참조하면 순환 의존 구조가 됩니다 → 실무에서는 꼭 피해야 합니다.

항목 | 실무 기준
-- | --
core 모듈 | Entity, Repository, 도메인 로직만 포함. 다른 모듈 의존 ❌
api 모듈 | DTO, 컨트롤러, 서비스. DTO → Entity 변환 책임
변환 위치 | 항상 상위 모듈(api)에서 DTO → Entity 변환 수행
좋은 설계 기준 | "Entity는 외부 세계를 모른다" → 순수한 도메인 모델로 유지

<br/>

#### 권장하는 의존성 방향
```markdown
api     →     core
        ↑
   (dto 변환)
```
- core는 절대 다른 모듈을 의존하지 않음
- DTO → Entity 변환은 항상 상위 모듈(api 등)에서 수행
- Entity에서 외부 모듈 타입을 사용하지 않음

<br/>

### DTO -> Entity 변환 방법 중 3가지
1. `api` 모듈 내부에서 처리 (2가지 방법)
   1) Service 클래스에서 변환 **(가장 흔한 방식)**
    - 변환 위치가 명확함
    - 불필요하게 Mapper 클래스를 만들지 않아도 됨 (간단한 프로젝트나 초기 단계에서 선호)
    ```java
    Product product = Product.builder()
            .name(dto.name())
            .price(dto.price())
            .category(dto.category())
            .build();
    ```

   2) DTO 클래스 내부에 변환 메서드 구현 (지양하는 방법)
    ```java
    // api 모듈
    package com.shop.api.model;

    public record ProductDto(String name, int price, String category) {
        public Product toEntity() {
            return Product.builder()
                    .name(name)
                    .price(price)
                    .category(category)
                    .build();
        }
    }
    ```
   하지만 이건 DTO가 도메인을 알아야 하므로, 구조적으로 의존성 역전이 어긋납니다. <br/>
   → 따라서 이 방식은 작은 프로젝트나 내부 전용용 API에서만 제한적으로 사용합니다. <br/>
   규모가 커질수록 지양합니다.

<br/>

2. Mapper 또는 Assembler 분리 (복잡하거나 규모 있는 프로젝트)

- DTO 변환 로직이 분리되어 SRP(Single Responsibility Principle) 충족
- 테스트, 재사용, 유지보수 용이
- 특히 DTO 구조가 복잡해질수록 효과적

   <br/>

  `ProductMapper` 클래스 생성
   ```java
   @Component
   public class ProductMapper {
       public Product toEntity(ProductDto dto) {
           return Product.builder()
                   .name(dto.name())
                   .price(dto.price())
                   .category(dto.category())
                   .build();
       }

       public ProductDto toDto(Product entity) {
           return new ProductDto(entity.getName(), entity.getPrice(), entity.getCategory());
       }
   }
   ```
   Service에서 사용:
   ```java
   Product product = productMapper.toEntity(dto);
   ```

<br/>

3. `MapStruct`
- `@Mapper` 인터페이스를 정의하면, 컴파일 시점에 구현 클래스가 자동 생성됩니다.
- `toEntity()`, `toDto()` 메서드만 선언하면 됩니다.

  1) Gradle 설정 방법 (Spring Boot 3.x 기준)
  ```gradle
  plugins {
      id 'java'
      id 'org.springframework.boot' version '3.2.0'
      id 'io.spring.dependency-management' version '1.1.3'
      id 'net.ltgt.apt' version '0.21' // annotation processing 지원
  }

  dependencies {
      implementation 'org.mapstruct:mapstruct:1.5.5.Final'
      annotationProcessor 'org.mapstruct:mapstruct-processor:1.5.5.Final'
  }
  ```

  2) Mapper 작성 예시
  ```java
  public record ProductDto(String name, int price, String category) {...}
  ```
  ProductMapper 인터페이스 (api 모듈에 위치)
  ```java
  @Mapper(componentModel = "spring") // componentModel = "spring" 옵션을 주면 Spring Bean으로 자동 등록됩니다.
  public interface ProductMapper {
      Product toEntity(ProductDto dto);
      ProductDto toDto(Product product);
  }
  ```

  3) 사용 예시
  ```java
  @Service
  @RequiredArgsConstructor
  public class ProductService {

      private final ProductRepository productRepository;
      private final ProductMapper productMapper;

      public void save(ProductDto dto) {
          Product product = productMapper.toEntity(dto);
          productRepository.save(product);
      }
  }
  ```
정리
- 작은 프로젝트: 수동 매핑 (서비스 or DTO 내부)
- 중간 이상 프로젝트: Mapper 클래스 분리
- 규모 큰 실무 프로젝트: MapStruct 도입 → 성능 + 유지보수 + 안정성 3박자 모두 확보

<br/>

---

<br/>

방식 | 실무 적합도 | 설명
-- | -- | --
Service 내부에서 변환 | ✅ 자주 사용 | 간단하고 명확, 초기 프로젝트에 적합
Mapper/Assembler 클래스 | ✅ 강력 추천 | 규모가 커질수록 효과적, SRP 원칙 충족
DTO 내부에서 변환 | ⚠️ 제한적 사용 | 간단한 경우 가능, 하지만 계층 의존성 깨질 수 있음
