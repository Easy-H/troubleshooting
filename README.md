# 트러블슈팅 기록

프로젝트에서 겪은 문제의 증상, 원인 판단, 조치를 기록합니다. 확인한 사실과 추정은 본문에서 구분합니다.

각 기록은 [작성 양식](https://github.com/Easy-H/troubleshooting/blob/main/TEMPLATE.md)에 따라 문제 상황, 원인, 해결, 검증 결과, 재발 방지, 배운 점 순서로 씁니다. 남긴 기록이 없는 절은 생략합니다.

## CrewOn

- [SSE 재접속 중 HikariCP Connection Pool 소진](crewon/sse-hikaricp.md)
- [JWT payload 계약 불일치](crewon/jwt-payload.md)
- [`@WithUserDetails` 테스트의 인증 정보 누락](crewon/withuserdetails-securityuser.md)

## READTHEM

- [MySQL FULLTEXT ngram 검색 누락](readthem/mysql-fulltext-ngram.md)
- [fallback 트랜잭션의 UnexpectedRollbackException](readthem/redis-fallback-transaction.md)
- [Redis 미배포로 도서 페이지 조회 실패](readthem/redis-missing-deployment.md)
- [권한 값 누락으로 소셜 로그인 실패](readthem/social-login-role-null.md)
- [Gemini 코드 리뷰의 참조 문서 누락](readthem/gemini-review-reference.md)

## 게임 클라이언트

- [Happy Planet의 Firebase와 WebGL 연동](game-client/firebase-webgl.md)

## cv-val

- [SharedArrayBuffer 제약으로 인한 웹 배포 실패](cv-val/sharedarraybuffer.md)
