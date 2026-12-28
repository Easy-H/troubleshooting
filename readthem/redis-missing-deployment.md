# Redis 미배포로 도서 페이지 조회 실패

- 프로젝트: READTHEM
- 기술: Java, Spring Boot, Redis, Docker

## 문제 상황

2026년 7월 8일 기능을 배포한 뒤 도서 상세 페이지와 프론트엔드 메인 페이지가 표시되지 않았다.

## 원인

- 로컬에서는 Docker로 Redis를 실행했지만 배포 환경에는 Redis가 없었다.
- 로컬에서 Redis 없이 실행해 같은 오류를 재현했다.
- 조회수 증가 코드는 Redis 호출의 예외를 처리하지 않아, Redis에 연결할 수 없으면 요청이 함께 실패하는 구조였다.

## 해결

Redis 호출을 `try-catch`로 감싸고, 실패하면 데이터베이스의 조회수를 사용하도록 바꿨다.

```java
public void incrementViewCount(Long bookId) {
    try {
        // Redis에 조회수 반영
    } catch (Exception e) {
        updateViewCountInDb(bookId, getDBViewCount(bookId));
    }
}
```

- 조회수 조회: 데이터베이스 값 반환
- 최근 1시간 인기 도서 조회: 빈 목록 반환
- 조회수의 데이터베이스 동기화: 작업을 건너뜀

## 검증 결과

수정한 코드를 다시 배포해 오류가 해결되고 인기 순위 조회 기능이 정상 배포된 것을 확인했다.

## 배운 점

외부 인프라에 의존하는 기능은 배포 환경을 미리 확인하고, 그 인프라를 사용할 수 없는 상황의 동작까지 정해야 한다.
