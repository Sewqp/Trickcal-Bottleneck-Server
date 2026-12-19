# Trickcal-Bottleneck-Server

[진행 일지](#진행-일지) · [뽑기 복구](docs/reliability-upgrade-20261109.md) · [배포 및 롤백](docs/linux-deployment-validation-20261115.md) · [Heartbeat 부하 시험](docs/heartbeat-aggregation-validation-20261117.md)

에피드게임즈의 트릭컬 리바이브에서 발생할 수 있는 서버 병목 현상을 예상하고 해결 방안을 설계해보는
프로젝트입니다. 트릭컬 리바이브의 실제 서버 로직과는 무관하며, 서버 프로그래밍의 설계와 구조를
익히기 위한 개인 학습용 리포지토리입니다.

목적은 콘텐츠 폭 확장이 아니라 **"게임의 병목을 지우는 것"** — 복잡한 로직이 필요해지는 결투장·
랭크업 시스템 등을 제외함.

[C# 버전 이전 프로젝트(Game-Server-CSharp)](https://github.com/Sewqp/Game-Server-CSharp)의 후속작으로,
완전히 새 저장소로 시작했지만 기술 스택과 코딩 컨벤션은 이어받습니다.

## APM으로 보완한 운영 관측·검증

- **Heartbeat 집계 전후 비교:** 로컬에서 3만 접속을 120초씩 유지하며 변경 전후 각각 3회 시험했다. 메모리 사용량의 중앙값은 수집기에서 605.5 → 182.0 MiB로 줄고, 게임 서버에서 17.4 MiB 늘었다. 변경 후 100ms 이상 걸린 33건은 모두 단계별 기록이 남았다. [실측표](docs/heartbeat-aggregation-validation-20261117.md) · [실행별 집계](docs/evidence/heartbeat-aggregation-20261117.json)
- **비동기 매칭 추적:** 매칭 접수·생성·결과 전송을 구분하고 원 요청과 연결했다. 20명 시범 재검증에서 결과 unknown 20건→0건, 결과 trace·원 요청 연결 각 20건을 확인했다.
- **3만 동접 수집 검증:** APM ON 6회에서 기본 요청 2,659,080건의 건수와 trace ID를 대조해 누락·중복 0건을 확인했다. 로그인/Heartbeat 부하이며 정상 내부 상세는 1% 선택 정책이다.
- **디스크 재전송 복구:** 실제 실행에서 3,072건을 보관한 뒤 모두 재전송했다. 저장된 묶음의 복구이며 무제한 장애 내성을 뜻하지 않는다.
- **처리 단계별 조사:** 패킷·핸들러·Grain·DB/Redis·응답 쓰기를 연결해 조사하고, 서버 처리시간과 클라이언트 왕복시간을 분리했다.

[APM의 실제 기여·구현 코드·검증 범위](docs/apm-operational-impact-20261110.md) · [실행별 공개 집계](docs/evidence/apm-operational-summary-20261110.json)

서버 처리 능력의 일률적인 향상률은 입증하지 않았다. 원인 미확정 런타임 정체와 최대 TPS·전체 콘텐츠 혼합 부하는 후속 검증 대상이다.

---

## 기술 스택

| 분류 | 기술 |
|---|---|
| 언어 / 플랫폼 | C# / .NET 10.0 |
| 네트워크 | TCP 소켓 (async/await) |
| 분산 처리 | Microsoft Orleans |
| DB | PostgreSQL 18.x(로컬 네이티브) / 16.x(docker-compose), Redis |
| 관측성 | 로컬 LLM APM(요청/trace/waterfall/자원 지표, 실측 기록 있음) + OpenTelemetry → Elastic(수신 미검증) |
| 배포 | Docker, Docker Compose / Linux systemd 릴리스 교체·롤백 실검증 |

---

## 핵심 아키텍처 — "보유"와 "성장"의 분리

이 서버의 데이터 저장 방식은 성격에 따라 완전히 다른 두 경로를 씁니다.

| | 보유 (캐릭터 신규 획득) | 성장 (레벨 · 보드 해금 · 전투력 · 재화) |
|---|---|---|
| 기준값 | PostgreSQL, **즉시 반영** | Redis, **델타 누적** |
| 이유 | 위변조 방지가 중요한 일회성 이벤트 | 매 순간 바뀌는 값 — redis로 부하 절감 |
| PostgreSQL 반영 시점 | 트랜잭션 즉시 | 세션 종료 + 30초 dirty 재시도. SessionFlush가 한 SQL 트랜잭션으로 저장 |

보드·강화·가챠·극장의 검증과 변경은 같은 PlayerGrain 호출 안에서 직렬화합니다.
Redis Lua가 재화와 진행 변경을 묶고, 가챠는 확정 추첨 기록으로 SQL/Redis 사이의 장애를 복구합니다.
극장 스냅샷과 세션 소유권도 이 Grain에서 관리합니다.

---

## 정합성·복구 업데이트 (2026-11-09)

- 중복 보드 해금·미보유 강화 차단, 두 재화의 원자적 차감, 반올림/전체 보드 전투력 보정
- 가챠 요청 ID와 복구 기록, 트랜잭션 flush 및 dirty 자동 재시도, 세션 교체/재접속 정리
- 로컬 계산·저장·Orleans·TCP 검증 40,298 assertions 통과 및 실제 GameServer kill/restart 복구 확인
- 매칭 접수/생성 결과 및 각 플레이어의 결과 전송 trace를 원 요청과 연결. 최종 시범 unknown 0건
- GitHub Actions의 Ubuntu 환경에서 Release 빌드, 40,298 assertions, 실제 GameServer kill/restart 복구를 실행·통과했다. APM 커밋과 PostgreSQL/Redis 검증 환경을 고정하고 로그 5개를 내려받아 확인했다. [CI 실행·재현 조건·한계](docs/ci-validation-20261115.md), [실제 실행](https://github.com/Sewqp/Trickcal-Bottleneck-Server/actions/runs/43609555599).
- Ubuntu 24.04의 실제 systemd 서비스에서 새 릴리스 배포, 수동 롤백, 기동 실패 시 자동 복원을 검증했다. 재접속 후 가챠 응답·캐릭터·재화·전투력과 PostgreSQL 저장값을 대조했고, 훼손된 배포물은 실행 전에 거부했다. 단일 인스턴스 재시작 방식으로 무중단 배포는 아니다. [실측 기록·트레이드오프](docs/linux-deployment-validation-20261115.md) · [배포·롤백 재현 절차](docs/linux-deployment.md).
- 게임 종료 후 3만 동접 60초, APM ON/OFF × 게임 전후 12회 측정 완료: [APM 비용·게임 코드 전후 반복 측정](docs/apm-ab-comparison-20261110.md). 위 CI의 정합성 검사와 별도 부하 측정이다.

코드별 변경, 패킷 호환성, 실행 명령, 검증 환경과 한계:
[정합성·복구 업데이트](docs/reliability-upgrade-20261109.md).

아래 2026-08 기록은 당시 결과이며, 이번 변경 이후 성능 측정 결과와 구분합니다.

## 이전 구현·측정 기록 (2026-08-13 기준)

**서버 사이드 전체 구현 + 동접 검증 + 백로그 정리까지 완료.**

- **DB 레이어** — `player`/`item_*`(재사용), `character_info`/`character_status`/`player_stat`/
  `character_board`류/`player_currency`(신규), Repository 9종(전투력 계산기 `CombatPowerCalculator` 포함)
- **Network/Packet** — TcpServer/ClientSession/PacketDispatcher 등 이전 프로젝트 패턴 그대로 재사용,
  극장 락 화이트리스트 게이트 추가
- **Handler** — Login/Reconnect/Heartbeat/Match/Item(재사용) + Character/Board/Gacha/Guild/Theater(신규)
- **Grain** — `PlayerGrain`(메시징 허브 + 세션 락 + 극장 스냅샷 + 터치 기반 하드 타임아웃 판정),
  `MatchGrain`(재사용), `GuildGrain`(신규, 접속/해제 알림 전용)
- **테스트 클라이언트** — `DummyClient`(접속/스트레스, 3만 명 검증 완료), `ScenarioClient`(가챠·강화·
  보드·극장·길드 기능 시나리오, 동시 다중 플레이어 지원)

**동시성 검증 결과 (2026-08-10, `rampUp 3000` 기준):**

| 시나리오 | 결과 |
|---|---|
| `DummyClient --count 30000 --rampUp 3000 --duration 30` | `connectFailed=0, loginOk=30000, hbAck=39117` 전원 성공 |
| `ScenarioClient --players 100`(동시 스폰, 전원 동일 길드명으로 생성 시도) | `loginOk=100 gachaOk=100 theaterOk=100 theaterTampered=0 guildCreateOk=1 failed=0` — 100명 경합에도 길드는 정확히 1명만 생성 성공 |

**전투력 연결 검증 (2026-08-12):** 신규 플레이어 가챠 직후 `redis-cli GET player:stat:{id}` →
0이 아닌 값(예: `1330`)으로 정상 계산 확인. 보드/강화 경로의 델타 가산은 초기 재화가 엘리프뿐이라
이 시나리오로는 아직 실기동 미검증(재화 지급 수단 필요 — 백로그).

**극장 락 하드 타임아웃 검증 (2026-08-13):** 임계값을 15초로 낮춰 터치 없이 30초 관람 시나리오
실행 → 정확히 15초 시점에 서버가 세션을 강제 종료하는 것 확인(로그 `Lock idle timeout` 발동 →
EXIT 요청 전 클라 강제 종료). 검증 후 임계값 300초(5분)로 원복.

**당시 백로그(2026-08, 현재 상태는 위 업데이트 참조):**
- 보드 해금 · 강화 경로의 combatPower 델타 가산 실기동 미검증(가챠 외 재화 지급 수단 없음)
- 관측성 스택(OpenTelemetry → Elastic APM) — docker-compose 구성만 되어있고 실제 기동/OTLP 수신 미검증
- `ScenarioClient`에 극장 터치 신호 전송 미구현 — 정상 시나리오에서 하드 타임아웃 경로가 자연스럽게
  커버되지 않음(지금은 임계값을 임시로 낮춰서만 검증)

---

## 데이터 흐름

```mermaid
flowchart TD
    Client["**Client (TCP)**"]

    subgraph SRV["  C# TCP 서버 — .NET 10  "]
        direction TB
        CS["**ClientSession**\n수신 · 재조립"]
        PD["**PacketDispatcher**\nPacketId 라우팅 · 인증 게이트\n극장 락 화이트리스트 게이트"]
        HANDLERS["**Handler**\nLogin/Reconnect/Heartbeat/Match/Item\nCharacter/Board/Gacha/Guild/Theater"]
        HB["**HeartbeatManager**\n타임아웃 체크(락이면 보류)\n5분 터치 무응답 하드 타임아웃"]
    end

    subgraph ORLEANS["  Microsoft Orleans Silo  "]
        direction TB
        PG["**PlayerGrain**\n진행 변경 직렬화 · 세션 소유권 · 극장 스냅샷"]
        MG["**MatchGrain**"]
        GG["**GuildGrain**\n온라인 멤버 접속알림"]
    end

    Postgres[("**PostgreSQL**\nplayer · character_status · boards\n(보유: 즉시 반영)")]
    RedisDB[("**Redis**\nplayer:stat · player:currency\nplayer:cboard/gboard · player:charlevel\n(성장: 델타 누적)")]

    Client --> CS --> PD --> HANDLERS
    HANDLERS -->|"GetGrain"| PG
    HANDLERS -->|"GetGrain"| MG
    HANDLERS -->|"GetGrain"| GG
    PG -->|"멱등 획득 (가챠 복구 기록)"| Postgres
    PG -->|"재화·성장 Lua"| RedisDB
    HB -->|"IsLockedAsync"| PG
    RedisDB -->|"SessionFlush\n(세션 종료 + dirty 재시도)"| Postgres

    style SRV fill:#0d1b2a,stroke:#4a90d9,color:#cce4ff
    style ORLEANS fill:#1a0d2a,stroke:#9c27b0,color:#e1bee7
    style Postgres fill:#2a1a0d,stroke:#ff9800,color:#ffe0b2
    style RedisDB fill:#2a0d0d,stroke:#f44336,color:#ffccbc
```

---

## 설계 문서

- [`docs/design-plan-draft.md`](docs/design-plan-draft.md) — DB 스키마 · 전투력 공식 · 보드 시스템 ·
  세션(스토리 락, redis→PG flush) 아키텍처. 최신 확정 소스(rev.3, 2026-08-07)
- [`docs/server-arch-note.md`](docs/server-arch-note.md) — 최초 문제 진단과 논의 기록(2026-08-05),
  배경 참고용
- [`DB/schema.sql`](DB/schema.sql) / [`DB/seed_characters.sql`](DB/seed_characters.sql) — 스키마 및
  테스트용 캐릭터 시드(가상 캐릭터 4종, 실제 콘텐츠와 무관)

---

## 트러블슈팅

동접 처리 단계에서 코드 리뷰와 실기동 검증 중 실제로 발견·수정한 문제들.

**1. 극장 락 우회 결제 버그 (2026-08-10, 코드 정적 분석으로 발견)** — `PacketDispatcher`엔 로그인
인증 게이트만 있고 극장 락 기반 게이트가 없어서, `THEATER_ENTER → BOARD_UNLOCK(또는 강화) →
THEATER_EXIT` 순서로 패킷만 보내면 보드 해금·레벨업은 DB/Redis에 그대로 반영되면서 재화만 극장
진입 시점 스냅샷으로 환불되는 결제 우회가 가능했음. "정상 UI는 이 경로를 안 만든다"는 반론도
있었지만, 클라이언트를 못 믿는 걸 전제로 한 위변조 방지 프로젝트라는 원칙에 따라 수정 확정.
`PacketDispatcher`에 화이트리스트 게이트(`AllowedWhileLocked`)를 추가해 락이 걸린 동안은 지정된
몇 개 패킷(퇴장/하트비트/재접속/터치) 외 전부 핸들러 도달 전에 드롭하도록 구조를 바꿈 — 새 핸들러를
추가해도 기본값이 "락 중엔 차단"이라 개별 체크를 깜빡할 위험이 없음.

**2. docker-compose 초기화 실패 — SQL 파일 실행 순서 문제 (2026-08-10)** — `docker-entrypoint-initdb.d`
아래 `.sql`은 알파벳순 자동 실행되는데, Npgsql 파라미터 템플릿(`$1`/`$2`)이라 직접 실행 불가한
`queries_bulk_insert.sql`이 `schema.sql`보다 먼저 실행되면서 초기화 전체가 중단됨. `docs/` 아래로
옮겨 문서 전용으로 분리해 해결.

**3. 포트/환경변수 충돌 — 엉뚱한 Redis/Postgres에 연결 (2026-08-10)** — Windows 네이티브
redis-server/postgres 서비스(이전 Game-Server-CSharp용)가 이미 6379/5432를 점유 중이었는데,
`docker-compose ps`의 "healthy" 표시는 컨테이너 내부 진단이라 실제 호스트 포트 라우팅을 증명하지
못해 서버가 네이티브 서비스로 붙고 있는 걸 놓칠 뻔함(`netstat`/`Get-Process`로 실제 연결 확인).
포트를 postgres 5433/redis 6380으로 분리하고, 환경변수도 `TRICKCAL_POSTGRES_CONN`/
`TRICKCAL_REDIS_CONN`으로 이전 프로젝트와 완전히 분리.

**4. DummyClient 3만 명 램프업 미달 — 스레드풀이 아니라 타이머 오차 누적 (2026-08-10)** —
`--rampUp 1500`으로 27,000명 선에서 정체. `ThreadPool.SetMinThreads`로 스레드 여유를 늘렸더니
오히려 더 나빠짐(16코어에 과도한 스레드는 컨텍스트 스위칭 비용만 늘어남). 실제 원인은 램프업
루프의 `Task.Delay(1000)`이 Docker Desktop/WSL2 상시 구동 등 백그라운드 부하로 매회 조금씩
더 걸리고, 그 오차가 배치 횟수만큼 누적된 것 — 배치 수가 적을수록(`rampUp` 값이 클수록) 누적
오차가 작아짐. `--rampUp 3000`으로 30,000/30,000 전원 성공.

**5. 신규 계정 시작 재화 없음 (2026-08-10)** — 계정 생성 시 재화 지급 로직이 아예 없어서 매번 새
플레이어로 시작하는 동접 테스트가 가챠 잔액 부족으로 실패할 뻔함. `GetOrCreateByNameAsync`가
신규 생성 여부를 반환하도록 바꾸고, 신규 가입 시 엘리프 1000 지급 추가.

**6. 보드 목록 순서 비결정적 (2026-08-10 발견 → 2026-08-11 수정)** — 100명 동시 테스트에서 대부분
같은 보드가 먼저 나와 가챠 RNG 문제를 의심했으나, 실제 원인은 `SELECT`에 `ORDER BY`가 없어 행
순서가 SQL 표준상 보장되지 않는 것이었음(우연히 일정하게 보였을 뿐). Redis 캐시를 거치는 구조라
SQL에 `ORDER BY`를 추가해도 캐시 히트 경로에서 다시 흐트러질 수 있어, 최종 반환 지점에서
`List.Sort`로 정렬하도록 수정.

**7. 전투력 계산이 어디에도 연결 안 됨 (2026-08-09 발견 → 2026-08-11 수정, 2026-08-12 검증)** —
전투력 환산 공식 자체는 확정돼 있었지만 캐릭터 획득/보드 해금/레벨업 어디서도 이를 호출하는 코드가
없어 `combatPower`가 항상 0으로 나옴. 공식이 선형이라는 점을 이용해 스탯 벡터 전체 재계산 없이
델타 하나만 더해도 동일한 증가분이 나오는 `CombatPowerCalculator`를 만들어 가챠/보드/강화 3곳에
연결. redis-cli로 직접 조회해 0이 아닌 값이 정상 계산됨을 확인.

**8. 극장 재화 복구의 비원자성 (2026-08-11 수정)** — 극장 퇴장 시 스탯/재화 비교·복구가 4번의
개별 redis 왕복(읽기 2회 + 쓰기 2회)에 걸쳐 있어 이론상 동시 재화 연산과 경합 시 lost update가
가능했음. Lua 스크립트 하나로 두 키(전투력 STRING + 재화 HASH)를 원자적으로 읽고 비교하고
필요시 덮어쓰기까지 처리하도록 변경.

**9. 극장 락이 연결 끊김 시 안 풀리는 문제 (2026-08-13 수정)** — `ClientSession.DisconnectAsync()`가
재화 flush·길드 오프라인 처리는 하면서도 그레인 언락은 호출한 적이 없어, 극장/가챠 처리 중 연결이
끊기면(정상이든 크래시든) 락이 Orleans 기본 유휴 타임아웃(15분)까지 풀리지 않았음. 한 줄 추가로
정상/비정상 종료 양쪽 다 해결. 여기에 "마지막 터치 이후 5분 무응답 시 강제 종료"하는 하트비트
스윕을 별도로 추가해, 연결이 끊기지 않은 채 방치되는 경우까지 커버.

---

## 진행 일지

[전체 커밋 보기](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commits/main/)

| 날짜 | 내용 |
|---|---|
| 2026-08-05 | 최초 문제 진단(하트비트/재접속 과다) 논의 |
| 2026-08-06 | 완전히 새 저장소로 시작 결정, DB 스키마 · 전투력 공식 초안 |
| 2026-08-07 | 계획서 rev.3 확정(보드 시스템, 전투력 공식, 세션 아키텍처) |
| 2026-08-08 | 저장소 스캐폴딩, schema.sql 확정, Config/DB/Network/Handler/Grain 전체 구현 (가챠 중복 허용 + 보상, 길드, 극장 위변조 방지 포함) |
| 2026-08-09 | DummyClient/ScenarioClient 작성, GitHub 첫 push, 실기동 E2E 검증(로그인~길드 전체 파이프라인 확인) |
| 2026-08-10 | 동접 처리 착수 — 극장 락 우회 결제 버그 수정, docker-compose/포트/램프업 트러블슈팅, DummyClient 3만 명 · ScenarioClient 100명 동접 검증 완료 |
| 2026-08-11 | 백로그 3건 해결 — 보드 정렬, 전투력 계산 연결, 극장 재화 복구 원자성(Lua 스크립트) |
| 2026-08-12 | 전투력 계산 연결 실기동 검증 완료 |
| 2026-08-13 | 극장 락 하드 타임아웃 안전장치(연결 종료 + 5분 터치 무응답) 구현·검증, 커밋·push 완료 |
| 2026-08-14 | 3만 접속 시험에서 확인한 연결 지연 원인과 극장 이용 중 연결이 끊긴 경우의 처리 과정을 문서화했다. [`86b7e91`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/86b7e91f8ff93fae9d0363c63d8ae9449c7611a8) |
| 2026-09-04 | 대화형 클라이언트와 Orleans Dashboard를 추가하고 관리자 로그인 경로 판정을 수정했다. [`d7e12e3`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/d7e12e352b0b6185be7214d3f899b0eb7193f9ad) [`b93ee85`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/b93ee85bd87f190f4b417d66b6e4467d98c074ae) |
| 2026-10-27 | 패킷 수신부터 응답까지 Grain 호출, Redis 처리, 전송 대기 시간을 APM에서 구분해 볼 수 있도록 계측했다. [`7fd5d04`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/7fd5d04857e341e08ee6fd3ecf22c790286c7b21) |
| 2026-11-10 | 뽑기 결과를 SQL에 저장한 직후 서버를 강제 종료했다. 재기동 후 같은 요청 ID로 추첨 결과와 재화 잔액을 대조했다. [복구 시험](docs/reliability-upgrade-20261109.md) · [매칭 추적](docs/apm-operational-impact-20261110.md) · [`7ccf728`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/7ccf7281102bfe1e9c4b091a95641ce2bc4ca469) |
| 2026-11-15 | Ubuntu CI에 서버 빌드와 정합성 검사를 추가했다. 복구 시험은 APM을 끈 상태에서 실행하고 검증 로그 5개를 보관했다. [검사 결과](docs/ci-validation-20261115.md) · [`daee1f6`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/daee1f6050d6a2e22e29b7b5d758e02828c63d41) [`91aec63`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/91aec6357dd5b3753e17dbcc8e0621677411d98e) [`83bdc17`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/83bdc177e469ad26424983d52be16dcca934b3fc) [`b802c59`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/b802c59673ba267ed16b8d27b00bb7ad979c5c2d) |
| 2026-11-15 | Ubuntu 24.04에서 systemd로 새 버전을 배포했다. 수동 롤백과 기동 실패 시 자동 복원 후 캐릭터와 재화가 유지되는지 확인했다. [배포 기록](docs/linux-deployment-validation-20261115.md) · [`192eb23`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/192eb2349900e2e5408fb7861f42017d60ef31e0) [`5374916`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/5374916dce8e4f1bcda1b3277f4e5a878ac17f21) [`e45702f`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/e45702fc1bdc49ae5ffe198478beb51062a75833) |
| 2026-11-17 | 정상 Heartbeat는 5초 단위로 집계하고 오류·지연·지정 유저 요청은 개별 추적했다. 동시 추적 버퍼도 늘렸다. [로컬 전후 비교](docs/heartbeat-aggregation-validation-20261117.md) · [`36bed13`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/36bed138cc406bf130769152773bbc7710e54b52) |
| 2026-11-17 | 서버 검사와 Linux 배포 검사에서 같은 버전의 APM 에이전트를 사용하도록 고정했다. [서버 복구 CI](https://github.com/Sewqp/Trickcal-Bottleneck-Server/actions/runs/43975275057) · [배포 및 롤백 CI](https://github.com/Sewqp/Trickcal-Bottleneck-Server/actions/runs/43975274951) · [`e6702d7`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/e6702d715f11e8b25a5da90aae944c030265bfff) [`5fd9476`](https://github.com/Sewqp/Trickcal-Bottleneck-Server/commit/5fd9476105060b036dda834a52c9581e1e5b3186) |

---

## GitHub

[로컬 LLM APM](https://github.com/Sewqp/llm-local-apm)

[Game-Server-CSharp (C# 이전 버전)](https://github.com/Sewqp/Game-Server-CSharp)
