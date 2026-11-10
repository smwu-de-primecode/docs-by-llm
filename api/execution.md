# 실행·제출·채점 API

2026-11-02 작성 · 공통 규칙은 [README](README.md)를 따릅니다.

| 항목 | 내용 |
| --- | --- |
| 요구사항 | JUDGE-07·09·11~15 (함께 보는 것: PRIMM-03·07, DASH-02의 제출 조회, SEC-08·13) |
| server 패키지 | `execution` |
| 테이블 | 쓰기 `code_run`, `submission`, `submission_result` / 읽기(다른 패키지 서비스로) `programming_language`, `problem_version`, `test_case`, `reference_solution`, `assignment`, `section_member`, `lesson_session` |
| Redis | `exec:*` ('대기열과 순번'), 빈도 제한 `rate:run:{userId}`·`rate:submit:{userId}`(README '빈도 제한') |
| 주차 | 2주 (내 제출 목록·분반 제출 목록은 3주 11/20, DASH-02와 함께) |

## 개요

- **실행**은 결과를 보려고 돌리는 것이고 채점하지 않습니다. 브라우저 실행 엔진이 있는 언어(4주는 Python, Pyodide)는 브라우저에서 돌리고 결과를 기록만 합니다. 그 밖의 언어(Kotlin·Java)는 서버 실행 대기열에 넣어 202로 접수하고, 순번·결과를 STOMP로 알린 뒤 GET으로 돌려줍니다(JUDGE-07).
- **제출**은 언어와 관계없이 서버 실행 엔진이 숨김 테스트케이스까지 채점합니다(JUDGE-09). 202로 접수하고, 멱등 키로 중복을 막고, 학생당 대기 제출은 1건입니다(서버 실행과 합쳐 처리 중 1건, 아래 제한 표).
- 대기열은 Redis 정렬 집합 2개(실행·채점)이고 실행을 먼저 꺼냅니다. 실행 엔진(judgement) 호출은 server 내부에서만 하며 공개 API가 없습니다.
- 실행과 제출은 학생의 과제 화면에서 일어나므로 과제 아래 경로로 받고, 범위 검사(분반 학생·공개일·문제 버전·허용 언어)를 과제 하나로 끝냅니다.
- 실행 기록·제출 접수·채점 완료 때 서버 내부 이벤트를 냅니다. 대시보드(반복 제출 신호, 활동 집계), 학습(진행률, 맞춤 진로), 게시판(뱃지)은 이 이벤트를 받고, 시도 수·최근 결과·제출은 조회 서비스로 읽습니다.

