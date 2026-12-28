# JWT payload 계약 불일치로 인증 정보 복원 실패

- 프로젝트: CrewOn
- 기술: Java, JWT

## 문제 상황

로그인 후 access token으로 API를 호출하면 `CustomAuthenticationFilter`가 JWT payload에서 `id`, `email`, `name`을 읽어 임시 `Member` 객체를 만들고 있었다.

```java
int id = (int) payload.get("id");
String email = (String) payload.get("email");
String name = (String) payload.get("name");
Member member = new Member(id, email, name);
```

그러나 access token을 발급할 때 실제 JWT에는 `id`와 `role`만 저장했다.

```java
Map.of("id", id, "role", role)
```

발급 측과 인증 측이 서로 다른 claim을 전제로 삼았기 때문에 `email`과 `name`을 읽는 과정에서 인증이 실패하거나 권한 정보가 올바르게 복원되지 않을 수 있었다.

### 발견이 늦어진 이유

기존 인증 테스트는 `@WithUserDetails`와 `CustomUserDetailsService`를 이용해 DB에서 principal을 만드는 경로를 검증했다. 실제 JWT filter가 token을 파싱하고 인증 객체를 구성하는 경로는 통과하지 않았기 때문에 claim 계약의 불일치를 발견하지 못했다.

## 원인

- JWT 발급 코드는 개인정보를 최소화하기 위해 `id`, `role`만 저장했다.
- 인증 필터는 `Member(id, email, name)`을 만들 수 있다고 가정했다.
- 숫자 claim을 항상 `int`로 받을 수 있다고 보고 직접 캐스팅했다.
- DB 기반 테스트만 존재해 JWT 발급/파싱 경로 사이의 계약을 검증하지 못했다.

즉, 문제의 핵심은 개별 null 처리보다 JWT 생산자와 소비자가 공유하는 payload 계약이 명시되어 있지 않았다는 점이었다.

## 해결

JWT에서 사용하는 claim을 타입화한 payload 객체로 통일했다.

```java
public record AccessTokenPayload(long memberId, Role role) { }
```

숫자 claim은 JWT 라이브러리에 따라 `Integer`가 아니라 `Long` 등으로 반환될 수 있으므로 직접 캐스팅하지 않고 `Number#longValue()`로 변환했다.

임시 `Member`와 `SecurityUser`도 token에 실제로 존재하는 값만 사용하도록 변경했다.

```java
Member member = new Member(payload.memberId(), payload.role());
SecurityUser user = new SecurityUser(member.getId(), member.getRole());
```

인증 흐름은 다음과 같이 정리했다.

```text
JWT(id, role)
→ AccessTokenPayload(memberId, role)
→ 임시 Member(id, role)
→ SecurityUser(id, role)
→ Rq.getActorFromDb()
→ 실제 Member 조회
```

`ROLE_ADMIN` 같은 권한은 `role`에서 복원하고, 이메일/이름/소셜 연결 정보처럼 변경 가능하거나 개인정보에 해당하는 값은 필요할 때 회원 ID로 DB에서 조회하도록 책임을 분리했다.

## 재발 방지

- JWT 발급과 파싱이 같은 타입화된 payload 계약을 사용하게 한다.
- 실제 JWT filter를 통과하는 통합 테스트를 추가한다.
- `@WithUserDetails` 테스트는 DB 기반 principal 경로만 검증한다는 한계를 명시한다.
- JWT에는 식별자와 권한처럼 인증에 필요한 최소 정보만 저장한다.
- claim 자료형을 특정 숫자 구현에 직접 캐스팅하지 않는다.

## 배운 점

토큰은 단순한 문자열이 아니라 발급자와 소비자 사이의 데이터 계약이다. 양쪽이 같은 필드명과 자료형, 필수 여부를 공유하지 않으면 컴파일 단계에서 드러나지 않는 인증 오류가 발생한다. 인증 테스트 역시 편의용 principal 주입만으로 끝내지 않고 실제 filter 경로를 별도로 검증해야 한다.
