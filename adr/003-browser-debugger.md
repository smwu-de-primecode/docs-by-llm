# ADR-003 브라우저 디버거: Pyodide 추적 후 재생

- 상태: 결정 (2026-11-02, 11/29 지원 iPadOS 26 이상 - 사용자 결정)
- 관련 요구사항: PRIMM-04, PRIMM-05, JUDGE-07, SEC-10 (대안으로 남기는 것: PRIMM-06)
- 근거 자료: `web/docs/spike-s3.md`(스파이크 S3), `web/scripts/trace-compare/`(CPython·Pyodide 비교 스크립트와 예제 19개)

## 배경

조사 단계 디버거(PRIMM-04)는 중단점, 다음 줄 실행, 다음 중단점까지 계속, 변수 보기, 이전 단계로 되돌리기를 지원합니다. 4주 범위는 Python이고, 브라우저에서 실행 기록을 만들어 재생하며 기록 단계 수에 상한을 둡니다. 교사가 정한 조사 지점("4번 줄 세 번째 실행")에 닿으면 질문을 보여 줍니다(PRIMM-05). 수용 기준은 반복문 코드의 단계별 변수 값이 실제 실행과 같고, 무한 루프가 상한에서 멈추는 것입니다.

조사 단계에서 학생이 살펴보는 코드는 교사가 준 템플릿 코드입니다. Python 실행은 브라우저의 Pyodide(Web Worker)에서 하고(JUDGE-07), 브라우저 실행 결과는 채점에 쓰지 않습니다(JUDGE-09). COOP·COEP를 켜므로(SEC-10) 다른 출처의 CDN에서 Pyodide를 받을 수 없습니다.

plan.md의 S3 계획은 "Pyodide Worker + `sys.settrace`, 단계 상한, Worker 종료로 시간 초과 처리"였습니다.

## 검토한 선택지

| 선택지 | 판단 |
| --- | --- |
| 브라우저 Worker에서 한 번 끝까지 추적한 뒤 재생, 추적기 `sys.monitoring`(PEP 669) | 예제 19개의 추적 결과가 CPython과 글자 그대로 같음. 모든 예외를 잡는 무한 반복도 단계 상한에서 멈춤. 채택 |
| 같은 방식, 추적기 `sys.settrace`(계획안) | 추적 함수가 예외를 던지면 추적이 꺼짐. 단계 상한 예외가 학생 코드의 `except:`(모든 예외 잡기)에 잡히면 그 뒤로 추적 없이 계속 돌아, 상한이 아니라 시간 초과로만 멈추고 기록도 잃음. 맥 CPython 3.14.5에서 상한이 `try` 안의 줄에 걸리면 프로그램이 추적 없이 끝까지 도는 것을 확인(일회성). 제외 |
| 문제 공개 때 서버에서 만든 `execution_trace` 재생(plan.md S3 대안) | 브라우저 추적이 S3를 통과해 Python에는 쓰지 않음. PRIMM-06(Python 외 언어, 4주 제외)을 위한 데이터 구조로만 둠 |

## 결정

Python 조사 단계(PRIMM-04·05)는 **브라우저에서 한 번 끝까지 추적하고, 화면은 그 기록을 재생**합니다.

- 학생 브라우저의 Web Worker에서 **Pyodide 314.0.7**(Python 3.14.2, 서버 채점 엔진과 같은 Python 버전)로 템플릿 코드를 끝까지 추적해 전체 기록을 만듭니다. 다음 줄, 이전 단계, 중단점까지 계속, 조사 지점은 모두 기록 안의 위치 이동이라 다시 실행하지 않습니다.
- **추적기는 `sys.monitoring`(PEP 669)이고, 계획의 `sys.settrace`는 쓰지 않습니다.** `sys.settrace`는 추적 함수가 예외를 던지면 추적이 꺼지므로, 학생 코드가 모든 예외를 잡으면 단계 상한이 풀립니다. `sys.monitoring` 콜백은 예외를 던져도 계속 불리므로 다음 줄에서 다시 멈춥니다. 모든 예외를 잡는 무한 반복(예제 14)이 CPython·Pyodide 모두 `STEP_LIMIT`으로 끝났습니다.
- **단계:** `line`은 그 줄을 실행하기 직전 상태(Python Tutor와 같음), `return`은 함수가 값을 돌려줄 때입니다. 맨 바깥(`<module>`)의 `return`은 프로그램이 끝난 상태입니다. 조사 지점 "n번 줄 k번째 실행"은 `line` 단계만 셉니다.
- **기록:** 전역 변수와 현재 함수의 지역 변수를 그 순간의 문자열로 기록합니다(`reprlib`로 줄임, 한 값 100자, 메모리 주소 ` at 0x…` 지움). 출력은 단계마다 그때까지의 길이(`outputLength`)만 두고 전체 출력은 한 번만 보냅니다. 표준 입력은 INVESTIGATE `input` 문자열입니다.
- **상한:**

  | 상한 | 값 | 넘으면 |
  | --- | --- | --- |
  | 단계 수 | 10,000 | `STEP_LIMIT` |
  | 기록한 변수 값 글자 수 합 | 2,000,000 | `STEP_LIMIT` |
  | 출력 | 65,536자(서버 엔진 stdout 64 KiB와 같은 수준) | `RUNTIME_ERROR` + `errorType = OutputLimitExceeded` |
  | 시간 | 5초 | `Worker.terminate()` → `TIMEOUT`. 다음 실행은 새 Worker(다시 준비 약 1.1초) |

