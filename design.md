# PrimeCode 시스템 설계서

Oct 30, 2026 · @Shin Yuna · 11월 2일 개정(서버 실행 엔진 go-judge와 언어별 실행 명령 ADR-001, 동시 편집 잠금 ADR-002, 조사 단계 디버거 ADR-003)

> 11월 1일 기준: [요구사항 명세서](requirements.md)와 다르면 명세서를 따릅니다. 데이터 모델은 명세서의 '데이터 모델 변경 사항'을 반영한 db-artifacts 저장소의 `migrations/V1__init_schema.sql`이 기준이며, 이 문서의 ERD와 테이블 명세(테이블 39개, 검사 41건 기준)에는 그 변경이 아직 반영되어 있지 않습니다. 반영 후 DDL은 테이블 46개, 검사 93건입니다. 11/11부터는 V1을 고치지 않고 변경을 다음 번호의 V 파일로 더하므로 V1과 그 뒤 V 파일이 함께 기준입니다(`V2__activity_answer_assignment_and_result_errors.sql`: `activity_response.assignment_id`와 과제별 시도 번호 고유 제약, `submission_result.error_line`·`error_message`).

## 개요와 설계 원칙

PrimeCode는 중학교 정보 수업에서 PRIMM(예측·실행·조사·수정·제작) 단계를 지원하는 실시간 코딩 수업 플랫폼입니다. 대학원 과제용 프로토타입이자 제품화를 고려한 포트폴리오 프로젝트로, 다음 원칙에 따라 설계했습니다.

- **검증된 오픈소스 활용:** 서버 실행·채점은 go-judge, 동시 편집은 Yjs와 Hocuspocus, 에디터는 CodeMirror 6을 사용합니다.
- **상태는 서버 메모리 밖에:** 실시간 상태는 Redis, 영속 데이터와 변경 이력은 PostgreSQL에 둡니다. 서버를 여러 대로 늘려도 같게 동작합니다.
- **채점은 항상 서버에서:** 실행은 언어에 따라 브라우저(WebAssembly) 또는 서버에서 하지만, 학생 기기의 실행 결과는 채점에 쓰지 않습니다.
- **개인정보 최소화:** 실명과 동의 기록은 별도 `pii` 스키마에 두고, 학습 데이터는 가명 ID로만 연결합니다.
- **감지 기능은 판정이 아닌 신호:** 대량 입력, 코드 유사도, 무활동은 교사가 확인할 '확인 필요' 알림으로만 표시합니다.
- **제약은 DB에서도 보장:** '분반당 담당 교사 1명', '학생당 대기 제출 1건'처럼 동시 요청에서 깨지기 쉬운 규칙은 부분 고유 인덱스로 막습니다.

구현은 세 단계로 나눕니다.

1. **1단계 — 문제 풀이와 채점:** 학생·교사 웹, API 서버, PostgreSQL, 서버 실행 엔진, 자체 실행·채점 대기열
2. **2단계 — 실시간 수업:** 동시 편집(원격 편집·커서 공유), 수업 모드 전환과 잠금, 교사 대시보드
3. **3단계 — 확장:** 태블릿 앱, AI 피드백, 코드 분석 워커(표절·오답 군집·학습 경향)

## 시스템 구성도

클라이언트 요청은 API 서버(HTTP·STOMP)와 동시 편집 서버(WebSocket)로 나뉘고, PostgreSQL에 쓰는 것은 API 서버뿐입니다.

&#91;embedded content: 시스템 구성도 · 클라이언트 3종, 서버 3종, 저장소 3종\]

서버 실행 엔진은 별도 VM에서 돌리고, API 서버의 대기열 디스패처가 호출해 결과를 받습니다. 동시 편집 서버는 연결 인증과 문서 저장을 API 서버에 맡기고, 서버를 여러 대로 늘릴 때 Redis로 서로 동기화합니다. 교사가 학생 편집을 잠그면 API 서버가 Redis Pub/Sub(`collab:control`)로 알리고, 동시 편집 서버가 잠금 값을 내부 API로 다시 읽어 그 학생 연결을 읽기 전용으로 바꿉니다. 잠긴 연결이 보낸 편집은 적용·전달하지 않고, 커서는 그대로 전달합니다([ADR-002](adr/002-collaborative-editing.md)).

API 서버와 동시 편집 서버는 여러 대로 늘릴 수 있습니다(NFR-04). 로그인 세션·수업 상태·대기열·빈도 제한·편집 잠금은 Redis 에 있어 앞단 분배기에 고정 연결(sticky)이 필요 없습니다. STOMP 브로커는 API 서버 안에 있고, 서버가 보내는 알림은 Redis Pub/Sub `stomp:relay`로 모든 API 서버에 전달해 어느 서버에 붙은 사용자에게나 닿습니다. 동시 편집 서버는 Hocuspocus Redis 확장으로 문서·커서를 서로 전달하고, 변경을 받은 서버만 저장합니다. 1초 순번 알림·제출 복구·10초 집계 같은 주기 작업은 모든 서버에서 돌지만 Redis 잠금·원자 연산과 DB 조건으로 결과는 한 번입니다. 대기열 작업자는 서버마다 있어 두 대면 서버당 1개(합 = 엔진 동시 실행 수)로 둡니다. 로컬 2대(nginx 라운드로빈) 측정은 infra `load/README.md` '결과(11/27)'에 있고, 시연 서버는 한 대입니다([ADR-004](adr/004-demo-single-server.md)).

구성도에 그리지 않은 요소는 다음과 같습니다.

