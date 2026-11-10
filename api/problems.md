# 문제·출제 API

2026-11-02 작성 · 공통 규칙(경로, 상태 코드, 오류, 목록, 권한 표기)은 [README](README.md)를 따릅니다.

| 항목 | 내용 |
| --- | --- |
| 요구사항 | JUDGE-01~05·10, PRIMM-01·05(출제 쪽: 활동 순서, 예측 질문·정답, 조사 지점), OPS-05 |
| server 패키지 | `problem` |
| 관련 테이블 | `programming_language`, `problem`, `problem_version`, `test_case`, `reference_solution`, `problem_activity` (`execution_trace`·`problem_review`는 다음 단계) |
| 주차 | 1주: 언어 목록, 문제·기본 정보·테스트케이스, 공개, 새 버전, 복제·학교 공개 / 2주: PRIMM 활동, 모범 답안과 검증, 공개 조건에 검증 추가 |

## 개요

- 교사가 문제를 만들면 1번 버전 **초안**(`published_at IS NULL`)이 함께 생깁니다. 출제 화면은 초안에 기본 정보·테스트케이스·PRIMM 활동·모범 답안을 탭별로 통째 저장합니다.
- 모범 답안 검증(202, execution의 채점 파이프라인)을 통과하고 공개 조건을 채우면 공개합니다. 공개한 버전은 고치지 않고 새 버전 초안을 만들어 고칩니다(JUDGE-04).
- 템플릿(PLATFORM)·학교(SCHOOL) 문제는 복제해서 고칩니다. 교사의 학교 공개는 공개 버전을 SCHOOL 문제로 복사하는 동작입니다(JUDGE-05).
- 학생은 언어 목록 말고는 이 문서의 엔드포인트를 쓰지 않습니다. 학생 풀이 화면은 [learning.md](learning.md)의 `solve-view`가 아래 '학생에게 보내지 않는 값'을 지켜 만듭니다.

**범위**(README 범위 표에 더하는 문제 전용 범위)

| 범위 | 뜻 |
| --- | --- |
| 본인 문제 | 교사: `owner_scope = TEACHER`이고 `owner_user_id`가 호출자인 문제. 플랫폼 관리자: 모든 문제(README의 `PROBLEM_AUTHOR` 배정) |
| 볼 수 있는 문제 | 본인 문제 + 템플릿(PLATFORM) + 호출자 학교의 학교(SCHOOL) 문제. 본인 문제가 아니면 공개 버전만 보입니다. `archived_at`이 있는 문제는 뺍니다 |
| 분반 과제 문제 | 호출자가 분반 운영인 분반의 과제·진로 대상으로 배정된 공개 버전(learning `isAssignedToOperatedSection(userId, problemVersionId)`로 확인). 출제 화면 읽기에만 쓰고 복제·목록·배정에는 쓰지 않습니다. 이 범위를 쓰는 학생 상세(DASH-02)와 함께 11/20 에 넣었습니다(`ProblemService.assignedEditor`, 출제 권한 키(교사) + learning `isAssignedToOperatedSection` - 지금 분반 운영인 분반의 과제 버전, 진로 대상은 PRIMM-10 과 함께) |