- **결과 종류:** `OK`, `COMPILE_ERROR`(`SyntaxError`·`IndentationError`), `RUNTIME_ERROR`, `STEP_LIMIT`, `TIMEOUT`입니다. DB `code_run.outcome` CHECK와 [api/execution.md](../api/execution.md)의 `browser-runs` 규칙(`STEP_LIMIT`은 `TRACE`에서만)에 그대로 맞습니다. `exit()`는 정상 종료로 봅니다.
- **배포:** Pyodide는 npm 패키지를 정확한 버전으로 고정하고 같은 출처 `/pyodide/`에서 제공합니다(개발 서버는 `node_modules/pyodide`에서 바로, 빌드는 `dist/pyodide/`로 복사). 외부 CDN을 쓰지 않습니다(SEC-10).
- **같은 추적기로 검사:** 브라우저와 CPython이 같은 `tracer.py`를 씁니다. 추적기를 바꾸면 `node scripts/trace-compare/compare.mjs`로 다시 비교합니다.
- **대안 보존:** 기록 형식(`line`·`event`·`func`·`globals`·`locals`·`returnValue`·`outputLength`)을 `execution_trace.trace`의 형식 후보로 둡니다. 그러면 나중에 서버 추적기(PRIMM-06)도 같은 재생 화면을 쓸 수 있습니다.
- iPad Safari에서 첫 준비 시간과 상한 시간이 허용 범위인지 11/12에 확인하는 것이 조건입니다. 넘으면 시간 상한이나 기록 상한을 조정합니다.
- **지원 iPadOS 는 26 이상입니다(11/29 사용자 결정, requirements NFR-07·JUDGE-06).** 11/12 시뮬레이터에서 iOS 18.2 Safari 는 Pyodide 314.0.7 준비가 실패했고 iOS 27.0 은 동작했습니다(아래 '남은 결정'). 브라우저 준비가 실패하면 서버 실행으로 돌리거나 이전 Pyodide 로 고정하는 대안은 쓰지 않습니다.

## 근거

| 기준(plan.md S3) | 결과 | 판정 |
| --- | --- | --- |
| 반복문 코드에서 단계별 변수 값이 실제 실행과 일치 | 예제 19개 모두 CPython과 Pyodide의 추적 결과 JSON이 글자 그대로 같음. 끝나는 예제 15개는 추적 없이 실행한 출력과도 같음 | 통과 |
| 무한 루프가 상한에서 멈춤 | `while True`는 1만 단계에서 `STEP_LIMIT`, 모든 예외를 잡는 무한 반복도 같음, 무한 출력은 출력 상한에서 멈춤 | 통과 |
| (11/4 확인 항목) Worker 종료로 시간 초과 처리 | 단계를 거의 쓰지 않는 C 수준 연산이 5초에 `terminate()`로 끝나고, 새 Worker·Pyodide를 약 1.1초에 다시 준비해 다음 실행이 정상 동작 | 통과 |

- 비교 환경은 CPython 3.14.5(맥 Homebrew)와 Pyodide 314.0.7(Python 3.14.2)입니다. 패치 버전이 달라도 차이가 없었습니다.
- 예제는 반복문·조건문, 함수 호출·반환, 재귀, 리스트 변경과 같은 리스트를 가리키는 두 이름, 표준 입력, 사전·문자열, 컴프리헨션·제너레이터·lambda, 클래스, 오류, 상한, 크기 측정을 다룹니다.