## 엔드포인트 요약

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/assignments/{assignmentId}/browser-runs` | 브라우저 실행 결과 기록(채점 아님) | 분반 학생 | JUDGE-07·09, PRIMM-03 | 구현됨 |
| POST | `/api/assignments/{assignmentId}/server-runs` | 서버 실행 접수(202) | 분반 학생 | JUDGE-07·11·12 | 구현됨 |
| GET | `/api/server-runs/{serverRunId}` | 서버 실행 상태·순번·결과 | 본인 | JUDGE-07·11·13 | 구현됨 |
| POST | `/api/assignments/{assignmentId}/submissions` | 제출 접수(202, 같은 멱등 키면 200) | 분반 학생 | JUDGE-09·11·12·15, PRIMM-07 | 구현됨 |
| GET | `/api/submissions/{submissionId}` | 제출 상세와 케이스별 결과 | 본인 · `CLASS_RECORD_VIEW` @ 분반 운영 | JUDGE-13·14, DASH-02, SEC-08 | 구현됨 |
| GET | `/api/me/submissions` | 내 제출 목록(과제별, 11/29 문제 버전 거르기) | 본인 | JUDGE-14, PRIMM-07·10 | 구현됨(11/20, 분반 제출 목록과 함께) |
| GET | `/api/sections/{sectionId}/submissions` | 분반 제출 목록(학생별·과제별) | `CLASS_RECORD_VIEW` @ 분반 운영 | DASH-02 | 구현됨(11/20) |

## 엔드포인트 상세

### 공통 접수 조건(실행 기록·서버 실행·제출)

| 순서 | 검사 | 실패하면 |
| --- | --- | --- |
| 1 | 호출자가 과제 분반의 구성원 | 404 `RESOURCE_NOT_FOUND` |
| 2 | 호출자가 분반 학생(`section_member.role = STUDENT`, `left_at IS NULL`). 분반 운영(`TEACHER`·`ASSISTANT`)은 볼 수 있지만 학생 동작이 아니므로 거부하고, 학생만 다음 조건으로 넘어감(README '오류', learning.md와 같음) | 403 `FORBIDDEN` |
| 3 | 과제 공개일이 지남(`opens_at`이 없거나 지금 이전). 학생에게 공개 전 과제는 없는 것과 같음(learning.md와 같은 규칙) | 404 `RESOURCE_NOT_FOUND` |
| 4 | `problemVersionId`가 이 학생이 이 과제에서 풀 수 있는 버전(기본 과제 버전, 또는 배정되고 취소되지 않은 도전·연습 문제 버전. learning `canSolve(userId, assignmentId, problemVersionId)`) | `NONE`이면 404 `RESOURCE_NOT_FOUND`, `CANCELLED`면 409 `PROBLEM_VERSION_NOT_AVAILABLE` |
| 5 | `language`가 문제 버전의 `allowed_languages`에 있고 켜진 언어(`is_enabled`) | 400 `VALIDATION_FAILED`(`language`) |
| 6 | 실행이면 `stage`가 `PREDICT`가 아님(`code_run` CHECK). PREDICT 질문의 `input` 실행은 web이 `stage = RUN`으로 보냄(learning.md) | 400 `VALIDATION_FAILED`(`stage`) |

- **마감일은 접수 조건이 아닙니다(결정됨(11/29) - 마감 뒤 제출은 받고 표시).** 디자인 가정('마감 뒤에도 풀 수 있게')을 따라 마감 뒤 제출도 받고 응답에 `isLate = true`로 표시합니다. 거부로 정하면 409 `ASSIGNMENT_CLOSED`를 추가합니다.
- **차시(`lessonId`)는 server가 채웁니다.** 과제 분반의 진행 중 차시(lesson `findActiveLessonId(sectionId)`), 없으면 null입니다. 클라이언트가 보내지 않으므로 다른 차시로 기록을 조작할 수 없습니다.
- 도전·연습 문제도 경로의 `assignmentId`는 기본 과제입니다(learning.md 묶음 응답이 알려 줌).

**크기·빈도 제한(SEC-13, 수치는 제안값)**

| 대상 | 한도 | 넘으면 | 구현 |
| --- | --- | --- | --- |
| 코드 길이 / 표준 입력 길이 | 50,000자 / 10,000자 | 400 `VALIDATION_FAILED` | 요청 DTO 검증(기존) |
| 대기·실행 중인 서버 실행 | 학생당 1건 | 409 `SERVER_RUN_ALREADY_QUEUED` | `exec:run:pending:{userId}` |
| 대기·채점 중인 제출 | 학생당 1건(JUDGE-11) | 409 `SUBMISSION_ALREADY_PENDING` | 부분 고유 인덱스 `submission_one_pending_per_user` |
| 채점 중인 제출이 있는 학생의 서버 실행 | 제출과 서버 실행을 합쳐 처리 중 1건(JUDGE-11, SEC-13, 11/11) | 409 `SERVER_RUN_BLOCKED_BY_SUBMISSION` | 서버 실행 접수가 자리를 잡은 뒤 `submission` 의 `QUEUED`·`JUDGING` 유무 확인 |
| 서버 실행이 대기·실행 중인 학생의 제출 | 위와 같음 | 409 `SERVER_RUN_ALREADY_QUEUED` | 제출 저장(커밋) 뒤 `exec:run:pending:{userId}` 확인, 있으면 방금 저장한 제출을 지움 |

같은 종류끼리의 제한과 멱등 키 재전송(200)은 그대로이고, 브라우저 실행(Python) 기록은 막지 않습니다. 과제·자유 연습의 네 경로(과제·연습 각각의 서버 실행·제출)에 모두 걸립니다. 한 학생이 느린 제출과 느린 서버 실행을 함께 넣어 서버 전체의 작업자 2개를 붙잡을 수 있던 것을 막으려는 규칙입니다(침해 테스트). 남는 틈은 두 가지입니다. 서버 실행의 자리는 TTL 3분이 지나면 풀려 그 실행은 제출을 막지 못하고, 두 요청이 거의 동시에 오면 둘 다 409를 받을 수 있습니다(둘 다 통과하는 경우는 없음).

| 이름 | 한도 | 창 | 넘을 때 |
| --- | --- | --- | --- |
| `run`(브라우저 기록 + 서버 실행 합산) | 학생당 30회 | 1분 | 429 `RATE_LIMITED` |
| `submit` | 학생당 10회 | 1분 | 429 `RATE_LIMITED` |

### POST `/api/assignments/{assignmentId}/browser-runs`

- 요청 `RecordBrowserRunRequest`(바뀜: `sessionId` 뺌) → 201 `CodeRunResponse`(바뀜: `sessionId` → `lessonId`)
- 규칙
  - 브라우저 실행 엔진이 있는 언어(`programming_language.browser_engine` 있음)만 받습니다. 아니면 400(`language`).
  - `runMode = TRACE`는 `live_trace` 언어만, `outcome = STEP_LIMIT`은 `TRACE`에서만 받습니다. 아니면 400(`runMode`·`outcome`).
  - **기록 전용입니다(JUDGE-09).** `code_run`(engine `BROWSER`, `executor_ref` null)에 한 행을 쓰는 것 말고는 통과·진행률·채점에 아무 영향이 없습니다. 요청에 통과 여부 같은 필드가 없습니다.
  - web은 Pyodide 결과를 먼저 화면에 보인 뒤 이 기록을 보냅니다(JUDGE-07 '서버 요청 없이 결과 표시'). 이 요청이 실패하거나 429여도 화면에 알리지 않고 버립니다.
  - Python `SyntaxError`·`IndentationError`는 `outcome = COMPILE_ERROR`로 보냅니다(서버 채점의 매핑과 같게).
  - 기록 뒤 `CodeRunRecorded` 이벤트를 냅니다.

### POST `/api/assignments/{assignmentId}/server-runs`

- 요청 `CreateServerRunRequest`(바뀜: `sessionId` 뺌) → 202 `ServerRunResponse`(`status = QUEUED`, `ahead`)
- 오류: 409 `SERVER_RUN_ALREADY_QUEUED`, 409 `SERVER_RUN_BLOCKED_BY_SUBMISSION`(채점 중인 제출이 있을 때, 11/11), 429 `RATE_LIMITED`
- 규칙
  - 브라우저 실행 엔진이 없는 언어만 받습니다(4주는 Kotlin·Java). 브라우저 실행 엔진이 있는 언어(Python)면 400(`language`).
  - 학생당 대기·실행 중인 서버 실행은 1건입니다(`SET NX`). 4주 범위의 web은 409를 받으면 server 안내 문구('앞에 누른 실행이 아직 끝나지 않았어요.', 채점 중인 제출 때문이면 '앞에 낸 코드를 채점하고 있어요. 결과가 나오면 다시 실행해 주세요.')만 보이고, 결과는 STOMP 대신 1초마다 `GET /api/server-runs/{id}`로 받습니다(60초 넘으면 다시 실행 안내). 진행 중인 실행 이어 받기는 web의 서버 실행 결과 받기를 STOMP(`SERVER_RUN_UPDATED`)로 바꿀 때 넣습니다. 앞 작업이 끝나면(또는 자리 TTL 3분) 자리가 풀려 다시 실행됩니다.
  - 대기열에서 꺼내면 `RUNNING`, 끝나면 `FINISHED`·`FAILED`로 바꾸고 그때마다 `SERVER_RUN_UPDATED`를 보냅니다.
  - 입력 방식은 채점과 같습니다. STDIO는 소스 그대로 돌리고 `stdinData`를 표준 입력으로 줍니다. FUNCTION은 채점과 같은 래퍼(`harness_template` + `type_map`)로 감싸고, `stdinData`를 테스트케이스 `inputData` 형식(인자 JSON 배열)으로 검사해(problems `validateInput(problemVersionId, input)`, 아니면 400 `stdinData`) 표준 입력으로 줍니다. 래퍼가 반환값을 JSON 한 줄로 `stdout`에 출력합니다(PRIMM-02·03).
  - 제한 시간은 `time_limit_ms × time_factor`, 메모리는 `memory_limit_kb`, 출력·프로세스 수는 엔진 상한입니다(JUDGE-12).
  - 작업은 Redis에만 둡니다(`exec:run:{serverRunId}`). `code_run.outcome`이 NOT NULL이라 접수 때 행을 만들 수 없고, 출력은 기록 대상이 아니기 때문입니다. 끝나면 `code_run`에 한 행(engine `SERVER`, `executor_ref` = 작업마다 만든 UUID)을 쓰고 `CodeRunRecorded`를 냅니다. 같은 엔진 결과가 두 번 와도 `executor_ref` 고유 제약으로 한 행입니다(JUDGE-15).
  - 엔진 호출이 실패하면 한 번 다시 시도하고(대기열에 다시 넣지 않음), 또 실패하면 `FAILED`로 끝내고 `code_run`에 쓰지 않습니다.

### GET `/api/server-runs/{serverRunId}`

- → 200 `ServerRunResponse`
- 규칙
  - 본인 작업만 돌려줍니다. 남의 작업, 보관 시간(끝난 뒤 10분)이 지난 작업, Redis 재시작으로 사라진 작업은 404이고, web은 "다시 실행해 주세요"를 보입니다.
  - `QUEUED`이면 `ahead`는 지금 순번입니다.
  - 출력·오류 원문은 학생 자신의 코드와 입력의 결과이므로 상한까지 그대로 줍니다.
  - 상태를 바꾸지 않습니다(SEC-02).

### POST `/api/assignments/{assignmentId}/submissions`

- 요청 `CreateSubmissionRequest`(바뀜) → 202 `SubmissionResponse`(`status = QUEUED`, `ahead`, `results = []`). 같은 멱등 키면 200 `SubmissionResponse`(지금 상태)
- 오류: 409 `SUBMISSION_ALREADY_PENDING`, 409 `SERVER_RUN_ALREADY_QUEUED`(서버 실행이 대기·실행 중일 때, 11/11), 409 `PROBLEM_VERSION_NOT_AVAILABLE`, 429 `RATE_LIMITED`
- 처리 순서
  1. **멱등(JUDGE-15):** (호출자, `idempotencyKey`)인 제출이 있으면 바로 200으로 그 제출을 줍니다. 본문이 달라도 처음 것을 줍니다. 대기 1건 검사보다 먼저 해야, 응답을 못 받고 다시 보낸 요청이 409가 아니라 200을 받습니다.
  2. 공통 접수 조건.
  3. 제출 빈도 → 429.
  4. `submission` 저장(`QUEUED`). 고유 제약 위반이면 같은 키의 제출을 다시 찾아 있으면 200, 없으면(`submission_one_pending_per_user`) 409 `SUBMISSION_ALREADY_PENDING`입니다. 동시에 들어온 같은 키 요청도 이렇게 1건이 됩니다.
  5. 서버 실행이 대기·실행 중이면(`exec:run:pending:{userId}`) 방금 저장한 제출을 지우고 409 `SERVER_RUN_ALREADY_QUEUED`입니다(11/11, JUDGE-11). 저장을 먼저 커밋하고 보므로, 서버 실행이 자리를 잡은 뒤 제출을 확인하는 것과 겹쳐도 둘 다 통과하지 않습니다.
  6. 커밋 뒤 채점 대기열에 넣고 `SubmissionAccepted`를 냅니다. 202 본문의 `ahead`는 넣은 직후 값입니다.
- 채점은 아래 '채점 처리', 시도 판정은 '코드 변경 판정'을 따릅니다.

### GET `/api/submissions/{submissionId}`

- → 200 `SubmissionResponse`(학생은 `forStudent`, 분반 운영은 `forTeacher`)
- 범위: 본인(분반을 떠나도 조회 가능) 또는 제출한 과제 분반의 분반 운영. 그 밖은 다른 학생과 플랫폼 관리자를 포함해 404입니다(SEC-08, '학생 A가 학생 B의 제출 ID로 조회하면 거부').
- 자유 연습 제출(`assignmentId = null`, 11/23 구현): 본인, 또는 학생이 풀이를 '선생님에게 보여 주기'로 골랐고 학생이 지금 수강하는 분반 중 호출자가 담당 교사·조교인 분반이 있을 때 `forTeacher`. 그 밖은 404이고 나만 보기로 바꾸면 지난 제출도 404입니다(PRAC-05, → [practice.md](practice.md)).
- 학생에게 빼는 값(JUDGE-02·14)

| 값 | 학생 | 분반 운영 |
| --- | --- | --- |
| SAMPLE 케이스의 모든 값 | 보냄 | 보냄 |
| HIDDEN 케이스의 `testCaseId`, `kind`, `seq`, `status` | 보냄 | 보냄 |
| HIDDEN 케이스의 `errorType`(오류 종류 - 예외 이름), `errorLine`(학생 코드 기준 줄) | 보냄(11/29 사용자 결정, 전에는 null) - `errorType`은 표준 예외 이름만(학생 코드가 지은 이름은 null) | 보냄 |
| HIDDEN 케이스의 `timeMs`, `memoryKb`, `outputExcerpt`, `errorMessage`(오류 원문·stderr) | null | 보냄 |
| 테스트케이스 입력·기대 출력 | 없음(SAMPLE은 learning.md 묶음 응답에 있음) | 없음(`GET /api/problems/{problemId}/editor?versionId=`, problems.md '분반 과제 문제') |

- 다른 학생의 제출 코드는 이 경로로 받을 수 없습니다. 제출 게시판(BOARD-04)은 community.md가 공개 기준을 검사해 따로 줍니다.

### GET `/api/me/submissions`

- 쿼리: `assignmentId`(선택), `problemVersionId`(선택, 1 이상 - 11/29 추가), `page`, `size`. 정렬은 `submittedAt` 내림차순 고정
- → 200 `{ items: SubmissionSummaryResponse[], page, size, totalCount }`
- 본인 제출만 줍니다. `problemVersionId`는 `assignmentId`와 함께 쓸 수 있고 `totalCount`도 거른 기준입니다. 맞춤 진로(도전·연습) 문제 화면의 '내 제출'이 그 문제 제출만 받으려고 더했습니다(11/29 사용자 결정, server `377b15c`). 선택 쿼리 추가라 하위 호환이고, 새 web 이 이전 server 에 보내면 무시되어 과제 전체 목록을 받습니다. 풀이 화면을 다시 열 때 대기 중인 제출을 찾는 데도 씁니다(`?assignmentId=..&size=1`의 첫 항목 `status`).

### GET `/api/sections/{sectionId}/submissions`

- 쿼리: `userId`(선택), `assignmentId`(선택), `page`, `size`. 정렬은 `submittedAt` 내림차순 고정
- → 200 `{ items: SubmissionSummaryResponse[], page, size, totalCount }`
- 규칙
  - 이 분반의 과제에 낸 제출입니다. 분반을 떠나거나 옮긴 학생의 제출도 원래 분반에 남습니다(ADM-09).
  - 학생 상세 화면(dashboard.md)의 제출 목록이 이 경로를 가리킵니다. 코드와 케이스별 결과는 `GET /api/submissions/{submissionId}`로 봅니다(DASH-02).
  - 항목에는 `userId`만 있고, 이름은 떠난 학생까지 잇도록 organization.md `GET /api/sections/{sectionId}/members?includeLeft=true`로 표시합니다(ADM-09).
  - 구현(11/20): `assignmentId`가 이 분반 과제가 아니면 404(신호 목록의 다른 분반 차시와 같게). 학생 403, 관리자 403(`CLASS_RECORD_VIEW` 없음). web 학생 상세는 학생으로 걸러 10개씩, 학생 풀이 화면은 '내 제출' 탭에서 `?assignmentId=`로 10개씩 씁니다. 풀이 화면을 다시 열 때 대기 중 제출 찾기는 아직 이 목록을 쓰지 않습니다(제출 상태를 화면 상태에 둠).

### 대기열과 순번(내부, JUDGE-11)

| 키 | 자료형 | 내용 |
| --- | --- | --- |
| `exec:queue:run` | 정렬 집합 | 서버 실행 대기열. 멤버 `run:{serverRunId}:{userId}`, 점수 = 접수 순서 번호 |
| `exec:queue:grade` | 정렬 집합 | 채점 대기열. 멤버 `submission:{submissionId}:{userId}` 또는 `verification:{problemVersionId}:{jobId}`(모범 답안 검증 작업 하나, problems.md) |
| `exec:queue:seq` | 문자열(`INCR`) | 접수 순서 번호 |
| `exec:run:seq` | 문자열(`INCR`) | 서버 실행 ID 발급 |
| `exec:run:{serverRunId}` | 해시(TTL) | 서버 실행 작업과 결과(상태, 출력, 오류). 끝난 뒤 10분 보관 |
| `exec:run:pending:{userId}` | 문자열(TTL 3분) | 대기·실행 중인 서버 실행 ID. 끝나면 지움. TTL은 작업이 사라졌을 때의 안전장치 |
| `exec:tick-lock` | 문자열(TTL 900ms) | 1초 순번 알림을 서버 한 대만 보내게 하는 잠금 |

- **점수는 시각이 아니라 `INCR` 순서 번호입니다.** 새 작업은 항상 맨 뒤에 붙으므로 앞사람 수는 줄기만 합니다. 같은 밀리초 동점이면 멤버 이름순으로 정렬돼 남의 앞에 끼어들 수 있어 시각을 쓰지 않습니다.
- **번호 받기·넣기·순번은 Lua 스크립트 하나입니다(11/13).** `INCR`·`ZADD NX`·`ZRANK`를 나눠 보내면 동시 접수에서 번호가 빠른 작업이 늦게 들어가, 먼저 들어가 순번을 받은 학생의 앞사람 수가 1 늘어납니다(30명 동시 제출 테스트가 21번 중 2번 잡음).
- **디스패처:** 실행 대기열에서 먼저 `ZPOPMIN`하고, 비었을 때 채점 대기열에서 꺼냅니다. 엔진에 동시에 보내는 수는 엔진 동시 실행 수와 같게 둡니다(시작 2, judgement ADR-001). `ZPOPMIN`은 원자적이라 서버 2대가 같은 작업을 꺼내지 않습니다.
- **`ahead`** = 같은 대기열의 `ZRANK`(앞에서 기다리는 작업 수, 처리 중인 작업 제외). 앞의 모범 답안 검증 작업도 셉니다. 접수 202·GET·1초 알림이 같은 값입니다. 학생당 대기 1건이라 '앞에 N명'과 같습니다(검증 작업이 있으면 그 수만큼 큼).
- **1초 알림(NFR-03):** 1초마다 `exec:tick-lock`을 잡은 서버가 두 대기열의 학생 작업(`run`·`submission` 멤버) 주인에게 `QUEUE_POSITION`을 보냅니다. 순번은 `ZRANK` 그대로입니다(검증 멤버는 알림만 보내지 않고 앞사람으로는 셈). 멤버에 `userId`가 있어 DB를 읽지 않습니다. web은 받은 값 중 가장 작은 값만 표시합니다. 순번 알림은 잠금을 잡은 서버, `SUBMISSION_UPDATED`·`SERVER_RUN_UPDATED`·검증 완료(`problem-verifications`)는 작업을 꺼낸 서버, 복구의 `SUBMISSION_UPDATED`는 복구를 돌린 서버가 보내고, 11/27 부터는 서버 사이 STOMP 전달(README '실시간 메시지', Redis Pub/Sub `stomp:relay`)로 어느 서버에 붙은 학생에게나 닿습니다. 11/27 2대 측정에서 순번 알림 간격 p95 1006ms, 다른 서버 작업자가 채점한 제출 결과 알림 p95 279ms 였습니다(infra `load/README.md` '결과(11/27)'). 2대면 작업자는 서버마다 `EXECUTION_WORKERS=1`(합 = 엔진 동시 실행 수 2)입니다.
- **재시도는 대기열에 다시 넣지 않습니다.** 앞에 다시 끼워 넣으면 다른 학생의 순번이 늘어나기 때문입니다.
- **복구(NFR-05):** 10초마다(11/29 사용자 결정, 전에는 30초) 접수 10초가 지난 DB의 `QUEUED` 제출 중 대기열에 없는 것(커밋 뒤 서버 중단, Redis 재시작)을 접수 순서(`submitted_at`, `id`)대로 새 순서 번호로 맨 뒤에 넣습니다(`ZADD NX`라 서버 2대가 해도 한 번). 접수 10분이 지나도 `QUEUED`·`JUDGING`인 제출은 `SYSTEM_ERROR`로 끝내 학생의 대기 1건을 풉니다. 대기열에 남은 멤버도 `ZREM`합니다(뒷사람 순번에 세지지 않게). 서버 실행과 검증 작업은 복구하지 않습니다(서버 실행은 TTL, 검증은 problems의 5분 `ERROR`로 정리).

### 채점 처리(내부, JUDGE-09·12·14·15)

1. 꺼내면 `status = JUDGING`, 모든 테스트케이스의 `submission_result`를 `PENDING`으로 만들고 `totalCount`를 채운 뒤 `SUBMISSION_UPDATED`를 보냅니다.
2. 케이스마다 엔진에 보냅니다. FUNCTION은 `harness_template` + `type_map`으로 만든 래퍼, STDIO는 소스 그대로이고, 입력은 모두 표준 입력으로 줍니다(소스에 끼워 넣지 않음, SEC-05). 제한은 서버 실행과 같습니다. 실패한 케이스가 있어도 모든 케이스를 돌립니다(케이스별 통과 여부, JUDGE-14).
3. 엔진 결과를 아래처럼 바꿉니다. go-judge 원래 값을 엔진 중립 결과(괄호 안 `RunStatus`·`ExecutionResult`)로 바꾸는 것은 엔진 어댑터이고(아래 '엔진 어댑터와 채점 래퍼', 구현에서 정함(11/9)), 그 결과를 케이스 상태로 바꾸는 것은 채점입니다.

| 엔진 결과 | 케이스 상태(`TestResultStatus`) | 서버 실행(`RunOutcome`) |
| --- | --- | --- |
| 컴파일 실패(Kotlin·Java `CompileError`, Python `SyntaxError`·`IndentationError`. Python은 컴파일 단계가 없어 어댑터 결과는 `RUNTIME_ERROR`) | `COMPILE_ERROR` | `COMPILE_ERROR` |
| 시간 초과(`TIME_LIMIT`) | `TIME_LIMIT_EXCEEDED` | `TIMEOUT` |
| 메모리 초과(`MEMORY_LIMIT`) | `MEMORY_LIMIT_EXCEEDED` | `MEMORY_LIMIT` |
| 출력 초과(`OUTPUT_LIMIT`) | `RUNTIME_ERROR` + `errorType = OutputLimitExceeded`(결정됨(11/29)) | `RUNTIME_ERROR` + 같은 `errorType` |
| 그 밖의 비정상 종료(`RUNTIME_ERROR`) | `RUNTIME_ERROR` | `RUNTIME_ERROR` |
| 정상 종료(`OK`), 출력 일치 / 불일치 | `PASSED` / `WRONG_ANSWER` | `OK` |
| 엔진 호출 실패(`EngineError`, 1회 재시도 뒤) | `SYSTEM_ERROR` | `FAILED`(작업 상태) |

4. 출력 비교(제안값): FUNCTION은 반환값 JSON을 값으로 비교, STDIO는 줄 끝 공백과 마지막 줄바꿈을 무시합니다.
5. 저장: `outputExcerpt`는 실제 출력 앞 1,000자, `errorMessage`는 오류 원문(컴파일러 메시지·stderr) 앞 2,000자입니다(`errorLine`·`errorMessage`는 11/11 V2 컬럼). SAMPLE·HIDDEN 모두 저장하고, 학생에게 HIDDEN은 상태만 줍니다. 발췌·오류 원문(컴파일러 출력 포함)의 NUL(U+0000)은 U+FFFD로 바꿔 저장합니다(PostgreSQL text가 받지 못함). 출력 비교는 바꾸기 전 원래 출력으로 합니다.
6. **`errorType`·`errorLine`(JUDGE-13):** `errorType`은 원래 오류 이름입니다(Python 예외 이름, Java·Kotlin 예외 단순 이름, 컴파일 오류는 첫 오류 문구에서 파일 위치와 `error:`를 뺀 것, 100자 이내). `errorLine`은 학생 코드 기준 줄입니다. 래퍼 안에 학생 코드가 들어가면 래퍼에서 학생 코드가 시작하는 줄만큼 빼고, 학생 코드 밖의 줄이면 null입니다(11/9: 학생 코드가 래퍼 맨 앞이라 빼는 줄은 0, 아래 '오류 줄 기준'). 한국어 이름·힌트는 web의 언어별 사전이 찾습니다. 예외는 이름으로, 컴파일 오류는 문구에 식별자가 섞이므로 언어별 문구 패턴(대소문자 무시, 예: Kotlin `Unresolved reference`·`Type mismatch`, Java `cannot find symbol`·`incompatible types`·`';' expected`)으로 찾습니다. server는 원문을 바꾸지 않고 분류 코드를 만들지 않습니다. 사전에 없으면 `errorMessage`(서버 실행은 `stderr`) 원문만 보입니다.
7. 최종 상태: 모두 `PASSED`면 `ACCEPTED`, 컴파일 실패면 `COMPILE_ERROR`, `SYSTEM_ERROR` 케이스가 있으면 `SYSTEM_ERROR`, 그 밖에는 `seq` 순서로 처음 실패한 케이스의 상태입니다. `passedCount`는 통과 케이스 수이고 `weight`는 4주에 쓰지 않습니다.
8. **한 번만 반영(JUDGE-15):** 케이스 결과는 엔진 작업 ID(`executor_ref`, 고유)로 행을 찾아 `PENDING`일 때만 바꿉니다. 최종 상태는 `JUDGING`일 때만 낙관적 락(`lock_version`)으로 한 번 반영하고, 늦게 온 중복 결과는 버립니다.
9. 끝나면 `SUBMISSION_UPDATED`를 보내고 `SubmissionJudged`를 냅니다.

**모범 답안 검증(JUDGE-03):** problems가 `enqueueVerification(problemVersionId, jobId)`로 맡긴 작업 하나를 채점 대기열 멤버 하나로 넣습니다. 꺼내면 problems `startVerification(problemVersionId, jobId)`로 모범 답안과 채점 입력을 받고(null이면 더 새 작업이 있어 버림), 모든 답안 × 모든 케이스를 위 2~6과 같이 돌립니다. 결과는 `submission_result`에 쓰지 않고 `ReferenceSolutionsVerified` 이벤트로 넘깁니다. 작업 ID·채점 입력 해시 비교와 반영은 problems.md가 합니다.

### 엔진 어댑터와 채점 래퍼(내부, 구현에서 정함(11/9))

server `execution/engine`(어댑터)과 `execution/service/HarnessGenerator`(래퍼 생성기)입니다. 11/10에 대기열·채점·검증과 이었습니다(아래 '대기열·채점 구현').

**엔진 인터페이스**

- 엔진 호출은 `execution/engine/ExecutionEngine` 한 곳이고 구현은 `GoJudgeEngine`입니다. Piston으로 되돌리면 구현만 바꿉니다([ADR-001](../adr/001-execution-engine.md) '되돌리기').
- `execute(program, stdins, limits)`는 컴파일 한 번(컴파일 명령이 있는 언어) → 입력마다 실행 → 컴파일 결과 캐시 삭제 순서입니다. 결과는 `Finished`(입력 순서의 `RunResult`: `status`, `stdout`, `stderr`, `exitCode`, `timeMs`, `memoryKb`), `CompileError`(컴파일러 `stdout`·`stderr`), `EngineError`(로그용 이유) 셋입니다.
- 엔진 오류가 나면 남은 입력을 돌리지 않고 `EngineError`로 끝냅니다. 위 '엔진 호출이 실패하면 한 번 다시 시도'는 호출하는 쪽(대기열·채점)이 `execute` 전체를 다시 부르는 것입니다.
- 명령은 언어 데이터(`source_file`·`compile_command`·`compile_output`·`run_command`)로만 만들고 언어 이름으로 나누지 않습니다(JUDGE-10). 실행 환경 변수(`PATH`·`JAVA_HOME`·`LANG`·`HOME`)는 엔진 이미지 경로의 고정값입니다.

**제한 계산과 상한**(JUDGE-12, 상한은 제안값)

| 항목 | 실행 | 컴파일 |
| --- | --- | --- |
| CPU 시간 | min(`time_limit_ms` × `time_factor`, 3초) | 10초 |
| 실제 시간 | min(CPU 시간 × 2, 6초) | 20초 |
| 메모리 | min(`memory_limit_kb`, 256 MiB) | 1 GiB |
| 프로세스·스레드 수 | 64 | 64 |
| stdout·stderr | 각 64 KiB | 각 64 KiB |

- 계산은 `RunLimits.of`, 상한은 `ExecutionLimits` 상수 한 곳입니다. 엔진 요청에는 ms → ns, KiB → 바이트로 바꿔 넣습니다.
- 위 '서버 실행'의 제한(`time_limit_ms × time_factor`, `memory_limit_kb`)과 '채점 처리' 2의 제한은 이 표의 실행 열입니다.

**컴파일 결과 캐시와 삭제**

- 컴파일 결과 파일(`compile_output`)을 엔진 캐시(`copyOutCached`)에 두고, 입력마다 그 파일 ID를 `copyIn`으로 넣어 실행합니다. 컴파일은 `execute` 한 번(입력 여러 개)에 한 번입니다. 컴파일이 없는 Python은 소스를 입력마다 넣습니다.
- 캐시는 끝나면 `DELETE /file/{id}`로 지웁니다. 컴파일 오류·엔진 오류·예외에도 지우고, 삭제 실패는 경고 로그만 남깁니다(남은 파일은 엔진 `-file-timeout`이 정리).
- Java는 래퍼·학생 코드의 클래스 파일 여러 개를 `code.jar` 하나로 묶어 캐시합니다(db-artifacts `c4f459f`, ADR-001 대가 표). Kotlin은 처음부터 `code.jar` 하나입니다.

**결과 변환**(구현 그대로, 위에서부터 처음 맞는 것)

| 순서 | go-judge 실행 결과 | 어댑터 결과 |
| --- | --- | --- |
| 1 | `Internal Error`·`File Error`·모르는 상태. HTTP 오류, 연결 실패, 응답 시간 초과(설정 기본값 연결 2초·응답 60초 - 컴파일 실제 시간 상한 45초보다 길게, 11/29), 응답 해석 실패, 결과 수가 1이 아님, 요청을 만들지 못함(잘못된 주소 등, 로그에는 예외 클래스 이름만). 토큰이 없거나 보이는 ASCII(`!`~`~`) 밖 글자가 듦(앞뒤 공백·줄바꿈은 빼고 봄, 엔진을 부르지 않음) | `EngineError` |
| 2 | `Output Limit Exceeded`, stdout(UTF-8)이 65,536바이트 초과, 또는 `Accepted`가 아니고 stderr에 `File too large` | `OUTPUT_LIMIT` |
| 3 | `Time Limit Exceeded` | `TIME_LIMIT` |
| 4 | `Memory Limit Exceeded`, 또는 `Accepted`가 아니고 stderr에 `OutOfMemoryError` | `MEMORY_LIMIT` |
| 5 | `Accepted` | `OK` |
| 6 | `Nonzero Exit Status`·`Signalled`·`Dangerous Syscall`(마지막은 경고 로그) | `RUNTIME_ERROR` |

- 출력 초과를 시간 초과보다 먼저 봅니다. 무한 출력하는 JVM 코드는 쓰기 오류를 무시하고 CPU 시간 상한까지 돌기 때문입니다.
- 컴파일 요청은 `Accepted`이고 캐시 파일 ID가 있으면 실행으로 넘어갑니다. `Accepted`인데 캐시 파일 ID가 없거나 `Internal Error`·`File Error`·모르는 상태면 `EngineError`, 그 밖(0이 아닌 종료 코드, 컴파일 시간·메모리 초과 등)은 `CompileError`입니다.
- 엔진 응답은 어댑터 전용 JSON 읽기 설정으로 읽습니다. 앱 설정의 NUL 문자 거부·모르는 필드 거부가 학생 출력과 엔진 필드에 걸리지 않게 하기 위해서입니다. 그래서 학생 출력에 NUL이 올 수 있어, 저장하거나 Redis에 넣기 전에 `CaseJudge.replaceNul`이 U+FFFD로 바꿉니다.
- 출력 비교, `TestResultStatus`·`RunOutcome`·`errorType`·`errorLine` 만들기, 응답 길이 자르기는 채점이 합니다(11/10, `CaseJudge`·`ErrorDetails`, 아래 '대기열·채점 구현').

**채점 래퍼와 학생 함수 관례**(JUDGE-10, SEC-05)

- STDIO는 학생 코드를 그대로 소스로 씁니다(Java는 `Main` 클래스의 `main`, Kotlin은 `fun main()`).
- FUNCTION은 언어의 `harness_template`(db-artifacts `R__programming_languages.sql`, Python·Java·Kotlin 모두 채움)의 자리 표시 3개를 `String.replace`로만 바꿉니다(템플릿 엔진·eval 없음). 자리 표시와 관례는 R__ 파일 머리 주석에도 있습니다.

| 자리 표시 | 넣는 값 |
| --- | --- |
| `{{SOLUTION}}` | 학생 코드 글자 그대로. 템플릿 맨 앞에 한 번이어야 하고, 생성기가 마지막에 바꿔 학생 코드 안의 자리 표시 글자는 그대로 남음 |
| `{{INVOKE}}` | 함수 호출. 시그니처 함수 이름 + 매개변수 위치별 읽기 함수(예: `solution(readIntArray(args[0]), readString(args[1]))`) |
| `{{WRITE}}` | 반환 타입의 쓰기 함수 이름(예: `writeLongArray`) |

- 읽기·쓰기 함수 이름은 `read`·`write` + `Int`·`Long`·`Bool`·`String`(배열은 뒤에 `Array`)이고, 추상 타입 8개 모두 템플릿 안에 있습니다.
- 입력은 표준 입력의 인자 JSON 배열(테스트케이스 `inputData` 형식)을 `args`로 읽습니다. 소스에 넣는 값은 검사한 함수 이름·타입별 함수 이름과 학생 코드뿐입니다.
- **반환값 JSON 줄:** 래퍼는 학생 출력 뒤에 줄바꿈 + 반환값(공백 없는 JSON, 문자열은 UTF-8 그대로) + 줄바꿈을 씁니다. 그래서 반환값은 stdout의 마지막 줄이고, 학생이 줄바꿈 없이 출력해도 반환값 줄과 섞이지 않습니다.

| 언어 | 학생 코드 관례 |
| --- | --- |
| Python | 최상위 `def`. 래퍼 이름은 `_primecode_main()` 안에만 있음 |
| Kotlin | 최상위 `fun`. `main` 함수를 두지 않음(래퍼가 `main`) |
| Java | `class Solution`(public 아님)의 static 메서드. `Main` 클래스와 package 선언을 두지 않음(래퍼가 `Main`) |

- 함수 이름으로 받지 않는 이름: 읽기·쓰기 함수 16개, `args`, Kotlin 래퍼 진입점 `main`(글자 그대로 비교라 `Main`은 받음), `primecode`로 시작하는 이름(대소문자·앞 밑줄 무시, 래퍼 안 다른 이름의 접두어)입니다(`HarnessGenerator.isReservedName`, 언어와 관계없이 같은 검사, `main`은 server `06575a2`). 같으면 학생 함수 대신 래퍼 이름이 먼저 불리거나, `main`은 Kotlin 래퍼의 최상위 `fun main()`과 겹쳐 학생이 고칠 수 없는 컴파일 오류가 학생 코드 줄로 보이기 때문입니다. 기본 정보 저장도 같은 검사로 400입니다([problems.md](problems.md)). 언어 예약어(`lambda`·`class` 등)는 아직 거르지 않습니다.

**오류 줄 기준**(JUDGE-13)

- 학생 코드가 래퍼 파일 맨 앞이라, 엔진이 알려 준 줄 번호가 그대로 학생 코드 기준 줄입니다.
- 생성기는 학생 코드 줄 수(`solutionLineCount`, CRLF·LF·CR을 세고 마지막 줄바꿈 뒤는 세지 않음)를 함께 줍니다. 이보다 큰 줄은 래퍼 줄이라 `errorLine`은 null입니다. 런타임 오류와 Kotlin·Java 컴파일 오류의 줄이 이 기준과 맞는 것을 실제 엔진으로 확인했습니다. stderr에서 줄 번호를 읽는 것은 채점의 `ErrorDetails`입니다(11/10).

**테스트**(실제 엔진 테스트는 로컬 전용, 관제 결정(11/9))

- 엔진 없이 도는 테스트(`GoJudgeEngineTest`: 가짜 HTTP 엔진으로 요청 모양·결과 변환·캐시 삭제·엔진 오류, `HarnessGeneratorTest`: DB의 실제 R__ 래퍼로 소스 모양, `RunLimitsTest`)는 기본 `./gradlew test`와 CI에서 돕니다.
- 실제 go-judge 엔진 테스트(`GoJudgeEngineLiveTest`, 태그 `engine`)는 `./gradlew engineTest`로 로컬에서만 돌고 CI에서는 건너뜁니다. 세 언어 래퍼 왕복, 래퍼 안 이름과 같은 학생 함수 이름, STDIO 여러 줄 입력과 컴파일 한 번으로 입력 여러 개, 여러 클래스 Java, 오류 줄, 시간·메모리·출력·프로세스 제한, 네트워크 차단, 캐시 삭제, 틀린 토큰을 봅니다(13개). 엔진·DB 래퍼·엔진 주소가 Gradle 입력이 아니라 최신 상태 검사 없이 늘 다시 돕니다. 엔진은 judgement 폴더에서 `ENGINE=go-judge scripts/start-engine.sh`로 띄웁니다.

### 코드 변경 판정(내부, PRIMM-10·AI-03의 '시도')

| 항목 | 규칙 |
| --- | --- |
| 정규화 | 줄바꿈 CRLF·CR → LF, 줄 끝 공백 제거, 끝의 빈 줄 제거. 들여쓰기·주석은 그대로. 시도 수 계산 두 곳(AI-03 `CodeAttempts`, PRIMM-10 `SubmissionAttempts`)이 `CodeNormalizer.normalize` 하나를 같이 씁니다(11/29 사용자 결정 - 세는 규칙은 그대로, server `477eae3`) |
| 제출 | 같은 학생·같은 문제 버전의 직전 제출(`SYSTEM_ERROR` 제외)과 언어 또는 정규화한 코드가 다르면 `codeChanged = true`. 첫 제출은 `true` |
| 실행 | 같은 학생·같은 문제 버전의 직전 `code_run`(브라우저·서버 구분 없음)과 같은 방식으로 비교 |
| 저장 | 저장하지 않고 직전 1건과 비교해 이벤트에 싣습니다(인덱스 `submission_user_problem_idx`, `code_run_user_problem_idx`). 학생당 대기 제출이 1건이라 접수 때와 채점 때 판정이 같습니다 |
| 쓰는 곳 | 이벤트의 `codeChanged`, 아래 `attempts` 서비스(learning.md 시도 수, ai.md '시도') |

`SYSTEM_ERROR` 제출을 비교 대상에서 빼는 이유는, 서버 쪽 실패 뒤 같은 코드를 다시 내면 그 제출이 처음으로 실제 판정을 받는 시도이기 때문입니다.

### 다른 영역에 주는 서비스(REST 아님)

다른 패키지는 `execution`의 `domain`을 직접 읽지 않고 아래 서비스를 부릅니다. 이름은 가칭입니다.

| 서비스 | 쓰는 곳 | 돌려주는 것 |
| --- | --- | --- |
| `attempts(userId, problemVersionId, includeRuns)` | learning(진행 갱신, `false`), ai(AI-03 판정, `true`) | `attempts`, `failedAttempts`, `firstAcceptedAt`(첫 `ACCEPTED` 제출의 `submittedAt`). 저장하지 않고 이력을 시각 순으로 읽어 '코드 변경 판정'대로 셉니다. 시도 = `codeChanged`인 판정 끝난 제출(`SYSTEM_ERROR` 제외, `includeRuns`면 실행 포함)을 첫 `ACCEPTED` 제출까지. 실패 = `ACCEPTED`가 아닌 제출, `outcome`이 `OK`가 아닌 실행 |
| `latestResult(userId, problemVersionId)` | ai(맥락) | 실행·제출 중 가장 최근 하나. 제출은 `forStudent`와 같은 값만(오류 이름·줄은 처음 실패한 SAMPLE 케이스 것) |
| `hasSubmissions(assignmentId)` | learning(배정 해제) | 이 과제에 제출이 있는지 |
| `latestAccepted(assignmentId, problemVersionId)` | community(제출 게시판) | 학생마다 가장 최근 `ACCEPTED` 제출 1건(코드 포함) |
| `submissions(ids)` | community(우수 코드·잦은 오답 선정, 선정 코드 보기) | 제출(코드, 언어, 상태, 과제, 문제 버전) |
| `enqueueVerification(problemVersionId, jobId)` | problems(JUDGE-03 검증 접수) | 없음. `exec:queue:grade` 맨 뒤에 `verification:{problemVersionId}:{jobId}` 추가 |
| `createPracticeSubmission`·`createPracticeServerRun`·`recordPracticeBrowserRun`(11/23 구현) | practice(자유 연습 실행·제출, PRAC-02) | 과제 경로와 같은 언어 검사(`ExecutionTargets.requireVersion`)·빈도·학생당 대기 1건·멱등 키·대기열로 접수하되 `assignment_id`·`session_id` NULL, 단계 `MAKE`, `SubmissionAccepted`·`CodeRunRecorded` 없음. 학생·잠금·연습 문제·최신 버전은 practice가 먼저 봄. → [practice.md](practice.md) |
| `myPracticeSubmissions(userId, versionIds, page, size)`·`acceptedProblemVersionIds(userId)`·`practiceProblemVersionIds(userId)`(11/23 구현) | practice(내 연습 제출, 목록 상태 PRAC-01·03, 교사 열람의 연습 제출 목록 PRAC-05) | 그 버전들의 과제 밖 제출(최근 순 페이지), 통과 제출이 있는 버전(과제·연습 모두), 연습 제출이 있는 버전 |
| `firstAcceptCounts(problemIds)`(11/23 구현) | practice(문제 통계 PRAC-04) | 문제마다 '처음 통과까지 낸 제출 수'별 학생 수. 문제 ID 기준 모든 버전의 과제·진로·연습 제출을 학생마다 접수 시각·ID 순으로 세고 `SYSTEM_ERROR`·`QUEUED`·`JUDGING`은 뺌. 문제 수와 상관없이 쿼리 하나(`problem_version` 조인), 통과한 학생이 없는 문제는 빠짐 |
| `lastPracticeSubmittedAt(userId)`(11/23 구현) | practice(교사 열람 요약 PRAC-05) | 학생이 연습 제출한 버전 → 마지막 접수 시각 |

### 서버 내부 이벤트

`@TransactionalEventListener(phase = AFTER_COMMIT)`로 받고, 같은 이벤트를 두 번 받아도 결과가 같게 만듭니다(server `CLAUDE.md`). 트랜잭션 밖에서 내는 `ReferenceSolutionsVerified`는 `fallbackExecution = true`로 받습니다. 멱등 재전송(200)은 이벤트를 내지 않습니다.

| 이벤트 | 언제 | 필드 | 받는 곳 |
| --- | --- | --- | --- |
| `SubmissionAccepted` | 제출 저장 커밋 뒤 | `submissionId`, `userId`, `sectionId`, `assignmentId`, `problemVersionId`, `lessonId?`, `codeChanged`, `submittedAt` | dashboard.md: `submit:rate:{userId}` 갱신, `FREQUENT_SUBMISSION` 판정, `submit_count` |
| `SubmissionJudged` | 최종 상태 반영 뒤 | `submissionId`, `userId`, `assignmentId`, `problemVersionId`, `status`, `passedCount`, `totalCount`, `submittedAt`, `judgedAt`(`sectionId`·`lessonId`·`codeChanged`는 받는 곳과 함께) | learning.md: 통과 시각·시도 수·진행률·맞춤 진로 판정. community.md: 뱃지 판정(BOARD-09, 4주 조건부) |
| `CodeRunRecorded` | `code_run` 기록 뒤(브라우저·서버) | `codeRunId`, `userId`, `sectionId`, `assignmentId`, `problemVersionId`, `lessonId?`, `stage`, `engine`, `outcome`, `errorType`, `codeChanged`, `executedAt` | dashboard.md: `run_count` |
| `ReferenceSolutionsVerified` | 모범 답안 검증 작업 끝 | `problemVersionId`, `jobId`, `solutions[]`(`referenceSolutionId`, `cases[]`: `testCaseId`, `status`, `timeMs`, `memoryKb`, `errorType`, `errorLine`, `outputExcerpt`) | problems.md: 작업 ID·해시 비교 뒤 반영, 요청자에게 STOMP |

`code_run`에는 과제 컬럼이 없으므로 `sectionId`·`assignmentId`는 요청 경로(서버 실행은 작업 해시)에서 채웁니다.

### 수용 기준 대응

| ID | 수용 기준 | 만족하는 곳 |
| --- | --- | --- |
| JUDGE-07 | Python 실행은 서버 요청 없이 결과 표시, Kotlin 실행은 서버 결과 표시 | web이 Pyodide 결과를 먼저 표시하고 `browser-runs`는 기록만. Kotlin은 `server-runs` → `SERVER_RUN_UPDATED` → `GET /api/server-runs/{id}`(web은 STOMP 전이라 1초 폴링) |
| JUDGE-09 | 브라우저에서 조작한 결과로는 통과 처리되지 않음 | `browser-runs`는 `code_run`만 쓰고 통과 개념이 없음. 통과는 서버 채점의 `SubmissionJudged`에서만 |
| JUDGE-11 | 30건 동시 제출 시 순번이 줄어드는 방향으로만 갱신 | `INCR` 점수 + `ZRANK`(넣기와 한 Lua), 재시도 재삽입 없음, 복구는 맨 뒤, web은 최솟값만 표시. 확인은 `SubmissionApiTest`의 30명 동시 제출(접수 각 1건, 두 번째 409, 학생별 순번 감소, 모두 채점) |
| JUDGE-11 | 학생당 대기 제출 2건 이상 불가 | `submission_one_pending_per_user` → 409 `SUBMISSION_ALREADY_PENDING` |
| JUDGE-11, SEC-13 | 제출과 서버 실행을 합쳐 학생당 처리 중 1건 | 채점 중인 제출이 있으면 서버 실행 409 `SERVER_RUN_BLOCKED_BY_SUBMISSION`, 서버 실행이 대기·실행 중이면 제출 409 `SERVER_RUN_ALREADY_QUEUED`. 확인은 `ServerRunApiTest`·`SubmissionApiTest`·`PracticeSubmissionApiTest` |
| JUDGE-12 | 무한 루프·무한 출력·프로세스 대량 생성 코드가 제한 안에서 끝나고 다른 학생 채점에 영향 없음 | 케이스마다 `time_limit_ms × time_factor`·메모리·엔진 상한, 디스패처 동시 수 = 엔진 동시 실행 수 |
| JUDGE-13 | 목록의 오류마다 한국어 이름·힌트, 사전에 없는 오류는 원문만 | `errorType`·`errorLine` + `errorMessage`·`stderr` 원문(사전은 web, 컴파일 오류는 문구 패턴) |
| JUDGE-14 | 숨김 테스트케이스의 출력이 노출되지 않음 | `forStudent`에서 HIDDEN은 상태와 오류 종류·학생 코드 줄(11/29)만, STOMP에는 결과를 싣지 않음. 테스트: 출력·오류 원문·실행 시간에 입력을 싣는 코드를 제출해도 학생 응답에 없음(`SubmissionApiTest`·`SubmissionLiveTest`) |
| JUDGE-15 | 같은 멱등 키를 다시 보내도 제출은 1건 | `UNIQUE (user_id, idempotency_key)` + 먼저 조회 → 200, 위반 시 다시 조회. 엔진 결과는 `executor_ref` + `PENDING`·`JUDGING` 조건 |
| SEC-08 | 학생 A가 학생 B의 제출 ID로 조회하면 거부 | `GET /api/submissions/{id}` 404, `/api/me/submissions`는 본인만, `GET /api/server-runs/{id}`는 주인만 |
| SEC-13 | 상한을 넘는 요청 거부 | 코드·입력 길이 400, 빈도 429, 동시 1건 409 |
| PRIMM-02·03(관련) | 예측과 실행 결과 나란히, 템플릿 코드의 실행 결과 표시 | Kotlin·Java FUNCTION도 `server-runs`가 채점 래퍼로 실행, PREDICT `input`은 `stage = RUN` |
| PRIMM-10·AI-03(관련) | 코드가 같은 재제출은 시도로 세지 않음 | '코드 변경 판정'의 `codeChanged`, `attempts` 서비스 |

### 대기열·채점 구현(구현에서 정함(11/10))

위 설계를 server `execution`에 만들면서 정한 것입니다. 이 절과 다르면 이 절이 지금 구현입니다.

| 항목 | 구현 |
| --- | --- |
| 대기열 | `execution/queue/ExecutionQueue`. 멤버·키는 위 표 그대로이고, 넣기는 모두 `ZADD NX`(복구가 다시 넣어도 한 번)입니다. `ahead`는 정수(OpenAPI int64)입니다 |
| 디스패처 | `ExecutionDispatcher`(SmartLifecycle). 작업자 가상 스레드 `primecode.execution.dispatcher.workers`개(환경 변수 `EXECUTION_WORKERS`, 기본 2)가 하나씩 꺼내고, 비었으면 200ms 쉽니다. 작업 하나의 예외는 오류 로그만 남기고 다음 작업을 꺼냅니다. 대기열 꺼내기 예외(Redis 연결 끊김 등)는 경고 로그 뒤 1초 쉬고 계속 돕니다(작업자가 끝나지 않음). 멈출 때는 다음 작업을 꺼내지 않고 처리 중인 작업이 끝나기를 모두 합쳐 최대 30초(보통 작업은 몇 초, 컴파일이 오래 걸리는 엔진 요청은 응답 제한 60초까지 갈 수 있음) 기다립니다. 넘기면 끊기고 복구(10분 `SYSTEM_ERROR`)가 정리합니다. 그 뒤 웹 요청 graceful 종료 단계(Spring 기본 최대 30초)가 이어지므로, 컨테이너 stop 유예 시간은 이 둘을 합친 것보다 길게(예: 60초 이상, Docker 기본 10초면 그 전에 SIGKILL) infra 배포 때 정합니다 |
| 주기 작업 | `ExecutionSchedules`(`primecode.execution.scheduled`, 기본 켬)가 1초마다 순번 알림, 10초마다 복구(`QueueMaintenance`)를 부릅니다(11/29 사용자 결정 - 30초에서 줄임, server `30decb1`). 복구의 재삽입은 접수 10초(`REQUEUE_AFTER`, 전에는 30초)가 지난 `QUEUED`만(커밋과 대기열 넣기 사이 제출을 건드리지 않게, 접수 순서대로), 10분이 지나면 `QUEUED`·`JUDGING` 모두 `SYSTEM_ERROR`와 `SUBMISSION_UPDATED`와 대기열 멤버 `ZREM`입니다 |
| 서버 실행 작업 | `exec:run:{id}`는 해시 대신 JSON 문자열 하나(`ServerRunJob`)입니다. 접수 뒤에는 작업자만 쓰므로 통째로 바꿔 씁니다. 대기 중 TTL 15분(자리 TTL 3분보다 길게), 끝나면 10분입니다. 학생당 1건 자리(`exec:run:pending:{userId}`)는 끝날 때 값이 그 작업일 때만 지웁니다(Lua). 출력의 NUL은 U+FFFD로 바꿔 넣습니다(앱 JSON 설정이 NUL을 거부해 읽지 못하므로) |
| 케이스 채점 | `CaseJudge`. 래퍼 → 엔진(엔진 오류면 `execute` 전체를 한 번 다시) → 케이스 상태를 제출 채점·모범 답안 검증·서버 실행이 같이 씁니다. 래퍼를 만들지 못하면(언어 데이터가 바뀜 등) 모든 케이스 `SYSTEM_ERROR`, 꺼진 언어도 같습니다 |
| 오류 이름·줄 | `ErrorDetails`. 언어 이름으로 나누지 않고 소스 파일 이름으로 찾습니다. 컴파일: 첫 `파일:줄(:칸): error: 문구`의 문구(100자)와 줄. 실행: `Exception in thread "…" 예외`면 예외 단순 이름과 첫 `(파일:줄)` 학생 코드 줄, 아니면 `File "…/파일", line N`이 있을 때 마지막 줄의 이름(`이름:` 앞)과 마지막 학생 코드 줄. Python `SyntaxError`·`IndentationError`·`TabError`는 `COMPILE_ERROR`로 셉니다. 세 언어 모두 실제 엔진으로 확인했습니다(`CaseJudgeLiveTest`) |
| 제출 채점 | `SubmissionGrader`. `QUEUED`일 때만 `JUDGING`과 케이스 `PENDING` 행(`executor_ref` = `{submissionId}:{testCaseId}`)을 만들고, 끝나면 `JUDGING`일 때만 `PENDING` 행을 채우고 최종 상태를 씁니다. 두 단계 모두 낙관적 락(`lock_version`)·고유 제약(SQLSTATE 23505)에 걸리면 다른 작업자가 먼저 한 것으로 보고 버립니다. 그 밖 데이터 오류는 오류 로그를 남기고 복구(10분 `SYSTEM_ERROR`)가 정리합니다. 같은 제출을 두 번 꺼내도 엔진은 한 번입니다 |
| 제출 접수 | 고유 제약 위반이 트랜잭션을 망가뜨려 저장만 따로(`TransactionTemplate`) 하고, 위반이면 같은 키를 다시 찾습니다. 응답은 202(새 접수)·200(같은 멱등 키)이고, `createProblemVersion`처럼 `@ApiResponse` 두 개로 OpenAPI(operationId `createSubmission`)에도 둘 다 나옵니다(11/15 코드 검토 뒤 붙임, web 스냅숏 반영) |
| 학생 과제 범위 | assignment `StudentAssignments.requireSolvable`(공통 접수 조건 1~4). 진로(도전·연습) 대상 버전은 11/23 PRIMM-10과 함께 `canSolve`로 넣었습니다(배정되고 취소되지 않은 진로 대상만, 취소된 진로는 409 `PROBLEM_VERSION_NOT_AVAILABLE` - learning.md '맞춤 진로 구현'). 시도 수는 `SubmissionAttempts.count(userId, assignmentId, problemVersionId)`(제출만, 과제로도 거름)입니다. 차시는 lesson `ActiveLessons.findActiveLessonId` |
| 서버 내부 이벤트 | `SubmissionJudged`는 11/11부터 최종 판정을 반영하는 트랜잭션에서 냅니다(필드는 `submissionId`·`userId`·`assignmentId`·`problemVersionId`·`status`·`passedCount`·`totalCount`·`submittedAt`·`judgedAt`, 받는 곳은 learning 첫 통과 시각 - `submittedAt`을 씀). `SubmissionAccepted`·`CodeRunRecorded`는 11/19 dashboard(구간 실행·제출 수, 반복 제출 신호)와 함께 넣었고 필드는 받는 곳이 쓰는 것만입니다(`SubmissionAccepted`: `submissionId`·`userId`·`sectionId`·`assignmentId`·`lessonId`·`submittedAt`, 대기열에 넣은 뒤 / `CodeRunRecorded`: `codeRunId`·`userId`·`lessonId`·`executedAt`, 브라우저·서버 실행 기록을 새로 남겼을 때). 둘 다 커밋 뒤 트랜잭션 밖에서 냅니다. `codeChanged`와 나머지 필드는 받는 곳(시도 수)과 함께 넣습니다 |
| 모범 답안 검증 | `VerificationRunner`가 problems `startVerification` → 답안마다 `CaseJudge` → `finishVerification`을 부릅니다(설계의 `ReferenceSolutionsVerified` 이벤트 대신 직접 호출) |
| 케이스 결과 응답 | `SubmissionResultResponse`에 `kind`·`seq`·`errorLine`·`errorMessage`를 더했습니다. 오류 줄·원문은 11/11 db-artifacts V2의 `submission_result.error_line`·`error_message`에 저장하고, 학생에게는 SAMPLE 케이스 것만 줍니다 |
| 실제 엔진 확인 | `SubmissionLiveTest`(`engineTest`)가 접수·대기열·채점·조회를 실제 API로, 엔진만 실제 go-judge로 돌려 Python 접수→채점→조회, 무한 루프(시간 초과)·512MiB(메모리 초과)·무한 출력(`OutputLimitExceeded`)·포크 폭탄이 상한 안에서 끝나고 다음 학생이 통과, 숨김 입력을 예외 문구에 실어도 학생 응답에 없음, Kotlin·Java 표준 입출력 통과를 봅니다(11/11 중간 점검) |
| 테스트 | API 테스트는 작업자·주기 작업을 끄고(`workers=0`, `scheduled=false`) 가짜 엔진(`ScriptedEngine`)으로 `runOnce`·`QueueMaintenance`를 직접 부릅니다. 시작 전에 대기열 두 키를 비웁니다(같은 Redis를 쓰는 지난 테스트의 작업) |

## 실시간 메시지

| 방향 | 대상 | type | 필드 | 요구사항 |
| --- | --- | --- | --- | --- |
| server → 학생 | `/user/queue/executions` | `QUEUE_POSITION` | `kind`(`SUBMISSION`·`SERVER_RUN`), `id`, `ahead` | JUDGE-11, NFR-03 |
| server → 학생 | `/user/queue/executions` | `SUBMISSION_UPDATED` | `submissionId`, `assignmentId`, `status`, `passedCount`, `totalCount` | JUDGE-09·14 |
| server → 학생 | `/user/queue/executions` | `SERVER_RUN_UPDATED` | `serverRunId`, `status`, `outcome` | JUDGE-07 |

- 케이스별 결과와 출력은 싣지 않습니다. 받으면 GET으로 가져옵니다. 학생용·교사용 값을 고르는 곳을 REST 한 곳으로 두기 위해서입니다.
- `QUEUE_POSITION`은 이미 받은 값보다 작을 때만 반영하고, `*_UPDATED`는 상태가 뒤로 가면 버립니다(`QUEUED` < `JUDGING`·`RUNNING` < 최종).
- 다시 연결되면 GET으로 현재 상태를 받습니다. 클라이언트가 보내는 메시지는 없습니다.
- 분반 운영에게 가는 제출 현황은 dashboard.md의 대시보드 메시지(2초 묶음)입니다.
- 구현(11/10) 뒤 기준은 [`../contracts/stomp/executions.schema.json`](../contracts/stomp/executions.schema.json)입니다. 연결·구독 규칙은 README '실시간 메시지'와 server `shared/StompRules`입니다.
- web(11/13): `realtime/userQueue`가 구독합니다(`@stomp/stompjs` 7.3.0, 같은 출처 `/ws`, CONNECT마다 CSRF 토큰, 끊기면 3초 뒤 다시). 제출은 `learning/useSubmission`이 202 응답의 `ahead` → `QUEUE_POSITION`(작아질 때만) → `SUBMISSION_UPDATED`를 받으면 GET으로 결과를 받고, 연결될 때마다와 5초마다 GET으로 놓친 알림을 메웁니다. 교사 출제 화면의 검증 결과는 아직 3초마다 다시 받습니다.

## 새로 만들거나 바꿀 DTO

**기존 DTO(바뀜).** web이 아직 쓰지 않아 지금 바꿉니다. 남는 필드와 검증은 그대로입니다.

| DTO | 바뀌는 점 | 이유 |
| --- | --- | --- |
| `CreateSubmissionRequest` | `assignmentId` 뺌, `sessionId` 뺌 | 과제는 경로로, 차시는 server가 정함 |
| `CreateServerRunRequest` | `sessionId` 뺌 | 차시는 server가 정함 |
| `RecordBrowserRunRequest` | `sessionId` 뺌 | 차시는 server가 정함 |
| `SubmissionResponse`, `CodeRunResponse` | `sessionId` → `lessonId`(이름 변경) | README '데이터 형식'의 차시 ID 규칙 |

**`ServerRunResponse`(새)**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | Long | 서버 실행 ID(Redis 발급) |
| `problemVersionId` | Long | |
| `stage` | PrimmStage | |
| `language` | String | |
| `status` | ServerRunStatus | `QUEUED`·`RUNNING`·`FINISHED`·`FAILED`(엔진 호출 실패) |
| `ahead` | Int? | `QUEUED`일 때 앞에서 기다리는 수, 그 밖 null |
| `outcome` | RunOutcome? | `FINISHED`일 때 |
| `stdout` | String? | 앞 16,000자(제안값), NUL(U+0000)은 U+FFFD |
| `stderr` | String? | 앞 4,000자(제안값), NUL(U+0000)은 U+FFFD. 컴파일러 메시지 포함 |
| `outputTruncated` | Boolean | 상한에서 잘렸는지(`stdout` 16,000자 또는 `stderr` 4,000자 - 둘 중 하나만 잘려도 true). web은 true이고 `stdout`이 상한 길이(16,000자)일 때만 `stdout` 잘림으로 보아, 함수형이어도 마지막 줄을 반환값으로 떼지 않고(마지막 줄이 학생 출력 조각일 수 있음) 출력이 길어 앞부분만 보인다고 안내합니다. `stderr`만 잘린 경우는 반환값을 그대로 떼고 안내하지 않습니다 |
| `errorType` | String? | 원래 오류 이름 |
| `errorLine` | Int? | 학생 코드 기준 줄 |
| `durationMs` | Int? | |
| `acceptedAt` | Instant | |
| `finishedAt` | Instant? | |

`ServerRunStatus`는 `execution`의 새 열거형입니다(Redis 작업 상태라 DB 컬럼 없음).

**`SubmissionResponse`(필드 추가)**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `ahead` | Int? | `QUEUED`이고 대기열에 있을 때 앞에서 기다리는 수, 그 밖 null |
| `isLate` | Boolean | 과제 마감 뒤 접수(`submittedAt > dueAt`). 마감이 없으면 false |
| `results` | `List<SubmissionResultResponse>` | 테스트케이스 `seq` 순. 채점 시작 전에는 빈 목록 |

- 생성 함수를 `forStudent`·`forTeacher`로 나눕니다. 차이는 `results`의 HIDDEN 값뿐입니다.
- `teacherEditRatio`는 그대로 둡니다. 뜻은 '제출 코드 중 교사가 원격 편집으로 입력한 글자 비율(0~1)'이고, LIVE-08 전까지 항상 0입니다.

**`SubmissionResultResponse`(필드 추가)**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `kind` | TestCaseKind | `SAMPLE`·`HIDDEN`. 학생 화면이 숨김 케이스를 '숨김 n'으로 표시 |
| `seq` | Short | 케이스 순서 |
| `errorLine` | Int? | 학생 코드 기준 줄 |
| `errorMessage` | String? | 오류 원문 앞 2,000자. 학생에게는 SAMPLE만 |

- `from(result, isSampleCase)`를 `forStudent`·`forTeacher`로 바꿉니다. `forStudent`의 HIDDEN 케이스는 `testCaseId`·`kind`·`seq`·`status`와 `errorType`·`errorLine`(11/29 사용자 결정, server `935f3f9`)만 채우고 나머지는 null입니다. 과제·자유 연습 공통이고 칸은 그대로라 응답 모양은 바뀌지 않습니다.
- `TestCaseKind`를 `problem.domain`에서 `shared`로 옮깁니다(`PrimmStage`와 같은 이유).
- V1 `submission_result`에 없던 `error_line integer CHECK (error_line > 0)`, `error_message text`를 11/11 db-artifacts V2로 더했습니다.

**`SubmissionSummaryResponse`(새, 목록용).** 목록에서 코드(최대 50,000자)를 빼려고 둡니다.

| 필드 | 타입 |
| --- | --- |
| `id`, `userId`, `problemVersionId` | Long |
| `assignmentId` | Long? |
| `language` | String |
| `status` | SubmissionStatus |
| `passedCount`, `totalCount` | Short? |
| `isLate` | Boolean |
| `submittedAt` | Instant |
| `judgedAt` | Instant? |

## 오류 코드

| 코드 | 상태 | 문구 | 언제 |
| --- | --- | --- | --- |
| `SUBMISSION_ALREADY_PENDING` | 409 | 앞에 낸 코드를 채점하고 있어요. 결과가 나오면 다시 제출해 주세요. | 학생의 `QUEUED`·`JUDGING` 제출이 이미 있을 때 |
| `SERVER_RUN_ALREADY_QUEUED` | 409 | 앞에 누른 실행이 아직 끝나지 않았어요. | 학생의 서버 실행이 대기·실행 중일 때(제출 접수에서도 같은 코드) |
| `SERVER_RUN_BLOCKED_BY_SUBMISSION` | 409 | 앞에 낸 코드를 채점하고 있어요. 결과가 나오면 다시 실행해 주세요. | 학생의 `QUEUED`·`JUDGING` 제출이 있을 때의 서버 실행 접수 |
| `PROBLEM_VERSION_NOT_AVAILABLE` | 409 | 이 문제는 지금 풀 수 없어요. 화면을 새로 고쳐 주세요. | `problemVersionId`가 이 학생이 이 과제에서 풀 수 있는 버전이 아닐 때(교사가 도전·연습 문제 배정을 취소함 등). learning.md `activity-answers` POST(취소된 진로의 활동)도 같은 코드 |

429 `RATE_LIMITED`는 README의 공통 코드를 씁니다.

## 확장 지점

| 기능 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| JUDGE-08 Runno | `browser-runs` | 브라우저 실행 여부를 언어 데이터(`browser_engine`)로 고르므로, JavaScript·C·C++에 엔진을 지정하면 `browser-runs`가 받고 `server-runs`는 거부합니다. API 변경 없음 |
| PRIMM-06 서버 추적 | 채점 대기열의 새 작업 종류(예: `trace:{activityId}`) | 대기열 멤버에 종류 접두어가 있고, 추적 기록은 문제 공개 때 problems가 만드는 것이라 학생 API가 늘지 않습니다. `code_run`의 서버 TRACE 금지는 그대로 |
| LIVE-08 교사 입력 비율 | 제출 접수 때 workspace의 교사·학생 입력 글자 수로 `teacher_edit_ratio` 계산 | 컬럼과 응답 필드가 이미 있고 지금은 0 |
| ADM-11 학기 마감 | 공통 접수 조건에 '분반 마감이면 409' 한 줄(코드는 organization.md) | 접수 조건이 한 곳이고, 오류 코드 추가는 호환되는 변경 |
| OPS-04 시스템 상태 | 대기열 길이(`ZCARD`), 대기 시간, 엔진 오류율 | 대기열이 Redis 키 2개이고, 같은 값을 Prometheus 지표로 먼저 냅니다(NFR-08) |
| OPS-03 런타임 재검증 | 모범 답안 검증 작업을 일괄로 채점 대기열에 | 검증이 이미 같은 대기열·처리를 씁니다 |
| OPS-02 품질 점검 | 문제 버전별 정답률 집계 | `submission_problem_status_idx`로 서버 내부에서 셉니다 |
| DASH-07 표절 유사도 | 같은 문제 제출 코드 비교 | 제출 코드를 모두 보관하고, 코드 정규화 규칙을 이어서 씁니다 |
| DASH-10 AI 부진 분석 | 실행·제출의 오류 유형 경향 | 실행도 `error_type`과 함께 기록합니다 |
| 실행 언어 관리 화면 | `programming_language` 데이터 | 언어 추가는 언어 목록과 래퍼 템플릿만으로 됩니다(JUDGE-10, OPS-05) |

## 결정과 이유

- **실행·제출은 과제 아래 경로:** 범위 검사를 과제 하나(분반·공개일·풀 수 있는 버전)로 끝내고, 학생에게 공개 전 과제는 404로 learning.md와 같게 다룹니다.
- **차시는 server가 정함:** 클라이언트가 보낸 차시 ID를 검증하는 것보다 진행 중 차시를 읽는 쪽이 짧고 조작할 수 없습니다.
- **서버 실행은 Redis 작업:** `code_run.outcome`이 NOT NULL이고 출력은 기록 대상이 아니어서, 끝난 뒤 `code_run` 한 행만 씁니다. ID는 README의 정수 ID 규칙에 맞춰 `INCR`로 주고, `executor_ref`는 따로 UUID를 써서 Redis가 비어 번호가 다시 시작해도 기존 행과 겹치지 않게 합니다.
- **순번 점수는 순서 번호, 재시도는 재삽입 없음:** '줄어드는 방향으로만'을 서버가 보장하고, web의 최솟값 표시는 한 번 더 막는 장치입니다.
- **멱등 조회를 가장 먼저:** 응답을 못 받고 다시 보낸 요청이 대기 1건 규칙에 걸려 409가 되지 않게 합니다.
- **HIDDEN은 상태와 오류 종류·줄까지(11/29 사용자 결정):** 설계 때는 학생 코드가 숨김 입력을 예외 이름·오류 줄·실행 시간·메모리에 실어 내보낼 수 있어(예: 입력값을 이름으로 한 예외) 모두 뺐습니다. 11/29 에 학생이 숨김 테스트에서 난 오류를 고칠 수 있게 오류 종류(예외 이름)와 학생 코드 기준 줄을 보이기로 정했고, 입력·기대 출력·실제 출력·오류 원문·시간·메모리는 그대로 숨깁니다(requirements JUDGE-14). 예외 이름은 학생 코드가 정할 수 있어(`[A-Za-z0-9_.$]` 100자) 이름에 숨김 입력 일부를 담을 수 있으므로, 학생에게는 언어 표준 예외 이름과 `OutputLimitExceeded`만 보내고(`SubmissionResultResponse.STUDENT_ERROR_TYPES`) 그 밖의 이름은 null 입니다(11/29 사용자 결정 - web 은 '실행 오류'와 줄). 교사 응답은 원래 이름 그대로입니다.
- **결과 상세는 GET으로만:** STOMP에 결과를 실으면 학생용·교사용 값을 두 곳에서 골라야 합니다.
- **시도 판정은 저장하지 않음:** 직전 1건 비교라 인덱스 한 번이면 되고, 스키마를 바꾸지 않습니다. 느려지면 그때 지문 컬럼을 추가합니다.
- **목록은 `/api/me/submissions`와 `/api/sections/{sectionId}/submissions`:** 학생 본인과 분반 운영의 범위가 달라 경로를 나누고, 항목은 코드를 뺀 `SubmissionSummaryResponse`로 줍니다.
- **Redis 키는 `exec:` 접두어로 모음(빈도 제한 제외):** 빈도 제한은 README 규칙대로 `rate:run:{userId}`·`rate:submit:{userId}`이고, design.md의 `run:rate:{userId}`를 대신합니다. `submit:rate:{userId}`(3분 창 반복 제출 신호)는 빈도 제한이 아니며 dashboard.md가 이벤트로 관리합니다.
- **출력 초과는 상태를 늘리지 않음(결정됨(11/29)):** `submission.status`·`code_run.outcome` CHECK에 출력 초과 값이 없어, 스키마를 바꾸지 않고 `RUNTIME_ERROR` + `errorType`으로 나타냅니다.