## 엔드포인트 요약

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/languages` | 활성 언어 목록 | 로그인 사용자 | OPS-05, JUDGE-10 | 구현됨 |
| GET | `/api/problems` | 교사 문제 목록(내 문제·학교·템플릿, 검색·페이지) | `PROBLEM_AUTHOR @ 볼 수 있는 문제` | JUDGE-05 | 구현됨 |
| POST | `/api/problems` | 문제와 1번 초안 만들기 | `PROBLEM_AUTHOR @ 본인 문제`(새 문제) | JUDGE-01 | 구현됨 |
| PUT | `/api/problems/{problemId}` | 제목·태그 수정 | `PROBLEM_AUTHOR @ 본인 문제` | JUDGE-01 | 구현됨 |
| GET | `/api/problems/{problemId}/editor` | 출제 화면 묶음 | `PROBLEM_AUTHOR @ 볼 수 있는 문제, 분반 과제 문제(11/20)` | JUDGE-01~05, PRIMM-01·05, DASH-02 | 구현됨 |
| POST | `/api/problems/{problemId}/versions` | 공개 후 수정용 새 버전 초안 | `PROBLEM_AUTHOR @ 본인 문제` | JUDGE-04 | 구현됨 |
| POST | `/api/problems/{problemId}/clone` | 복제 | `PROBLEM_AUTHOR @ 볼 수 있는 문제` | JUDGE-05 | 구현됨 |
| POST | `/api/problems/{problemId}/share-to-school` | 학교 공개 | `PROBLEM_AUTHOR @ 본인 문제` | JUDGE-05 | 구현됨 |
| PUT | `/api/problem-versions/{versionId}` | 기본 정보 저장(지문·입력 방식·시그니처·템플릿·허용 언어·제한) | `PROBLEM_AUTHOR @ 본인 문제` | JUDGE-01, SEC-06 | 구현됨 |
| PUT | `/api/problem-versions/{versionId}/test-cases` | 테스트케이스 통째 저장 | `PROBLEM_AUTHOR @ 본인 문제` | JUDGE-02, SEC-05·06 | 구현됨 |
| PUT | `/api/problem-versions/{versionId}/activities` | PRIMM 활동 통째 저장(순서 포함) | `PROBLEM_AUTHOR @ 본인 문제` | PRIMM-01·02·05 | 구현됨 |
| PUT | `/api/problem-versions/{versionId}/reference-solutions` | 모범 답안 통째 저장 | `PROBLEM_AUTHOR @ 본인 문제` | JUDGE-03 | 구현됨 |
| POST | `/api/problem-versions/{versionId}/verify` | 모범 답안 검증 접수(202) | `PROBLEM_AUTHOR @ 본인 문제` | JUDGE-03 | 구현됨 |
| GET | `/api/problem-versions/{versionId}/verification` | 최근 검증 결과 | `PROBLEM_AUTHOR @ 본인 문제` | JUDGE-03 | 구현됨 |
| POST | `/api/problem-versions/{versionId}/publish` | 공개 | `PROBLEM_AUTHOR @ 본인 문제` | JUDGE-02~04 | 구현됨 |

## 엔드포인트 상세

### 공통 규칙

- 버전 ID로 오는 요청은 버전 → 문제로 올라가 범위를 검사합니다. 볼 수 없으면 404 `RESOURCE_NOT_FOUND`, 볼 수 있지만 본인 문제가 아니면 403 `FORBIDDEN`입니다(SEC-08).
- 학생은 볼 수 있는 문제가 없습니다. 문제·버전 ID로 부르는 경로는 404, ID가 없는 목록·만들기(GET·POST `/api/problems`)는 403입니다(README '오류').
- 감사 로그는 남기지 않습니다(`audit_log.action`에 문제 동작이 없고, 계정·학생 기록에 대한 조치가 아님).

**초안과 공개**

| 상태 | 판별 | 할 수 있는 일 |
| --- | --- | --- |
| 초안 | `published_at IS NULL` | 저장 PUT 네 개, 검증, 공개. 문제마다 초안은 하나 |
| 공개 | `published_at` 있음 | 읽기, 과제 배정([learning.md](learning.md)), 제출([execution.md](execution.md)). 저장·검증·공개는 409 `VERSION_ALREADY_PUBLISHED` |

- 초안은 과제·제출·학생 화면에 쓰이지 않으므로 초안의 테스트케이스·활동은 지우고 다시 넣어도 됩니다. 공개 버전의 행은 지우지 않으므로 이전 제출의 케이스별 결과(`submission_result.test_case_id`)가 그대로 남습니다(JUDGE-04).

**채점 입력과 검증 무효화**(JUDGE-03)

- 해시 계산과 `verified_at` 무효화는 모범 답안 저장·검증과 함께 넣었습니다(11/10, server `GradingInputs`).

- 채점 입력 = 입력 방식, 함수 시그니처, 제한 시간·메모리, 테스트케이스(순서·입력·기대 출력), 모범 답안(언어·코드).
- 서버는 채점 입력을 정해진 순서의 JSON으로 만들어 SHA-256 **채점 입력 해시**를 계산하는 함수 하나를 둡니다. 저장·검증 시작·검증 반영이 모두 이 함수를 씁니다.
  - 구현에서 정함(11/10): JSON 배열 `[입력 방식, [함수 이름, [[매개변수 이름, 타입]…], 반환 타입] 또는 null, 제한 시간, 메모리, [[seq, 입력, 기대 출력]…], [[언어, 코드]…]]`입니다. 시그니처는 저장 요청으로 만든 맵과 JSONB에서 읽은 맵의 키 순서가 달라 값만 꺼내 넣고, 케이스 종류(공개·숨김)·해설·가중치는 넣지 않습니다.
- 저장 PUT 뒤 해시가 바뀌면 그 버전의 모든 `reference_solution.verified_at`을 지웁니다. 지문·템플릿·해설·가중치·활동만 바꾸면 그대로 둡니다.
- 저장과 검증 반영은 `problem_version` 행 잠금(`SELECT … FOR UPDATE`)으로 차례로 처리합니다(SEC-04).

**추상 타입**(JUDGE-01, SEC-06)

| 타입 | JSON 값 | 범위 |
| --- | --- | --- |
| `int` | 정수 | -2,147,483,648 ~ 2,147,483,647 (32비트) |
| `long` | 정수 | ±9,007,199,254,740,991 (2^53−1, 웹의 JSON 숫자 정밀도) |
| `bool` | `true`·`false` | |
| `string` | 문자열 | 테스트케이스 크기 제한 안 |
| `int[]`, `long[]`, `bool[]`, `string[]` | 배열(원소는 위 규칙) | 1차원 |

- `null`은 어느 타입의 값도 아닙니다(배열 원소 포함).
- 시그니처의 타입은 이 표에 있고, 허용 언어 모두의 `type_map` 키에 있어야 합니다. 언어가 지원하는 타입은 언어 목록의 `supportedTypes`입니다.

**학생에게 보내지 않는 값**([learning.md](learning.md)의 `solve-view`는 활동 `content`를 허용 목록 복사로, SAMPLE 케이스를 학생용 `SampleTestResponse`(`weight` 제외)로 내보내 이 규칙을 지킵니다)

| 값 | 학생에게 | 요구사항 |
| --- | --- | --- |
| HIDDEN 테스트케이스의 입력·기대 출력·해설 | 보내지 않음(SAMPLE만) | JUDGE-02 |
| 모범 답안, 검증 결과 | 보내지 않음 | JUDGE-03 |
| PREDICT `questions[].fields[].answer`, INVESTIGATE `checkpoints[].fields[].answer` | 키째 뺌 | PRIMM-02·05 |
| 초안 버전 | 보내지 않음(공개 버전만 배정) | JUDGE-04 |
| 비활성 언어 | 허용 언어·템플릿 코드에서 뺌 | OPS-05 |
| `test_case.weight`, 소유자 ID, `createdBy` | 보내지 않음(학생 화면에 쓸 곳 없음) | SEC-08 |

**다른 영역에 주는 서비스**(REST 아님, 이름은 가칭)

| 서비스 | 쓰는 곳 | 돌려주는 것 |
| --- | --- | --- |
| `findUsableVersion(userId, problemVersionId)` | learning(과제·진로 대상 지정) | 볼 수 있는 문제의 버전인지, 공개됐는지 |
| `solveContent(problemVersionId)` | learning(`solve-view`), workspace(템플릿), ai(맥락) | 공개 버전의 학생에게 보내도 되는 값만: 지문, 입력 방식, 시그니처, 제한, 허용∩활성 언어(순서 유지), 언어별 템플릿, SAMPLE 케이스 |
| `activities(problemVersionId)` | learning만(`solve-view` 허용 목록 복사, 활동 응답 채점) | 활동 원본(`seq` 순, 정답 포함). 구현 이름은 `SolveContents.solveContent`·`SolveContents.activities`이고 공개 전이면 각각 null·빈 목록(11/15 코드 검토로 나눔) |
| `problemSummaries(problemVersionIds)` | learning·dashboard·community(제목, 버전 → 문제 ID) | 버전별 `problemId`, `title`, `versionNo`. 문제 ID만 있으면(질문 연결) `problemTitles(problemIds)` |
| `lineageRootId(problemIds)` | community(선정 코드 `codeLocked`) | 문제별 계보 루트: `origin_problem_id`를 null이 될 때까지 따라간 문제 ID |
| `gradingInput(problemVersionId)` | execution(채점·서버 실행) | 채점 입력 전체(HIDDEN 케이스, 모범 답안 ID·언어·코드 포함) |
| `validateInput(problemVersionId, input)` | execution(`server-runs`의 `stdinData`) | FUNCTION이면 테스트케이스 `inputData`와 같은 검사(인자 JSON 배열, 길이 = 매개변수 수, 원소마다 추상 타입) 결과. STDIO는 검사 없음 |
| `startVerification(problemVersionId, jobId)` | execution(검증 작업을 꺼낼 때) | Redis 작업 ID가 같으면 상태를 `RUNNING`으로 바꾸고 `gradingInput`과 같은 값, 다르면(더 새 작업이 있음) null이고 execution은 작업을 버림 |
| `finishVerification(problemVersionId, jobId, solutions[])` | execution(검증 작업을 끝냈을 때, 11/10) | 없음. 위 'POST verify'의 반영과 알림 |
| `TemplateProblems.practiceProblems()`·`practiceProblem(problemId)`·`problemIdsOf(versionIds)`·`versionIdsOf(problemId)`·`makeTasks(versionId)`(11/23 구현) | practice(자유 연습, PRAC-01·02) | 연습 문제(보관하지 않은 템플릿의 최신 공개 버전 중 활동이 모두 `MAKE`, 허용 ∩ 켜진 언어가 있는 것)와 그 버전·난이도·태그·언어, 버전 → 문제 ID, 문제의 버전 ID, 제작 활동 할 일(정답 없음). → [practice.md](practice.md) |

- 구현(11/10): `gradingInput`·`validateInput`은 `GradingInputService`(`gradingInput`·`isValidInput`), `startVerification`·`finishVerification`은 `ProblemVerificationService`이고 셋 다 버전 행을 잠가 접수와 차례로 처리합니다.

### GET `/api/languages`

- 응답: 200 `{ items: ProgrammingLanguageResponse[] }`. `is_enabled = true`인 언어만 `code` 순입니다. `supportedTypes` 필드를 더합니다(→ DTO).
- 학생·교사가 모두 씁니다(편집기 언어 선택, 실행 위치: `browserEngine`이 있으면 브라우저, 없으면 서버).
- **언어 추가(JUDGE-10):** `programming_language` 행(엔진 런타임, `harness_template`, `type_map`)을 db-artifacts 마이그레이션으로 넣으면 코드를 고치지 않고 이 목록, 허용 언어 검사, 시그니처 타입 검사, 채점 래퍼([execution.md](execution.md))에 반영됩니다. web은 언어를 고정 목록으로 두지 않고, 문법 강조를 모르는 언어는 일반 텍스트로 보여 줍니다.
  - **시연 절차(11/22 로컬에서 한 번 따라 함):** (1) 엔진 이미지에 있는 런타임을 확인합니다(`docker exec <go-judge 컨테이너> /usr/bin/perl -v` - 로컬 `primecode/go-judge:1.13.3`에 perl 5.40.1). (2) 실제 추가는 R__ 행 + `./migrate.sh`이고, 시연은 같은 INSERT 를 psql 로 넣습니다: `INSERT INTO programming_language (code, display_name, server_engine, server_runtime, server_version, source_file, run_command, type_map, is_enabled) VALUES ('perl','Perl','GO_JUDGE','perl','5.40.1','main.pl','{/usr/bin/perl,main.pl}','{}'::jsonb,true)`. `harness_template`이 없으면 표준 입출력 문제만 됩니다. (3) server 재시작 없이 언어 목록·출제 화면 허용 언어에 보입니다. (4) 표준 입출력 문제를 출제하고(제작이나 수정 활동을 하나 둠 - 활동이 없으면 학생 화면에 편집기가 없음) 모범 답안 검증(실제 go-judge)·공개·배정합니다. (5) 학생 풀이 화면(일반 텍스트 편집기, 언어 탭은 허용 언어가 둘 이상일 때만)에서 서버 실행·제출 통과를 봅니다. (6) 시연이 끝나면 행을 지우지 않고 `is_enabled = false`로 끕니다(그 언어로 연 코드 문서는 '내 코드를 불러오지 못했어요', 제출 400). 11/22 결과: 행을 넣고 1초 안에 목록에 나옴, 검증 통과 0.3초, 학생 서버 실행 7ms·제출 ACCEPTED 2/2, 끈 뒤 목록에서 빠짐(server `SubmissionLiveTest` 'JUDGE-10 코드 변경 없이 넣은 언어 행으로…'도 같은 방식)
- **비활성화(OPS-05):** `is_enabled = false`면 다음 요청부터 이 목록에서 빠지고, 문제 저장(허용 언어·모범 답안)에서 400, 공개 조건 `LANGUAGE_DISABLED`, 학생 화면·제출에서 빠집니다. 이미 저장된 문제의 값은 지우지 않습니다.

### GET `/api/problems`

| 쿼리 | 값 |
| --- | --- |
| `ownerScope` | 필수. `TEACHER`(내 문제), `SCHOOL`(내 학교의 학교 문제), `PLATFORM`(템플릿) |
| `q` | 선택. 제목 부분 일치, 1~50자. `%`·`_`는 이스케이프해 바인딩(SEC-03) |
| `tag` | 선택. 태그 하나와 정확히 일치(`tags @> ARRAY[CAST(:tag AS text)]`, GIN 인덱스). JPQL 배열 함수는 `text[] @> varchar[]`로 비교해 실패하므로 목록 쿼리는 네이티브 SQL입니다(구현에서 정함(11/6)) |
| `page`, `size` | README 목록 규칙 |

- 응답: 200 `PageResponse<ProblemListItemResponse>`. 최근 만든 순(`id DESC`) 고정입니다.
- 본인 문제가 아니면 공개 버전이 있는 문제만 나옵니다. 플랫폼 관리자는 `PLATFORM`만 씁니다(`TEACHER`는 소유한 교사 문제가 없고, `SCHOOL`은 학교가 없어 빈 목록).
- 과제 배정 화면도 이 목록의 `publishedVersionId`로 배정합니다([learning.md](learning.md)).

### POST `/api/problems`

- 요청: `CreateProblemRequest`(바뀜, `version` 추가) → 201 `ProblemEditorResponse`.
- 소유 범위는 요청이 아니라 호출자로 정합니다. 교사는 `TEACHER`(`owner_user_id` = 호출자, `owner_school_id` = 호출자 학교), 플랫폼 관리자는 `PLATFORM`(템플릿)입니다.
- `version`이 1번 초안이 되고, 검사 규칙은 PUT 기본 정보와 같습니다.
- 제목 1~100자, 태그 10개 이하·태그당 1~20자(앞뒤 공백 제거, 중복 제거).

### PUT `/api/problems/{problemId}`

- 요청: `UpdateProblemRequest` → 200 `ProblemResponse`.
- 제목·태그는 버전 밖(`problem`)에 있어 공개 뒤에도 바로 바뀝니다. 채점과 무관하므로 새 버전을 만들지 않습니다.

### GET `/api/problems/{problemId}/editor?versionId=`

- `versionId`(선택): 없으면 초안, 초안이 없으면 최신 공개 버전입니다. 이 문제의 버전이 아니거나 볼 수 없는 버전(남의 초안)이면 404입니다.
- 분반 과제 문제로만 볼 수 있으면 `versionId`가 그 배정 버전이어야 하고(없거나 다르면 404), `versions`에는 배정 버전만 담고 `isOwner = false`입니다. 남의 교사 문제를 맡은 조교·교체된 담당 교사가 학생 상세(DASH-02)에서 활동 질문·정답과 케이스 입력을 볼 때 씁니다. 11/20 에 넣었습니다(분반 운영에서 빠지면 다시 404, 학생은 404 그대로 - `AssignedProblemEditorApiTest`).
- 응답: 200 `ProblemEditorResponse`. 언어 목록은 앱이 한 번 받아 두므로 넣지 않습니다.
- 숨김 테스트케이스와 모범 답안이 들어 있어 `PROBLEM_AUTHOR`만 받습니다. 템플릿·학교 문제도 교사에게는 숨김 케이스·모범 답안을 보여 줍니다(복제하면 어차피 보임).

### POST `/api/problems/{problemId}/versions`

- 본문 없음 → 201 `ProblemEditorResponse`(새 초안).
- 최신 공개 버전의 기본 정보·테스트케이스·활동·모범 답안을 `version_no + 1` 초안으로 복사합니다. 채점 입력이 같으므로 `verified_at`도 복사합니다(지문 오타만 고치면 다시 검증하지 않고 공개). 모범 답안 복사는 11/10, 활동 복사는 11/11에 넣었습니다(`createdBy`는 복사한 사람, 복제·학교 공개와 같음).
- 이미 초안이 있으면 새로 만들지 않고 그 초안을 200으로 돌려줍니다. 응답이 201·200 두 가지라 OpenAPI에 두 응답을 모두 적었습니다(operationId `createProblemVersion`).
- 한 번도 공개하지 않은 문제(1번 초안만 있음)도 위 문장대로 그 초안을 200으로 돌려줍니다(결정됨(11/29) - 11/7 구현은 공개 버전을 먼저 찾아 409 `PROBLEM_NOT_PUBLISHED`였고 11/29 에 고침, server `08d1f45`). 409 는 버전이 하나도 없을 때만 남는데 문제를 만들면 1번 초안이 함께 생기므로 실제로는 나지 않습니다. web 은 200 이어도 201 과 같이 'vN 초안을 만들었어요'라고 알립니다(공개 전 문제에는 새 버전 버튼이 없어 거의 보이지 않음).
- 동시에 두 번 오면 문제 행을 잠가(학교 공개와 같은 잠금) 차례로 처리하므로 하나만 201이고 나머지는 같은 초안 200입니다(SEC-04). 설계의 'UNIQUE (problem_id, version_no)에 걸린 쪽이 기존 초안 200' 대신 행 잠금을 썼고, 결과는 같습니다. PostgreSQL은 고유 제약 위반 뒤 같은 트랜잭션을 더 쓸 수 없어 기존 초안을 읽으려면 새 트랜잭션이 필요하기 때문입니다(구현에서 정함(11/7)).
- 학교 문제는 플랫폼 관리자도 403입니다. 학교 문제는 소유 교사가 없어 아무도 직접 고치지 않고, 학교 공개가 학교 문제 행을 잠그지 않은 채 다음 `version_no`로 공개 버전을 덧붙입니다. 관리자 초안을 허용하면 이 번호 계산과 겹쳐(고유 제약 500) 초안보다 높은 번호의 공개 버전이 생길 수 있어, 학교 공개의 '템플릿·학교 문제 403'과 같게 막았습니다. 관리자는 교사 문제·템플릿에는 새 버전을 만듭니다(구현에서 정함(11/7)).
- 기존 버전과 그 버전의 과제·제출은 그대로입니다(JUDGE-04). 과제는 배정한 버전에 고정되고, 새 버전은 새로 배정합니다([learning.md](learning.md) '결정과 이유').

### POST `/api/problems/{problemId}/clone`

- 본문 없음 → 201 `ProblemEditorResponse`(새 문제).
- 원본의 최신 공개 버전을 새 문제의 1번 초안으로 복사합니다(테스트케이스·활동·모범 답안 포함, `verified_at` 유지). 모범 답안(11/10)·활동(11/11)까지 복사합니다.
- 본인 문제에 공개 버전이 없으면 409 `PROBLEM_NOT_PUBLISHED`입니다. 남의 문제는 공개 버전만 보이므로(위 '볼 수 있는 문제') 공개 버전이 없으면 404입니다(구현에서 정함(11/6)).
- 새 문제의 소유 범위는 만들기와 같은 규칙이고, `origin_problem_id` = 원본, 제목·태그를 복사합니다.
- 원본 행에는 쓰지 않습니다. 복제본을 고쳐도 원본은 바뀌지 않습니다(JUDGE-05). 본인 문제도 복제할 수 있습니다(비슷한 문제 만들기).

### POST `/api/problems/{problemId}/share-to-school`

- 본문 없음 → 201 `ProblemResponse`(학교 문제).
- `TEACHER` 문제만 됩니다(템플릿·학교 문제는 403). 공개 버전이 없으면 409 `PROBLEM_NOT_PUBLISHED`입니다.
- 최신 공개 버전을 학교 문제(`owner_scope = SCHOOL`, `owner_school_id` = 원본 TEACHER 문제의 `owner_school_id`, `owner_user_id` NULL, `origin_problem_id` = 이 문제)로 복사하고 바로 공개 상태로 둡니다(검증을 마친 버전의 복사본이므로 `verified_at`과 함께 `published_at` = 지금). 교사가 부르면 원본의 학교는 호출자 학교와 같습니다. 학교가 없는 플랫폼 관리자도 `PROBLEM_AUTHOR` 전체 범위라 부를 수 있어 원본의 학교로 정했습니다(구현에서 정함(11/6)). 복사 범위는 복제와 같습니다(모범 답안·활동 포함).
- 다시 공개하면 새 학교 문제를 만들지 않고, 이 문제로 만든 학교 문제에 새 버전으로 덧붙입니다. 원본 문제 행을 잠그고 처리해 두 번 눌러도 학교 문제는 하나입니다. 이때 학교 문제의 제목·태그도 원본에 맞춥니다(학교 문제는 직접 고치는 사람이 없음). 같은 공개 버전을 두 번 공개하면 같은 내용의 버전이 하나 더 붙습니다(구현에서 정함(11/6)).
- 학교 문제는 소유 교사가 없어 아무도 직접 고치지 않고, 같은 학교 교사는 복제해서 고칩니다(JUDGE-05).

### PUT `/api/problem-versions/{versionId}`

- 요청: `SaveProblemVersionRequest` → 200 `ProblemEditorResponse`. 초안만 됩니다.
- DTO 검증 뒤 서버 검사(실패하면 400 `VALIDATION_FAILED`, `fieldErrors[].field`는 아래 경로)

| 필드 | 규칙 |
| --- | --- |
| `allowedLanguages[i]` | 활성 언어, 중복 없음. 뺀 언어의 모범 답안은 지움(구현에서 정함 11/10, 아래 모범 답안 저장 절). FUNCTION이면 `harness_template`이 있는 언어만. 11/9에 Python·Java·Kotlin의 래퍼를 채워(db-artifacts `47687fe`) FUNCTION 문제가 세 언어 모두에서 이 검사를 통과합니다. 그 전에는 실제 언어 행의 래퍼가 비어 있어 FUNCTION 문제는 이 칸 오류였고, server 테스트는 래퍼 자리를 넣은 자기 언어 행을 썼습니다 |
| `starterCode.<언어>` | 키는 허용 언어 중에서, 코드당 50,000자(제출과 같음). 빠진 언어는 공개 조건에서 막음 |
| `functionSignature` | FUNCTION이면 필수, STDIO면 null |
| `functionSignature.name` | 채점 래퍼가 쓰는 이름이 아님: 읽기·쓰기 함수 16개(`readInt`~`writeStringArray`), `args`, `main`(허용 언어와 관계없이, `Main`은 받음), `primecode`로 시작하는 이름(대소문자·앞 밑줄 무시). 같으면 학생 함수 대신 래퍼 이름이 불리거나 `main`은 Kotlin 래퍼 진입점과 겹쳐 컴파일 오류가 나기 때문이고, 채점 래퍼 생성기와 같은 검사입니다([execution.md](execution.md) '엔진 어댑터와 채점 래퍼'). 언어 예약어는 아직 거르지 않습니다(구현에서 정함(11/9), server `0d41782`·`06575a2`) |
| `functionSignature.params[i].type`, `functionSignature.returns` | 추상 타입 표에 있고 허용 언어 모두의 `type_map`에 있음 |
| `functionSignature.params[i].name` | 서로 다름 |

- 입력 방식이나 시그니처를 바꾸면 기존 테스트케이스·조사 지점이 맞지 않을 수 있습니다. 저장은 받고 공개 조건(`TEST_CASE_INVALID`, `ACTIVITY_INVALID`)에서 막습니다.
- `statementMd`는 원문으로 저장하고, 화면은 한 곳의 마크다운 렌더러로 정제해 그립니다(SEC-01).

### PUT `/api/problem-versions/{versionId}/test-cases`

- 요청: `SaveTestCasesRequest` → 200 `ProblemEditorResponse`. 초안만 됩니다.
- 목록 순서가 `seq`(1부터)입니다. 기존 행을 지우고 flush한 뒤 다시 넣습니다(같은 `seq` 고유 제약).
- 크기 제한(SEC-13, 제안값): 0~50개, 모든 입력·기대 출력 합계 200,000자. Nginx 기본 요청 크기(1MB) 안에 듭니다.
- 형식 검사(SEC-06, 실패하면 400 `items[3].inputData` 등)

| 입력 방식 | `inputData` | `expectedOutput` |
| --- | --- | --- |
| FUNCTION | JSON 배열. 길이 = 매개변수 수, 원소마다 추상 타입 검사 | `returns` 타입의 JSON 값 |
| STDIO | 원문. 줄바꿈은 `\n`으로 바꿔 저장 | 원문. 줄바꿈은 `\n` |

- FUNCTION 값은 공백 없는 JSON으로 바꿔 저장합니다. 래퍼가 출력하는 JSON 한 줄과 바로 비교할 수 있게 하기 위해서입니다(비교 규칙은 [execution.md](execution.md)).
- 입력은 텍스트로 저장만 하고 평가하지 않습니다. 채점 때 표준 입력으로만 넘깁니다(SEC-05).
- SAMPLE·HIDDEN 각 1개 이상은 저장 조건이 아니라 공개 조건입니다(JUDGE-02).

### PUT `/api/problem-versions/{versionId}/activities`

- 요청: `SaveProblemActivitiesRequest` → 200 `ProblemEditorResponse`. 초안만 됩니다.
- 목록 순서가 `seq`이고 그대로 학생 화면 순서입니다(PRIMM-01). 0~20개이고, 같은 단계를 여러 번 둘 수 있으며 순서는 자유입니다. 다섯 단계를 모두 둘 필요는 없고, `MAKE`만 두면 제작 전용 문제입니다(PRIMM-01 명세 추가). 학생 화면은 `MAKE`만 있으면 `codeStart = EMPTY`(빈 코드)로 열리고, 그 외에는 템플릿으로 열립니다. 코드는 바뀌지 않았습니다.
- `content`는 단계별 JSON Schema(→ DTO의 '활동 content')로 검사한 뒤 교차 검사를 합니다. 실패하면 400, 경로 예 `items[2].content.checkpoints[0].line`.
  - 교차 검사: 활동 안 `key` 중복, INVESTIGATE `language`(허용 언어이고 `live_trace` 언어이며 템플릿 코드가 있음), `line` ≤ 그 언어 템플릿 코드 줄 수, `input`이 테스트케이스 입력 형식에 맞음.
- 활동은 채점 입력이 아니어서 검증 상태를 바꾸지 않습니다. 기본 정보를 나중에 바꿔 맞지 않게 되면 공개 조건 `ACTIVITY_INVALID`로 막습니다.
- 구현에서 정함(11/11): 검사는 JSON Schema 라이브러리 대신 같은 규칙을 코드로 봅니다(server `ActivityRules`, 계약 파일 `../contracts/activity-content/`). 키 중복은 질문·조사 지점 키가 활동 안에서, 답안 칸 키가 그 질문 안에서 서로 다르게 봅니다. 볼 변수 이름은 `^[A-Za-z_][A-Za-z0-9_]{0,30}$`입니다. 조사 언어가 틀리면(허용·`live_trace`·템플릿) 줄 상한은 보지 않고 언어 오류 하나만 냅니다. 활동 이름은 DTO `@NotBlank`가 먼저 보므로 이름이 비면 content 검사 전에 400입니다. 초안 활동은 지운 뒤 다시 넣습니다(초안에는 응답이 없음).

### PUT `/api/problem-versions/{versionId}/reference-solutions`

- 요청: `SaveReferenceSolutionsRequest` → 200 `ProblemEditorResponse`. 초안만 됩니다.
- 언어마다 하나(중복 400), 언어는 허용 언어 중에서, 코드 50,000자. 목록에 없는 언어의 답안은 지웁니다.
- **여러 언어 규칙(JUDGE-03):** 모범 답안은 1개 이상이면 되고 모든 허용 언어에 있을 필요는 없습니다. 등록한 답안은 모두 모든 테스트케이스를 통과해야 공개합니다. 답안이 없는 허용 언어는 PUT 기본 정보의 타입·래퍼 검사로 채점할 수 있음만 보장합니다.
- 구현에서 정함(11/10): 같은 언어의 답안은 행을 바꾸지 않고 코드만 고칩니다. 오류 경로는 `items[i].language`(같은 언어 두 번, 허용 언어가 아님)입니다. 기본 정보 저장에서 허용 언어를 빼면 그 언어의 모범 답안을 지웁니다(채점할 수 없고 출제 화면에 고칠 곳이 없어 공개가 막히기만 함).

### POST `/api/problem-versions/{versionId}/verify`

- 본문 없음 → 202 `ProblemVerificationResponse`(`QUEUED`).
- 조건: 초안(아니면 409 `VERSION_ALREADY_PUBLISHED`), 모범 답안과 테스트케이스가 각각 1개 이상(아니면 409 `VERIFICATION_NOT_READY`).

| 순서 | 동작 |
| --- | --- |
| 접수 | 초안 → 모범 답안·테스트케이스 각 1개 이상(409) → 빈도 제한(429) 순으로 봅니다(구현에서 정함(11/10)). Redis `problem:verify:{versionId}`(JSON, TTL 24시간 제안)에 작업 ID(`jobId`, UUID), 요청자 `userId`, 상태 `QUEUED`, 채점 입력 해시, 접수 시각을 둡니다. 같은 해시로 `QUEUED`·`RUNNING`인 작업이 있으면 새로 만들지 않고 그 작업을 202로 돌려줍니다. 새 작업이면 execution `enqueueVerification(problemVersionId, jobId)`를 부릅니다 |
| 실행 | execution이 채점 대기열 `exec:queue:grade` 맨 뒤에 `verification:{problemVersionId}:{jobId}`로 넣고, 꺼낼 때 `startVerification`으로 상태를 `RUNNING`으로 바꾸며 입력을 받아 모든 모범 답안 × 모든 테스트케이스(SAMPLE·HIDDEN)를 같은 래퍼·엔진으로 돌립니다. `submission` 행을 만들지 않고 학생당 대기 제한에 들지 않습니다 |
| 반영 | execution이 결과를 problems `finishVerification(problemVersionId, jobId, solutions[])`로 넘기면(설계의 이벤트 `ReferenceSolutionsVerified` 대신 시작과 같은 방향의 직접 호출, 구현에서 정함(11/10)) `jobId`가 Redis의 작업 ID와 같을 때만(다르면 더 새 작업이 있어 버림) 버전 행을 잠그고 해시를 다시 계산합니다. 같고 모두 통과면 `PASSED`와 모든 답안 `verified_at` = 지금, 하나라도 실패면 `FAILED`(`verified_at`은 NULL 그대로). 다르면(검증 중에 저장함) `OUTDATED`로 두고 `verified_at`을 쓰지 않습니다. 케이스 결과는 Redis 기록에 둡니다. 답안별 `passed`는 그 기록의 케이스로 정하고, 응답 `cases`는 지금 테스트케이스 ID로 잇습니다 - 엔진이 도는 동안 테스트를 다시 저장하면(ID가 바뀜) `cases`가 비어 보일 수 있습니다(다시 검증하면 채워짐) |
| 실패 | 케이스에 `SYSTEM_ERROR`가 있거나(엔진 오류) 접수 후 5분(제안값)이 지나도 끝나지 않으면 `ERROR`입니다. 시간 초과는 조회가 이 시각으로 판정하므로 따로 쓰지 않습니다 |
| 알림 | Redis 기록의 요청자에게 STOMP `PROBLEM_VERIFICATION_FINISHED` |

빈도 제한(SEC-13, 제안값)

| 이름 | 한도 | 창 | 넘을 때 |
| --- | --- | --- | --- |
| `verify` | 교사당 10회 | 10분 | 429 `RATE_LIMITED` |

- 숨김 케이스를 포함한 결과를 교사에게만 보이므로 학생 쪽 규칙(JUDGE-14)과 무관합니다.

### GET `/api/problem-versions/{versionId}/verification`

- 응답: 200 `ProblemVerificationResponse`. Redis 기록이 없으면 `NOT_RUN`과 빈 `solutions`입니다(이때 공개 가능 여부는 답안의 `verifiedAt`으로 봅니다).
- STOMP가 끊겨 있으면 web은 `QUEUED`·`RUNNING` 동안 3초 간격(제안값)으로 이 경로를 다시 부릅니다(README 'STOMP는 알림').

### POST `/api/problem-versions/{versionId}/publish`

- 본문 없음 → 200 `ProblemEditorResponse`.
- 아래 조건을 모두 채워야 공개합니다. 하나라도 빠지면 409 `PROBLEM_NOT_PUBLISHABLE`이고, 빠진 조건은 출제 화면 묶음의 `publishBlockers`로 봅니다(화면은 공개 전에 체크리스트로 보여 줌).

| 조건 | `PublishBlocker` | 요구사항 |
| --- | --- | --- |
| SAMPLE 1개 이상 | `SAMPLE_CASE_MISSING` | JUDGE-02 |
| HIDDEN 1개 이상 | `HIDDEN_CASE_MISSING` | JUDGE-02 |
| 테스트케이스가 지금 입력 방식·시그니처와 맞음 | `TEST_CASE_INVALID` | JUDGE-01, SEC-06 |
| 허용 언어마다 템플릿 코드 | `STARTER_CODE_MISSING` | JUDGE-01 |
| 허용 언어가 모두 활성 | `LANGUAGE_DISABLED` | OPS-05 |
| PRIMM 활동 1개 이상 | `ACTIVITY_MISSING` | JUDGE-03·PRIMM-01(11/29) |
| 활동 `content`가 지금 기본 정보와 맞음(조사 지점 줄 등) | `ACTIVITY_INVALID` | PRIMM-05 |
| 모범 답안 1개 이상 | `REFERENCE_SOLUTION_MISSING` | JUDGE-03(2주부터) |
| 모든 모범 답안 `verified_at` 있음 | `REFERENCE_SOLUTION_NOT_VERIFIED` | JUDGE-03(2주부터) |

- 1주에는 위 표에서 '2주부터' 두 조건 없이 공개했고, 11/10에 검증(JUDGE-03)과 함께 켰습니다(아직 배포 전이라 검증 강화가 문제 되지 않음). `ACTIVITY_INVALID`는 11/11 활동 저장과 함께 켜서 여덟 개를 판정했고, 11/29 사용자 결정으로 `ACTIVITY_MISSING`을 더해 지금은 아홉 개입니다(server `f114fa6`, web 출제 화면 공개 조건 문구 `ac500ab`).
- 버전 행을 `SELECT … FOR UPDATE`로 잠근 뒤 초안인지 확인하고 `published_at`을 넣습니다. 이미 공개했으면(두 번 누름) 409 `VERSION_ALREADY_PUBLISHED`입니다. 설계의 조건부 `UPDATE … WHERE published_at IS NULL` 대신 저장 PUT과 같은 행 잠금을 썼고, 결과는 같습니다(구현에서 정함(11/6)).
- 활동이 0개면 `ACTIVITY_MISSING`으로 공개하지 않습니다(결정됨(11/29)). 11/22 까지는 활동 없이 공개·배정되어 학생 풀이 화면에 편집기·제출이 없었습니다. 이미 공개한 버전은 그대로 두므로, 활동 없이 공개한 버전을 학교에 공개하면 그대로 복사됩니다. 복제·새 버전 초안은 공개할 때 이 조건으로 막힙니다.
- 조사 단계 추적 기록(`execution_trace`) 생성은 PRIMM-06(다음 단계)이라 공개 때 하지 않습니다.

### 수용 기준 대응

| 수용 기준 | 만족하는 곳 |
| --- | --- |
| JUDGE-01 학생 화면에서 허용 언어별 템플릿과 함께 열림 | 공개 조건 `STARTER_CODE_MISSING`, `solveContent` → learning `solve-view` |
| JUDGE-02 학생 응답에 숨김 케이스 입력·기대 출력 없음 | 이 문서의 문제 엔드포인트는 학생 404·403, `solveContent`는 SAMPLE만, '학생에게 보내지 않는 값', 공개 조건 SAMPLE·HIDDEN 각 1개 |
| JUDGE-03 검증에 실패한 문제는 공개 불가 | 검증 `FAILED`면 `verified_at` NULL → 공개 409 `PROBLEM_NOT_PUBLISHABLE`·`REFERENCE_SOLUTION_NOT_VERIFIED`. 채점 입력을 바꾸면 `verified_at`을 지움 |
| JUDGE-04 버전이 바뀌어도 이전 제출 결과 그대로 | 공개 버전 저장 409, 새 버전은 새 행으로 복사, 공개 버전 행은 지우지 않음. 과제는 배정한 버전에 고정(`StudentAssignments.requireSolvable`, 다른 버전 ID 제출 404), 채점은 제출의 `problem_version_id`(`SubmissionGrader`). 테스트 `SubmissionApiTest` 'JUDGE-04 새 버전을 공개해도 이전 제출의 채점 결과가 그대로이고 원래 과제의 새 제출도 원래 버전 케이스로 채점한다'(11/22) |
| JUDGE-05 복제본이 원본을 참조하고 원본 불변 | `clone`이 `origin_problem_id`를 채우고 새 행에만 씀 |
| JUDGE-10 코드 변경 없이 새 언어 추가 | `programming_language` 행 추가 → 언어 목록, 허용 언어·타입 검사가 데이터로 동작. 11/22 시연(위 '언어 추가'의 시연 절차)과 실제 엔진 테스트 |
| OPS-05 설정 변경만으로 활성·비활성 | `is_enabled` → 언어 목록, 저장 검사, `LANGUAGE_DISABLED` |
| PRIMM-01 바꾼 활동 순서가 학생 화면에 그대로 | PUT 활동의 목록 순서 = `seq`, learning `solve-view`가 `seq` 순 |
| PRIMM-02(출제 쪽) 한 퀴즈에 답안 필드 여러 개 | PREDICT `questions[].fields` 1~5개 |
| PRIMM-05 "4번 줄 세 번째 실행"에서 질문 | INVESTIGATE `checkpoints[]`의 `line: 4`, `hit: 3`, `question`. 응답 기록은 learning |

## 실시간 메시지

| 방향 | 대상 | type | 필드 | 요구사항 |
| --- | --- | --- | --- | --- |
| server → 검증 요청자 | `/user/queue/problem-verifications` | `PROBLEM_VERIFICATION_FINISHED` | `problemVersionId`, `status`(`PASSED`·`FAILED`·`OUTDATED`·`ERROR`), `finishedAt` | JUDGE-03 |

- 케이스별 결과는 싣지 않고 GET `verification`으로 받습니다.
- 구현(11/10) 뒤 기준은 [`../contracts/stomp/problem-verifications.schema.json`](../contracts/stomp/problem-verifications.schema.json)입니다. web 출제 화면은 STOMP 연결(학생 화면과 함께) 전이라 진행 중이면 3초마다 GET으로 받습니다.

## 새로 만들거나 바꿀 DTO

그대로 쓰는 것: `ProblemResponse`, `ProblemVersionResponse`, `TestCaseResponse`, `ProblemActivityResponse`, `ReferenceSolutionResponse`, `SaveReferenceSolutionRequest`.

**바꾸는 DTO**

| DTO | 바뀌는 것 |
| --- | --- |
| `CreateProblemRequest` | `version: SaveProblemVersionRequest` 추가(필수, `@Valid`). 1번 초안의 내용 |
| `SaveProblemVersionRequest` | 필드 그대로. KDoc의 '공개 후 - 새 버전 생성'을 '초안만 저장, 공개 후 수정은 새 버전 초안'으로 |
| `SaveTestCaseRequest` | `seq` 제거(목록 순서) |
| `SaveProblemActivityRequest` | `seq` 제거(목록 순서) |
| `ProgrammingLanguageResponse` | `supportedTypes: List<String>` 추가(`type_map` 키, 정렬). 언어별 타입 이름(`IntArray` 등)은 계속 뺌 |

**새 요청 DTO**

| DTO | 필드 | 제약 |
| --- | --- | --- |
| `UpdateProblemRequest` | `title`, `tags` | `CreateProblemRequest`와 같음 |
| `SaveTestCasesRequest` | `items: List<SaveTestCaseRequest>` | `@Valid`, 50개 이하 |
| `SaveProblemActivitiesRequest` | `items: List<SaveProblemActivityRequest>` | `@Valid`, 20개 이하 |
| `SaveReferenceSolutionsRequest` | `items: List<SaveReferenceSolutionRequest>` | `@Valid`, 10개 이하 |

**`ProblemEditorResponse`**(출제 화면 묶음)

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `problem` | `ProblemResponse` | |
| `version` | `ProblemVersionResponse` | 지금 보는 버전 |
| `versions` | `List<ProblemVersionSummaryResponse>` | 볼 수 있는 버전, `versionNo` 내림차순 |
| `testCases` | `List<TestCaseResponse>` | `seq` 순, HIDDEN 포함 |
| `activities` | `List<ProblemActivityResponse>` | `seq` 순, 정답 포함 |
| `referenceSolutions` | `List<ReferenceSolutionResponse>` | |
| `verification` | `ProblemVerificationResponse?` | 본인 문제의 초안일 때만, 그 밖은 null. 2주에 추가 |
| `publishBlockers` | `List<PublishBlocker>` | 본인 문제의 초안에 남은 공개 조건. 그 밖은 `[]` |
| `isOwner` | `Boolean` | 본인 문제. 편집 가능 = `isOwner && version.publishedAt == null` |
| `schoolProblemId` | `Long?` | 이 문제를 학교에 공개해 만든 학교 문제 |

1주에는 `activities`·`referenceSolutions`가 빈 목록이고 `verification` 필드는 없었습니다. 11/10에 `referenceSolutions`를 채우고 `verification`을 nullable 필드로 더했으며(호환되는 변경), `TestResultStatus`·`TestCaseKind`를 `shared`로 옮겼습니다. `activities`는 11/11부터 채웁니다.

**`ProblemVersionSummaryResponse`**: `id: Long`, `versionNo: Int`, `createdAt: Instant`, `publishedAt: Instant?`

**`ProblemListItemResponse`**

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `id` | `Long` | |
| `ownerScope` | `OwnerScope` | |
| `originProblemId` | `Long?` | 교사 문제·템플릿은 복제 원본, 학교 문제는 학교 공개한 원본 교사 문제(`ProblemResponse`도 같음). web 출제 화면은 교사 문제에만 '복제한 문제'로 표시합니다(11/9) |
| `title`, `tags` | `String`, `List<String>` | |
| `difficulty` | `Short?` | 최신 버전(본인 문제가 아니면 최신 공개 버전) |
| `allowedLanguages` | `List<String>` | 같은 버전 |
| `publishedVersionId` | `Long?` | 최신 공개 버전. 과제 배정에 씀 |
| `publishedVersionNo` | `Int?` | |
| `draftVersionId` | `Long?` | 본인 문제의 초안, 그 밖은 null |
| `sharedToSchool` | `Boolean` | TEACHER 문제를 학교에 공개했는지 |
| `createdAt` | `Instant` | |

**`ProblemVerificationResponse`**

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `problemVersionId` | `Long` | |
| `status` | `VerificationStatus` | |
| `requestedAt`, `finishedAt` | `Instant?` | |
| `solutions[]` | | 언어별 결과 |
| `solutions[].language` | `String` | |
| `solutions[].passed` | `Boolean?` | 끝나기 전 null. 끝나면 그 답안의 원래 케이스 결과가 모두 통과인지(검증 중 테스트를 다시 저장해 `cases`에서 빠진 케이스도 셈, 결과가 비면 false, 11/15 코드 검토) |
| `solutions[].cases[]` | | `testCaseId: Long`, `seq: Short`, `kind: TestCaseKind`, `status: TestResultStatus`, `timeMs: Int?`, `memoryKb: Int?`, `errorType: String?`, `errorLine: Int?`, `outputExcerpt: String?`(실제 출력 발췌, HIDDEN 포함, 길이는 execution 발췌와 같음), `errorMessage: String?`(오류 원문 앞 2,000자 - 컴파일러 메시지·stderr. 교사 화면의 검증 실패 풀이용, 구현에서 정함(11/10)). `outputExcerpt`·`errorMessage`의 NUL(U+0000)은 U+FFFD로 바꾼 값입니다(검증 기록 JSON을 앱 JSON 설정으로 읽으므로) |

**열거형**(web은 모르는 값을 기본 처리)

| 열거형 | 값 |
| --- | --- |
| `VerificationStatus` | `NOT_RUN`, `QUEUED`, `RUNNING`, `PASSED`, `FAILED`, `OUTDATED`, `ERROR` |
| `PublishBlocker` | 공개 조건 표의 9개(`ACTIVITY_MISSING`은 11/29 추가 - 열거형 값 추가, web 은 모르는 값에 기본 문구) |

`TestResultStatus`는 execution과 함께 쓰므로 `shared`로 옮깁니다.

### 활동 content(`problem_activity.content`)

단계별 JSON Schema 파일로 저장 전에 검사합니다(SEC-06). 공통 규칙은 다음과 같습니다.

- 정의하지 않은 키는 거부합니다(`additionalProperties: false`, `__proto__`·`constructor` 포함).
- `key`는 `^[a-z0-9_]{1,20}$`이고 한 활동 안에서 서로 다릅니다. 학생 응답(`SubmitActivityAnswerRequest.answers`)의 '질문 키 → 필드 키'가 이 키입니다.
- 필드 객체는 `{ key, label, answer }`입니다. `label` 50자·null 가능, `answer` 200자·null이면 정답이 없는 서술형(학생 응답 `isCorrect` null).
- `input`은 테스트케이스 `inputData`와 같은 형식입니다(FUNCTION은 인자 JSON 배열, STDIO는 원문).
- `?`가 붙은 키는 빼거나 null로 둘 수 있습니다.

| 단계 | content | 제약 |
| --- | --- | --- |
| PREDICT | `{"questions":[{"key","prompt","input"?,"fields":[필드]}]}` | 질문 1~10개, `prompt` 1~500자, 필드 1~5개. `input`이 있으면 학생 화면이 템플릿 코드를 그 입력으로 실행해 예측과 나란히 보임 |
| RUN | `{"task"}` | `task` 마크다운 1~5,000자 |
| INVESTIGATE | `{"language","input"?,"checkpoints":[{"key","line","hit","description","watch"?,"question"?,"fields"}]}` | `language`: 허용 언어·`live_trace`(4주는 Python)·템플릿 있음. `input`: FUNCTION이면 필수. 조사 지점 1~20개, `line` 1~템플릿 줄 수, `hit` 1~1,000(그 줄의 n번째 실행), `description` 1~1,000자, `watch` 변수 이름 10개 이하, `question` 500자. `question`이 null이면 `fields`는 `[]`, 있으면 1~5개 |
| MODIFY | `{"task"}` | 시작 코드는 버전의 `starterCode`(코드 시작 방식은 learning `codeStart`) |
| MAKE | `{"task"}` | 같음 |

```json
{"questions":[{"key":"q1","prompt":"[3,8,5]이면 결과는?","input":"[[3,8,5]]","fields":[{"key":"out","label":"반환값","answer":"16"}]}]}
{"language":"python","input":"[[3,8,5,2]]","checkpoints":[{"key":"c1","line":4,"hit":3,"description":"세 번째 반복입니다.","watch":["total"],"question":"지금 total은?","fields":[{"key":"v","label":null,"answer":"16"}]}]}
```

스키마 파일은 `../contracts/activity-content/{stage}.schema.json`에 둡니다. 구현에서 정함(11/11): server는 같은 규칙을 코드(`ActivityRules`)로 검사하고, web은 같은 모양을 손으로 쓴 타입으로 둡니다(출제 `src/problems/activityDraft.ts`, 학생 `src/learning/solveText.ts`). 스키마에서 타입을 만드는 단계가 없으므로 계약 파일을 바꾸면 이 파일들을 함께 고칩니다(목록은 [contracts/README](../contracts/README.md)). V1 COMMENT의 예와 키 이름(`questions`·`fields`·`answer`, `checkpoints`·`line`·`hit`·`watch`·`question`, `task`)은 같고, 조사 지점에 `key`·`description`·`fields`, 활동에 `language`·`input`을 더했습니다.

## 오류 코드

| 코드 | 상태 | 문구(해요체) | 언제 |
| --- | --- | --- | --- |
| `VERSION_ALREADY_PUBLISHED` | 409 | 공개한 버전은 고칠 수 없어요. 새 버전을 만들어 고쳐 주세요. | 공개 버전에 저장·검증·공개 |
| `PROBLEM_NOT_PUBLISHABLE` | 409 | 공개 조건을 아직 채우지 못했어요. 확인 목록을 봐 주세요. | 공개 조건 미충족(`publishBlockers`) |
| `PROBLEM_NOT_PUBLISHED` | 409 | 아직 공개하지 않은 문제예요. | 공개 버전 없이 복제·학교 공개(새 버전 초안은 11/29 부터 1번 초안 200 - 버전이 하나도 없을 때만 409). [learning.md](learning.md)도 같은 코드를 씀(공개 전 버전을 과제·진로 대상으로 지정) |
| `VERIFICATION_NOT_READY` | 409 | 모범 답안과 테스트케이스를 먼저 저장해 주세요. | 모범 답안이나 테스트케이스가 없는데 검증 요청 |

## 확장 지점

| 다음 단계 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| OPS-01 템플릿 검수 | `POST /api/problem-versions/{versionId}/review-requests`, 관리자 승인·반려. 승인하면 PLATFORM 문제 생성(`problem_review.template_problem_id`) | 학교 공개와 같은 '공개 버전을 범위만 바꿔 복사'하는 절차를 그대로 씀. 템플릿이 복사본이라 원본 교사가 고쳐도 안 바뀜 |
| OPS-02 품질 점검 | 관리자 목록(정답률·신고된 문제) | 정답률은 `submission`, 신고는 `content_report`(`PROBLEM`)에서 읽음. 검증 실패를 오래 남기려면 그때 저장 테이블을 더함(지금 결과는 Redis) |
| OPS-03 런타임 재검증 | 공개 버전에 대한 관리자용 검증 요청 | 검증이 '버전 + 모범 답안'만 입력으로 받으므로 대상만 공개 버전으로 넓힘 |
| JUDGE-08 Runno | 언어 행의 `browser_engine`·`browser_version` | 실행 위치를 언어 목록의 `browserEngine`으로 web이 판단 |
| PRIMM-06 서버 추적 | INVESTIGATE `language`의 `live_trace` 조건을 풀고, 공개 때 `execution_trace` 생성 | 조사 활동이 이미 `language`·`input`을 가져 `execution_trace`의 (활동, 언어, 입력) 키와 맞음 |
| 학교 관리자 | `PROBLEM_AUTHOR @ 학교`로 학교 문제 직접 편집 | 학교 문제를 소유 교사 없는 학교 소유로 두었고, TEACHER 문제에도 `owner_school_id`를 채움 |
| 실행 언어 관리 화면 | 만들지 않음(OPS-05) | 언어는 데이터이고 API는 목록만 읽음 |
| 타입 추가(`double`, 2차원 배열) | 추상 타입 표와 값 검사기 | 시그니처가 타입 이름 문자열이고 언어 대응은 `type_map` 데이터 |
| ADM-10 과목 복제 | 과제의 `problemVersionId`를 그대로 복사 | 공개 버전은 바뀌지 않으므로 복제한 과목이 같은 버전을 안전하게 참조 |

## 결정과 이유

| 결정 | 이유 |
| --- | --- |
| 학교 공개 = 공개 버전을 SCHOOL 문제로 복사(사용자 결정, 11/2) | V1 `problem_owner_matches_scope`가 SCHOOL에 `owner_user_id` NULL을 요구하므로 그대로 맞고, '학교 문제는 복제 후 수정'이 저절로 지켜짐. 복제·검수 승인과 같은 복사 절차 하나로 끝남. TEACHER 문제에 표시만 두는 방식은 `owner_school_id`의 뜻이 둘이 되어 버림 |
| 공개 후 수정은 '새 버전' 동작으로 명시 | 탭별 저장이 여러 번이라 저장할 때 자동으로 갈라지면 어느 저장에서 버전이 생기는지 헷갈림. 문제마다 초안 하나 |
| 하위 목록은 통째 PUT(항목별 CRUD 없음) | 초안에만 쓰므로 행을 참조하는 곳이 없고, 순서가 목록 순서로 정해져 PRIMM-01이 단순함. 항목에 필드를 더하는 규칙은 README 'PUT 요청에 필드를 추가할 때'의 예외 |
| 저장 응답 = 출제 화면 묶음 | 검증 무효화·공개 조건을 server가 계산하므로 web이 상태를 맞추지 않고 통째로 바꿔 끼움. 교사 화면이고 크기 제한 안 |
| 검증 결과는 Redis, DB에는 `verified_at`만 | 스키마를 바꾸지 않음. 결과가 사라져도 다시 검증하면 됨 |
| 공개 조건 실패는 코드 하나 + `publishBlockers` | 조건이 늘어도 오류 코드가 늘지 않고, 열거형 값 추가는 호환되는 변경 |
| 활동 content는 Map + 단계별 JSON Schema | SEC-06 요구 그대로. 스키마 파일 하나를 server 검사(`ActivityRules`)와 web 타입(손으로 씀)의 기준으로 두고, 바꾸면 함께 고침 |
| `editor`, `verification`은 단수형 | README '경로와 메서드'의 예외(부모마다 하나뿐인 하위 자원) |
| 같은 초안을 두 탭에서 저장하면 마지막 저장이 이김 | 교사 한 명이 쓰는 화면. 낙관적 락 컬럼을 더하지 않음 |
