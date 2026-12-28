# MySQL FULLTEXT ngram 검색 누락과 stopword

## 1. 개요

- 기존 `LIKE '%keyword%'` 기반 도서 검색을 MySQL `FULLTEXT INDEX` 기반 검색으로 변경
- 검색 대상 컬럼
  - `title`
  - `authors`
  - `publisher`
- 한국어 부분 문자열 검색 지원을 위한 `ngram` 파서 적용

```sql
SELECT b.*
FROM book b
WHERE MATCH(b.title, b.authors, b.publisher)
      AGAINST(:keyword IN BOOLEAN MODE)
ORDER BY
    MATCH(b.title, b.authors, b.publisher)
    AGAINST(:keyword IN BOOLEAN MODE) DESC,
    b.id DESC;
```

- 변경 후 발생한 주요 문제
  - 일부 영어 검색 결과 누락
  - 영어 대소문자 구분 문제로 추정되는 현상
  - `LIKE` 검색과 FULLTEXT 검색 결과 불일치
  - FULLTEXT 인덱스 재생성 직후 검색 성능 저하
- 문서 목적
  - MySQL FULLTEXT 인덱스에 `ngram` 파서 적용 시 주의사항 정리
  - stopword와 ngram 토큰화 조합에서 발생 가능한 검색 누락 분석
  - FULLTEXT 설정 변경 및 인덱스 재생성 절차 정리
  - 검색 결과와 성능 검증 방법 정리

---

## 2. 사용 환경

- FULLTEXT 인덱스 구성

```sql
CREATE TABLE book (
    id BIGINT NOT NULL AUTO_INCREMENT,
    authors LONGTEXT,
    publisher VARCHAR(255),
    title LONGTEXT NOT NULL,
    PRIMARY KEY (id),
    FULLTEXT KEY ft_book_search
        (title, authors, publisher)
        WITH PARSER ngram
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_0900_ai_ci;
```

- 주요 MySQL 설정

```
character_set_server            = utf8mb4
collation_server                = utf8mb4_0900_ai_ci
innodb_ft_enable_stopword       = ON
innodb_ft_min_token_size        = 3
innodb_ft_max_token_size        = 84
ngram_token_size                = 2
```

- 주요 환경 특성
  - 스토리지 엔진: InnoDB
  - 문자셋: `utf8mb4`
  - Collation: `utf8mb4_0900_ai_ci`
  - FULLTEXT 파서: `ngram`
  - ngram 토큰 크기: 2
  - InnoDB 기본 stopword: 활성화

---

## 3. 문제 현상

- 다음 두 쿼리의 결과가 다르게 조회되는 현상 발생

```sql
SELECT COUNT(*)
FROM book
WHERE title LIKE '%Java%';
```

```sql
SELECT COUNT(*)
FROM book
WHERE MATCH(title, authors, publisher)
      AGAINST('Java' IN BOOLEAN MODE);
```

- 확인 결과
  - `LIKE '%Java%'`: 검색 결과 존재
  - FULLTEXT 검색: 검색 결과 0건
- 추가 관찰 내용
  - 영어 검색어에 따라 검색 결과 누락 발생
  - 대소문자별 검색 결과 차이로 추정되는 현상 발생
  - FULLTEXT 인덱스 재생성 직후 검색 속도 저하

---

## 4. 원인: ngram 파서와 기본 stopword의 조합

- InnoDB FULLTEXT 검색의 기본 stopword 기능 활성화

```
innodb_ft_enable_stopword = ON
```

- `ngram_token_size=2`에 따른 `Java` 토큰화

```
Java → ja, av, va
```

- MySQL 기본 stopword 목록에 한 글자 `a` 포함
- 일반 FULLTEXT 파서의 stopword 처리 방식
  - 생성된 단어 토큰 전체가 stopword와 일치할 경우 제외
- ngram 파서의 stopword 처리 방식
  - 생성된 ngram 토큰 안에 stopword가 포함된 경우 토큰 제외 가능

```
ja → a 포함 → 제외
av → a 포함 → 제외
va → a 포함 → 제외
```

- 최종 결과
  - `Java`를 구성하는 ngram 토큰 전체 누락
  - FULLTEXT 역색인에 검색 가능한 토큰 미생성
  - 실제 데이터에 `Java`가 존재해도 FULLTEXT 검색 결과 0건 반환
