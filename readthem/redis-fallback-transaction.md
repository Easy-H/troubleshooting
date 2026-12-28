# 검색 fallback이 성공해도 요청이 실패한 UnexpectedRollbackException

- 프로젝트: READTHEM
- 기술: Kotlin, Spring Boot, Spring Data JPA, Hibernate, MySQL, H2

## 문제 상황

- 도서 검색 API에서 MySQL FULLTEXT 검색을 먼저 실행하고, 실패할 경우 제목 부분 검색으로 fallback하도록 구현
- FULLTEXT 검색 예외는 `try-catch`에서 정상적으로 처리되었고 fallback 쿼리도 성공했지만, 최종 API 응답은 실패하며 다음 예외 발생
    
    ```
    UnexpectedRollbackException:
    Transaction silently rolled back because it has been marked as rollback-only
    ```

### 발생 환경

- Spring Boot
- Spring Data JPA
- Hibernate
- Kotlin
- 테스트 및 로컬 데이터베이스: H2
- 운영 데이터베이스: MySQL
- 검색 방식
    - 1차 검색: MySQL `MATCH ... AGAINST`
    - fallback 검색: `LIKE '%검색어%'`

### 기존 구현

```kotlin
@Transactional(readOnly = true)
fun getBooksBySearch(
    searchTerm: String,
    page: Int,
    size: Int
): List<BookDto> {
    val pageable = PageRequest.of(page, size)

    try {
        val books = bookRepository
            .searchByKeyword(searchTerm, pageable)
            .toList()

        return getBookDtos(books)
    } catch (e: Exception) {
        log.error("FULLTEXT search failed", e)

        return getBookDtos(
            bookRepository
                .findByTitleContaining(searchTerm, pageable)
                .toList()
        )
    }
}
```

FULLTEXT 검색과 fallback 검색이 하나의 트랜잭션 안에서 실행되는 구조

### 발생 증상

- H2에서 MySQL 전용 쿼리를 실행
    
    ```sql
    SELECT b.*
    FROM book b
    WHERE MATCH(b.title, b.authors, b.publisher)
          AGAINST(? IN BOOLEAN MODE)
    ORDER BY
        MATCH(b.title, b.authors, b.publisher)
        AGAINST(? IN BOOLEAN MODE) DESC,
        b.id DESC;
    ```
    
- H2는 MySQL의 `MATCH` 함수를 지원 x → 오류 발생
    
    ```
    Function "MATCH" not found
    ```
    
- 예외 발생 이후 `catch` 블록으로 진입했고, fallback인 `findByTitleContaining()` 쿼리는 정상 실행
    - 로그에서도 fallback으로 도서와 관련 데이터가 조회된 것 확인
- 트랜잭션 종료 시점에 오류 발생
    
    ```
    UnexpectedRollbackException:
    Transaction silently rolled back because it has been marked as rollback-only
    ```
    

fallback 조회는 성공했지만 최종 응답은 반환되지 않음

## 원인

- **예외 처리 범위와 트랜잭션 범위가 동일**
- 실행 흐름
    1. BookQueryService.getBooksBySearch 트랜잭션 시작
    2. FULLTEXT 검색 실행
    3. H2에서 MATCH 함수 오류 발생
    4. 현재 트랜잭션이 rollback-only 상태로 변경
    5. catch에서 예외 처리
    6. 같은 트랜잭션으로 fallback 검색 실행
    7. fallback 조회 성공
    8. 메서드 종료 후 트랜잭션 커밋 시도
    9. rollback-only 상태이므로 UnexpectedRollbackException 발생
- 애플리케이션 코드에서 예외를 `catch`하더라도, 이미 트랜잭션이 `rollback-only`로 표시된 상태는 복구 x
- 같은 트랜잭션 안에서 fallback 쿼리를 실행하면 조회 자체는 성공할 수 있지만, 최종 커밋 단계에서 전체 요청이 실패

## 해결

- 트랜잭션이 없는 상위 파사드에서 FULLTEXT 검색 예외를 처리하도록 구조를 변경
- FULLTEXT 검색 메서드의 트랜잭션이 완전히 종료된 뒤, 파사드에서 예외를 잡아 fallback 검색을 별도로 호출

### 변경된 구조

```
BookService
    ├─ FULLTEXT 검색 호출
    │    └─ 별도 트랜잭션 시작
    │         └─ 실패 시 해당 트랜잭션 롤백 후 예외 전달
    │
    └─ 예외 처리 후 fallback 검색 호출
         └─ 새로운 정상 트랜잭션에서 실행
```

### 상위 파사드

```kotlin
@Service
class BookService(
    private val bookQueryService: BookQueryService
) {
    fun getBooksBySearch(
        searchTerm: String,
        page: Int,
        size: Int
    ): List<BookDto> {
        return try {
            bookQueryService.getBooksByFullTextSearch(
                searchTerm = searchTerm,
                page = page,
                size = size
            )
        } catch (e: DataAccessException) {
            log.warn(
                "FULLTEXT search failed. Falling back to title search. searchTerm={}",
                searchTerm,
                e
            )

            bookQueryService.getBooksByTitleSearch(
                searchTerm = searchTerm,
                page = page,
                size = size
            )
        }
    }
}
```

상위 파사드에는 `@Transactional`을 적용하지 않았다.

### 조회 서비스

