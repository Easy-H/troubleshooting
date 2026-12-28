# SSE 재접속 중 HikariCP Connection Pool 소진 장애

- 프로젝트: CrewOn
- 기술: SSE, HikariCP, JPA, PostgreSQL, Nginx

## 문제 상황

- 장애 시간: 2026-09-11 21:50~22:10 KST
- 최초 증상: 알림 SSE 요청의 upstream timeout
- 확대 범위: 일반 API, 쪽지, SSR 요청의 HTTP 500 오류
- 인프라 상태: PostgreSQL과 EC2 자체가 중단된 것은 아니었음
- 직접적인 실패 상태: HikariCP Connection Pool 10개가 모두 사용 중이 되어 신규 DB Connection 획득 실패

관찰의 핵심은 SSE가 약 60초마다 끊기고 재접속될 때마다 Hikari의 `active` connection도 하나씩 증가했다는 점이었다.

### 타임라인

| 시각 | 관찰 내용 |
| --- | --- |
| 21:45~21:54 | Hikari `active=0`, `idle=10`; 일반 API 정상 |
| 21:55 | `/api/v1/notifications/subscribe`에서 첫 60초 upstream timeout; `active=1` |
| 21:56~22:03 | SSE가 약 1분마다 timeout 후 재접속; `active`도 매분 약 1씩 증가 |
| 22:04 | `active=10`, `idle=0`; Pool 소진과 일반 API 500 발생 |
| 22:05~22:06 | Connection 획득 timeout이 알림/쪽지/SSR로 확대 |
| 22:10 이후 | `active=10`, `idle=0` 상태 지속 |

### 장애가 전체 API로 확산된 이유

HikariCP는 애플리케이션이 PostgreSQL Connection을 재사용하도록 관리한다. 정상 상태에서는 요청이 DB 작업을 마친 뒤 Connection을 Pool에 반환하므로 `active`가 감소하고 `idle`이 증가한다.

장애 당시에는 최대 크기 10인 Pool의 모든 Connection이 `active` 상태로 남았다. 이후 DB가 필요한 요청은 Connection을 기다리다가 timeout됐고, 같은 Pool을 사용하는 일반 API와 SSR까지 HTTP 500을 반환했다. Pool 크기를 늘리는 조치는 소진 시점을 늦출 뿐, Connection이 반환되지 않는 구조를 해결하지 못한다.

## 원인

### SSE 재접속과 리소스 누적

1. 브라우저가 `/notifications/subscribe`로 SSE 연결을 생성했다.
2. 일정 시간 데이터가 전달되지 않자 Nginx가 약 60초 후 upstream timeout을 발생시켰다.
3. 브라우저의 `EventSource`가 종료된 연결을 자동으로 재접속했다.
4. 이전 요청과 관련된 DB 리소스가 정상적으로 정리되지 않은 상태에서 새 요청이 누적된 것으로 판단했다.
5. 약 10회의 주기가 지난 뒤 Connection Pool이 모두 소진됐다.

SSE timeout과 Hikari `active` 증가가 같은 60초 주기를 보였다는 점은 두 현상의 연관성을 강하게 시사한다. 다만 이것만으로 JDBC Connection을 붙잡은 정확한 코드 경로까지 확정되는 것은 아니다.

### OSIV가 만든 위험

장애 당시 OSIV(Open EntityManager in View)가 활성화돼 있었다. OSIV는 Service transaction이 끝난 뒤에도 HTTP 요청이 종료될 때까지 `EntityManager`를 유지할 수 있다. 일반 REST 요청은 짧아 영향이 드러나지 않을 수 있지만, SSE처럼 하나의 요청이 장시간 지속되는 비동기 방식에서는 요청과 JPA 리소스의 생명주기가 결합될 위험이 커진다.

재발 방지를 위해 다음과 같이 OSIV를 비활성화했다.

```properties
spring.jpa.open-in-view=false
```

### 검토 후 기각한 가설

초기에는 `rq.getActorFromDb()`가 JPA `Member` entity를 반환한 것이 Connection을 SSE 종료까지 점유한다고 의심했다. DTO를 반환하면 transaction 밖의 lazy loading 가능성을 줄일 수 있지만, entity 반환 자체만으로 JDBC Connection의 장기 점유를 단정할 수는 없다.

`@Transactional` 종료, `EntityManager` 생명주기, JDBC Connection 반환 시점은 동일한 개념이 아니다. 따라서 이 가설은 설계상 개선할 여지는 있지만 이번 장애의 직접적인 root cause 설명에서는 제외했다.

## 해결

### DB와 SSE 생명주기 분리

- OSIV 비활성화
- SSE 구독 시 `rq.getActorFromDb()` 대신 인증 컨텍스트의 `rq.getActor()` 또는 `memberId` 사용
- 회원 상태 확인이 필요하면 짧은 transaction에서 필요한 값만 조회한 뒤 종료
- 장기 SSE 요청이 DB/JPA 리소스를 계속 보유할 수 있는 경로 제거

### SSE와 Nginx 설정 정합성 확보

- 백엔드에서 20~30초 주기의 heartbeat 전송
- SSE 전용 Nginx location에 다음 설정 적용
  - `proxy_buffering off`
  - `proxy_cache off`
  - `proxy_read_timeout 70s`
- `onCompletion`, `onTimeout`, `onError`에서 emitter 정리
- heartbeat write 실패를 통해 끊어진 연결 감지

timeout 값만 수십 분으로 늘리면 죽은 연결을 늦게 발견할 수 있으므로 근본 대책으로 사용하지 않았다.

### 최종 정리

이번 장애는 PostgreSQL이나 EC2의 중단이 아니라 애플리케이션의 HikariCP Connection Pool 소진으로 발생했다. SSE의 60초 timeout과 자동 재접속, Hikari `active` 증가가 같은 주기로 관측됐고, 장기 요청에서 OSIV가 활성화된 구조를 주요 위험 요인으로 판단했다.

최종 대응은 다음 세 가지였다.

1. OSIV를 비활성화한다.
2. SSE 구독 과정에서 DB 조회를 제거해 장기 요청과 DB 리소스의 생명주기를 분리한다.
3. heartbeat와 Nginx timeout 설정을 맞추고 종료된 emitter를 확실히 정리한다.