| 경우 | 브라우저(Chromium, 확인 화면) |
| --- | --- |
| 무한 반복 `while True: x += 1` | `STEP_LIMIT`, 10,000단계, Worker 58.5 ms, 전체 63.8 ms |
| 모든 예외를 잡는 무한 반복 | `STEP_LIMIT`, 10,000단계, Worker 53.2 ms |
| 무한 출력 | `RUNTIME_ERROR`/`OutputLimitExceeded`, Worker 2.3 ms |
| 변수가 많은 무한 반복 | `STEP_LIMIT`(기록 크기), 2,480단계, Worker 536.4 ms, 전체 544.5 ms |
| 단계를 거의 쓰지 않는 C 수준 연산 `sum(range(10**10))` | 5,001.7 ms에 `terminate()` → `TIMEOUT`, 다시 준비 1,081 ms, 그다음 예제 01 정상(18단계, 5.6 ms) |

| 시간(브라우저, 일회성) | 값 |
| --- | --- |
| 첫 준비(Worker 생성 → Pyodide·tracer 준비 끝) | 1,134 ms |
| 시간 초과 뒤 다시 준비 | 1,081 ms |
| 짧은 예제 추적(18단계) | Worker 1.4~3.9 ms, 전체 5.6~8.3 ms |
| 6,004단계·리스트 | Worker 148.1 ms, 전체 152.8 ms |

- 브라우저 수치는 로컬 개발 서버(COOP `same-origin`, COEP `require-corp`, `crossOriginIsolated === true`)에서 확인 화면 `/dev/debugger-spike`를 별도 탭에 띄워 한 번 잰 값입니다.
- 받는 파일은 같은 출처 `/pyodide/` 5개뿐이고 외부 요청은 0건이었습니다(일회성 확인).
- web의 `npm run lint`, `npm test`(Vitest 47개, 그중 디버거 10개), `npm run build`가 통과합니다.

## 대가와 대응

| 대가 | 대응 |
| --- | --- |
| 학생마다 Pyodide 파일 약 6.3 MB(gzip, 원본 13.5 MB)를 받음. 30명이면 약 190 MB | plan.md 위험 대응대로 서비스 워커로 미리 받기, 수업 전 접속 안내. 운영 Nginx에 `application/wasm` 형식과 긴 캐시를 두고, 긴 캐시를 쓰면 경로에 버전을 넣음 |
| 시간 초과는 Worker를 통째로 버리므로 그때까지의 단계 기록이 없음(`steps: []`) | 단계·기록 상한에 걸리는 코드는 기록이 남음. 필요하면 Worker가 단계를 묶음으로 미리 보내게 바꿈 |
| 학생 코드가 `sys.monitoring.set_events`를 직접 부르면 단계 상한이 꺼짐. `builtins`를 바꾸면 같은 Worker의 다음 실행까지 영향이 남음 | 시간 상한(5초)이 마지막 안전장치. 브라우저 결과는 채점에 쓰지 않으므로(JUDGE-09) 안전 문제는 아님. 이상하면 Worker를 다시 만듦 |
| Worker 안 학생 코드가 Pyodide `js` 모듈의 `fetch`로 학생 쿠키를 실은 같은 출처 GET을 보낼 수 있음 | 학생 자신의 권한. Worker에는 `document.cookie`가 없어 CSRF 헤더를 만들 수 없으므로 상태를 바꾸는 요청은 막힘 |
| 추적 중에는 추적기 함수가 호출 깊이를 함께 써서, 추적 없는 실행(CPython 998단계 깊이)보다 몇 단계 일찍 `RecursionError` | 오류 종류·줄·출력은 같음 |
| 실행(`PythonRunner`)과 추적(`TraceRunner`)이 Worker·Pyodide를 따로 띄워, 한 화면에서 둘 다 쓰면 두 번째 준비(약 1.1~1.6초)와 Pyodide 인스턴스 메모리가 한 번 더 듦(구현에서 정함 11/10) | 받는 파일은 같은 출처 `/pyodide/`라 브라우저 캐시를 타서 두 배가 되지 않음. `runner.py`와 `tracer.py`는 출력 상한·학생 줄 찾기·함수 호출 코드가 같으므로 한쪽을 고치면 다른 쪽도 함께 고침. 메모리가 문제면 `tracer.py`에 추적 끄기 인자를 두고 하나로 합침 |
| 변수가 많고 긴 코드는 기록이 커짐(상한 추가 전 1만 단계 결과 13.8 MB, Node 추적 2.3~4.3초, 일회성) | 기록 크기 상한 2,000,000자로 2,480단계에서 멈춤(3.4 MB, 약 0.5~0.7초) |

아직 확인하지 않은 것입니다.