- 핵심 주의사항
  - 한국어 검색을 위해 적용한 ngram 파서가 영어 데이터에도 동일하게 적용됨
  - MySQL 기본 영어 stopword가 ngram 토큰을 과도하게 제거할 가능성 존재
  - 한국어와 영어가 혼합된 데이터에서 기본 stopword 사용 시 검색 누락 가능성 증가

---

## 5. 대소문자 문제로 오인한 원인

- 테이블 Collation

```
utf8mb4_0900_ai_ci
```

- Collation 의미
  - `ai`: Accent Insensitive
  - `ci`: Case Insensitive
- 정상적인 경우 동일한 결과가 나와야 하는 검색어
  - `Java`
  - `java`
  - `JAVA`

```sql
SELECT 'Java' AS keyword, COUNT(*) AS cnt
FROM book
WHERE MATCH(title, authors, publisher)
      AGAINST('Java' IN BOOLEAN MODE)

UNION ALL

SELECT 'java', COUNT(*)
FROM book
WHERE MATCH(title, authors, publisher)
      AGAINST('java' IN BOOLEAN MODE)

UNION ALL

SELECT 'JAVA', COUNT(*)
FROM book
WHERE MATCH(title, authors, publisher)
      AGAINST('JAVA' IN BOOLEAN MODE);
```

- 실제 원인
  - 대소문자 구분 문제 아님
  - stopword에 의한 ngram 토큰 제거 문제
- 대소문자 문제로 오인할 수 있는 요인
  - 검색어별 토큰 구성 차이
  - 애플리케이션 검색어 전처리
  - 검색 결과 캐시
  - 검색 대상 컬럼 차이
  - FULLTEXT 인덱스 생성 시점의 설정 차이

---

## 6. 해결: stopword 비활성화 후 FULLTEXT 인덱스 재생성

- 현재 MySQL 세션의 stopword 비활성화

```sql
SET SESSION innodb_ft_enable_stopword = OFF;
```

- 현재 설정 확인

```sql
SELECT @@SESSION.innodb_ft_enable_stopword;
```

- 정상 결과

```
0
```

- 주의사항
  - 세션 변수 변경만으로 기존 FULLTEXT 인덱스 변경 불가
  - 기존 인덱스에 생성 당시의 stopword 정책 유지
  - 변경된 설정 반영을 위한 인덱스 재생성 필요
- 기존 FULLTEXT 인덱스 삭제

```sql
ALTER TABLE book
    DROP INDEX ft_book_search;
```

- FULLTEXT 인덱스 재생성

```sql
ALTER TABLE book
    ADD FULLTEXT INDEX ft_book_search
        (title, authors, publisher)
        WITH PARSER ngram;
```

- 필수 조건
  - `SET SESSION`과 `ALTER TABLE`을 동일한 MySQL 연결에서 실행
  - 인덱스 생성 직전 현재 연결, 데이터베이스 및 설정 확인

```sql
SELECT
    CONNECTION_ID(),
    DATABASE(),
    @@SESSION.innodb_ft_enable_stopword;
```

- 적용 결과
  - stopword 비활성화 상태로 FULLTEXT 인덱스 재생성
  - `Java` 검색 정상화

---

## 7. 인덱스 재생성 시 주의사항

- 최초 실행한 인덱스 재생성 명령

```sql
ALTER TABLE book
    DROP INDEX ft_book_search,
    ADD FULLTEXT INDEX ft_book_search
        (title, authors, publisher)
        WITH PARSER ngram;
```

- SQL 문법 자체는 정상
- 최초 실행 결과

```
Query OK, 0 rows affected (0.08 sec)
```

- `0 rows affected`의 의미
  - DDL 명령에서 정상적으로 표시 가능한 결과
  - 인덱싱된 행이 0개라는 의미 아님
- 이상 징후
  - 약 133만 건 규모의 테이블에서 작업이 약 `0.08초` 만에 완료
  - 실제 FULLTEXT 인덱스 재구축 시간으로 보기 어려운 소요 시간
  - 인덱스 내부에 ASCII `ja`, `av`, `va` 토큰 미존재
  - FULLTEXT 검색 결과 계속 0건
- 이후 수행한 작업
  - `DROP INDEX`와 `ADD FULLTEXT INDEX`를 별도 명령으로 실행
  - 인덱스 생성 시 상당한 시간 소요
  - 생성 완료 후 검색 결과 정상화
- 최초 작업에서 추정 가능한 원인
  - `SET SESSION`과 `ALTER TABLE`을 서로 다른 연결에서 실행
  - stopword가 활성화된 연결에서 인덱스 생성
  - 예상과 다른 데이터베이스 또는 테이블을 대상으로 실행
  - 실제 역색인 재구축이 기대한 방식으로 수행되지 않음