| 요소 | 기술 | 단계 | 역할 |
| --- | --- | --- | --- |
| 배포 | Docker Compose, 서비스용 VM과 실행·채점용 VM | 1 | 학생 코드를 격리 실행하는 엔진은 서비스와 분리된 VM에 배치 |
| 모니터링 | Prometheus, Grafana | 1 | 지표 수집과 대시보드 |
| 부하 테스트 | k6 | 1 | 학급 여러 개가 동시에 실행·제출하는 시나리오 검증 |
| 코드 분석 워커 | Python(`ast`) | 3 | 표절·잦은 오답 군집·학습 경향 분석. Redis 큐에서 작업 수신 |
| 외부 LLM API | LG EXAONE(K-EXAONE 2.5) 기본, 설정으로 Anthropic Claude(11/29 사용자 결정, [ai.md](api/ai.md)) | 3(4주 조건부로 구현) | AI 피드백 생성과 자연어 규칙 변환. API 서버만 호출 |

## 코드 실행 엔진

실행은 언어마다 가장 가벼운 곳에서 하고, 채점은 언어와 관계없이 서버 실행 엔진에서 합니다. Python·JavaScript·C·C++은 브라우저의 WebAssembly 런타임으로 실행합니다. Kotlin·Java·Rust·Go·Swift처럼 브라우저에서 쓸 만한 컴파일러가 없는 언어는 서버의 실행 대기열로 보냅니다.

| 언어 | 실행 | 학생 코드 추적(수정·제작) | 주어진 코드 추적(조사) | 채점 |
| --- | --- | --- | --- | --- |
| Python | 브라우저(Pyodide) | 가능: 브라우저에서 실시간 추적 | 가능: 브라우저에서 추적 후 재생(ADR-003) | 서버 실행 엔진 |
| JavaScript | 브라우저(QuickJS, Runno) | 추후: 코드 변환 방식으로 별도 구현 | 사전 생성(3단계) | 서버 실행 엔진 |
| C, C++ | 브라우저(Runno의 clang) | 지원 안 함 | 사전 생성(3단계, gdb) | 서버 실행 엔진 |
| Kotlin, Java | 서버 | 지원 안 함 | 사전 생성(3단계, JDI) | 서버 실행 엔진 |
| Rust, Go, Swift | 서버 | 지원 안 함 | 사전 생성(3단계 이후, gdb·lldb) | 서버 실행 엔진 |
| 그 밖의 엔진 지원 언어 | 서버 | 지원 안 함 | 지원 안 함 | 서버 실행 엔진 |

### 서버 실행 엔진

서버 실행과 채점에는 go-judge를 씁니다([ADR-001](adr/001-execution-engine.md)). 스파이크 S1에서 Piston과 같은 기준(탈출 시도 5종, Kotlin 제출 10초)으로 비교해 정했습니다.

