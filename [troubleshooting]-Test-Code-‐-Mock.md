# 잘못된 Mock 사용으로 인한 오류

<br/>

## 기존 테스트 코드
```java
// given
Product mockProduct = setMockProduct();
doReturn(mockProduct).when(productMapper).toEntity(any(ProductDto.class));

// when
productService.addProduct(any(ProductDto.class));

// then
verify(productRepository, times(1)).save(mockProduct);
```

<br/>

## 오류 발생
상품 정보 추가하는 부분에서 잘못된 mock을 사용하여 다음과 같은 오류가 발생했습니다.
```
org.mockito.exceptions.misusing.PotentialStubbingProblem: 
Strict stubbing argument mismatch. Please check:
 - this invocation of 'toEntity' method:
    productMapper.toEntity(null);
    -> at com.shop.api.service.ProductService.addProduct(ProductService.java:27)
 - has following stubbing(s) with different arguments:
    1. productMapper.toEntity(null);
      -> at com.shop.api.service.ProductServiceUnitTest.addProduct_test(ProductServiceUnitTest.java:59)
Typically, stubbing argument mismatch indicates user mistake when writing tests.
Mockito fails early so that you can debug potential problem easily.
However, there are legit scenarios when this exception generates false negative signal:
  - stubbing the same method multiple times using 'given().will()' or 'when().then()' API
    Please use 'will().given()' or 'doReturn().when()' API for stubbing.
  - stubbed method is intentionally invoked with different arguments by code under test
    Please use default or 'silent' JUnit Rule (equivalent of Strictness.LENIENT).
For more information see javadoc for PotentialStubbingProblem class.

	at com.shop.api.service.ProductService.addProduct(ProductService.java:27)
	at com.shop.api.service.ProductServiceUnitTest.addProduct_test(ProductServiceUnitTest.java:62)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
```
`org.mockito.exceptions.misusing.PotentialStubbingProblem: Strict stubbing argument mismatch.`은 Mockito의 **strict stubbing**에서 스텁된 인자와 실제 호출된 인자가 다를 때 발생하는 예외입니다.

<br/>

## 발생 원인
현재 테스트에서는 다음과 같은 스텁이 존재합니다.
`doReturn(mockProduct).when(productMapper).toEntity(any(ProductDto.class));`
그런데 실제 코드에서 toEntity(null)이 호출되었고, Mockito는 any(ProductDto.class)로 스텁된 것과 null로 호출된 것을 다르게 본 것입니다.

즉, Mockito는 `any(ProductDto.class)`는 null이 아닌 객체를 의미한다고 간주했지만 실제 코드에서는 `productMapper.toEntity(null)`이 실행됨. → 매칭 실패 → 예외 발생

<br/>

## 그럼 any()는 언제 사용하는걸까? 그리고 왜 null로 호출됐을까?
우선, any()에 대해 알아야 하는 점은 **any()는 "어떤 인자든 허용되는 Matcher"이지 실제 값을 반환하는 메서드가 아닙니다.**

### 문제 핵심
`productService.addProduct(any(ProductDto.class));` -> 이 부분에서 문제가 발생합니다.

`any(ProductDto.class)`는 Mockito 내부에서 인자 매칭에만 쓰는 도구인데, 여기서 실제 인자처럼 사용했기 때문에 결과적으로 null이 전달된 것입니다.

### 잘못된 사용 예시
```java
productService.addProduct(any(ProductDto.class)); // 실제 호출에 사용 → any()는 null 반환
```
→ 이 코드는 productService.addProduct(null) 과 같게 됩니다.

### 해결 방법: 실제 객체를 넘겨야 함
```java
ProductDto productDto = new ProductDto();
productService.addProduct(productDto);
```
→ 그런 다음 Mockito에서는 `any(ProductDto.class)`나 `eq(productDto)`로 매칭합니다.

<br/>

## 정리
- `any()`는 Mockito의 ArgumentMatcher입니다.
- 실제 메서드 호출에 `any()`를 넘기면 `null`이 전달됩니다.
- Mockito가 strict stubbing 모드일 경우, `any()`와 `null`을 다르게 취급하기 때문에 에러가 납니다.
- 따라서 실제 인자를 넘겨야 하고, verify/stub 시에 any()를 사용하는 것이 올바른 패턴입니다.

<br/>

## 최종 수정된 코드 (테스트 성공)
```java
// given
Product mockProduct = setMockProduct();
ProductDto mockDto = new ProductDto("mock name", 1000, "mock category");
doReturn(mockProduct).when(productMapper).toEntity(any(ProductDto.class));

// when
productService.addProduct(mockDto);

// then
verify(productRepository, times(1)).save(mockProduct);
```