- 권장 실행 절차

```sql
SET SESSION innodb_ft_enable_stopword = OFF;

SELECT
    CONNECTION_ID(),
    DATABASE(),
    @@SESSION.innodb_ft_enable_stopword;

ALTER TABLE book
    DROP INDEX ft_book_search;

SHOW INDEX FROM book
WHERE Key_name = 'ft_book_search';

ALTER TABLE book
    ADD FULLTEXT INDEX ft_book_search
        (title, authors, publisher)
        WITH PARSER ngram;
```

- 운영 시 권장 사항
  - 인덱스 삭제와 생성을 별도 명령으로 실행
  - 삭제 완료 여부를 `SHOW INDEX`로 확인
  - 동일 연결 여부를 `CONNECTION_ID()`로 확인
  - 대용량 테이블의 인덱스 생성 시간 기록
  - 서비스 사용량이 적은 시간대에 작업 수행

---

## 8. FULLTEXT 인덱스 내부 토큰 검증

- 대상 테이블의 FULLTEXT 보조 테이블 지정

```sql
SET GLOBAL innodb_ft_aux_table = '데이터베이스명/book';
```

- `Java`에 해당하는 ASCII ngram 토큰 확인

```sql
SELECT
    WORD,
    HEX(WORD) AS word_hex,
    COUNT(DISTINCT DOC_ID) AS document_count
FROM INFORMATION_SCHEMA.INNODB_FT_INDEX_TABLE
WHERE HEX(WORD) IN (
    '6A61', -- ja
    '6176', -- av
    '7661'  -- va
)
GROUP BY WORD, HEX(WORD);
```

- `HEX()` 사용 이유
  - 현재 Collation의 accent-insensitive 특성
  - 일반 문자열 비교에서 악센트 포함 문자가 동일하게 취급될 가능성 존재

```
ja
jà

av
áv

va
và
```

- 주의사항
  - 화면에 표시되는 `WORD` 값만으로 실제 ASCII 토큰 여부 판단 어려움
  - FULLTEXT 내부 토큰 검증 시 `HEX(WORD)` 기준 확인 필요
  - `INNODB_FT_INDEX_TABLE` 조회 전 `innodb_ft_aux_table` 대상 확인 필요

---

## 9. 글로벌 stopword 설정

- 세션 설정

```sql
SET SESSION innodb_ft_enable_stopword = OFF;
```

- 세션 설정 특성
  - 현재 MySQL 연결에만 적용
  - 연결 종료 시 세션 설정 소멸
  - 해당 세션에서 생성한 FULLTEXT 인덱스는 테이블에 영구 유지
  - FULLTEXT 인덱스 자체가 세션에 종속되는 것은 아님

### 현재 서버의 글로벌 기본값 변경

```sql
SET GLOBAL innodb_ft_enable_stopword = OFF;
```

- 글로벌 값 확인

```sql
SELECT @@GLOBAL.innodb_ft_enable_stopword;
```

- 글로벌 설정 특성
  - 이후 생성되는 새 연결의 기본값으로 사용
  - 이미 연결된 세션의 값은 자동으로 변경되지 않을 수 있음
  - 기존 FULLTEXT 인덱스는 자동으로 재구축되지 않음

### MySQL 재시작 후에도 유지

```sql
SET PERSIST innodb_ft_enable_stopword = OFF;
```

- 적용 효과
  - 현재 글로벌 값 변경
  - 영구 설정으로 저장
  - MySQL 재시작 후에도 설정 유지
- 확인

```sql
SELECT
    @@GLOBAL.innodb_ft_enable_stopword,
    @@SESSION.innodb_ft_enable_stopword;
```

### 설정 파일로 관리

```
[mysqld]
innodb_ft_enable_stopword=OFF
```

- 설정 파일 변경 후 MySQL 재시작 필요
- 설정 변경 후 기존 FULLTEXT 인덱스 재생성 필요

---

## 10. `LIKE`와 FULLTEXT 검색 결과 차이

- 비교 쿼리

```sql
SELECT COUNT(*)
FROM book
WHERE title LIKE '%Java%';
```

```sql
SELECT COUNT(*)
FROM book
WHERE MATCH(title, authors, publisher)
      AGAINST('Java' IN BOOLEAN MODE);
```

### `LIKE` 검색

- 검색 대상
  - `title` 컬럼
- 검색 방식
  - 실제 문자열에 검색어가 연속으로 포함되는지 검사
- stopword
  - 미적용
