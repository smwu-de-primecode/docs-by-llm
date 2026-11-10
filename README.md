# PrimeCode

PrimeCode 는 중학교 정보 수업에서 PRIMM(예측·실행·조사·수정·제작) 단계를 따라 코딩을 배우게 하는 실시간 코딩 수업 플랫폼입니다. 교사는 문제를 내고 PRIMM 활동을 구성해 분반에 배정하고, 수업 중에는 화면 모드·잠금·PDF 자료로 학생 화면을 이끌며 학생 코드를 원격으로 고치고, 대시보드에서 학생별 단계·진행·확인 필요 신호를 봅니다. 학생은 브라우저에서 예측하고 실행하고(Python 은 브라우저 Pyodide), 디버거로 조사한 뒤 고치거나 직접 만들어 제출하며, 채점은 모든 언어를 서버 실행 엔진(go-judge)이 합니다. 질문 게시판, 맞춤 진로(도전·연습 문제), 자유 연습, 뱃지, AI 도우미(힌트만)도 있습니다. 대학원 과제 시연과 개발 포트폴리오용 프로토타입이고, 2026-11-02 부터 11-29 까지 4주 동안 만들었습니다.

이 저장소(docs-by-llm)는 기준 문서 저장소입니다. 코드는 아래 표의 다른 저장소에 있습니다.

## 구성도

클라이언트 요청은 API 서버(HTTP·STOMP)와 동시 편집 서버(WebSocket)로 나뉘고, PostgreSQL 에 쓰는 것은 API 서버뿐입니다. 실시간 상태(세션·수업 상태·대기열·편집 잠금)는 Redis 에 두어 server·collab 을 여러 대로 늘려도 같게 동작합니다. 자세한 것은 [설계서](design.md)입니다.

```mermaid
flowchart LR
    W["web<br/>학생·교사·관리자 화면<br/>React · CodeMirror · Pyodide · pdf.js"]
    N["nginx<br/>HTTPS · 같은 출처 · 보안 헤더"]
    S["server<br/>Spring Boot API · STOMP<br/>실행·채점 대기열"]
    C["collab<br/>Hocuspocus 동시 편집"]
    J["go-judge<br/>실행·채점 엔진(샌드박스)"]
    P[("PostgreSQL<br/>영속 데이터 · pii 스키마")]
    R[("Redis<br/>세션 · 수업 상태 · 대기열 · Pub/Sub")]
    O[("SeaweedFS<br/>S3 호환 · PDF 자료")]
    L["AI 제공사<br/>EXAONE 기본 · Anthropic"]

    W -->|"/ · /api · /ws(STOMP)"| N
    W -->|"/collab(WebSocket)"| N
    N --> S
    N --> C
    N -->|"수업 자료 PDF(X-Accel)"| O
    S --> P
    S <--> R
    S --> O
    S -->|"HTTP 실행·채점"| J
    S -->|"HTTPS 힌트"| L
    C -->|"내부 API /internal/collab"| S
    C <--> R
```

- 로컬 개발에서는 nginx 대신 web 개발 서버(Vite, 5173)가 `/api`·`/ws`를 server(8080)로, `/collab`을 collab(1234)으로 넘깁니다.
- 시연 서버는 OCI arm64 서버 한 대에 위 구성을 모두 올립니다([ADR-004](adr/004-demo-single-server.md)). 설계는 실행 엔진을 별도 VM 에 두는 것이고, 실제 학교 운영 전에 나눕니다.

## 저장소

