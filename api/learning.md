# 과제·학습 활동 API

2026-11-02 작성 · 공통 규칙은 [README](README.md)를 따릅니다.

| 항목 | 내용 |
| --- | --- |
| 요구사항 | PRIMM-02~05·07~10 (PRIMM-01은 학생 화면 표시만, 출제는 [problems.md](problems.md). PRIMM-09 전송은 [dashboard.md](dashboard.md)) |
| server 패키지 | `assignment` |
| 관련 테이블 | 쓰기: `assignment`, `assignment_branch_rule`, `assignment_progress`, `activity_response` / 읽기(problems 서비스 `findUsableVersion`·`solveContent`·`activities`·`problemSummaries` 경유): `problem`, `problem_version`, `problem_activity`, `test_case`, `programming_language` |
| 스키마 변경 | `activity_response.assignment_id` 추가와 고유 제약 변경 - 11/11 결정으로 db-artifacts `V2__activity_answer_assignment_and_result_errors.sql`(V1 수정 대신 새 파일)에 넣었습니다 |
| 주차 | 2주 (교사의 응답 열람은 3주 11/20 DASH-02와 함께, PRIMM-10은 4주 조건부) |

## 개요

- 담당 교사가 분반에 공개된 문제 버전을 과제로 배정합니다(순서·공개일·마감일·게시판 공개 기준). 같은 버전은 분반마다 한 번(`UNIQUE (section_id, problem_version_id)`)이고, 다른 분반에는 다른 기간으로 따로 배정합니다.
- 학생은 홈(`/api/me/assignments`)에서 공개된 과제만 봅니다. 과제에 들어오면 `open`으로 처음 연 시각을 남기고, 풀이 화면 묶음(`solve-view`) 하나로 지문·예제·템플릿·활동을 받습니다. 예측·조사 질문 응답은 `activity-answers`로 보냅니다. 코드 문서는 [workspace.md](workspace.md), 실행·제출은 [execution.md](execution.md)입니다.
- 학생별 진행은 `assignment_progress`의 MAIN 행 하나입니다. `open`이 만들고, 첫 통과가 `passedAt`을 채웁니다. 홈 상태, 대시보드 진행률(DASH-01), 게시판 공개 기준 `AFTER_SOLVE`(BOARD-04)가 모두 이 값을 씁니다.
- PRIMM-10(4주 조건부): 과제마다 심화·보충 규칙을 두고, 채점 완료 이벤트와 30초 주기 작업이 판정해 ENRICH·REMEDIAL 행을 더합니다. 학생에게는 `CHALLENGE`(도전 문제)·`PRACTICE`(연습 문제)로만 보입니다.