- 일반 인덱스
  - 선행 `%`로 인해 B-tree 인덱스 사용 어려움
- 성능
  - 많은 행의 문자열 직접 검사 가능성
  - 대용량 테이블에서 검색 성능 저하 가능성

### FULLTEXT 검색

- 검색 대상
  - `title`
  - `authors`
  - `publisher`
- 검색 방식
  - ngram 토큰 및 FULLTEXT 역색인 사용
- stopword
  - 인덱스 생성 당시 설정에 따라 적용
- 관련도
  - 관련도 점수 계산 가능
- 성능
  - 역색인을 이용한 검색
  - 반복적인 부분 문자열 검색에 일반적으로 유리한 구조

### 검색 결과 건수가 다른 이유

- 검색 대상 컬럼 차이
- FULLTEXT 검색의 ngram 토큰화 영향
- FULLTEXT 인덱스 생성 시점의 stopword 정책 영향
- Boolean mode의 검색 규칙 적용
- `LIKE`의 실제 문자열 직접 비교 방식
- 제목만 동일한 범위로 비교할 경우 제목 전용 FULLTEXT 인덱스 필요

```sql
ALTER TABLE book
    ADD FULLTEXT INDEX ft_book_title (title)
    WITH PARSER ngram;
```

```sql
SELECT COUNT(*)
FROM book
WHERE MATCH(title)
      AGAINST('Java' IN BOOLEAN MODE);
```

---

## 11. 검색 성능 저하와 캐시 영향

- stopword 비활성화 후 FULLTEXT 검색 결과 정상화
- 인덱스 재생성 직후 검색 속도 일시적 저하

### 처음 의심한 원인

- stopword 비활성화에 따른 기존 제외 토큰의 인덱싱

```
Java → ja, av, va
```

- 증가 가능 비용
  - FULLTEXT 인덱스 토큰 수
  - 토큰별 문서 목록 크기
  - 검색 후보 문서 수
  - 관련도 계산 비용
  - 검색 결과 정렬 비용
  - InnoDB 버퍼 풀 사용량
  - INSERT 및 UPDATE 시 인덱스 갱신 비용

### 실제 확인 결과

- 동일하거나 유사한 검색 반복 후 검색 속도 회복
- 인덱스 재생성 직후 콜드 캐시 영향으로 판단
- 성능 변화 과정
  - 새 FULLTEXT 인덱스 페이지의 버퍼 풀 미적재
  - 초기 검색 시 디스크 I/O 발생
  - 반복 검색 시 인덱스 페이지의 버퍼 풀 적재
  - 캐시 워밍업 후 검색 속도 개선
- 결론
  - stopword 비활성화에 따른 구조적 비용 증가 가능성 존재
  - 이번 일시적인 성능 저하의 주요 원인은 콜드 캐시
  - 성능 측정 시 콜드 캐시와 워밍 캐시 구분 필요

---

## 12. 검색 쿼리 최적화

- 기존 쿼리의 `b.*` 사용
  - 검색 목록에 불필요한 대용량 컬럼 조회 가능성
- 주요 대용량 컬럼
  - `title`
  - `authors`
  - `description`
- 검색 목록에 필요한 컬럼만 조회

```sql
SELECT
    b.id,
    b.title,
    b.authors,
    b.publisher,
    b.img_url,
    b.average_rating,
    b.review_count,
    MATCH(b.title, b.authors, b.publisher)
        AGAINST(:keyword IN BOOLEAN MODE) AS score
FROM book b
WHERE MATCH(b.title, b.authors, b.publisher)
      AGAINST(:keyword IN BOOLEAN MODE)
ORDER BY score DESC, b.id DESC
LIMIT :limit;
```

- 적용 가능한 최적화
  - `b.*` 사용 최소화
  - 검색 결과 `LIMIT` 적용
  - 상세 설명 컬럼의 상세 페이지 별도 조회
  - 불필요한 `COUNT(*)` 생략
  - `LIMIT + 1` 방식으로 다음 페이지 존재 여부 확인
  - 큰 `OFFSET` 사용 최소화
  - 필요 시 커서 기반 페이지네이션 적용

---

## 13. 최종 적용 구성

- 최종 MySQL FULLTEXT 설정

```
FULLTEXT parser      = ngram
ngram_token_size     = 2
stopword             = OFF
character set        = utf8mb4
collation            = utf8mb4_0900_ai_ci
```

- FULLTEXT 인덱스

```sql
FULLTEXT INDEX ft_book_search
    (title, authors, publisher)
    WITH PARSER ngram
```