GitHub 조직 [smwu-de-primecode](https://github.com/smwu-de-primecode)에 구성 요소마다 따로 둡니다. 로컬에서는 작업 폴더(`PrimeCode/`, git 아님)에 같은 이름으로 나란히 받습니다.

| 저장소 | 맡는 일 |
| --- | --- |
| [docs-by-llm](https://github.com/smwu-de-primecode/docs-by-llm) | 요구사항 명세서(기준), 설계서, API 설계, 4주 계획, 진행 표, 디자인 결정, 시연 대본 |
| [db-artifacts](https://github.com/smwu-de-primecode/db-artifacts) | DB 형상: Flyway 마이그레이션(V1~V9, 언어 목록 R__), 스키마 검증 스크립트. 스키마를 바꾸는 유일한 곳 |
| [server](https://github.com/smwu-de-primecode/server) | Spring Boot API 서버(Kotlin, JDK 23). PostgreSQL 에 쓰는 유일한 서버 |
| [web](https://github.com/smwu-de-primecode/web) | React 웹(학생·교사·관리자) |
| [judgement](https://github.com/smwu-de-primecode/judgement) | 서버 실행·채점 엔진(go-judge, 되돌릴 대안 Piston)과 실행 VM 구성 |
| [collab](https://github.com/smwu-de-primecode/collab) | Hocuspocus 동시 편집 서버(Node.js) |
| [infra](https://github.com/smwu-de-primecode/infra) | 로컬 Docker Compose, 시연 서버 배포(nginx), 시연 데이터 시드, 가상 학생 봇, 부하·복구 시험, 보안 스캔 |

저장소 사이의 약속은 DB 스키마(db-artifacts → server 는 JPA `validate`), REST API(server 의 OpenAPI 명세 → web 이 TypeScript 클라이언트 생성), 실시간 메시지(`contracts/`의 JSON Schema), 동시 편집(collab → server `/internal/collab/**`), 실행·채점(server → go-judge HTTP)에서만 맺습니다.

## 로컬 실행

맥 기준입니다. 필요한 것: Docker Desktop, PostgreSQL(Postgres.app 18 - DB `primecode`, 역할 `primecode`), JDK 23, Node 22.22 이상(24 LTS 권장). 명령은 작업 폴더(`PrimeCode/`)에서 시작합니다. Docker CLI 가 PATH 에 없으면 `/Applications/Docker.app/Contents/Resources/bin/docker`입니다.

```sh
# 1. 환경 변수(처음 한 번) - S3 키, go-judge 토큰, collab 내부 토큰(openssl rand -hex 32)을 채움. 커밋하지 않음
cp infra/.env.example infra/.env

# 2. Redis·SeaweedFS
docker compose -f infra/docker-compose.yml up -d

# 3. 스키마
(cd db-artifacts && ./migrate.sh)

# 4. 실행·채점 엔진(go-judge, 127.0.0.1:5050) - 처음 한 번은 build-image.sh
(cd judgement && set -a && . ../infra/.env && set +a && scripts/build-image.sh && scripts/start-engine.sh)

# 5. API 서버(8080) - ../infra/.env 를 build.gradle.kts 가 읽음
(cd server && ./gradlew bootRun)

# 6. 동시 편집 서버(1234) - 다른 창. 처음 한 번 collab/.env 를 만들고 COLLAB_INTERNAL_TOKEN 을 infra/.env 와 같은 값으로 채움
(cd collab && npm ci && cp -n .env.example .env)
(cd collab && npm start)

# 7. 웹(5173) - 다른 창
(cd web && npm ci && npm run dev)
```

http://localhost:5173 을 엽니다. 시연 데이터(학교·교사·학생 30명·과제 3개 등)는 빈 DB 에 `cd infra/seed && npm ci && npm run seed -- --out <저장소 밖 절대 경로>`로 한 번 넣고, 계정 CSV 는 그 폴더에 생깁니다(`--out`을 빼면 시연 서버 계정 파일 자리인 `seed/out/`에 씀). AI 도우미는 `infra/.env`에 `AI_API_KEY`가 없으면 질문만 503 이고 나머지는 동작합니다. 저장소마다 검사 명령은 각 저장소의 `README.md`·`CLAUDE.md`에 있습니다.

## 부하·복구 결과

로컬 맥 한 대(Apple M1 Pro 8코어·16GB, Docker Desktop)에서 가상 학생 봇·k6·교사 조작 스크립트로 쟀습니다. 학생은 봇이고 실제 브라우저·iPad 가 아닙니다. 측정 방법·환경·그래프·원본 수치는 infra [`load/README.md`](https://github.com/smwu-de-primecode/infra/blob/main/load/README.md)와 `load/results/`입니다.

| 날짜 | 부하 | 기준 | 결과 |
| --- | --- | --- | --- |
| 11/27 | 30명 학급 3개(봇 90명·교사 3명이 10초마다 50번 화면 변경), server·collab 1대와 2대 | NFR-02 화면 전환·원격 편집 p95 1초 | 상태 변경 4,500/4,500건 p95 22ms(1대)·19ms(2대), 원격 편집 30건 p95 18·17ms |
| 11/27 | 〃, k6 로 90명이 10초 안에 제출(문제 하나·케이스 2개) | NFR-03 Python 결과 p95 10초, 순번 1초마다 | k6 p95 535~543ms(0.5초 간격 확인), 봇 제출→결과 p95 268·279ms, 순번 간격 p95 1,006ms(일부러 느린 코드로 대기열을 쌓아 잼) |
| 11/27 | 2대에서 수업을 이어 가며 복구 4가지 | NFR-04·05 | Redis 정상 재시작 352ms·구독 다시 붙기 0.7초 안, server 한 대 SIGTERM 뒤 봇 45명 다시 붙기 p95 3.07초·수업 복구 45/45, collab 재시작 1.6초·코드 90/90 같음, 15분 상태 변경 7,200/7,200건, 5xx 0 |
| 11/28 | 따로 띄운 Redis(RDB 기본값), 봇 60명 | NFR-05 남은 복구 | Redis 통째 유실 뒤 다시 로그인 60/60·STOMP p95 3.0초·사라진 대기 제출 모두 판정(최대 47~69초), server 2대 중 1대 `kill -9` 다시 붙기 p95 3.06초·5xx 0, 1대 구성 재시작 약 11초, 화면과 collab 을 함께 `kill -9`하면 문서마다 최대 44자(6.3초) 잃음. 옛 스냅숏으로 수업 버전이 내려가던 결함을 찾아 고침 |
| 11/29 | 시연 시드 과제(케이스 5개, 숨김 3) 30명 학급 하나, server 1대, Python 27건·Kotlin 정답 3건 몰림 3번 | NFR-03 Python p95 10초, JUDGE-11 순번 1초 | Python p95 9,832·4,658·1,093ms(세 번 합 81건 p95 4,660ms, 1건 11.1초), Kotlin(참고) p95 12,363·8,688·5,135ms, 순번 간격 404건 p95 1,014ms, 상태 변경 1,200/1,200건 p95 33ms. Kotlin 정답 15건 중 2건이 경합 때 `COMPILE_ERROR`(결함 후보, 원인 확인 못 함) |
| 11/29 | AOF(`appendfsync everysec`) Redis 를 대기열 24건일 때 `docker kill` | NFR-05 | PONG 까지 610ms, 세션 155 → 155·대기열 24 → 24·수업 버전 19 → 19, 다시 로그인 0, 30/30 판정 |

- 모든 실행 뒤 DB 의 SEC-04 불변식(학생당 대기 제출 1건, 멱등 키 한 행, 케이스 결과 수, 진행 행 중복, 수업 상태 이력 버전 빠짐 등) 위반은 0 이었습니다.
- 11/29 는 맥에 다른 작업이 함께 돌아 1분 부하 평균이 평균 44.5·최대 82.8 이었습니다. 학급 3개(90명)·server 2대에 Kotlin 을 섞은 몰림은 재지 않았습니다.

## 보안 검증(11/26)

요구사항 SEC-01~14 를 저장소마다 따로 만든 worktree 에서 네 흐름으로 확인했습니다(자세한 기록은 [plan.md](plan.md) 4주차 11/26·11/27 문단과 [progress.md](progress.md)).

| 항목 | 결과 |
| --- | --- |
| XSS(SEC-01) | 페이로드 표 35종을 글자 칸·마크다운 영역(지문·게시글·AI 응답 등)에 넣는 자동 테스트, 정제기를 끄면 실패하는 것 확인. 실제 XSS 0 |
| API 계약·권한(SEC-02·06·08·13) | 4주차 경로 25개의 로그인 없는 401, 상태 변경 13개의 CSRF 토큰 없음·틀림·남의 토큰 403, 잘못된 타입 400, 권한 칸 대조. 결함 0 |
| 정적 분석·의존성·이미지(SEC-03·05·14) | semgrep 규칙 오탐 고침, gitleaks 7개 저장소 모든 브랜치 0건, npm audit 높음 1건(orval 8.45.0)·nginx 이미지 고침. go-judge·temurin 23·node 25·SeaweedFS 이미지의 HIGH·CRITICAL 은 시연 뒤 갱신(11/29 사용자 결정) |
| 동적 점검(SEC-10) | OWASP ZAP 2.17.0 기본 스캔 화면 19 URL·API 162 URL 실패 0(Low 경고만). 11/29 에 그 경고였던 화면 `Permissions-Policy`·정적 파일 CORP 를 넣음 |
| 퍼징(SEC-07) | Schemathesis 4.33.1 1회차에서 찾은 3가지(multipart 제어 문자 500, 방화벽 거부 응답의 헤더·본문, 필터 오류 본문)를 고치고 2회차 30,393건 5xx 0. 11/29 에 인코딩한 `/`도 JSON 400 으로 바꾸고 server CI 퍼징(`api-fuzz.yml`)을 넣음(push 뒤 실행 확인) |
| 샌드박스·로그(SEC-05·14) | 탈출 시도 13종 차단, 실제 엔진 테스트 통과. 로그 샘플에서 비밀번호·세션 ID·토큰·실명·AI 질문 원문 0건 |

실제 AI 모델 레드팀(AI-02·SEC-12)은 키가 없어 돌리지 않았습니다(사용자가 키를 넣으면 한 번, 11/29 결정).

## ADR

| ADR | 결정 |
| --- | --- |
| [ADR-001](adr/001-execution-engine.md) 서버 실행·채점 엔진 | go-judge(스파이크 S1 에서 Piston 과 같은 기준으로 비교). Piston 은 되돌릴 대안 |
| [ADR-002](adr/002-collaborative-editing.md) 동시 편집 | Hocuspocus 4.7.1 + Yjs, 교사가 잠그면 collab 이 그 학생 연결을 읽기 전용으로 바꿔 서버에서 강제. 여러 대는 Hocuspocus Redis 확장 |
| [ADR-003](adr/003-browser-debugger.md) 브라우저 디버거 | Python 조사 단계는 Pyodide Web Worker 에서 `sys.monitoring`으로 한 번 끝까지 추적한 뒤 재생. 지원 iPadOS 26 이상(11/29) |
| [ADR-004](adr/004-demo-single-server.md) 시연 배포 | 시연은 OCI arm64 서버 한 대에 nginx·server·collab·Redis·SeaweedFS·go-judge·PostgreSQL 을 모두 올림(엔진 컨테이너만 AppArmor 해제). 실행 VM 분리는 실제 운영 전 |

## 문서

| 문서 | 내용 |
| --- | --- |
| [requirements.md](requirements.md) | 요구사항 명세서 - 다른 문서와 다르면 이 문서를 따름 |
| [design.md](design.md) | 시스템 설계서 - 구성도, 데이터 저장 위치·Redis 키, ERD, 실행 엔진, DDL 설계 결정 |
| [plan.md](plan.md) | 4주 구현 계획과 날마다의 기록, 시연 시나리오, 다음 단계 |
| [progress.md](progress.md) | 요구사항 ID 별 진행 표 |
| [api/](api/README.md) | 기능 영역별 API 설계(REST·STOMP·collab 내부 API), 하위 호환 규칙, [결정 대기](api/open-questions.md) |
| [contracts/](contracts/README.md) | 실시간 메시지·Redis 채널·활동 내용의 JSON Schema |
| [adr/](adr/) | 기술 결정 기록 4개(위 표) |
| [demo-script.md](demo-script.md) | 최종 게이트 시연 대본(12장면, 약 21분)과 시연 전 준비·현장 장애 대비 |
| [design-system.md](design-system.md) | 디자인 시스템과 기능별 화면 Artifact 링크, 디자인 결정 |