## 엔드포인트 요약

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/sections/{sectionId}/assignments` | 분반 과제 목록(교사) | 분반 운영 | PRIMM-08 | 구현됨 |
| POST | `/api/sections/{sectionId}/assignments` | 과제 배정 | `ASSIGNMENT_MANAGE` @ 분반 교사 | PRIMM-08 | 구현됨 |
| PUT | `/api/assignments/{assignmentId}` | 기간·게시판 공개 기준 변경 | `ASSIGNMENT_MANAGE` @ 분반 교사 | PRIMM-08, BOARD-04 | 구현됨 |
| PUT | `/api/sections/{sectionId}/assignment-order` | 과제 순서 저장 | `ASSIGNMENT_MANAGE` @ 분반 교사 | PRIMM-08 | 구현됨 |
| DELETE | `/api/assignments/{assignmentId}` | 배정 해제 | `ASSIGNMENT_MANAGE` @ 분반 교사 | PRIMM-08 | 구현됨 |
| GET | `/api/me/assignments` | 학생 홈 과제 목록·상태 | 본인 | PRIMM-08·10 | 구현됨 |
| POST | `/api/assignments/{assignmentId}/open` | 처음 연 시각 기록 | 분반 학생 | PRIMM-08·10 | 구현됨 |
| GET | `/api/assignments/{assignmentId}/solve-view` | 풀이 화면 묶음 | 분반 학생 | PRIMM-01~05·07, JUDGE-01·02 | 구현됨 |
| POST | `/api/assignments/{assignmentId}/activity-answers` | 예측·조사 질문 응답 | 분반 학생 | PRIMM-02·05 | 구현됨 |
| GET | `/api/assignments/{assignmentId}/activity-answers` | 학생 한 명의 응답 열람 | `CLASS_RECORD_VIEW` @ 분반 운영 | PRIMM-02·05 | 구현됨(11/20, DASH-02) |
| PUT | `/api/assignments/{assignmentId}/branch-rules` | 심화·보충 규칙 저장 | `ASSIGNMENT_MANAGE` @ 분반 교사 | PRIMM-10 | 구현됨(11/23) |
| GET | `/api/assignments/{assignmentId}/student-tracks` | 학생별 진행·진로 | `CLASS_RECORD_VIEW` @ 분반 운영 | PRIMM-10 | 구현됨(11/23) |
| POST | `/api/assignments/{assignmentId}/student-tracks` | 진로 직접 배정 | `ASSIGNMENT_MANAGE` @ 분반 교사 | PRIMM-10 | 구현됨(11/23) |
| POST | `/api/student-tracks/{trackId}/cancel` | 진로 배정 취소 | `ASSIGNMENT_MANAGE` @ 분반 교사 | PRIMM-10 | 구현됨(11/23) |

공통 범위 규칙

- 과제의 범위는 `assignment.section_id`의 분반입니다. 분반 학생에게 공개일 전 과제(`opensAt > now`)는 없는 것처럼 404입니다. 교사·조교는 공개일과 상관없이 봅니다.
- 학생 화면용 엔드포인트(`open`, `solve-view`, `activity-answers` POST)를 분반 운영이 부르면 403입니다(볼 수는 있지만 학생 동작은 아님).
- 학생에게 가는 응답과 STOMP 메시지에는 아래 값이 없습니다: 숨김 테스트케이스, PREDICT 정답, 모범 답안, 진로 규칙의 조건, `ENRICH`·`REMEDIAL`과 '심화'·'보충'이라는 말, 남은 시간(카운트다운), 확인 필요 신호, 다른 학생의 기록.

## 엔드포인트 상세

### 과제 배정(교사)

#### GET `/api/sections/{sectionId}/assignments`

- 응답: 200 `{ "items": [SectionAssignmentResponse] }`, `seq` → `id` 순. 공개일 전 과제도 포함합니다.
- `studentCount`·`openedCount`·`passedCount`는 지금 수강 중인 학생(`left_at IS NULL`)의 MAIN 행 기준입니다.
- 학생은 이 경로 대신 `/api/me/assignments`를 씁니다(교사 목록에는 다른 학생의 집계가 있어 학생이 부르면 403).

#### POST `/api/sections/{sectionId}/assignments`

- 요청 `CreateAssignmentRequest`(바뀜: `seq` nullable) → 201 `AssignmentResponse`
- `problemVersionId`는 호출자가 볼 수 있는 문제의 버전이어야 합니다(problems `findUsableVersion(userId, problemVersionId)`). 볼 수 없으면 404, 공개 전(`publishedAt` null)이면 409 `PROBLEM_NOT_PUBLISHED`.
- 같은 분반에 같은 버전이면 409 `ASSIGNMENT_DUPLICATE`. 동시 요청은 고유 제약 위반을 같은 코드로 바꿉니다. **다른 분반에는 같은 버전을 다른 기간으로 배정할 수 있습니다(PRIMM-08 수용 기준).**
- `opensAt`·`dueAt`: null이면 각각 '바로 공개'·'마감 없음'. 둘 다 있고 `opensAt >= dueAt`이면 400 `VALIDATION_FAILED`(`dueAt`). DB `assignment_period`는 마지막 방어선입니다.
- `seq`가 null이면 분반의 가장 큰 `seq` + 1(맨 뒤). 같은 `seq`가 생겨도 `id` 순으로 정렬하고, 순서 저장 때 1부터 다시 매깁니다.

#### PUT `/api/assignments/{assignmentId}`

- 요청 `UpdateAssignmentRequest`(바뀜: `seq` 제거) → 200 `AssignmentResponse`. 문제 버전은 바꾸지 않습니다('결정과 이유').
- 순서는 이 엔드포인트로 바꾸지 않고 `assignment-order`로만 바꿉니다(바꾸는 길을 하나로).
- 공개일을 미래로 미루면 학생 화면에서 사라지고, 학생 기록은 그대로 남습니다. 마감일을 바꿔도 이미 낸 제출은 바뀌지 않습니다.
- `boardPolicy`를 바꿀 때 `boardReleasedAt`은 건드리지 않습니다. 교사 공개 동작과 공개 판단은 [community.md](community.md)입니다.

#### PUT `/api/sections/{sectionId}/assignment-order`

- 요청 `SaveAssignmentOrderRequest` → 204. 목록 순서대로 `seq`를 1부터 한 트랜잭션에서 다시 매깁니다.
- 목록 안에 같은 ID가 두 번 있으면 400 `VALIDATION_FAILED`. 목록이 분반의 지금 과제 ID 집합과 다르면(그 사이 추가·해제됨) 409 `ASSIGNMENT_ORDER_MISMATCH`이고, 웹은 목록을 다시 받습니다. 웹은 순서를 보낸 뒤 다시 받은 새 목록이 올 때까지 다음 옮기기를 막습니다(11/15 코드 검토).

#### DELETE `/api/assignments/{assignmentId}`

- 204. 학생 진행 행, 활동 응답(`activity_response.assignment_id`, db-artifacts V2), 제출(execution `hasSubmissions(assignmentId)`), 수업 기록(`lesson_state_log.assignment_id`, LIVE-04 원격 열기), AI 대화(`ai_conversation.assignment_id`, db-artifacts V6) 중 하나라도 있으면 409 `ASSIGNMENT_IN_USE`. 수업 기록은 lesson 서비스가 없어 외래 키 위반으로 알아내고, 외래 키 위반은 모두 같은 코드로 바꿉니다.
- 함께 지우는 것(학생 기록이 아닌 설정): 이 과제의 `assignment_branch_rule`, 과제별 AI 힌트 규칙(ai 서비스 `deleteAssignmentRules(assignmentId)` 호출, [ai.md](ai.md) - AI 영역과 함께 넣음, 11/12 구현에는 아직 없음).
- 학생 기록이 있는 과제를 학생 화면에서 치우려면 공개일을 미룹니다(숨김 컬럼은 '확장 지점').

### 학생 학습

#### GET `/api/me/assignments`

- 응답: 200 `{ "items": [MyAssignmentResponse] }`. 지금 수강 중이고 마감되지 않은(`archived_at IS NULL`, `/api/me/sections`와 같은 기준) 분반의 **공개된 과제만**(`opensAt` null 또는 `<= now`), `sectionId` → `seq` → `id` 순.
- `status`(홈 상태 3종, 위에서부터 먼저 맞는 것): MAIN `passedAt` 있음 → `PASSED`, `firstOpenedAt` 있음 → `IN_PROGRESS`, 그 밖(행 없음 포함) → `TODO`.
- 진행률은 `PASSED` 수 ÷ `items` 수입니다(웹 계산). 대시보드 진행률(DASH-01)과 같은 기준입니다.
- 마감 표시는 `dueAt`으로 웹이 정합니다. 분반 이름과 학생용 분반 설정은 `/api/me/sections`([organization.md](organization.md))입니다.
- `tracks`(4주 조건부, 구현(11/23)): 열렸고 취소되지 않은 진로만, `CHALLENGE`·`PRACTICE`로 보냅니다.

#### POST `/api/assignments/{assignmentId}/open`

- 요청 `OpenAssignmentRequest`(본문 생략 가능, `track` null이면 `MAIN`) → 204
- 그 진로의 행이 없으면 만들고(`INSERT … ON CONFLICT DO NOTHING`), `firstOpenedAt`이 null이면 서버 시각으로 채웁니다. 두 번째부터는 아무것도 바꾸지 않습니다(멱등).
- 이 시각이 PRIMM-10 시간 조건의 기준입니다. 상태를 바꾸므로 GET(`solve-view`)과 나눴습니다(SEC-02).
- `CHALLENGE`·`PRACTICE`는 배정되어 있고 취소되지 않았을 때만 됩니다. 배정된 적 없으면 404, 취소됐으면 409 `PROBLEM_VERSION_NOT_AVAILABLE`(`canSolve`와 같은 규칙).
- 웹 순서: 풀이 화면에 들어올 때 `open` → `solve-view`(`open`이 끝난 뒤, 실패해도 풀이는 보임). 응답·통과 뒤 다시 받을 때는 `open` 없이 `solve-view`만 받습니다. 교사 원격 열기(LIVE-04)로 들어와도 같습니다.

#### GET `/api/assignments/{assignmentId}/solve-view?track=MAIN`

- 응답: 200 `AssignmentSolveViewResponse`. `track` 생략 시 `MAIN`. 상태를 바꾸지 않습니다.
- `track`이 `CHALLENGE`·`PRACTICE`면 진로 규칙의 대상 문제 버전으로 같은 모양을 채웁니다. 배정된 적 없는 진로는 404, 취소된 진로는 409 `PROBLEM_VERSION_NOT_AVAILABLE`.

| 묶는 것 | 출처 | 학생에게서 빼는 것 |
| --- | --- | --- |
| 과제(기간·상태·진로 목록) | `assignment`, `assignment_progress` | 진로 규칙 조건, `ENRICH`·`REMEDIAL`, 남은 시간 |
| 제목 | problems `problemSummaries` | — |
| 지문·입력 방식·함수 시그니처·제한 | problems `solveContent` | — |
| 허용 언어 정보 | problems `solveContent`(허용 ∩ 활성, 순서 유지) | 채점 래퍼·타입 대응·엔진 런타임(이미 `ProgrammingLanguageResponse`에 없음) |
| 언어별 템플릿 코드 | problems `solveContent`(허용 언어만) | — |
| 공개 예제 | problems `solveContent`(`SAMPLE`만) → 학생용 `SampleTestResponse` | `HIDDEN` 케이스 전부(JUDGE-02), `weight` |
| 활동(`seq` 순) | problems `activities`(정답 포함 원본) | 아래 허용 목록 밖의 키(정답 `answer` 포함) |
| 내 활동 응답 요약 | `activity_response`(이 과제 것만, db-artifacts V2(11/11)) | 다른 학생 응답 |

활동 `content`는 **허용 목록에 있는 키만 복사**합니다. 정답이나 problems.md가 나중에 더하는 키는 이 표에 넣기 전까지 학생에게 가지 않습니다.

| 단계 | 학생에게 보내는 키 | 쓰임 |
| --- | --- | --- |
| PREDICT | `questions[].key`, `prompt`, `input`, `fields[].key`, `fields[].label` | 질문 표시, `input`으로 템플릿 코드를 실행해 예측과 나란히 표시(PRIMM-02) |
| INVESTIGATE | `language`, `input`, `checkpoints[].key`, `line`, `hit`, `watch`, `description`, `question`, `fields[].key`, `fields[].label` | `language`의 템플릿 코드를 `input`으로 브라우저에서 추적하고, `line`의 `hit`번째 실행에 도달하면 설명·질문 표시(PRIMM-05) |
| RUN·MODIFY·MAKE | `task` | 할 일 안내 |

- `codeStart`(PRIMM-07): 늘 `STARTER`(템플릿 코드로 시작)입니다. 11/29 사용자 결정으로 제작(`MAKE`)만 있는 버전도 빈 코드 대신 언어별 템플릿 코드로 시작합니다(server `bb4daa7`, requirements PRIMM-01·07). `EMPTY`는 열거형에 남기되 보내지 않고(하위 호환), learning 내부 함수 `codeStart(problemVersionId)`는 지웠습니다. 코드 문서는 [workspace.md](workspace.md)가 그 언어의 템플릿 코드로 만듭니다. 자유 연습은 PRAC-02 문장('빈 코드로 열어')대로 빈 코드 그대로입니다([practice.md](practice.md)).
- 예측·실행·조사 단계(PRIMM-02~04)의 코드는 `starterCode`를 읽기 전용으로 보여 줍니다. 실행은 `languages[].browserEngine`이 있으면 브라우저에서 하고 `browser-runs`로 기록, 없으면(Kotlin·Java) `server-runs`로 서버에서 합니다([execution.md](execution.md)). PREDICT `input` 실행은 `stage = RUN`으로 보냅니다(실행 기록에 PREDICT 단계가 없음). 조사 추적만 INVESTIGATE `language`(`liveTrace` 언어)로 한정합니다.
- Python 브라우저 실행·조사 추적은 같은 Pyodide 라 지원 iPadOS 는 26 이상입니다(11/29 사용자 결정, requirements NFR-07 - 11/12 시뮬레이터에서 iOS 18.2 Safari 는 Pyodide 준비가 실패, [ADR-003](../adr/003-browser-debugger.md)).
- Python FUNCTION 문제의 브라우저 실행(PRIMM-02·03 템플릿 실행, INVESTIGATE `input`)은 web이 Python 래퍼를 가집니다(구현에서 정함(11/11), 결정됨(11/29) - 방식 (나)). web `src/run/runner.py`의 `run_code`가 인자 JSON 배열로 `functionSignature.name` 함수를 불러 반환값을 공백 없는 JSON으로 돌려줍니다. 브라우저 실행 언어가 Python 하나라 `solve-view`에 `harness_template`을 싣지 않습니다.
- 예측 전 실행 잠금은 **server가 보장하지 않습니다.** Python은 브라우저에서 실행되어 막을 수 없기 때문입니다. 웹이 앞의 PREDICT 활동의 `latestAnswer`가 null이면 실행 활동의 실행 버튼과 조사 활동의 따라가기 버튼을 잠급니다(조사 잠금은 11/12 결정 - 추적도 템플릿을 실행해 출력이 보이므로).
- 코드 문서 ID·연결 토큰은 [workspace.md](workspace.md), 내 제출 기록은 [execution.md](execution.md)를 따로 부릅니다.

#### POST `/api/assignments/{assignmentId}/activity-answers`

- 요청 `SubmitActivityAnswerRequest`(바뀜) → 201 `ActivityAnswerResponse`
- `activityId`는 이 과제의 문제 버전이나 진로 규칙 대상 버전의 `PREDICT`·`INVESTIGATE` 활동이어야 합니다. 아니면 400 `VALIDATION_FAILED`(`activityId`). 진로 대상 버전인데 나에게 배정된 적 없으면 같은 400, 취소됐으면 409 `PROBLEM_VERSION_NOT_AVAILABLE`(`canSolve`와 같은 규칙).
- `answers` 검사(SEC-06·13, 제안값)

| 항목 | 규칙 |
| --- | --- |
| 키 | 활동 `content`에 있는 질문·조사 지점·필드 키만. 모르는 키는 400(`answers.q1.out`) |
| PREDICT | 모든 질문의 모든 필드를 한 번에 답함(퀴즈 한 번 = 시도 한 번) |
| INVESTIGATE | 도달한 조사 지점만 답해도 됨(조사 지점 일부) |
| 크기 | 질문 20개(기존 `@Size`), 질문당 필드 10개, 값 1~200자 |

**빈도 제한**(제안값)

| 이름 | 한도 | 창 | 넘을 때 |
| --- | --- | --- | --- |
| `activity-answer` | 학생당 30회 | 60초 | 429 `RATE_LIMITED` |

- `attemptNo`: 이 과제에서 내 같은 활동 응답의 최대 + 1. 고유 제약(`assignment_id, activity_id, user_id, attempt_no`, db-artifacts V2(11/11)) 충돌이면 다음 번호로 최대 5번까지 다시 매기고, 그래도 겹치면 409 `ACTIVITY_ANSWER_CONFLICT`('답을 한꺼번에 여러 번 보냈어요. 잠시 뒤 다시 내 주세요.')입니다(PRIMM-02 시도 번호, 11/11 침해 테스트에서 동시 세 건 이상이 500이던 것을 고침). 멱등 키는 두지 않고, 웹이 응답을 받을 때까지 보내기 버튼을 잠급니다.
- `isCorrect`: problems `activities`의 정답이 있는 필드만 앞뒤 공백을 지우고 그대로 비교해 모두 같으면 true. 보낸 필드 중 정답이 있는 것이 없으면 null. 응답에 정답 원문은 넣지 않습니다.
- `assignment_id`(db-artifacts V2(11/11))는 경로 과제로, `lessonId`(DB `session_id`)는 요청에서 받지 않고 분반의 진행 중 차시가 있으면 server가 채웁니다(lesson `findActiveLessonId(sectionId)`).
- 마감 뒤에도 받습니다(제안값, 제출과 같은 규칙).
- 웹은 PREDICT·INVESTIGATE 응답 뒤 `solve-view`를 다시 받아 `latestAnswer`·`answeredKeys`로 답한 상태를 맞춥니다(다른 탭에 갔다 와도 유지, 11/15 코드 검토).

#### GET `/api/assignments/{assignmentId}/activity-answers?userId={userId}&page=0&size=20`

- 응답: 200 `PageResponse<ActivityAnswerResponse>`, `createdAt` 내림차순. `userId` 필수.
- `assignment_id`가 이 과제인 응답(과제 버전과 진로 대상 버전의 활동)만 줍니다(db-artifacts V2(11/11)). 같은 버전을 배정한 다른 분반의 응답은 섞지 않습니다(SEC-08). 활동 제목·정답은 problems `GET /api/problems/{problemId}/editor?versionId=`('분반 과제 문제' 범위, [problems.md](problems.md))로 잇습니다.
- `userId`는 이 분반에 학생으로 속했던 사람(organization `wasStudent(sectionId, userId)`)이면 탈퇴·이동 뒤에도 됩니다(ADM-09 기록 유지). 아니면 404.
- 대시보드 학생 상세([dashboard.md](dashboard.md))가 예측·조사 응답을 보여 줄 때 이 엔드포인트를 가리킵니다.
- 구현(11/20): `LearningController.listActivityAnswers` → `LearningService.studentAnswers`. 학생 403, 관리자 403, 다른 학교 교사·없는 과제·이 분반 학생이 아니었던 사람 404, `userId` 없으면 400. web 학생 상세는 과제마다 '응답 보기'로 50개까지 받습니다.

### 맞춤 진로(PRIMM-10, 4주 조건부)

#### PUT `/api/assignments/{assignmentId}/branch-rules`

- 요청 `SaveBranchRulesRequest` → 200 `{ "items": [AssignmentBranchRuleResponse] }`
- 과제의 진로 규칙을 통째로 저장합니다. 목록에 있는 진로는 저장(있으면 같은 행을 고침), 목록에 없는 진로는 지웁니다. 빈 목록이면 모두 지웁니다.

| 검사 | 실패 |
| --- | --- |
| `branch`는 `ENRICH`·`REMEDIAL`, 진로마다 하나 | 400(`rules[1].branch`) |
| ENRICH는 `passedWithinMinutes`·`maxAttempts` 중 하나 이상, 보충 항목은 null | 400 |
| REMEDIAL은 `notPassedAfterMinutes`·`failedAttempts` 중 하나 이상, 심화 항목은 null | 400 |
| 대상 문제 버전: 호출자가 볼 수 있고 공개됨, 과제 자신의 버전이 아니고 두 진로의 대상이 서로 다름 | 404 / 409 `PROBLEM_NOT_PUBLISHED` / 400 |
| 취소되지 않은 배정 학생이 있는 진로의 대상 변경·삭제 | 409 `BRANCH_RULE_IN_USE` |

- 조건만 바꾸는 것은 언제든 됩니다. 이미 배정된 학생은 그대로이고, 다음 판정부터 새 조건을 씁니다. 새로 만든 규칙은 다음 판정 작업부터 이미 조건을 넘은 학생에게도 적용됩니다.
- 대상 문제 버전을 바꾸거나 진로를 지우면, 그 진로의 (모두 취소된) 진행 행 `firstOpenedAt`을 저장할 때 비웁니다(11/29 사용자 결정 '대상이 바뀐 채 다시 배정하면 비움', server `0d03d23`). 진행 행에 대상 버전 칸이 없어 다시 배정하는 순간에는 대상이 바뀌었는지 알 수 없으므로 규칙 저장 때 비우는 보수적인 방식이고, 그래서 취소된 동안에도 `firstOpenedAt`이 null 이며 A → B → A 처럼 원래 대상으로 돌아와도 비워집니다([결정 대기](open-questions.md) '11/29 구현에서 생긴 확인').

#### GET `/api/assignments/{assignmentId}/student-tracks`

- 응답: 200 `{ "items": [AssignmentProgressResponse] }`. 지금 이 분반을 수강하는 학생의 MAIN·ENRICH·REMEDIAL 행(취소 포함)입니다. 분반을 떠난 학생의 행은 DB 에 남지만 이 목록에서는 뺍니다(11/29 사용자 결정, server `aa292bd`, web 학생별 진행 카드 `f3dcdfd`). 학생 표시 이름은 분반 명단([organization.md](organization.md))과 `userId`로 잇습니다.
- 대시보드의 학생별 경로(기본·심화·보충) 표시는 이 데이터(또는 같은 서비스)를 씁니다.

#### POST `/api/assignments/{assignmentId}/student-tracks`

- 요청 `AssignStudentTrackRequest` → 새로 만들면 201, 이미 있던 행이면 200 `AssignmentProgressResponse`
- `userId`는 지금 이 분반 학생이어야 합니다(아니면 404). 그 진로의 규칙이 없으면 409 `BRANCH_RULE_MISSING`.
- 취소된 행이면 `cancelledAt`을 null로, `assignedBy`를 호출자로 바꿉니다. 이미 진행 중이면 바꾸지 않고 200입니다. 조건과 상관없이 배정합니다(교사 판단).
- 새로 열리거나 다시 열리면 학생에게 `TRACK_OPENED`를 보냅니다.

#### POST `/api/student-tracks/{trackId}/cancel`

- 본문 없음 → 200 `AssignmentProgressResponse`. `trackId`는 `assignment_progress.id`이고, 범위는 그 과제 분반의 분반 교사입니다.
- MAIN 행이면 409 `TRACK_NOT_CANCELLABLE`. 이미 취소됐으면 그대로 200.
- `cancelledAt`만 채우고 학생의 코드 문서·제출은 지우지 않습니다. 취소한 진로는 자동으로 다시 배정하지 않습니다. 학생에게 `TRACK_CLOSED`를 보냅니다.

### 진행 갱신(server 작업, 2주)

- execution `SubmissionJudged`(`AFTER_COMMIT`)를 받아, 제출의 문제 버전이 과제 버전이면 MAIN 행, 진로 대상 버전이면 그 진로 행을 고릅니다. 행이 없으면 만듭니다(`firstOpenedAt`은 null로 둠).
- 그 행의 `attemptCount`·`passedAt`을 execution `attempts(userId, problemVersionId, includeRuns = false)`의 `attempts`·`firstAcceptedAt`으로 **다시 계산해 저장**합니다(정의는 아래 표의 '시도'·'통과 시각'). 더하지 않으므로 같은 이벤트를 두 번 받아도 같은 값입니다. 같은 학생 처리는 행을 `SELECT … FOR UPDATE`로 잡아 차례로 합니다. 커밋 뒤 `AssignmentProgressChanged`를 냅니다(아래 서비스 표).
- 2주에는 여기까지(홈 상태·진행률·`AFTER_SOLVE`)이고, 4주에 PRIMM-10을 하면 저장 직후 아래 판정 함수를 부릅니다.
- 2주 구현은 `passed_at`만 채웁니다(아래 '학생 학습 구현'의 진행 갱신 행, 값은 위와 같은 첫 `ACCEPTED`의 `submittedAt`). 시도 수 다시 계산·`FOR UPDATE`·`AssignmentProgressChanged`는 PRIMM-10과 함께 넣습니다(PRIMM-09 는 단계 기록만이고 11/18 DASH-01 과 함께 끝남). 구현(11/23): 아래 '맞춤 진로 구현'.

### 맞춤 진로 판정(server 작업, 4주 조건부)

판정 함수 하나를 두 곳에서 부릅니다. (1) 진행 갱신 직후 그 학생 판정. (2) 30초 주기 작업: 저장된 값으로 공개된 과제의 진행 중 MAIN 행을 모두 판정합니다(시간 조건, 이벤트 처리 실패 보충).

| 항목 | 규칙 |
| --- | --- |
| 시간 기준 | MAIN 행 `firstOpenedAt`(서버 시각, `open`). null이면 시간 조건은 판정하지 않음 |
| 통과 시각 | 처음 `ACCEPTED`인 제출의 `submittedAt`(채점이 끝난 시각이 아니라서 대기열 지연에 흔들리지 않음) |
| 시도 | 직전 시도와 코드가 다른 최종 판정 제출만, `SYSTEM_ERROR` 제외, 처음 통과까지(정의와 조회는 execution.md) |
| 심화 | 통과했고, `passedWithinMinutes`가 있으면 `passedAt − firstOpenedAt ≤ N분`, `maxAttempts`가 있으면 `시도 ≤ M`(있는 항목 모두 만족) |
| 보충 | 통과하지 않았고, `notPassedAfterMinutes`가 있으면 `now − firstOpenedAt ≥ N분` 또는 `failedAttempts`가 있으면 `시도 ≥ M`(하나라도 만족) |
| 경계값 예 | 15분 0초·3회 통과 → 심화, 15분 0.001초 또는 4회 → 아님 / 19분 59초·4회 실패 → 아님, 20분 0초 또는 5회 실패 → 보충 |
| 1분 안에 | 주기 30초라 아무것도 하지 않은 학생도 조건을 넘긴 뒤 최대 30초 + 처리 시간 안에 보충이 열림 |
| 한 번만 | `INSERT … ON CONFLICT (user_id, assignment_id, branch) DO NOTHING`. 실제로 넣은 경우에만 알림. 채점 결과와 주기 작업이 동시에 와도, 서버 2대가 같이 돌아도 한 번(ShedLock 없이 시작) |
| 취소한 진로 | 행이 남아 있어 자동 재배정 없음 |
| 보충 통과 | REMEDIAL 대상 문제를 통과하면 그 행의 `passedAt`. 학생 화면은 `PRACTICE`가 `PASSED`이면 원래 과제로 안내. MAIN 시간은 다시 재지 않음 |
| 진로 문제의 진행 | ENRICH·REMEDIAL 행의 `firstOpenedAt`·`passedAt`·`attemptCount`는 그 대상 문제 기준(진로 판정에는 쓰지 않음) |
| 대상 | 지금 수강 중인 학생, 공개된 과제, 규칙이 있는 진로 |

### 다른 영역에 주는 서비스(REST 아님)

다른 패키지는 `assignment`의 `domain`을 직접 읽지 않고 아래 서비스를 부릅니다. 이름은 가칭입니다.

| 서비스 | 쓰는 곳 | 돌려주는 것 |
| --- | --- | --- |
| `canSolve(userId, assignmentId, problemVersionId)` | execution(제출·실행 기록), workspace(문서 확보), ai(대화 만들기·질문) | `OK`(공개된 과제의 기본 버전 또는 나에게 배정되고 취소되지 않은 진로 대상), `CANCELLED`(나에게 배정됐다가 취소된 진로 대상), `NONE`(그 밖). 부르는 쪽은 `NONE`이면 404, `CANCELLED`면 409 `PROBLEM_VERSION_NOT_AVAILABLE`로 답합니다. 나에게 열리지 않은 진로 규칙이 있는지 드러나지 않게 하기 위해서입니다 |
| `codeStart(problemVersionId)` | (11/29 지움) | 11/29 사용자 결정으로 시작 코드가 늘 템플릿이라 workspace 가 부르지 않음 |
| `assignmentInfo(assignmentId)` | execution(접수 조건의 분반·공개일), workspace(문서 확보 범위의 분반·공개일, 학생 문서 목록), community(제출 게시판 `boardPolicy`·`boardReleasedAt`·`dueAt`), ai(`sectionId`) | `sectionId`, `problemId`, `problemVersionId`, 진로 대상 버전들, `opensAt`, `dueAt`, `boardPolicy`, `boardReleasedAt` |
| `assignmentsOf(sectionId)` | workspace(문서의 분반 운영 판정: 분반 과제의 기본·진로 대상 버전), community(질문 연결 문제 검사 `problemId`·`opensAt`, 선정 코드 `codeLocked`의 조회자 분반 기본 문제), ai(분반 대화 목록) | 분반 과제마다 위와 같은 값, `seq` 순 |
| `findSectionAssignment(sectionId, assignmentId)` | lesson(LIVE-04), dashboard(활동 보고), ai(규칙 저장) | 같은 분반 과제인지와 공개 여부 |
| `isAssignedToOperatedSection(userId, problemVersionId)` | problems(출제 화면 '분반 과제 문제' 범위) | 호출자가 분반 운영인 분반에 그 버전이 과제 또는 진로 대상으로 배정됐는지 |
| `hasPassed(userId, assignmentId)` | community(BOARD-04 `AFTER_SOLVE`, BOARD-09) | MAIN `passedAt` 유무 |
| `passedCount(userId)` | community(BOARD-09 뱃지 지표 `SOLVED_PROBLEMS`, 4주 조건부) | 그 학생의 MAIN `passedAt`이 있는 과제 수(진로 제외). 11/23 구현 |
| `progressOf(sectionId)` | dashboard(DASH-01 진행률, 학생별 경로) | 학생별 통과 과제 수·공개 과제 수, 과제별 진로 |
| `studentProgress(sectionId, userId)` | dashboard(DASH-02 학생 상세) | 분반 과제 전체(공개 전 포함, `seq` 순)와 그 학생의 MAIN·진로 행(취소 포함). 이동·탈퇴 학생도 이 분반 과제만 |
| `setBoardReleasedAt(assignmentId, at)` | community(BOARD-04 교사 공개·되돌리기) | `at`(null이면 되돌림)을 저장한 `AssignmentResponse` |
| 이벤트 `AssignmentProgressChanged(userId, assignmentId)` | dashboard(진행률) | 진행 갱신 커밋 뒤(AFTER_COMMIT) |
| 이벤트 `StudentTrackChanged(userId, assignmentId, branch, OPENED·CLOSED)` | dashboard | 교사 화면 갱신용(AFTER_COMMIT) |

### 수용 기준 대응

| 요구사항 | 수용 기준 | 만족하는 곳 |
| --- | --- | --- |
| PRIMM-01 | 교사가 바꾼 활동 순서가 학생 화면에 반영 | `solve-view` 활동을 `seq` 순으로 |
| PRIMM-02 | 시도 번호와 함께 기록, 예측과 실행 결과 나란히 | `activity-answers` POST의 `attemptNo`, `solve-view`의 `latestAnswer`·PREDICT `input`(실행은 execution.md, `stage = RUN`) |
| PRIMM-03 | 템플릿 코드의 실행 결과 표시 | `solve-view`의 `starterCode`·`languages`, 실행은 `browserEngine`에 따라 execution.md의 `browser-runs`·`server-runs` |
| PRIMM-04 | 단계별 변수 값, 상한에서 멈춤 | 브라우저 몫. server는 `liveTrace`와 INVESTIGATE `language`·`input`·조사 지점만 |
| PRIMM-05 | "4번 줄 세 번째 실행"에서 질문 표시, 응답 기록 | INVESTIGATE `line`·`hit`, `activity-answers` POST |
| PRIMM-07 | 수정 과제는 시작 코드가 채워짐, 채점 결과 표시 | `codeStart` + workspace.md 문서 확보, 채점은 execution.md |
| PRIMM-08 | 같은 문제를 두 분반에 다른 기간으로 | 분반 A·B에 같은 `problemVersionId`로 각각 POST, 고유 제약은 분반 안에서만 |
| PRIMM-10 | 경계값, 1분 안에 보충, 두 번 배정 없음, 학생별 경로 | '맞춤 진로 판정' 표, `student-tracks` GET |
| JUDGE-02 | 학생 응답에 숨김 테스트케이스 없음 | `solve-view`의 `sampleTests`는 `SAMPLE`만 |
| DASH-09 | 학생 화면에 신호 없음 | 학생 응답·메시지에 신호 필드 없음 |

### 학생 학습 구현(구현에서 정함(11/11))

| 항목 | 구현 |
| --- | --- |
| 범위 | assignment `StudentAssignments.requireStudent`(분반 학생·공개일), 실행·제출의 `requireSolvable`도 이것을 거칩니다. 진로(`track` `CHALLENGE`·`PRACTICE`)는 11/23 PRIMM-10과 함께 넣었습니다(배정된 적 없으면 404, 취소됐으면 409 - 아래 '맞춤 진로 구현') |
| 풀이 내용 | problems `SolveContents.solveContent`(공개 버전만, 허용 ∩ 활성 언어 순서, 그 언어 템플릿, 공개 예제 - 학생에게 보내도 되는 값만)와 활동 원본 `SolveContents.activities`(공개 버전만, ⚠️ 정답 포함, learning만 - 11/15 코드 검토로 나눔). 활동 `content`는 assignment `StudentContents`가 위 표의 키만 복사합니다 |
| 열기 | `INSERT … ON CONFLICT DO NOTHING` 뒤 `first_opened_at IS NULL`일 때만 채우는 조건부 UPDATE(멱등, 204) |
| 응답 | 검사는 `AnswerRules`(PREDICT 모든 질문·필드, INVESTIGATE 질문 있는 조사 지점만, 모르는 키·빠진 칸·1~200자, 오류 경로 `answers.q1.out`). 시도 번호는 최대 + 1을 짧은 트랜잭션으로 저장하고 고유 제약에 걸리면 다음 번호로 최대 5번(`SAVE_TRIES`)까지 다시 매깁니다(커밋 전 같은 번호를 기다린 뒤 다시 매김·동시 두 건은 `LearningApiTest`로 확인). 겹칠 때마다 다른 요청 하나가 저장되므로 동시 5건까지는 모두 받고, 그보다 많아 5번이 모두 겹치면 500이 아니라 409 `ACTIVITY_ANSWER_CONFLICT`입니다(11/11, 웹은 응답을 받을 때까지 보내기 버튼을 잠금). 응답에 정답 원문은 없습니다 |
| 진행 갱신 | execution `SubmissionJudged`(최종 판정 반영 트랜잭션에서 냄)를 `ProgressUpdates`가 커밋 뒤 새 트랜잭션으로 받아, `ACCEPTED`면 MAIN 행을 만들고 `passed_at`이 비었을 때만 그 제출의 접수 시각(`submittedAt`, 위 '맞춤 진로 판정' 표의 '통과 시각'과 같은 정의 - 대기열 지연과 무관)을 씁니다. 학생당 대기 제출이 1건이라 판정이 차례로 와서 처음 쓴 값이 곧 첫 `ACCEPTED`의 `submittedAt`입니다(11/15 코드 검토로 고침 - 전에는 판정 시각). 시도 수(`attempt_count`)·맞춤 진로는 11/23 PRIMM-10과 함께 넣었습니다(아래 '맞춤 진로 구현' - 다시 계산해 저장) |
| 학생 홈(11/14, PRIMM-08) | `MyAssignmentController`의 `GET /api/me/assignments`. 분반은 organization `SectionMembers.openSectionIdsOf`(현재 학생이고 마감되지 않은 분반 - `/api/me/sections`와 같은 기준), 과제는 공개일이 지났거나 없는 것만 분반 → 순서 → ID 순, 상태는 풀이 화면과 같은 규칙입니다. 학생이 아니면 빈 목록입니다. 열린 진로 `tracks`는 11/23 PRIMM-10과 함께 더했습니다(필드 추가라 하위 호환) |
| 교사의 응답 열람(11/20) | GET `activity-answers?userId=`(DASH-02, 위 상세의 '구현') |
| web | 학생 홈 `/s`(11/14: 해야 할 과제·끝낸 과제·전체 탭, 과제마다 오늘 마감·마감 지남·통과 배지와 시작하기·이어서 하기·다시 보기 링크, 진행률 = 통과 수 ÷ 과제 수, 받은 과제 없음과 탭 결과 없음을 나눈 빈 상태). 학생 풀이 화면 `/s/assignments/:assignmentId`(열기 → `solve-view`, 예측 퀴즈·예측 뒤 템플릿 실행 비교·실행 활동, 예측 전 실행 잠금, 11/12 조사 디버거). Kotlin·Java 실행은 STOMP 연결 전이라 1초마다 `GET server-runs`로 받습니다 |
| 조사 디버거(11/12, PRIMM-04) | INVESTIGATE `language` 템플릿을 `input`으로 브라우저에서 한 번 끝까지 추적해 재생합니다(ADR-003). 함수형은 추적기가 코드를 실행한 뒤 인자 JSON 배열로 `functionSignature.name` 함수를 불러 그 안까지 추적하고 반환값을 줍니다(브라우저 실행의 `runner.py`와 같은 호출, 래퍼 줄이 기록에 없음). 추적 기록은 `browser-runs`에 `stage = INVESTIGATE`, `runMode = TRACE`로 남깁니다. 앞의 예측을 내기 전에는 따라가기가 잠깁니다(11/12 결정). 조사 지점 질문은 아래 11/13 |
| 조사 지점(11/13, PRIMM-05) | 추적 기록에서 조사 지점마다 `line` 줄의 `hit`번째 줄 실행 단계를 찾고(함수 반환 단계는 세지 않음), 그 단계에 오면 설명·질문·답안 칸과 `watch` 변수의 '그 줄을 지날 때마다' 값 표를 보입니다. '다음 중단점까지'는 조사 지점에서도 멈춥니다. 답 내기는 그 조사 지점 하나만 보내는 시도 한 번이고(정답 있는 칸만 맞음 여부), 답하지 않아도 다음 단계로 갑니다. 입력으로 지나지 않는 조사 지점은 끝에서 알립니다. 앞서 낸 답의 값은 마지막 시도 것만 채웁니다(`latestAnswer`) |
| 수정·제작 화면(11/13, PRIMM-07) | 수정·제작 활동이 같은 코드(언어별)와 같은 제출 상태를 씁니다. 처음 코드는 `codeStart`(11/29 부터 늘 템플릿)이고, 실행(`stage` MODIFY·MAKE)은 채점과 무관합니다. 제출 → QueueStatus(대기 순번, 채점 중, 채점 서버 오류) → 통과 수, 실패한 공개 예제(입력·기대·내 출력), 숨김 테스트 묶음(통과 수만), 첫 오류 풀이. 통과하면 `solve-view`를 다시 받아 통과 배지가 됩니다. 코드는 아직 저장하지 않아 새로 고치면 처음 코드입니다(코드 문서는 workspace, LIVE-05와 함께) |

### 과제 배정 구현(구현에서 정함(11/12))

| 항목 | 구현 |
| --- | --- |
| 범위 | 목록은 분반 운영과 모든 분반을 보는 관리자(`SectionAccess.requireRole(..., withManager = true)` - 명단 조회와 같음), 바꾸기는 `ASSIGNMENT_MANAGE`(담당 교사, 관리자는 키가 없어 403) |
| 배정할 버전 | problems `AssignableVersions.requireAssignable`(위 `findUsableVersion`): 볼 수 없는 버전(남의 초안·범위 밖)은 404, 볼 수 있지만 공개 전(본인 초안)이면 409 `PROBLEM_NOT_PUBLISHED`. 목록의 제목·버전 번호는 `summaries`(위 `problemSummaries`) |
| 순서 | 분반 과제 행을 잠그고(`SELECT … FOR UPDATE`) 목록 순서대로 1부터 다시 매깁니다. 배정의 `seq`가 null이면 그때의 가장 큰 `seq` + 1 |
| 해제 | 진로 규칙을 지운 뒤 과제 행을 지우고, 외래 키 위반(진행·활동 응답·제출·수업 기록·AI 대화)은 모두 409 `ASSIGNMENT_IN_USE` |
| 응답 | `SectionAssignmentResponse.branchRules`는 11/23 PRIMM-10과 함께 더했습니다(ENRICH → REMEDIAL 순, 없으면 `[]` - 응답 필드 추가는 호환) |
| web | 교사 분반 과제 화면 `/t/sections/:sectionId/assignments`(순서·기간·연 학생·통과 학생 수, 위아래 옮기면 바로 순서 저장, 과제 배정 창은 문제 목록 API의 `publishedVersionId`로 고름, 기간 바꾸기, 배정 해제). 조교·관리자는 보기만 |

### 맞춤 진로 구현(11/23, PRIMM-10)

| 항목 | 구현 |
| --- | --- |
| 교사 경로 | server `assignment/web/TrackController`(`saveBranchRules`·`listStudentTracks`·`assignStudentTrack`·`cancelStudentTrack`) → `TrackService`. 같은 과제의 규칙 저장·직접 배정·취소는 과제 행을 잠가(`SELECT … FOR UPDATE`) 차례로 합니다 |
| 규칙 저장 | 설계 표대로입니다. 검사 순서는 400(`rules[i].branch` - `MAIN`·같은 진로 두 번, `rules[i].condition` - 진로에 맞는 항목 하나 이상이고 다른 진로 항목 없음, `rules[i].targetProblemVersionId` - 과제 자신의 버전·두 진로의 같은 대상, 항목 범위는 기존 `BranchConditionRequest`의 분 1~180·횟수 1~50) → 대상 버전 404·409 `PROBLEM_NOT_PUBLISHED` → 409 `BRANCH_RULE_IN_USE`입니다. 조건 JSON 에는 값이 있는 항목만 저장합니다 |
| 학생별 진로 | 그 과제의 진행 행(MAIN·ENRICH·REMEDIAL, 취소 포함)을 `userId` → `id` 순으로 줍니다. 11/23 에는 분반을 떠난 학생도 줬고, 11/29 사용자 결정으로 지금 수강생만 줍니다. 조교·담당 교사 200, 학생·관리자 403, 다른 학교 교사 404 |
| 직접 배정·취소 | 설계대로입니다. 지금 이 분반 학생이 아니면 404, 규칙 없으면 409 `BRANCH_RULE_MISSING`, `MAIN`은 400 `branch`. 동시 배정 5건에도 행 하나·201 하나입니다. 취소는 `cancelledAt`만 채우고 이미 취소됐으면 그대로(알림 없음), 다시 배정하면 `cancelledAt` null·`assignedBy` 호출자입니다. 다시 배정할 때 `attemptCount`·`passedAt`은 지금 규칙 대상 문제의 제출 이력으로 다시 셉니다(취소된 진로만 있으면 대상을 바꿀 수 있어, 이전 대상 문제의 통과가 새 문제의 통과로 보이지 않게 - 11/23 검토로 고침). `firstOpenedAt`은 다시 배정할 때 그대로이고, 대상이 바뀐 진로는 규칙 저장 때 비웁니다(11/29, 위 '진로 규칙 저장') |
| 시도 수·통과 시각 | execution `SubmissionAttempts.count(userId, assignmentId, problemVersionId)`가 제출 이력을 접수 순으로 읽어 셉니다('코드 변경 판정' - 직전 제출(`SYSTEM_ERROR`·채점 전 제외)과 언어나 정규화한 코드가 다르면 시도, 첫 `ACCEPTED`까지, 통과 시각은 그 제출의 `submittedAt`). execution.md의 `attempts(userId, problemVersionId, includeRuns)`와 달리 과제로도 거르고 실행은 세지 않습니다(같은 버전을 배정한 다른 분반 과제의 제출이 섞이지 않게 - 분반 이동 학생. AI-03 의 `includeRuns`는 AI 영역 몫) |
| 진행 갱신 | `ProgressUpdates`가 `SubmissionJudged`를 커밋 뒤 새 트랜잭션으로 받아, 과제 버전이면 MAIN 행(없으면 만듦 - 오답 판정에도), 규칙 대상 버전이면 배정된 그 진로 행(없으면 아무것도 안 함)을 고르고 MAIN 행을 `FOR UPDATE`로 잠근 뒤(진로 행도 잠금) `attemptCount`·`passedAt`을 다시 계산해 저장합니다. `AssignmentProgressChanged`를 내고, MAIN 이면 같은 트랜잭션에서 판정 함수를 부릅니다 |
| 판정 | `TrackJudge.judge(userId, assignmentId)` 하나를 진행 갱신 직후와 30초 주기 작업(`AssignmentSchedules`, `fixedRate` 30초, `primecode.assignment.scheduled=false`면 꺼짐)이 부릅니다. MAIN 행 잠금 → 과제 행 공유 잠금(`FOR SHARE` - 판정 중 규칙 저장·배정이 끼어들지 않게) → 공개된 과제·지금 수강 학생만 → 규칙마다 조건(`BranchConditions`, 위 표 - 처음 연 시각이 없으면 시간 항목은 만족하지 않음) → `INSERT … ON CONFLICT DO NOTHING`이 넣었을 때만 알림. 주기 작업은 공개된 과제의 MAIN 행 중 규칙이 있는데 그 진로 행이 없는 것마다 따로 트랜잭션으로 판정합니다. 시각은 주입한 `Clock`(테스트는 고정 시계)입니다. 30초 주기, ShedLock 없이 시작(이 문서 설계대로 - plan.md 11/23 행의 '1분 주기 작업에 ShedLock'과 다름) |
| 이벤트 | `AssignmentProgressChanged(userId, assignmentId, sectionId)`, `StudentTrackChanged(userId, assignmentId, sectionId, branch, OPENED·CLOSED)`. 위 서비스 표에 없는 `sectionId`를 더했습니다(대시보드가 진행 중 차시를 찾으려고) |
| 학생 화면 | 홈 `tracks`와 `solve-view`의 `tracks`(이 과제에서 열린 다른 진로 - 지금 보는 진로 제외), `MyTrackResponse`는 `track`·`title`(대상 문제 제목)·`status`(그 진로 기준). 연습 문제 통과 뒤 원래 과제로 안내하는 값은 따로 두지 않고 `PRACTICE`의 `status = PASSED`입니다(web 이 원래 과제 `track` 없이 다시 엶). 진로 열기는 그 진로 행의 `firstOpenedAt`만 채우고 MAIN 시간은 다시 재지 않습니다. 예측·조사 응답은 과제 버전이나 나에게 열린 진로 대상 버전의 활동만(배정된 적 없는 진로의 활동 400, 취소 409). 11/29 사용자 결정: 도전·연습 문제 화면의 '내 제출'은 그 문제 버전의 제출만(`GET /api/me/submissions?problemVersionId=`, 'n번째 제출'도 그 기준, web `374ab71`)이고 AI 도우미 카드는 없습니다([ai.md](ai.md) '구현(11/29)'). 기본 과제 화면의 '내 제출'은 지금처럼 과제 전체(그 과제에서 푼 도전·연습 문제 제출 포함)입니다 |
| 풀 수 있는 범위 | `StudentAssignments.canSolve(userId, assignmentId, problemVersionId)`(`OK`·`CANCELLED`·`NONE`)를 더했고, 실행·제출·코드 문서·AI 가 부르는 `requireSolvable`(이름·매개변수 그대로)이 이것으로 404·409 `PROBLEM_VERSION_NOT_AVAILABLE`을 냅니다. '문서의 분반 운영'·출제 화면 '분반 과제 문제'(`hasVersionInSections`)와 학생 문서 목록에 진로 대상 버전이 들어갑니다 |
| 조건이 겹칠 때 | 심화·보충이 둘 다 열릴 수 있게 둠(저장 때 막지 않음) - 제안대로 구현(11/23), 결정됨(11/29) |
| 테스트 | server `BranchConditionsTest`(경계값 15분 0초·3회 → 심화, 15분보다 1밀리초·4회 → 아님, 19분 59초·4회 실패 → 아님, 20분 0초·5회 실패 → 보충), `BranchRuleApiTest`, `TrackJudgeApiTest`(제출로 판정·코드가 같은 재제출은 시도 아님·아무것도 하지 않아도 주기 작업이 보충을 엶·채점 결과와 주기 작업 동시 8건에 한 번·취소 뒤 재배정 없음), `StudentTrackApiTest`, `TrackAccessApiTest`, `TrackStudentViewApiTest`(학생 응답에 진로 조건·`ENRICH`·`REMEDIAL`·'심화'·'보충' 없음, 다른 학생 비노출, 질문 연결·제출 게시판 제외), `TrackDashboardApiTest`, `TrackLiveTest`(실제 엔진, `engineTest` - 원래 과제의 실제 채점 결과로 도전·연습 문제가 열리고, 도전 문제는 대상 버전의 테스트 케이스로 채점해 원래 과제 답은 오답, 연습 문제를 통과해도 원래 과제의 시도·통과는 그대로) |
| 규칙 응답 대상 이름(11/23 web 단계) | `AssignmentBranchRuleResponse`에 `targetProblemId`·`targetProblemTitle`·`targetVersionNo`를 더했습니다(응답 필드 추가라 호환). 규칙에는 버전 ID 만 있어 교사 화면이 대상 문제 이름을 보일 수 없었기 때문입니다. 분반 과제 목록 `branchRules`와 규칙 저장 응답 둘 다 problem `summaries`·`requireAssignable` 값을 싣습니다(server `BranchRuleApiTest`) |
| web(11/23) | 교사: 분반 과제 표 '맞춤 진로' 칸(규칙 요약·링크) → `/t/sections/:sectionId/assignments/:assignmentId/tracks`(규칙 카드 - 진로마다 대상 문제 고르기(과제 자신·다른 진로 대상 제외)와 시간·횟수 칸, 처음 고르면 명세서 예 15분·3번 / 20분·5번, 통째 저장과 칸 오류·409 띠 / 학생별 진행 - 기본 과제 상태·시도 수와 진로 상태, 직접 배정·확인 창을 거친 취소, 조교·관리자는 보기만). 대시보드: 타일 '경로 기본·심화·보충' 배지와 학생 상세의 과제별 진로(취소 포함) - 확인 필요 신호 칩과 다른 모양. 학생: 홈 탭 위 '더 풀어 볼 문제'(탭과 상관없이 열린 도전·연습 문제, 연습 문제를 통과하고 원래 과제가 아직이면 '과제로 돌아가기'), 풀이 화면 `?track=CHALLENGE·PRACTICE`(진로 이름, '원래 과제로 돌아가기', 연습 문제 통과 띠, 열린 다른 진로 링크). 카운트다운·조건 값·심화·보충 낱말은 학생 화면에 없습니다(web `noTrackWords.test.ts`와 화면 테스트) |

## 실시간 메시지

| 방향 | 대상 | type | 필드 | 요구사항 |
| --- | --- | --- | --- | --- |
| server → 학생 | `/user/queue/assignments` | `TRACK_OPENED` | `assignmentId`, `track`(`CHALLENGE`·`PRACTICE`), `title` | PRIMM-10 |
| server → 학생 | `/user/queue/assignments` | `TRACK_CLOSED` | `assignmentId`, `track` | PRIMM-10 |

- 알림을 받으면 웹은 `/api/me/assignments`(풀이 화면이면 `solve-view`)를 다시 받습니다. 기준은 REST입니다.
- web 구현(11/23): 홈·풀이 화면이 각각 구독하고 연결될 때마다(홈) 다시 받습니다. 받으면 '도전 문제가 열렸어요 · 문제 이름'·'연습 문제가 목록에서 빠졌어요' 알림을 띄웁니다. 풀이 화면이 지금 보는 진로의 `TRACK_CLOSED`를 받으면 다시 받지 않고(409 가 되므로) 쓰던 화면 위에 '이제 풀 수 없어요' 띠와 원래 과제 링크를 보입니다. 그 뒤 같은 진로의 `TRACK_OPENED`(선생님이 다시 배정)를 받으면 띠를 지우고 다시 받습니다(11/23 검토로 고침).
- 구현(11/23): 형식은 [contracts/stomp/assignments.schema.json](../contracts/stomp/assignments.schema.json)이고 server `TrackNotifier`가 커밋 뒤 보냅니다. 실제로 열렸을 때(자동 배정 `INSERT`가 넣었거나 교사가 새로·다시 배정) 한 번, 이미 취소된 진로를 다시 취소하면 `TRACK_CLOSED`를 보내지 않습니다.
- PRIMM-09 현재 단계 보고는 [dashboard.md](dashboard.md)의 활동 보고 메시지입니다. 교사 화면의 경로 갱신도 dashboard.md 묶음 메시지입니다.

## 새로 만들거나 바꿀 DTO

**스키마·엔티티(바뀜)** 11/11에 db-artifacts V2로 넣었습니다(V1을 고치면 로컬 개발 DB를 다시 만들어야 해서 새 파일로, `schema_check.mjs` 검사 추가).

| 대상 | 바뀌는 점 | 이유 |
| --- | --- | --- |
| `activity_response` | `assignment_id bigint NOT NULL REFERENCES assignment (id)` 추가, 고유 제약을 `(assignment_id, activity_id, user_id, attempt_no)`로 | 같은 문제 버전을 배정한 다른 분반(분반 이동 전후 포함)의 응답과 섞이지 않게(SEC-08, ADM-09). 시도 번호도 과제마다 |
| `ActivityResponse`(엔티티) | `val assignmentId: Long` | 위 컬럼 |

기존 그대로 쓰는 것: `AssignmentResponse`, `AssignmentBranchRuleResponse`(교사 전용, 11/23 대상 문제 ID·제목·버전 번호 필드 추가 - 위 '맞춤 진로 구현'), `AssignmentProgressResponse`(교사 전용), `SaveBranchRuleRequest`·`BranchConditionRequest`, `ProgrammingLanguageResponse`.

**바꾸는 요청·응답**(web이 아직 쓰지 않아 지금 바꿈)

| DTO | 바뀌는 점 |
| --- | --- |
| `CreateAssignmentRequest` | `seq: Short?`(1~500), null이면 맨 뒤 |
| `UpdateAssignmentRequest` | `seq` 제거(순서는 `SaveAssignmentOrderRequest`로만) |
| `SubmitActivityAnswerRequest` | `activityId: Long`(`@Positive`) 추가, `sessionId` 제거(server가 채움) |
| `ActivityAnswerResponse` | `sessionId` → `lessonId`(README '데이터 형식') |

**새 요청**

| DTO | 필드 | 타입·검증 |
| --- | --- | --- |
| `SaveAssignmentOrderRequest` | `assignmentIds` | `List<Long>`, `@NotEmpty`, `@Size(max = 500)` |
| `OpenAssignmentRequest` | `track` | `LearningTrack?`, null이면 `MAIN` |
| `SaveBranchRulesRequest` | `rules` | `List<SaveBranchRuleRequest>`, `@Valid`, `@Size(max = 2)` |
| `AssignStudentTrackRequest` | `userId` | `Long`, `@Positive` |
| | `branch` | `AssignmentBranch`(`ENRICH`·`REMEDIAL`, `MAIN`은 400) |

**새 응답**

`SectionAssignmentResponse`(교사 목록 항목)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `assignment` | `AssignmentResponse` | 배정 그대로 |
| `problemId` | `Long` | |
| `problemTitle` | `String` | problems `problemSummaries` |
| `versionNo` | `Int` | problems `problemSummaries` |
| `studentCount` | `Int` | 지금 수강 학생 수 |
| `openedCount` | `Int` | 연 학생 수 |
| `passedCount` | `Int` | 통과한 학생 수 |
| `branchRules` | `List<AssignmentBranchRuleResponse>` | 4주 조건부, 없으면 `[]` |

`MyAssignmentResponse`(학생 홈 항목)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `assignmentId` | `Long` | |
| `sectionId` | `Long` | |
| `problemId` | `Long` | 기본 과제 문제. 질문의 연결 문제 고르기([community.md](community.md)) |
| `seq` | `Short` | |
| `title` | `String` | 문제 제목(problems `problemSummaries`) |
| `opensAt` | `Instant?` | |
| `dueAt` | `Instant?` | |
| `status` | `ProgressStatus` | MAIN 기준 |
| `tracks` | `List<MyTrackResponse>` | 4주 조건부, 없으면 `[]` |

`MyTrackResponse`: `track`(`LearningTrack`, `CHALLENGE`·`PRACTICE`), `title`(대상 문제 제목, problems `problemSummaries`), `status`(`ProgressStatus`)

`AssignmentSolveViewResponse`(풀이 화면 묶음)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `assignmentId` | `Long` | |
| `sectionId` | `Long` | |
| `track` | `LearningTrack` | 지금 보는 진로 |
| `title` | `String` | 문제 제목 |
| `dueAt` | `Instant?` | |
| `status` | `ProgressStatus` | 이 진로 기준 |
| `passedAt` | `Instant?` | |
| `tracks` | `List<MyTrackResponse>` | 이 과제에서 열린 다른 진로, 4주 조건부 |
| `problemVersionId` | `Long` | 코드 문서·실행·제출 요청에 씀 |
| `statementMd` | `String` | |
| `entryType` | `EntryType` | |
| `functionSignature` | `Map<String, Any?>?` | 브라우저 실행용 호출부 |
| `timeLimitMs` | `Int` | |
| `memoryLimitKb` | `Int` | |
| `languages` | `List<ProgrammingLanguageResponse>` | 허용 ∩ 활성 |
| `starterCode` | `Map<String, String>` | 허용 언어만 |
| `codeStart` | `CodeStart` | |
| `sampleTests` | `List<SampleTestResponse>` | `SAMPLE`만 |
| `activities` | `List<StudentActivityResponse>` | `seq` 순 |

`SampleTestResponse`(학생용 예제): `seq`(`Short`), `inputData`(`String`), `expectedOutput`(`String`), `explanation`(`String?`). 교사용 `TestCaseResponse`에 필드가 늘어도 학생에게 가지 않습니다.

`StudentActivityResponse`

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | `Long` | |
| `seq` | `Short` | |
| `stage` | `PrimmStage` | |
| `title` | `String` | |
| `content` | `Map<String, Any?>` | 허용 목록 키만 |
| `attemptCount` | `Int` | 내 응답 수(PREDICT·INVESTIGATE, 그 밖에는 0) |
| `latestAnswer` | `ActivityAnswerResponse?` | 내 마지막 응답 |
| `answeredKeys` | `List<String>` | 내가 한 번이라도 답한 질문·조사 지점 키 |

**새 열거형**(`assignment` 패키지)

| 열거형 | 값 | 비고 |
| --- | --- | --- |
| `ProgressStatus` | `TODO`, `IN_PROGRESS`, `PASSED` | 학생 응답 |
| `LearningTrack` | `MAIN`, `CHALLENGE`, `PRACTICE` | 학생 응답용 중립 이름. `ENRICH` → `CHALLENGE`, `REMEDIAL` → `PRACTICE` |
| `CodeStart` | `STARTER`, `EMPTY`(11/29 부터 보내지 않음 - 늘 `STARTER`) | PRIMM-07 |

## 오류 코드

| 코드 | 상태 | 문구(해요체) | 언제 |
| --- | --- | --- | --- |
| `ASSIGNMENT_DUPLICATE` | 409 | 이 분반에 이미 배정한 문제예요. | 같은 분반에 같은 문제 버전을 다시 배정 |
| `ASSIGNMENT_ORDER_MISMATCH` | 409 | 과제 목록이 바뀌었어요. 새로 고친 뒤 다시 정렬해 주세요. | 순서 목록이 분반의 지금 과제와 다름 |
| `ASSIGNMENT_IN_USE` | 409 | 학생 기록이 있는 과제는 배정을 해제할 수 없어요. 공개일을 미뤄 숨길 수 있어요. | 진행·활동 응답·제출·수업 기록·AI 대화가 있는 과제 해제 |
| `BRANCH_RULE_IN_USE` | 409 | 이 문제를 받은 학생이 있어 바꿀 수 없어요. 먼저 배정을 취소해 주세요. | 배정 학생이 있는 진로의 대상 변경·삭제 |
| `BRANCH_RULE_MISSING` | 409 | 먼저 이 과제의 심화·보충 문제를 정해 주세요. | 규칙 없는 진로에 직접 배정 |
| `TRACK_NOT_CANCELLABLE` | 409 | 기본 과제는 취소할 수 없어요. | MAIN 행 취소 |
| `ACTIVITY_ANSWER_CONFLICT` | 409 | 답을 한꺼번에 여러 번 보냈어요. 잠시 뒤 다시 내 주세요. | 예측·조사 응답의 시도 번호가 다시 매겨도 5번 겹칠 때(11/11) |

진로 관련 코드는 교사 엔드포인트에서만 나오므로 문구에 '심화'·'보충'을 써도 학생에게 가지 않습니다.

다른 문서의 코드를 그대로 씁니다: `PROBLEM_NOT_PUBLISHED`(409, 공개 전 버전을 과제·진로 대상으로 지정)는 [problems.md](problems.md), `PROBLEM_VERSION_NOT_AVAILABLE`(409, 취소된 진로의 활동 응답)은 [execution.md](execution.md).

## 확장 지점

| 기능 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| ADM-10 과목 복제 | organization의 복제 서비스가 assignment 서비스를 불러 배정·진로 규칙을 복사(기간 null) | `opensAt`·`dueAt`이 nullable이고 규칙이 과제 ID에만 매여 새 엔드포인트가 필요 없음 |
| ADM-11 학기 마감 | 쓰기 엔드포인트 전부(배정·변경·순서·해제·`open`·`activity-answers`·진로)에 마감 409(코드는 organization.md). 보관 분반의 과제는 별도 경로(organization.md 보관 목록과 같은 방식) | 모든 쓰기가 분반 범위 검사 한 곳을 지나므로 거기에 검사 하나를 더함. `/api/me/assignments`가 처음부터 마감 안 된 분반만 주므로 기본 동작이 바뀌지 않음 |
| 기록 있는 과제 숨김 | `assignment.archived_at` 추가 후 기록이 있으면 DELETE를 숨김으로 처리 | 지금은 409인 요청이 204가 되는 검증 완화라 호환됨 |
| 과제 버전 교체 | 기록 없는 과제에 한해 `UpdateAssignmentRequest`에 `problemVersionId`(nullable, null이면 유지) 추가 | PUT 요청 필드 추가는 호환(README). 지금은 새로 배정해 같은 일을 함 |
| PRIMM-06 서버 추적 | `StudentActivityResponse`에 추적 기록 필드 추가 | 응답 필드 추가는 호환, 웹은 `liveTrace`로 분기 |
| JUDGE-08 Runno | 변경 없음 | 언어 정보를 `languages[].browserEngine`으로 받으므로 언어가 늘어도 그대로 |
| DASH-10 AI 부진 분석 | `assignment_progress`의 시각·시도 수를 읽음 | 학생별 진행 값이 한 테이블에 있음 |
| 학교 관리자 | `ASSIGNMENT_MANAGE` 배정 표에 열 추가 | 권한 키로 검사 |
| 외부 연동(성적 내보내기·LTI) | MAIN `passedAt` 기준 | 통과 여부가 한 곳에서 정해짐 |
| 진로 종류 추가 | `AssignmentBranch`·`LearningTrack` 값 추가, DB CHECK 확장 | 열거형 값 추가는 호환(README '받는 쪽 규칙') |

## 결정과 이유

| 결정 | 이유 |
| --- | --- |
| 학생 홈은 `/api/me/assignments`, 교사 목록은 분반 아래 | 학생 응답은 본인 진행, 교사 응답은 분반 집계라 내용이 다름. README의 본인 기준 목록 규칙 |
| 처음 연 시각은 `POST open`으로 따로 | GET은 상태를 바꾸지 않음(SEC-02). PRIMM-10 시간 기준이라 서버 시각으로 한 번만 기록 |
| 풀이 화면은 `solve-view` 묶음 하나 | 지문·예제·템플릿·언어·활동·내 응답을 한 번에. 코드 문서·제출은 영역이 달라 따로 |
| 활동 `content`는 허용 목록 복사, 예제는 학생용 `SampleTestResponse` | 정답 키를 빠뜨려 새는 실수를 막고, problems.md가 키·필드를 더해도 학생에게 자동으로 가지 않음 |
| 활동 응답은 과제 아래, `assignment_id` 저장(db-artifacts V2(11/11)), 차시는 server가 채움 | 과제가 권한 범위를 정하는 부모. 같은 버전을 배정한 다른 분반 응답과 섞이지 않음. 클라이언트가 보낸 차시 ID를 믿지 않음 |
| 과제는 배정한 문제 버전에 고정 | 새 버전(JUDGE-04)을 쓰려면 새로 배정하고, 이전 과제는 기록이 없으면 해제, 있으면 공개일을 미뤄 숨김. 진행·제출이 버전 사이에 섞이지 않음 |
| 예측 전 실행 잠금은 웹 몫 | 브라우저 실행은 server가 막을 수 없고, 학습 순서 안내이지 보안 통제가 아님 |
| 순서는 `assignment-order` PUT 하나로 | 바꾸는 길이 둘이면 동시 수정 때 엇갈림. `seq` 중복은 정렬에서 `id`로 풀어 고유 제약 없이 단순하게 |
| 해제는 기록이 없을 때만 | V1에 숨김 컬럼이 없고 활동 응답·제출·수업 기록이 외래 키로 과제를 가리킴. 학생 기록을 지우지 않음 |
| 진로 규칙은 과제마다 통째 PUT | 규칙이 최대 2개라 만들기·고치기·지우기를 하나로 |
| 시도·통과는 다시 계산해 저장 | 이벤트 중복에도 같은 결과(server CLAUDE.md 이벤트 규칙) |
| 한 번만 배정은 DB 고유 제약 | 동시 채점 결과·주기 작업·서버 2대에서도 잠금 없이 보장(SEC-04) |
| 판정 주기 30초 | 1분 주기면 최악 60초 + 처리 시간이라 '1분 안에'를 넘을 수 있음 |
| 학생에게는 `LearningTrack` 중립 이름 | 심화·보충이라는 말이 API 응답에서도 보이지 않게(PRIMM-10). 교사 응답만 `AssignmentBranch` |
| 마감 뒤에도 풀이·응답 허용(제안값) | 디자인 가정 '마감 뒤에도 풀 수 있게'. 마감 여부는 `dueAt`으로 표시 |