```kotlin
@Service
class BookQueryService(
    private val bookRepository: BookRepository
) {
    @Transactional(readOnly = true)
    fun getBooksByFullTextSearch(
        searchTerm: String,
        page: Int,
        size: Int
    ): List<BookDto> {
        val pageable = PageRequest.of(page, size)

        val books = bookRepository
            .searchByKeyword(searchTerm, pageable)
            .toList()

        return getBookDtos(books)
    }

    @Transactional(readOnly = true)
    fun getBooksByTitleSearch(
        searchTerm: String,
        page: Int,
        size: Int
    ): List<BookDto> {
        val pageable = PageRequest.of(page, size)

        val books = bookRepository
            .findByTitleContaining(searchTerm, pageable)
            .toList()

        return getBookDtos(books)
    }
}
```

### 해결되는 이유

- FULLTEXT 검색에서 예외가 발생하면 해당 검색 메서드의 트랜잭션은 롤백되고 종료
- 예외는 트랜잭션이 없는 상위 파사드까지 전달
- 파사드가 예외를 처리한 후 fallback 메서드를 호출
- fallback 검색은 앞에서 실패한 트랜잭션과 관계없는 새로운 트랜잭션에서 실행
- 정리
    1. FULLTEXT 트랜잭션 시작
    2. SQL 오류
    3. FULLTEXT 트랜잭션 롤백 및 종료
    4. 파사드에서 예외 처리
    5. fallback 트랜잭션 시작
    6. fallback 검색 성공
    7. 정상 커밋
    8. 응답 반환
- 첫 번째 트랜잭션의 `rollback-only` 상태가 fallback 트랜잭션에 전달되지 않음
    - `UnexpectedRollbackException`이 발생하지 않는다.

### 고려했던 다른 해결 방법

- 같은 메서드에서 `try-catch` 유지
    - 첫 쿼리가 현재 트랜잭션을 `rollback-only`로 변경하기 때문에 해결되지 않는다.
- 같은 클래스 내부에서 메서드만 분리
    - 같은 객체 내부 호출은 Spring 트랜잭션 프록시를 통과하지 않을 수 있다. 따라서 메서드에 별도의 `@Transactional`을 추가해도 새로운 트랜잭션 경계가 만들어지지 않을 수 있다.
- `noRollbackFor` 사용
    - Hibernate 또는 JPA 계층에서 이미 트랜잭션을 `rollback-only`로 표시했다면, Spring의 rollback 규칙만 변경해도 트랜잭션 상태가 정상으로 복구되지 않는다.
- `TransactionTemplate`과 `REQUIRES_NEW` 사용
    - 별도 Bean이나 파사드 없이 명시적으로 트랜잭션을 분리할 수 있다. 다만 현재 프로젝트에는 이미 트랜잭션이 없는 상위 파사드가 존재했기 때문에, 파사드에서 예외를 처리하는 구조가 더 단순하고 명확했다.

## 검증 결과

다음 시나리오를 기준으로 동작을 확인했다.

### H2 환경

1. FULLTEXT 검색 실행
2. `MATCH` 함수 미지원으로 예외 발생
3. FULLTEXT 트랜잭션 롤백
4. 상위 파사드에서 예외 처리
5. `findByTitleContaining()` 실행
6. fallback 검색 결과 정상 반환
7. `UnexpectedRollbackException` 미발생

### MySQL 환경

1. FULLTEXT 인덱스가 존재하면 `MATCH ... AGAINST` 검색 수행
2. 검색 결과를 관련도 순으로 반환
3. fallback은 실행하지 않음

### 예상하지 못한 애플리케이션 오류

DTO 변환 등의 비-DB 예외는 `DataAccessException`에 포함되지 않으므로 fallback으로 숨겨지지 않고 정상적으로 상위로 전파된다.

## 재발 방지

- 서로 대체 관계인 DB 작업은 실패 후 같은 트랜잭션에서 다시 실행하지 않는다.
- fallback은 실패한 작업과 별도의 트랜잭션 경계를 갖도록 구성한다.
- 서비스 계층의 `try-catch` 범위와 `@Transactional` 범위를 함께 검토한다.
- DB 전용 SQL을 사용하는 경우 H2 테스트 환경과 운영 DB의 문법 차이를 고려한다.
- 모든 예외를 `Exception`으로 처리하지 않고, fallback 대상 예외를 구체적으로 제한한다.
- fallback이 실행됐다는 사실을 검색어, DB 환경 등과 함께 로그로 남긴다.

## 배운 점

### 최종 결론

- 문제의 직접적인 원인: H2가 MySQL FULLTEXT 문법인 `MATCH ... AGAINST`를 지원 x
- API 응답이 실패한 근본적인 원인: FULLTEXT 검색과 fallback 검색을 하나의 트랜잭션에서 실행
    - 첫 번째 검색 실패로 트랜잭션이 `rollback-only` 상태
    - 예외를 `catch`한 뒤 fallback 조회가 성공하더라도 최종 커밋 과정에서 `UnexpectedRollbackException`이 발생
- 트랜잭션이 없는 상위 파사드에서 예외를 처리하도록 구조 변경
    - FULLTEXT 검색 트랜잭션을 완전히 롤백하고 종료
    - fallback 검색을 새로운 트랜잭션으로 실행
    - 정상 응답을 반환
