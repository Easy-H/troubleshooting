# `@WithUserDetails` 테스트에서 `SecurityUser` 전달 실패

- 프로젝트: CrewOn
- 기술: Kotlin, Spring Boot 4, Spring Security, MockMvc

## 문제 상황

프로젝트에서 `@WithUserDetails`를 사용하는 모든 테스트가 인증된 사용자를 실제 `MockMvc` 요청까지 전달하지 못했다. `CustomUserDetailsService.loadUserByUsername()`은 정상적으로 호출되고 내부에서 `SecurityUser`도 생성됐지만, 요청 처리 시점의 principal은 다음과 같이 `anonymousUser`로 바뀌었다.

```text
AnonymousAuthenticationToken
principal = anonymousUser
```

`Rq.getActor()`는 `SecurityUser`만 인식하므로 `null`을 반환했다. 그 결과 로그아웃, refresh token 재발급, 인증 사용자 조회, 권한이 필요한 API처럼 현재 사용자 정보에 의존하는 테스트에서 NPE 또는 인증 오류가 발생할 수 있었다.

## 원인

기존 테스트 의존성은 다음과 같았다.

```kotlin
testImplementation("org.springframework.security:spring-security-test")
```

`spring-security-test`는 `@WithUserDetails`가 사용할 테스트 보안 컨텍스트를 만들지만, 현재 프로젝트의 Spring Boot 4 `MockMvc` 구성에서는 그 컨텍스트를 각 HTTP 요청에 연결하는 테스트 자동 설정이 적용되지 않았다. 따라서 사용자 조회와 `SecurityUser` 생성까지는 성공했지만, 실제 요청이 시작될 때 인증 정보가 이어지지 않고 익명 인증으로 대체됐다.

핵심은 사용자 생성 실패가 아니라 다음 두 단계 사이의 연결 실패였다.

1. `@WithUserDetails`가 테스트용 `SecurityContext`를 생성한다.
2. `MockMvc` 요청이 해당 컨텍스트를 사용한다.

## 해결

테스트 의존성을 Spring Boot Security Test Starter로 변경했다.

```kotlin
testImplementation("org.springframework.boot:spring-boot-starter-security-test")
```

이 Starter가 제공하는 테스트 자동 설정을 통해 `MockMvc`에 `testSecurityContext()`가 적용되고, `@WithUserDetails`가 생성한 `SecurityUser`가 요청의 `SecurityContext`까지 전달되도록 했다.

## 검증 결과

- `@WithUserDetails`가 적용된 refresh token 테스트가 통과했다.
- 요청 시 principal이 `anonymousUser`가 아니라 `SecurityUser`로 유지됐다.
- `Rq.getActor()`가 현재 로그인한 회원을 정상적으로 반환했다.
- 동일한 어노테이션을 사용하는 다른 인증/권한 테스트에서도 같은 문제가 해소되는지 확인했다.

## 배운 점

보안 테스트에서는 principal을 만드는 과정과 실제 HTTP 요청에 principal을 연결하는 과정을 구분해서 확인해야 한다. 사용자 조회 로그가 정상이라는 사실만으로 요청의 인증 상태까지 정상이라고 단정할 수 없다. 또한 프레임워크 버전을 올릴 때는 운영 코드뿐 아니라 테스트 자동 설정과 Starter 구성의 변화도 함께 점검해야 한다.
