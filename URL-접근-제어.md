# URL 접근 제어
`@PreAuthorize` 이외의 접근 제어에 대해 알아보았습니다.

<br/>

## URL 접근 제어 비교
**Spring Boot 3.1+ / Spring Security 6+ / Jwt 조합**에서는 다음과 같은 방식이 주류입니다.

접근 방식 | 사용 여부 | 실무 적합성
-- | -- | --
@PreAuthorize | 점점 덜 사용 | 권한 로직이 컨트롤러에 노출됨 → 복잡한 정책에는 부적합
SecurityFilterChain + Custom JwtFilter + 권한별 URI 설정 | 주로 사용 | (권장 방식) — 역할별 URI 제한을 필터에서 처리
MethodSecurity (ex. @PreAuthorize) | 단순한 프로젝트에서만 사용 | 간단한 API 보호에는 여전히 유용

<br/>

### 권장 방식: Jwt + SecurityFilterChain + Role 기반 URL 접근 제어
```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
        .csrf(csrf -> csrf.disable())
        .sessionManagement(sess -> sess.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/admin/**").hasRole("ADMIN")
            .requestMatchers("/user/**").hasAnyRole("USER", "ADMIN")
            .anyRequest().permitAll()
        )
        .addFilterBefore(jwtAuthenticationFilter(), UsernamePasswordAuthenticationFilter.class)
        .build();
}
```
- JWT 토큰을 `Filter`에서 파싱 → `SecurityContextHolder`에 `Authentication` 등록
- `/admin/**` → `ROLE_ADMIN`만 접근 가능
- 이 방식이 실무에서 가장 깔끔하고, 유지보수에도 유리하다고 합니다.

### _Troubleshooting_: SecurityConfig.java의 SecurityFilterChain에서 접근제어하는 부분에서 접한 오류
```java
@Bean
protected SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
	return http
			// CSRF, CORS
			.csrf(AbstractHttpConfigurer::disable)
			.cors(Customizer.withDefaults())

			// ...생략

			// Permission rules
			.authorizeHttpRequests(authorizeHttpRequests -> authorizeHttpRequests
					.requestMatchers(AUTH_WHITELIST).permitAll()
					.requestMatchers(AUTH_ADMIN_LIST).hasRole("**ROLE_ADMIN**")
			)
			.build();
}
```

```bash
# 오류 로그
Error starting ApplicationContext. To display the condition evaluation report re-run your application with 'debug' enabled.
2025-04-30T20:18:51.955+09:00 ERROR 9458 --- [           main] o.s.boot.SpringApplication               : Application run failed

org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'filterChain' defined in class path resource [com/shop/auth/config/SecurityConfig.class]: Failed to instantiate [org.springframework.security.web.SecurityFilterChain]: Factory method 'filterChain' threw exception with message: ROLE_ADMIN should not start with ROLE_ since ROLE_ is automatically prepended when using hasAnyRole. Consider using hasAnyAuthority instead.
	at org.springframework.beans.factory.support.ConstructorResolver.instantiate(ConstructorResolver.java:657) ~[spring-beans-6.2.5.jar:6.2.5]
	# ...생략
Caused by: org.springframework.beans.BeanInstantiationException: Failed to instantiate [org.springframework.security.web.SecurityFilterChain]: Factory method 'filterChain' threw exception with message: ROLE_ADMIN should not start with ROLE_ since ROLE_ is automatically prepended when using hasAnyRole. Consider using hasAnyAuthority instead.
	at org.springframework.beans.factory.support.SimpleInstantiationStrategy.lambda$instantiate$0(SimpleInstantiationStrategy.java:199) ~[spring-beans-6.2.5.jar:6.2.5]
	# ...생략
Caused by: java.lang.IllegalArgumentException: ROLE_ADMIN should not start with ROLE_ since ROLE_ is automatically prepended when using hasAnyRole. Consider using hasAnyAuthority instead.
	at org.springframework.util.Assert.isTrue(Assert.java:135) ~[spring-core-6.2.5.jar:6.2.5]
	# ...생략
```
- 오류 내역 중  `ROLE_ADMIN should not start with ROLE_ since ROLE_ is automatically prepended when using hasAnyRole.`를 보면 알 수 있듯이 `ROLE_`이라는 prefix를 넣어서 발생한 문제입니다.
- 그러므로 `.requestMatchers(AUTH_ADMIN_LIST).hasRole("ADMIN")`으로 수정하면 정상 동작하는 것을 확인할 수 있습니다.

<br/>

### `@PreAuthorize`는 언제 쓰나?
- 간단한 권한 분기가 필요한 경우
```java
@PreAuthorize("hasRole('ADMIN')")
@GetMapping("/admin/dashboard")
public String dashboard() { ... }
```
- 도메인 기반 권한 체크에 사용 가능
```java
@PreAuthorize("#userId == authentication.principal.id")
public void deleteAccount(Long userId) { ... }
```
- 그러나 이 방식은 <!-- **Spring Expression Language(SpEL)**에 익숙해야 하고, --> 복잡한 로직은 **읽기 어려워지므로 실무에서는 선호되지 않음**.

<br/>

## 실무에서 자주 사용하는 구조
1. JwtAuthenticationFilter → Jwt 검증 후 `Authentication` 등록
2. SecurityConfig → `SecurityFilterChain`으로 URL 기반 Role 접근 제한
3. Role 기반 권한 체크는 컨트롤러 진입 전에 끝남
4. 복잡한 권한은 서비스에서 도메인 기반 검사 (`if (!isOwner(user)) throw new AccessDeniedException()`)

<br/>

## Authentication 등록 예시
```java
UsernamePasswordAuthenticationToken authentication =
    new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
SecurityContextHolder.getContext().setAuthentication(authentication);
```