- 검색 정책
  - `MATCH ... AGAINST ... IN BOOLEAN MODE` 사용
  - 검색 결과에 `LIMIT` 적용
  - 필요한 컬럼만 조회
  - 인덱스 생성 전 stopword 설정 확인
  - 인덱스 생성 후 실제 검색어로 결과 검증

---

## 14. ngram FULLTEXT 적용 시 핵심 주의사항

### 기본 stopword 목록 확인 필요

- InnoDB FULLTEXT의 기본 stopword 활성화 여부 확인 필요

```sql
SELECT @@GLOBAL.innodb_ft_enable_stopword;
SELECT @@SESSION.innodb_ft_enable_stopword;
```

- 기본 영어 stopword가 한국어 검색용 ngram 토큰에도 영향을 줄 수 있음
- 영어와 한국어 혼합 데이터에서 예상치 못한 검색 누락 가능성 존재

### 설정 변경 후 인덱스 재생성 필요

- stopword 설정 변경만으로 기존 FULLTEXT 인덱스 변경 불가
- 인덱스 생성 시점의 설정을 기준으로 역색인 구성
- 설정 변경 후 `DROP INDEX` 및 `ADD FULLTEXT INDEX` 필요

### `SET SESSION`의 연결 범위 주의

- `SET SESSION`은 현재 연결에만 적용
- 연결이 변경되면 설정값 초기화 가능
- 커넥션 풀이나 자동 재접속 환경에서 특히 주의 필요
- 설정 변경과 인덱스 생성을 동일 연결에서 수행 필요

### Collation 특성 확인 필요

- `utf8mb4_0900_ai_ci`
  - 대소문자 미구분
  - 악센트 미구분
- 인덱스 내부 토큰 검증 시 문자열 표시값만으로 판단 지양
- 정확한 토큰 검증을 위한 `HEX(WORD)` 사용 권장

### 검색 범위 차이 확인 필요

- `LIKE`와 FULLTEXT 쿼리의 대상 컬럼 일치 여부 확인 필요
- 여러 컬럼을 묶은 FULLTEXT 검색과 단일 컬럼 `LIKE` 검색은 직접 비교 불가
- 검색 결과 차이가 반드시 오류를 의미하는 것은 아님

### 인덱스 재생성 완료 여부 검증 필요

- `0 rows affected`만으로 실제 인덱스 재구축 여부 판단 불가
- 확인 기준
  - 인덱스 생성 소요 시간
  - `SHOW INDEX`
  - FULLTEXT 내부 토큰
  - 실제 검색 결과
  - 실행 대상 데이터베이스 및 테이블

### 캐시 영향을 고려한 성능 측정 필요

- 인덱스 재생성 직후 콜드 캐시 발생 가능
- 초기 검색 속도만으로 성능 저하 판단 지양
- 반복 실행 후 워밍 캐시 상태의 검색 시간 측정 필요
- 검색어별 결과 건수와 선택도를 함께 고려한 성능 비교 필요

---

## 15. 최종 요약

- 한국어 부분 문자열 검색 지원을 위한 2글자 ngram FULLTEXT 인덱스 적용
- 기본 stopword 활성화 상태에서 `Java` 토큰화

```
Java → ja, av, va
```

- 기본 stopword `a`에 의한 전체 ngram 토큰 제외
- 발생 결과
  - `LIKE '%Java%'` 검색 결과 존재
  - FULLTEXT 검색 결과 0건
- 해결 과정
  - `innodb_ft_enable_stopword=OFF` 설정
  - 동일 MySQL 연결에서 기존 FULLTEXT 인덱스 삭제
  - ngram FULLTEXT 인덱스 재생성
  - 인덱스 내부 토큰 및 실제 검색 결과 검증
- 해결 결과
  - `Java` 검색 정상화
  - 대소문자 문제로 추정했던 현상 해소
- 성능 분석
  - 인덱스 재생성 직후 일시적인 검색 속도 저하
  - 반복 검색 후 성능 회복
  - InnoDB 버퍼 풀의 콜드 캐시를 주요 원인으로 판단
- 핵심 결론
  - ngram 파서 적용 시 기본 stopword 정책 확인 필수
  - stopword 설정 변경 후 FULLTEXT 인덱스 재생성 필수
  - 세션 설정과 인덱스 생성을 동일 연결에서 수행 필요
  - 인덱스 내부 토큰과 실제 검색 결과를 통한 검증 필요
  - 캐시 상태를 구분한 검색 성능 측정 필요