- **go-judge:** MIT 라이선스이고 공식 arm64 이미지가 있습니다. 엔진이 언어 목록을 정하지 않으며, 엔진 이미지에 넣은 런타임을 API 서버가 명령줄로 실행합니다. 언어별 명령줄은 `programming_language`의 `compile_command`·`run_command`(인자 배열)에 둡니다. 요청마다 CPU 시간·메모리·프로세스 수·출력 크기를 지정하고, 컴파일 결과를 캐시해 테스트케이스마다 다시 컴파일하지 않습니다. 학생 코드에는 seccomp가 걸리고, 엔진 컨테이너는 privileged가 아닙니다([go-judge](https://github.com/criyle/go-judge)).
- **엔진을 바꿀 수 있는 구조:** 대기열과 결과 매칭은 API 서버가 직접 하므로, 엔진은 코드를 받아 격리 실행하고 결과만 돌려줍니다. 언어마다 `programming_language.server_engine`으로 엔진을 고르므로, S1을 통과한 Piston으로 되돌리거나 일부 언어만 남겨 둘 수 있습니다.
- **제외한 엔진:** Judge0는 arm64 이미지가 없고 cgroup v1이 필요하며, 기본 컴파일러 이미지가 Kotlin 1.3.70, OpenJDK 13 등 2020년 무렵 버전입니다([judge0-compilers](https://github.com/amikryukov/judge0-compilers)). Piston은 공식 이미지가 amd64 전용이고 업스트림 유지보수가 멈춰, arm64로 직접 빌드한 S1 구성을 되돌릴 대안으로만 남깁니다([Piston](https://github.com/engineer-man/piston)).

Kotlin 같은 JVM 언어에는 다음을 추가로 반영했습니다.

- **제한 시간 배율:** 실행할 때마다 컴파일과 JVM 시작이 반복돼 다른 언어보다 느립니다. `time_factor`로 언어별 제한 시간을 늘리고, 실행 대기열에서 JVM 언어의 처리 용량을 따로 잡습니다.
- **컴파일러 상주(선택):** Kotlin Playground의 서버인 JetBrains kotlin-compiler-server(Apache-2.0, 2026년 4월까지 갱신)로 컴파일러를 띄워 둘 수 있습니다. 학생 코드 격리 방식이 문서에 없으므로 샌드박스 안에서만 씁니다([kotlin-compiler-server](https://gittrend.io/repo/JetBrains/kotlin-compiler-server)).
- **브라우저 실행은 권하지 않음:** Kotlin/JS나 Kotlin/Wasm으로 바꾸면 브라우저에서 돌릴 수 있지만, `java.util.Scanner` 같은 JVM 전용 API를 쓸 수 없어 서버 채점 결과와 달라질 수 있습니다.

언어가 늘어나도 문제는 한 번만 만들면 되도록, 함수 시그니처는 `int[]` 같은 추상 타입으로 저장합니다. 채점 코드는 언어별 `type_map`(예: Kotlin은 `IntArray`)과 `harness_template`으로 생성합니다. 컴파일 오류 형식도 언어마다 달라 한국어 번역 사전은 언어별로 둡니다.

선택 이유는 다음과 같습니다.

- **Runno:** Python, Ruby, JavaScript(QuickJS), SQLite, C, C++, PHP를 브라우저의 WASI 샌드박스에서 실행하는 MIT 라이선스 라이브러리입니다. 여러 언어를 한 인터페이스로 다룰 수 있습니다. ([Runno](https://www.Github.com/taybenlor/runno))
- **Java를 서버로 보내는 이유:** 브라우저용 JVM인 CheerpJ는 상용 제품·SaaS와 자체 호스팅에 유료 라이선스가 필요해 제품화 방향과 맞지 않습니다. ([CheerpJ Licensing](https://cheerpj.com/licensing/))
- **Python Tutor를 그대로 쓰지 않는 이유:** Python·Java·C·C++·JavaScript를 시각화하지만 서버에서 실제 구현으로 실행하는 방식이고, 공개 코드를 직접 설치하면 Python 외 언어는 원작자의 서버를 호출합니다. ([Python Tutor](https://pythontutor.com/llms.txt), [OnlinePythonTutor](https://github.com/python-bakery/OnlinePythonTutor))

주의할 점은 다음과 같습니다.

- **C·C++ 컴파일러 다운로드 크기:** 브라우저 컴파일러는 큽니다. 예를 들어 한 브라우저 C++ 실행 환경은 첫 접속 때 약 60MB를 받고, Clang 8 기반이라 예외와 스레드를 쓸 수 없습니다([UH C++ Playground](https://www2.cs.uh.edu/~panruowu/cpp_playground.html)). 교실 전체가 수업 중에 동시에 받지 않도록 수업 전에 미리 캐시하고, 태블릿 앱에는 앱에 포함합니다.
- **표준 입력과 보안 헤더:** Runno의 표준 입력은 SharedArrayBuffer를 쓰므로 COOP·COEP 헤더가 필요합니다. 이 헤더를 켜면 오브젝트 스토리지의 PDF처럼 다른 출처의 리소스도 CORS 또는 CORP 헤더를 갖춰야 불러올 수 있습니다.
- **버전 차이:** 브라우저 런타임과 서버 실행 엔진의 런타임 버전이 다를 수 있습니다. `programming_language`에 양쪽 버전을 기록하고, 결과가 다르면 서버 채점을 기준으로 안내합니다.
- **서버 실행 부하:** Kotlin·Java 등은 실행 버튼을 누를 때마다 서버를 거칩니다. Redis 대기열을 실행용과 채점용으로 나눠 실행을 먼저 처리하고, 학생당 실행 빈도를 제한합니다.

### 조사 단계 디버거

PRIMM의 조사 단계에서 학생이 살펴보는 코드는 교사가 준 템플릿 코드입니다. 그래서 추적 기록을 한 번 만들고, 학생 화면은 그 기록을 재생만 합니다. 다음 줄, 이전 단계, 중단점까지 계속, 조사 지점(PRIMM-05)은 모두 기록 안의 위치 이동이라 다시 실행하지 않습니다.

- **Python(4주 범위, PRIMM-04):** 학생 브라우저의 Web Worker에서 Pyodide로 템플릿 코드를 한 번 끝까지 추적합니다([ADR-003](adr/003-browser-debugger.md)). 추적기는 `sys.monitoring`(PEP 669)입니다. `sys.settrace`는 추적 함수가 예외를 던지면 추적이 꺼져, 학생 코드가 모든 예외를 잡으면 단계 상한이 풀리므로 쓰지 않습니다. 브라우저와 CPython이 같은 추적기 파일을 쓰고, 스파이크 S3에서 예제 19개의 추적 결과가 글자 그대로 같았습니다.
- **단계와 기록:** 단계는 줄을 실행하기 직전(`line`)과 함수 반환(`return`)입니다. 조사 지점 "n번 줄 k번째 실행"은 `line` 단계만 셉니다. 단계마다 전역 변수와 현재 함수의 지역 변수를 그 순간의 문자열로 기록하고, 출력은 그때까지의 길이만 둡니다.
- **상한:** 단계 10,000, 기록한 변수 값 2,000,000자, 출력 65,536자, 시간 5초입니다. 시간을 넘으면 Worker를 종료하고 새 Worker로 다시 준비합니다(약 1.1초). 결과 종류는 `code_run.outcome`(`OK`·`COMPILE_ERROR`·`RUNTIME_ERROR`·`STEP_LIMIT`·`TIMEOUT`)과 같습니다.
- **배포:** Pyodide는 npm 패키지를 정확한 버전으로 고정하고 같은 출처 `/pyodide/`에서 제공합니다(COEP 때문에 외부 CDN을 쓰지 않음).
- **Python 외 언어(PRIMM-06, 4주 제외):** 문제를 공개할 때 서버에서 추적 기록을 한 번 만들어 `execution_trace`에 저장하고 재생합니다. 언어별 추적기(Kotlin·Java는 JDI, C·C++·Rust·Go는 gdb 기반)는 학생 수만큼이 아니라 문제 공개 때 한 번만 실행됩니다. 브라우저 추적 기록 형식을 `execution_trace.trace`의 형식 후보로 두어 같은 재생 화면을 쓸 수 있게 합니다.

## 데이터 저장 위치

수업 중 실시간으로 바뀌는 값은 Redis에, 나중에 다시 볼 값은 모두 PostgreSQL에 둡니다. Redis가 비워져도 진행 중인 수업 상태는 `lesson_state_log`의 마지막 버전으로 복구합니다.

| 저장소 | 두는 데이터 | 이유 |
| --- | --- | --- |
| PostgreSQL (`public`) | 학교·분반·문제·제출·질문 등 영속 데이터, 수업 상태 변경 이력, 활동 이벤트 요약, 감사 로그 | 기록과 분석의 원본 |
| PostgreSQL (`pii`) | 실명, 교사 이메일, 개인정보·보호자 동의 기록 | 접근 권한을 스키마 단위로 분리 |
| Redis | 로그인 세션, 수업 실시간 상태, 실행·채점 대기열, 제출 빈도, 접속·마지막 반응 시각, 이벤트 집계 버퍼 | 원자적 연산과 서버 간 공유. AOF(`appendonly yes`·`appendfsync everysec`)로 지속해 강제 종료 때도 1초 안팎만 잃음(11/29 사용자 결정, NFR-05) |
| 오브젝트 스토리지 | PDF 수업 자료 원본(숨김 삭제해도 남음, 11/29), 일괄 생성 정리본(버킷 수명 1일) | 대용량 파일. API가 권한을 확인한 뒤 Nginx X-Accel-Redirect로 같은 출처에서 전달(COEP 때문에 서명된 URL 직접 다운로드는 쓰지 않음) |
| 브라우저 | 대표 탭 잠금(Web Locks), WebAssembly 실행 엔진 캐시, Python 실시간 추적 기록 | 서버로 보낼 필요가 없는 상태 |
| 실행 엔진 내부 저장소 | 컴파일 결과 캐시(go-judge 파일 캐시) | API 서버가 제출을 마치면 지우고, 엔진이 30분 뒤 남은 것을 정리. 결과는 API 서버가 받아 우리 DB에 기록 |

Redis 키는 다음과 같이 설계합니다.

| 키 | 자료형 | 내용 |
| --- | --- | --- |
| `session:user:{userId}` | 집합 (TTL) | 그 계정의 세션 ID. 다른 세션이 살아 있으면 로그인은 허용하고 경고(AUTH-02), 교사가 해제할 때 모두 지움 |
| `login:fail:{loginId}` | 문자열 (TTL 10분) | 연속 로그인 실패 수. 5번이면 잠금(AUTH-07) |
| `login:code:{userId}` | 해시 (TTL 10분) | 교사가 발급한 일회용 로그인 코드의 해시와 남은 시도 수(AUTH-08) |
| `lesson:{sessionId}:state` | 해시 | 화면 모드, 조작 잠금, 자료·페이지, 배정 과제, `version`. Lua 스크립트로 버전과 함께 원자적으로 변경 |
| `lesson:{sessionId}:edit-lock` | 집합 | 교사가 편집을 잠근 학생 ID. API 서버가 바꾸고 커밋 뒤 `collab:control`로 알림. 동시 편집 서버는 이 키를 직접 읽지 않고 내부 API로 다시 읽음(ADR-002) |
| `collab:token:{token}` | 문자열 (TTL 60초) | 동시 편집 연결용 1회용 토큰(문서·사용자·역할). 동시 편집 서버가 확인을 요청하면 API 서버가 `GETDEL`로 읽고 지움 |
| `collab:control` | Pub/Sub 채널 | API 서버 → 동시 편집 서버 알림 `{type, userId}`(`EDIT_LOCK_CHANGED`, `ACCESS_REVOKED`) |
| `stomp:relay` | Pub/Sub 채널 | API 서버 사이 STOMP 전달 `{destination, userId, body}`(11/27, NFR-04). 보낸 서버를 포함한 모든 API 서버가 받아 자기 브로커로 넘김. `userId`가 있으면 그 사용자 연결이 있는 서버에서만 닿음 |
| `stomp:left-section` | Pub/Sub 채널 | 분반에서 빠진 사용자 ID(숫자 글자). 모든 API 서버가 받아 자기 STOMP 연결을 닫음(11/27, SEC-08) |
| `hocuspocus:code-document:{documentId}` | Pub/Sub 채널 | 동시 편집 서버 사이 문서·커서(awareness) 동기화(Hocuspocus Redis 확장, 11/27, NFR-04). 접두어는 `COLLAB_REDIS_PREFIX`(기본 `hocuspocus`) |
| `hocuspocus:code-document:{documentId}:lock` | 문자열 (TTL 1초) | 같은 문서를 두 대가 함께 저장하지 않게 하는 저장 잠금. 못 잡은 쪽은 저장을 건너뜀 |
| `hocuspocus#reply:{identifier}` | Pub/Sub 채널 | 동시 편집 서버마다 하나인 답 채널(동기화 요청에 대한 다른 서버의 답) |
| `lesson:{sessionId}:presence` | 정렬 집합 | 학생 ID → 마지막 반응 시각. 무활동 학생 조회 |
| `exec:queue:run, exec:queue:grade` | 정렬 집합 | 멤버 `run:{serverRunId}:{userId}`·`submission:{submissionId}:{userId}`(검증 작업은 `verification:{problemVersionId}:{jobId}`), 점수 = `exec:queue:seq`(`INCR`) 접수 순서 번호(설계 때의 '접수 시각' 대신, [execution.md](api/execution.md) '대기열'). 실행 대기열을 먼저 처리하고, 학생당 실행·제출 빈도는 `rate:run:{userId}`·`rate:submit:{userId}`로 제한([API 공통 규칙](api/README.md) '빈도 제한'). 대기 순번 = `ZRANK` |
| `submit:rate:{userId}` | 정렬 집합 | 최근 제출 시각. 3분 창으로 잦은 제출 판정 |
| `lesson:{sessionId}:events:{userId}` | 해시 | 현재 집계 구간의 키 입력·실행·붙여넣기 수. 10초마다 `activity_event_summary`에 기록 |

## ERD

테이블 39개(`public` 37개, `pii` 2개)를 6개 도메인으로 나눈 관계도입니다. 각 도면에는 키와 핵심 컬럼만 표시했고, 전체 컬럼은 DDL 파일에 있습니다. 다른 도메인의 테이블은 `id`만 표시해 연결 지점을 나타냅니다.

### 조직 · 사용자

```mermaid
erDiagram
    school ||--o{ app_user : "소속"
    school ||--o{ subject : "개설"
    school ||--o{ academic_record : "학적 학교"
    subject ||--o{ section : "분반"
    section ||--o{ section_member : "구성원"
    app_user ||--o{ section_member : "참여"
    app_user ||--o{ academic_record : "학년도별"
    app_user ||--o| user_identity : "신원 pii"
    app_user ||--o{ consent_record : "동의 pii"

    school {
        bigint id PK
        text name
        text school_code UK
    }
    app_user {
        bigint id PK
        bigint school_id FK
        text login_id UK
        text account_type "STUDENT TEACHER ..."
        text nickname "익명 표시용"
        boolean must_change_password
    }
    user_identity {
        bigint user_id PK, FK
        text real_name
        text email
    }
    consent_record {
        bigint id PK
        bigint user_id FK
        text consent_type
        text agreed_by "SELF GUARDIAN"
    }
    academic_record {
        bigint id PK
        bigint user_id FK
        bigint school_id FK
        smallint school_year
        smallint grade
        smallint class_no
    }
    subject {
        bigint id PK
        bigint school_id FK
        text name
        smallint school_year
    }
    section {
        bigint id PK
        bigint subject_id FK
        text name
        jsonb settings
    }
    section_member {
        bigint section_id PK, FK
        bigint user_id PK, FK
        text role "TEACHER ASSISTANT STUDENT"
        timestamptz left_at
    }
```

### 문제 · PRIMM

```mermaid
erDiagram
    problem ||--o{ problem : "복제 원본"
    problem ||--|{ problem_version : "버전"
    problem_version ||--o{ problem_activity : "PRIMM 활동"
    problem_version ||--|{ test_case : "테스트케이스"
    problem_version ||--o{ reference_solution : "모범 답안"
    problem_version ||--o{ assignment : "배정"
    section ||--o{ assignment : "진도"
    problem_activity ||--o{ execution_trace : "조사용 추적 기록"
    programming_language ||--o{ execution_trace : "언어"
    programming_language ||--o{ reference_solution : "언어"

    programming_language {
        text code PK "python kotlin cpp ..."
        text server_engine "GO_JUDGE PISTON"
        text server_runtime
        text server_version
        text source_file "학생 코드 파일 이름"
        text_array compile_command "컴파일 명령, 없으면 null"
        text compile_output "컴파일 결과 파일"
        text_array run_command "실행 명령"
        text browser_engine "PYODIDE QUICKJS RUNNO_CLANG ..."
        text browser_version
        boolean live_trace "학생 코드 실시간 추적"
        numeric time_factor "제한 시간 배율"
        text harness_template "채점 래퍼"
        jsonb type_map "추상 타입 대응"
    }
    problem {
        bigint id PK
        text owner_scope "PLATFORM SCHOOL TEACHER"
        bigint owner_school_id FK
        bigint owner_user_id FK
        bigint origin_problem_id FK
        text title
    }
    problem_version {
        bigint id PK
        bigint problem_id FK
        integer version_no
        text entry_type "FUNCTION STDIO"
        jsonb function_signature
        jsonb starter_code "언어 코드별"
        text_array allowed_languages
        timestamptz published_at
    }
    problem_activity {
        bigint id PK
        bigint problem_version_id FK
        smallint seq
        text stage "PREDICT RUN INVESTIGATE MODIFY MAKE"
        jsonb content
    }
    execution_trace {
        bigint id PK
        bigint activity_id FK
        text language FK
        text input_data
        integer step_count
        jsonb trace
        text generator
    }
    test_case {
        bigint id PK
        bigint problem_version_id FK
        text kind "SAMPLE HIDDEN"
        text input_data
        text expected_output
    }
    reference_solution {
        bigint id PK
        bigint problem_version_id FK
        text language FK
        timestamptz verified_at
    }
    assignment {
        bigint id PK
        bigint section_id FK
        bigint problem_version_id FK
        smallint seq
        timestamptz due_at
        text board_policy
    }
    section {
        bigint id PK
    }
```

### 수업 운영

```mermaid
erDiagram
    section ||--o{ lesson_session : "차시"
    lesson_session ||--|{ lesson_state_log : "상태 이력"
    lesson_session ||--o{ session_participant : "접속"
    lesson_session ||--o{ activity_event_summary : "10초 요약"
    lesson_session ||--o{ alert : "확인 필요"
    subject ||--o{ material : "수업 자료"
    material |o--o{ lesson_state_log : "표시 중"
    assignment |o--o{ lesson_state_log : "배정 중"

    lesson_session {
        bigint id PK
        bigint section_id FK
        timestamptz started_at
        timestamptz ended_at "NULL이면 진행 중"
    }
    lesson_state_log {
        bigint session_id PK, FK
        integer version PK "Redis 버전과 동일"
        text screen_mode "MATERIAL CODING"
        boolean control_locked
        bigint material_id FK
        integer material_page
        bigint assignment_id FK
    }
    session_participant {
        bigint session_id PK, FK
        bigint user_id PK, FK
        timestamptz last_seen_at
        integer active_seconds
    }
    activity_event_summary {
        bigint session_id PK, FK
        bigint user_id PK, FK
        timestamptz window_start PK "월 파티션"
        text current_stage
        integer max_insert_chars
        smallint paste_count
    }
    alert {
        bigint id PK
        bigint session_id FK
        bigint user_id FK
        text alert_type
        timestamptz reviewed_at
    }
    material {
        bigint id PK
        bigint subject_id FK
        text storage_key UK
        integer page_count
        timestamptz deleted_at
    }
    section {
        bigint id PK
    }
    subject {
        bigint id PK
    }
    assignment {
        bigint id PK
    }
```

### 코드 · 제출

```mermaid
erDiagram
    app_user ||--o{ code_document : "작성"
    problem_version ||--o{ code_document : "문제별 1개"
    code_document ||--o{ code_snapshot : "과정 기록"
    app_user ||--o{ code_run : "실행"
    problem_activity ||--o{ activity_response : "예측 조사 응답"
    app_user ||--o{ submission : "제출"
    problem_version ||--o{ submission : "채점 대상"
    assignment |o--o{ submission : "과제"
    submission ||--|{ submission_result : "케이스별 결과"
    test_case ||--o{ submission_result : "채점 기준"
    programming_language ||--o{ code_document : "언어"
    programming_language ||--o{ code_run : "언어"
    programming_language ||--o{ submission : "언어"

    code_document {
        bigint id PK
        bigint user_id FK
        bigint problem_version_id FK
        text language FK
        bytea yjs_state
        text plain_text
    }
    code_snapshot {
        bigint id PK
        bigint document_id FK
        timestamptz taken_at
        integer teacher_char_count
    }
    code_run {
        bigint id PK
        bigint user_id FK
        bigint problem_version_id FK
        text language FK
        text engine "BROWSER SERVER"
        text run_mode "RUN TRACE"
        text outcome
        text error_type
        text executor_ref UK "서버 실행만"
    }
    activity_response {
        bigint id PK
        bigint activity_id FK
        bigint user_id FK
        jsonb answers
        boolean is_correct
    }
    submission {
        bigint id PK
        bigint user_id FK
        bigint problem_version_id FK
        bigint assignment_id FK
        text language FK
        uuid idempotency_key
        text status
        numeric teacher_edit_ratio
        integer lock_version
    }
    submission_result {
        bigint submission_id PK, FK
        bigint test_case_id PK, FK
        text executor_ref UK
        text status
    }
    programming_language {
        text code PK
    }
    app_user {
        bigint id PK
    }
    problem_version {
        bigint id PK
    }
    problem_activity {
        bigint id PK
    }
    assignment {
        bigint id PK
    }
    test_case {
        bigint id PK
    }
```

### 커뮤니티 · 뱃지

```mermaid
erDiagram
    submission ||--o{ curation : "우수 코드 잦은 오답"
    section ||--o{ question : "질문"
    question ||--o{ question_reply : "답변"
    question ||--o{ question_reaction : "공감"
    question ||--o{ question_problem : "관련 문제"
    problem ||--o{ question_problem : "연결"
    badge ||--o{ user_badge : "획득"
    app_user ||--o{ user_badge : "보유"

    curation {
        bigint id PK
        bigint submission_id FK
        text kind "EXEMPLARY COMMON_MISTAKE"
        text selected_by_scope
        text visibility "SECTION TEACHER SCHOOL PUBLIC"
        text reason
    }
    question {
        bigint id PK
        bigint section_id FK
        bigint author_id FK
        boolean is_anonymous
        text status
    }
    question_reply {
        bigint id PK
        bigint question_id FK
        boolean is_accepted
    }
    question_reaction {
        bigint question_id PK, FK
        bigint user_id PK, FK
    }
    question_problem {
        bigint question_id PK, FK
        bigint problem_id PK, FK
    }
    badge {
        bigint id PK
        text code UK
        jsonb criteria
    }
    user_badge {
        bigint user_id PK, FK
        bigint badge_id PK, FK
        smallint level
    }
    submission {
        bigint id PK
    }
    section {
        bigint id PK
    }
    problem {
        bigint id PK
    }
    app_user {
        bigint id PK
    }
```

### AI 피드백 · 인증 · 감사

```mermaid
erDiagram
    section ||--o{ ai_feedback_rule : "분반 기본 규칙"
    assignment |o--o{ ai_feedback_rule : "과제별 규칙"
    ai_feedback_rule |o--o{ ai_feedback : "적용 규칙"
    submission |o--o{ ai_feedback : "대상 제출"
    app_user ||--o{ ai_feedback : "받은 피드백"
    app_user ||--o{ login_history : "로그인"
    app_user ||--o{ audit_log : "조치자"

    ai_feedback_rule {
        bigint id PK
        bigint section_id FK
        bigint assignment_id FK
        text natural_language "교사 원문"
        jsonb compiled_rule "확인된 규칙"
        boolean is_active
    }
    ai_feedback {
        bigint id PK
        bigint user_id FK
        bigint submission_id FK
        bigint rule_id FK
        text feedback_level
        boolean helpful
    }
    login_history {
        bigint id PK
        bigint user_id FK
        text client_type "WEB TABLET_APP"
        text result
    }
    audit_log {
        bigint id PK
        bigint actor_id FK
        bigint target_user_id FK
        text action
        jsonb detail
    }
    section {
        bigint id PK
    }
    assignment {
        bigint id PK
    }
    submission {
        bigint id PK
    }
    app_user {
        bigint id PK
    }
```

## 테이블 명세 요약

1단계에 필요한 테이블은 21개이고, 2단계에서 15개, 3단계에서 3개를 더합니다. 처음 DDL은 전체를 `V1` 파일 하나에 담았습니다. `V2`는 11/11 변경(위 머리말)에 썼고 V1은 이미 적용되어 고치지 않으므로, 단계별로 나눠 배포하는 대신 V1 전체를 배포합니다.

| 도메인 | 테이블 | 역할 | 단계 |
| --- | --- | --- | --- |
| 조직·사용자 | `school` | 학교 | 1 |
| 조직·사용자 | `app_user` | 계정. 로그인 ID, 계정 유형, 익명 별명. 실명 없음 | 1 |
| 조직·사용자 | `pii.user_identity` | 실명, 교사 이메일 | 1 |
| 조직·사용자 | `pii.consent_record` | 개인정보·보호자·코드 공개·연구 활용 동의 이력 | 1 |
| 조직·사용자 | `academic_record` | 학년도별 학년·반·번호 | 1 |
| 조직·사용자 | `subject` | 과목(학교 > 과목 > 분반) | 1 |
| 조직·사용자 | `section` | 분반과 분반 설정(붙여넣기 차단, 감지 임계값) | 1 |
| 조직·사용자 | `section_member` | 분반 구성원과 역할(담당 교사·조교·학생) | 1 |
| 문제·PRIMM | `programming_language` | 지원 언어 목록. 서버 실행 엔진·런타임, 컴파일·실행 명령, 브라우저 실행 엔진, 양쪽 버전, 제한 시간 배율, 채점 래퍼. 행은 반복 마이그레이션 `R__programming_languages.sql`이 관리 | 1 |
| 문제·PRIMM | `problem` | 문제와 소유 범위(템플릿·학교·교사), 복제 원본 | 1 |
| 문제·PRIMM | `problem_version` | 지문, 함수 시그니처, 언어별 템플릿 코드, 허용 언어, 제한 시간·메모리 | 1 |
| 문제·PRIMM | `problem_activity` | PRIMM 단계별 활동(예측 퀴즈, 조사 지점, 수정·제작 과제) | 1 |
| 문제·PRIMM | `test_case` | 공개 예제와 숨김 테스트케이스 | 1 |
| 문제·PRIMM | `execution_trace` | 조사 단계용 사전 생성 추적 기록(언어·입력별) | 3 |
| 문제·PRIMM | `reference_solution` | 언어별 모범 답안과 테스트케이스 검증 시각 | 1 |
| 수업 운영 | `assignment` | 분반별 과제 배정, 진도 순서, 게시판 공개 기준 | 1 |
| 수업 운영 | `material` | PDF 수업 자료(과목 단위로 공유). 수업에서 보여 준 자료를 지우면 `deleted_at`만 채우는 숨김 삭제(V9, 11/29), `page_count`는 11/29 부터 새 자료는 NULL | 2 |
| 수업 운영 | `lesson_session` | 수업 차시. 분반당 진행 중인 차시 1개 | 2 |
| 수업 운영 | `lesson_state_log` | 화면 모드·잠금·페이지·배정 과제 변경 이력 | 2 |
| 수업 운영 | `session_participant` | 차시별 접속 여부와 참여 시간 | 2 |
| 수업 운영 | `activity_event_summary` | 10초 단위 활동 요약(키 입력, 대량 삽입, 붙여넣기, 화면 이탈). 월 파티션 | 2 |
| 수업 운영 | `alert` | 교사 대시보드의 확인 필요 신호와 검토 기록 | 2 |
| 코드·제출 | `code_document` | 학생별 동시 편집 문서(Yjs 상태) | 2 |
| 코드·제출 | `code_snapshot` | 작성 과정 스냅샷, 교사·학생 입력 글자 수 | 2 |
| 코드·제출 | `code_run` | 실행 기록(브라우저·서버), 줄 단위 추적 여부, 오류 유형 | 1 |
| 코드·제출 | `activity_response` | 예측 퀴즈·조사 질문 응답 | 1 |
| 코드·제출 | `submission` | 채점 제출. 학생당 대기 1건, 중복 전송 방지 키 | 1 |
| 코드·제출 | `submission_result` | 테스트케이스별 결과, 실행 엔진 작업 ID | 1 |
| 커뮤니티 | `curation` | 우수 코드·잦은 오답 선정, 이유, 공개 범위 | 2 |
| 커뮤니티 | `question` | 분반 질문(학생에게는 익명 가능) | 2 |
| 커뮤니티 | `question_problem` | 질문과 문제의 다대다 연결 | 2 |
| 커뮤니티 | `question_reaction` | 질문 공감(사용자당 1회) | 2 |
| 커뮤니티 | `question_reply` | 답변과 채택 여부 | 2 |
| 커뮤니티 | `badge` | 뱃지 정의와 획득 조건 | 2 |
| 커뮤니티 | `user_badge` | 사용자별 뱃지와 등급 | 2 |
| AI 피드백 | `ai_feedback_rule` | 교사 자연어 원문과 확인된 규칙(분반 기본·과제별) | 3 |
| AI 피드백 | `ai_feedback` | 제공한 피드백, 모델, 토큰 수, 학생 평가 | 3 |
| 인증·감사 | `login_history` | 로그인 결과(동시 세션 경고 포함) | 1 |
| 인증·감사 | `audit_log` | 비밀번호 재설정, 세션 해제, 실명 조회, 편집 잠금 등 조치 이력 | 1 |

## DDL 설계 결정과 검증

DDL(`V1__init_schema.sql`)은 PostgreSQL 18.6(PGlite)에서 전체 실행과 제약 조건 검사 41건을 모두 통과했습니다. 대상 버전은 PostgreSQL 16 이상입니다(`UNIQUE NULLS NOT DISTINCT`는 15부터 지원).

| 결정 | 이유 |
| --- | --- |
| 기본 키는 `bigint GENERATED BY DEFAULT AS IDENTITY` | JPA `GenerationType.IDENTITY`와 그대로 맞음 |
| 상태값은 PostgreSQL ENUM 대신 `text` + `CHECK` | 값을 추가할 때 타입 변경이 필요 없고, JPA `@Enumerated(STRING)`과 일치 |
| 부분 고유 인덱스 4개 | 담당 교사 1명, 진행 중 차시 1개, 학생당 대기 제출 1건, 활성 AI 규칙 1개를 동시 요청에서도 DB가 보장 |
| 멱등 키와 낙관적 락 | 중복 클릭은 `(user_id, idempotency_key)` 고유 제약, 채점 결과 갱신 충돌은 `lock_version`(JPA `@Version`)으로 처리 |
| `executor_ref` 고유 제약 | 실행 엔진의 결과가 두 번 도착해도 한 번만 반영 |
| 문제 버전 분리 | 공개 후 수정은 새 버전으로 만들어 과거 제출의 채점 기준을 보존 |
| 언어 목록 테이블과 외래 키 | 언어 코드 오타를 DB가 거부하고, 실행 엔진·런타임, 컴파일·실행 명령, 브라우저·서버 버전, 제한 시간 배율, 채점 래퍼를 한곳에서 관리 |
| 언어 행은 반복 마이그레이션 | Python·Java·Kotlin 행을 Flyway 반복 마이그레이션 `R__programming_languages.sql`로 채움. 명령의 경로와 버전은 go-judge 엔진 이미지에 맞추고, 파일을 고치면 다시 적용되어 있는 행을 갱신. 언어 추가·버전 변경·비활성화는 이 파일만 고치고 행은 지우지 않고 `is_enabled = false`로 뺌(OPS-05, ADR-001) |
| 줄 단위 추적은 브라우저 실행에서만 | `code_run`의 CHECK로 서버 실행에 TRACE 모드를 막아, 서버에 대화형 디버깅 세션을 두지 않음 |
| 긴 제약에는 이름을 직접 지정 | PostgreSQL은 63자를 넘는 식별자를 잘라 냄. 검증 중 자동 생성된 고유 제약 이름이 실제로 잘려, 제약 이름으로 오류를 구분하는 코드가 어긋날 수 있었음 |
| JSONB 반정형 컬럼 | PRIMM 활동 내용, 예측 응답, 추적 기록, 언어별 타입 대응, 확인된 AI 규칙, 분반 설정. 별도 NoSQL 없이 처리 |
| `pii` 스키마 분리 | `REVOKE ALL ON SCHEMA pii FROM PUBLIC`. 운영 환경에서는 실명 조회 전용 계정에만 권한 부여 |
| `activity_event_summary` 월 파티션 | 가장 빠르게 커지는 테이블. 오래된 달은 파티션 단위로 분리·삭제. 다음 달 파티션은 스케줄 작업이 미리 생성 |
| 모든 테이블에 `COMMENT ON` | ERD 도구와 DB 문서 생성기가 설명을 그대로 사용 |

| 검사 | 결과 |
| --- | --- |
| 전체 DDL 실행 | 통과. 테이블 39개, 파티션 3개, 인덱스 91개 |
| 브라우저 엔진은 있는데 버전이 없는 언어 | 거부(`programming_language_browser_pair`) |
| 서버 전용 언어에 실시간 추적 지정 | 거부 |
| 제한 시간 배율이 1.0\~5.0 밖 | 거부 |
| 같은 엔진·런타임·버전 중복 등록 | 거부(`programming_language_runtime_key`). 다른 엔진(PISTON)으로 등록하는 것은 허용, Judge0는 거부(`programming_language_server_engine_check`) |
| 컴파일 명령은 있는데 컴파일 결과 파일 이름이 없는 언어 | 거부(`programming_language_compile_pair`) |
| 빈 DB에 언어 목록 반복 마이그레이션을 두 번 적용 | 통과. 활성 언어는 Java·Kotlin·Python |
| 목록에 없는 언어로 제출 | 거부(외래 키). Kotlin 제출은 허용 |
| 같은 분반에 두 번째 담당 교사 | 거부(`section_member_one_teacher`), 조교 추가는 허용 |
| 학교 없는 교사 계정 | 거부(`app_user_school_required`) |
| 학기가 NULL인 같은 과목 중복 | 거부(`NULLS NOT DISTINCT`) |
| 템플릿 문제에 소유 교사 지정 | 거부(`problem_owner_matches_scope`) |
| 함수 시그니처 없는 FUNCTION 문제 버전 | 거부(`problem_version_signature_required`) |
| 같은 분반에 진행 중 차시 2개 | 거부. 이전 차시 종료 후 새 차시는 허용 |
| 같은 학생의 대기 제출 2건 | 거부. 다른 학생의 동시 대기, 채점 완료 후 재제출은 허용 |
| 같은 멱등 키 재전송 | 거부 |
| 같은 실행 엔진 결과 중복 수신 | 거부 |
| Python 브라우저 추적, Kotlin 서버 실행의 컴파일 오류 기록 | 허용 |
| 서버 실행에 줄 단위 추적 요청 | 거부(`code_run_trace_in_browser`) |
| 브라우저 실행에 엔진 작업 ID | 거부 |
| 같은 활동·언어·입력의 추적 기록 중복 | 거부. 다른 입력은 허용 |
| 2026년 11월과 2027년 3월 이벤트 | 각각 11월 파티션과 기본 파티션으로 저장 |
| 활성 분반 기본 AI 규칙 2개 | 거부. 기본 규칙 1개와 과제별 규칙 1개는 허용 |
| 검토자 없이 검토 완료된 알림 | 거부(`alert_review_pair`) |
| 같은 질문에 중복 공감 | 거부 |

검증 중 실제로 부딪힌 주의점이 하나 있습니다. 시드 데이터에 `id`를 직접 넣으면 identity 시퀀스가 증가하지 않아, 이후 일반 `INSERT`가 기본 키 충돌로 실패합니다. 시드에서는 `id`를 생략하거나, 넣은 뒤 `setval`로 시퀀스를 맞추십시오. 같은 검사는 `schema_check.mjs`로 다시 실행할 수 있습니다.