- iPad Safari·Firefox. Chromium에서만 확인했습니다. iPad Safari는 11/12 시뮬레이터 확인 때 함께 봅니다.
- 메모리. `performance.measureUserAgentSpecificMemory`를 쓸 수 없어, 결과 JSON 3.4 MB가 화면 스레드 객체로 몇 배가 되는지 보지 않았습니다.
- 운영 빌드에서 추적 화면을 끝까지 실행하는 것. `npm run build`가 `dist/pyodide/`에 파일 5개를 복사하는 것까지 확인했습니다. 빌드 결과에는 부르지 않는 `trace.worker-*.js`(6.6 KB)가 남고, 2주차에 실제 화면이 쓰면 해소됩니다.
- CPython 3.14.2와의 비교. 비교는 3.14.5로 했습니다.
- 브라우저 창이 가려진 동안(백그라운드)에는 같은 준비가 15초 걸렸습니다(일회성 관찰). 학생이 다른 탭을 보고 있을 때 미리 준비하면 늦어질 수 있습니다.

## 영향

- requirements.md: 기술 결정 요약에 디버거 행
- design.md: 조사 단계 디버거 절(Python은 브라우저 추적 후 재생, 서버 사전 생성은 Python 외 언어)
- plan.md: S3 결과
- web(2주차 PRIMM-04, 11/12): `src/debugger/`의 `TraceRunner`와 `trace.ts` 함수(`findHitStep`, `nextBreakpointStep`, `outputAt`)를 그대로 씀. 시간 초과 뒤 다시 준비를 `TraceRunner` 안으로 옮김. JUDGE-07(11/10) 일반 실행은 구현에서 따로 둠: `src/run/run.worker.ts` + `runner.py`(`PythonRunner`). 실행과 추적이 Worker·Pyodide를 하나씩 띄움(대가는 위 표). `web/docs/spike-s3.md` 9절 3번('같은 Worker')은 스파이크 때 계획이고 구현은 이 줄을 따름
- db-artifacts: 바꿀 것 없음. 결과 종류가 `code_run.outcome` 값과 같고, `execution_trace`는 PRIMM-06용으로 그대로 둠

## 남은 결정

- **FUNCTION 문제의 함수 호출 래퍼.** 이번 스파이크는 표준 입력(STDIO)만 확인했습니다. 구현에서 정함(11/12): 래퍼 코드를 붙이지 않고 `tracer.py`가 학생 코드를 실행한 뒤 인자 JSON 배열로 함수를 직접 불러 그 안까지 추적합니다(브라우저 실행 `runner.py`와 같은 호출). 줄 번호는 학생 코드 그대로이고, 함수를 부르기 전의 맨 바깥 끝 단계는 기록하지 않으며(프로그램 끝은 함수 반환), 반환값은 공백 없는 JSON(`returnValue`)입니다. 비교 예제 20(함수형)도 CPython·Pyodide 결과가 같습니다. web이 래퍼를 가지는 방식 자체도 11/29 사용자 결정으로 그대로 정했습니다(결정됨(11/29)).
- **안내 문구(JUDGE-13 사전).** 구현에서 정함(11/12): `STEP_LIMIT`은 나누지 않고 "너무 오래 돌아서 앞부분만 기록했어요 - 10,000단계(또는 기록할 수 있는 변수 크기)까지"로 그 앞 단계를 따라가게 하고, `TIMEOUT`은 "따라갈 기록을 만들지 못했어요 - 5초 안에 끝나지 않았어요", `OutputLimitExceeded`는 실행 결과와 같은 오류 풀이 카드(사전에 없으면 원문)입니다.
- **시간 상한 5초.** iPad Safari(11/12) 결과로 맞는지 다시 봅니다. 11/12 Chromium(개발 서버) 다시 잼: 준비 1,150 ms, 함수형 17단계 2 ms, 무한 반복 1만 단계 54 ms. 같은 날 iPad 시뮬레이터 Safari(개발 화면 `/dev/debugger-spike`, 일회성): iOS 27.0(iPad Pro 11-inch M5)은 첫 준비 1,580 ms, 예제 01 18단계 Worker 49.3 ms·전체 212.5 ms로 동작합니다. **iOS 18.2(iPad Air 11-inch M2)는 Pyodide 준비가 실패합니다**(`RuntimeError: Out of bounds memory access`, 다시 불러오면 `call_indirect to a null table entry`, 둘 다 `_PyRun_SimpleString`). 브라우저 실행(JUDGE-07)도 같은 Pyodide라 iPadOS 18에서는 Python 브라우저 실행·조사 추적이 모두 안 됩니다. 대응은 11/29 사용자 결정으로 '지원 iPadOS 를 26 이상으로'(문서만, 위 '결정')입니다. 실기기로는 확인하지 않았습니다. 시뮬레이터 화면 갱신이 늦어 무한 반복의 상한 시간은 iPad에서 재지 못했습니다.
