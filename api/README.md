# PrimeCode API 설계

2026-11-02 작성 · 기준: [요구사항 명세서](../requirements.md), [4주 구현 계획](../plan.md), db-artifacts의 `V1__init_schema.sql`, server의 엔티티·요청·응답 DTO

기능 영역별 REST API, 실시간 메시지(STOMP), 내부 API의 설계입니다. 이 폴더는 구현 전 설계이고, 구현한 뒤에는 REST는 server가 springdoc로 만든 OpenAPI 명세가, STOMP 메시지와 JSONB 내용(활동 `content`, → [problems.md](problems.md))은 `../contracts/`의 JSON Schema가 기준입니다. 구현하면서 설계와 달라지면 해당 영역 문서를 함께 고칩니다.

## 문서 목록

| 문서 | 영역 | 요구사항 | server 패키지 | 주차 |
| --- | --- | --- | --- | --- |
| [identity.md](identity.md) | 인증·계정 | AUTH-01~03·06~08, ADM-02·03·05 | `identity`, `audit` | 1 |
| [organization.md](organization.md) | 학교·과목·분반·수강 | ADM-01·06~09 | `organization` | 1 |
| [problems.md](problems.md) | 문제·버전·테스트케이스·모범 답안·PRIMM 활동 구성·언어 목록 | JUDGE-01~05·10, PRIMM-01·05(출제), OPS-05 | `problem` | 1~2 |
| [execution.md](execution.md) | 실행·제출·채점·대기 순번 | JUDGE-07·09·11~15 | `execution` | 2 |
| [learning.md](learning.md) | 과제 배정·학생 학습 화면·활동 응답·맞춤 진로 | PRIMM-02~05·07~10 | `assignment` | 2 (PRIMM-10은 4주 조건부) |
| [lesson.md](lesson.md) | 차시·수업 상태·수업 자료·세션 일괄 해제 | LIVE-01~04, AUTH-04·05 | `lesson` | 3 |
| [workspace.md](workspace.md) | 코드 문서·원격 편집·collab 내부 API | LIVE-05~07 | `workspace` | 3 |
| [dashboard.md](dashboard.md) | 활동 보고·접속·대시보드·확인 필요 신호 | DASH-01~06·08·09, PRIMM-09 | `monitoring` | 3 |
| [community.md](community.md) | 질문·답변·공감·제출 게시판·선정 코드·신고·뱃지 표시 | BOARD-01~07·09 | `community` | 3 (BOARD-09는 4주 조건부) |
| [ai.md](ai.md) | AI 대화·힌트 공개 규칙·교사 열람 | AI-01~06 | `aifeedback` | 4 조건부 |
| [practice.md](practice.md) | 자유 연습 목록·풀이·연습 코드·연습 실행·제출·수업 잠금·풀이 공개·문제 통계 | PRAC-01~06 | `practice` | 4 조건부 |

설계하면서 사용자가 정해야 할 것으로 남긴 항목은 [결정 대기](open-questions.md)에 모았습니다.

## 하위 호환

### 호환이 깨지는 곳

web과 server를 함께 배포하더라도, 아래 경우에는 이전 코드와 새 코드가 동시에 돕니다.

- **열어 둔 탭과 캐시된 번들:** 수업 중(45분) 열어 둔 탭, 서비스 워커가 캐시한 web 번들은 배포 뒤에도 이전 코드로 요청합니다.
- **서버 2대 순차 배포(NFR-04):** 배포하는 동안 이전 서버와 새 서버가 함께 응답합니다.
- **collab:** server와 따로 배포합니다(`/internal/collab/**`).
- **STOMP 연결:** 수업 내내 연결이 유지되므로, 배포 전에 붙은 클라이언트가 새 서버의 메시지를 받습니다.
- **그 밖의 클라이언트:** 가상 학생 봇(infra), 태블릿 앱(web을 그대로 띄우므로 web과 같음).

그래서 '이전 클라이언트 + 새 서버', '새 클라이언트 + 이전 서버'가 잠시 함께 있어도 동작하게 바꿉니다.

### 버전을 두지 않음

경로에 버전을 넣지 않습니다(`/api/...`). 이미 쓰는 `/api/auth/**`를 그대로 두기 위해서이고, 전체 버전을 올리는 대신 깨지는 변경을 하지 않는 쪽을 택합니다. 의미가 꼭 바뀌어야 하면 새 필드나 새 경로를 만들고 아래 '확장 → 전환 → 정리' 순서로 옮깁니다.

### 호환되는 변경과 깨지는 변경

| 호환됨(바로 해도 됨) | 깨짐(확장 → 전환 → 정리로만) |
| --- | --- |
| 엔드포인트, STOMP 메시지 `type` 추가 | 경로·메서드 변경, 엔드포인트 제거 |
| 응답 필드 추가 | 필드 이름·타입·단위 변경, 필드 제거 |
| 요청 필드 추가(nullable, 없으면 기본값) | 요청 필드를 필수로 바꾸기, 검증 강화(최대 길이 줄이기 등) |
| 검증 완화 | 응답의 non-null 필드를 nullable로 바꾸기 |
| 응답의 nullable 필드를 항상 채우기 | 열거형 값 제거·이름 변경 |
| 열거형 값·오류 코드 추가 | 같은 상황의 HTTP 상태·오류 코드 변경 |
| | 기본 동작 변경(예: 전체를 주던 목록에 나중에 페이지 붙이기) |

- **PUT 요청에 필드를 추가할 때:** 이전 클라이언트는 새 필드를 보내지 않으므로, 추가한 필드는 nullable로 두고 null이면 '지금 값 유지'로 처리합니다. 기본값으로 덮어쓰지 않습니다.
  - 예외: 행을 지우고 다시 만드는 통째 저장 목록(문제 초안의 테스트케이스·활동·모범 답안, → [problems.md](problems.md))은 유지할 기존 행이 없습니다. 항목에 필드를 더할 때는 null이면 이전 동작과 같은 기본값으로 저장하고, 이전 탭이 저장하면 그 필드가 기본값으로 돌아가는 것을 받아들입니다(공개 전 초안이고 편집자는 교사 한 명).
- **열거형 값 추가:** 응답에 새 값이 나가기 전에 클라이언트에 기본 처리가 있어야 합니다(아래 '받는 쪽 규칙').

**확장 → 전환 → 정리**

1. **확장:** 새 필드·경로를 추가하고 이전 것도 그대로 동작하게 둡니다. 이전 것에는 Kotlin `@Deprecated`를 붙여 OpenAPI에 `deprecated: true`로 표시하고, 해당 영역 문서의 '폐기 예정' 절(아래 '영역 문서 형식' 10)에 적습니다.
2. **전환:** web·collab·봇이 새 것을 쓰도록 바꿔 배포합니다.
3. **정리:** 그다음 배포에서(열린 탭·캐시가 사라진 뒤) 이전 것을 지웁니다.

### 배포 순서와 받는 쪽 규칙

- **제공하는 쪽을 먼저 배포합니다.** server가 먼저, web·collab·봇이 나중입니다. server는 알 수 없는 요청 필드를 거부하므로(SEC-06), 새 필드를 보내는 web이 먼저 나가면 이전 server가 400을 냅니다.
- **요청은 엄격하게, 응답과 메시지는 너그럽게 읽습니다.**
  - server: 알 수 없는 요청 필드와 다른 타입의 스칼라 값 거부(지금 설정 유지, 아래 '데이터 형식').
  - web·collab·봇: 응답과 STOMP 메시지의 모르는 필드는 무시하고, 모르는 `type`의 메시지는 버립니다. 모르는 열거형 값은 기본 처리하고, 모르는 오류 코드는 `message`를 그대로 보여 줍니다.
  - web: server 열거형을 다루는 `switch`에는 `default`를 둡니다.
  - collab: server 응답을 런타임 스키마로 검증할 때 추가 필드를 허용합니다(`__proto__`·`constructor` 거부는 유지, SEC-06).

### 이미 구현된 API(동결)

web이 이미 쓰거나 web의 생성 클라이언트(orval)에 들어가 있으므로 경로·요청·응답을 바꾸지 않습니다. 새 규칙(예: 경로 이름)에 맞추려고 고치지도 않습니다. 오류 코드·응답 필드 추가는 호환되는 변경입니다(예: AUTH-07 로그인 잠금 코드, AUTH-02 동시 세션 경고의 `UserResponse.otherSessionCount`).

영역 문서 요약 표에서 상태가 `구현됨`인 엔드포인트가 모두 이 표에 있습니다. 엔드포인트를 구현하면 이 표와 영역 문서의 상태를 함께 고칩니다.

| 메서드 | 경로 | 요청 → 응답 | 요구사항 |
| --- | --- | --- | --- |
| GET | `/api/auth/csrf` | → 204, `XSRF-TOKEN` 쿠키 | SEC-02 |
| POST | `/api/auth/login` | `LoginRequest` → 200 `UserResponse` | AUTH-01·03, SEC-09 |
| POST | `/api/auth/login-code` | `LoginCodeRequest` → 200 `UserResponse` | AUTH-08 |
| POST | `/api/auth/logout` | → 204 | AUTH-01 |
| GET | `/api/auth/me` | → 200 `UserResponse` | AUTH-01 |
| POST | `/api/auth/password` | `ChangePasswordRequest` → 200 `UserResponse` | AUTH-06 |
| POST | `/api/schools/{schoolId}/teachers` | `CreateTeachersRequest` → 201 `ListResponse<CredentialResponse>` | ADM-02 |
| GET | `/api/schools/{schoolId}/teachers` | → 200 `ListResponse<AccountResponse>` | ADM-02·05·08 |
| GET | `/api/schools/{schoolId}/students` | → 200 `PageResponse<AccountResponse>` | ADM-05·09 |
| POST | `/api/users/{userId}/reset-password` | → 200 `TemporaryPasswordResponse` | ADM-05, AUTH-06 |
| POST | `/api/users/{userId}/login-code` | → 201 `LoginCodeResponse` | AUTH-08, ADM-05 |
| POST | `/api/users/{userId}/release-session`, `lock`, `unlock`, `withdraw` | → 204 | ADM-05 |
| POST | `/api/schools/{schoolId}/bulk-jobs` | `multipart/form-data` `CreateBulkJobRequest` → 201 `BulkJobDetailResponse`(같은 `idempotencyKey`면 200) | ADM-03, SEC-11 |
| GET | `/api/schools/{schoolId}/bulk-jobs` | → 200 `PageResponse<BulkJobResponse>` | ADM-03 |
| GET | `/api/bulk-jobs/{jobId}` | → 200 `BulkJobDetailResponse` | ADM-03 |
| POST | `/api/bulk-jobs/{jobId}/apply` | → 200 `BulkJobApplyResponse` | ADM-03 |
| POST | `/api/bulk-jobs/{jobId}/cancel` | → 200 `BulkJobResponse` | ADM-03 |
| POST | `/api/bulk-jobs/{jobId}/reissue-passwords` | → 200 `ListResponse<CredentialResponse>` | ADM-03·05 |
| POST | `/api/schools` | `CreateSchoolRequest` → 201 `SchoolResponse` | ADM-01 |
| GET | `/api/schools` | → 200 `PageResponse<SchoolResponse>` | ADM-01 |
| POST | `/api/schools/{schoolId}/subjects` | `CreateSubjectRequest` → 201 `SubjectResponse` | ADM-06 |
| GET | `/api/schools/{schoolId}/subjects` | → 200 `ListResponse<SubjectResponse>` | ADM-06·07·08 |
| POST | `/api/subjects/{subjectId}/sections` | `CreateSectionRequest` → 201 `SectionResponse` | ADM-07 |
| GET | `/api/me/sections` | → 200 `ListResponse<SectionResponse>` | ADM-07·09 |
| GET | `/api/sections/{sectionId}` | → 200 `SectionResponse` | ADM-07 |
| PUT | `/api/sections/{sectionId}/settings` | `UpdateSectionSettingsRequest` → 200 `SectionResponse` | ADM-07, DASH-03~06 |
| GET | `/api/sections/{sectionId}/members` | → 200 `ListResponse<SectionMemberResponse>` | ADM-08·09 |
| POST | `/api/sections/{sectionId}/members` | `AddSectionMemberRequest` → 201 `SectionMemberResponse` | ADM-08·09 |
| DELETE | `/api/sections/{sectionId}/members/{userId}` | → 204 | ADM-08·09 |
| POST | `/api/sections/{sectionId}/enroll-class` | `EnrollClassRequest` → 200 `EnrollClassResponse` | ADM-09 |
| POST | `/api/sections/{sectionId}/members/{userId}/move` | `MoveSectionMemberRequest` → 200 `SectionMemberResponse` | ADM-09 |
| POST | `/api/sections/{sectionId}/replace-teacher` | `ReplaceSectionTeacherRequest` → 200 `SectionResponse` | ADM-08 |
| GET | `/api/languages` | → 200 `ListResponse<ProgrammingLanguageResponse>` | OPS-05, JUDGE-10 |
| GET | `/api/problems` | → 200 `PageResponse<ProblemListItemResponse>` | JUDGE-05 |
| POST | `/api/problems` | `CreateProblemRequest` → 201 `ProblemEditorResponse` | JUDGE-01 |
| PUT | `/api/problems/{problemId}` | `UpdateProblemRequest` → 200 `ProblemResponse` | JUDGE-01 |
| GET | `/api/problems/{problemId}/editor` | → 200 `ProblemEditorResponse` | JUDGE-01~05 |
| POST | `/api/problems/{problemId}/versions` | → 201 `ProblemEditorResponse`(이미 초안이 있으면 200) | JUDGE-04 |
| POST | `/api/problems/{problemId}/clone` | → 201 `ProblemEditorResponse` | JUDGE-05 |
| POST | `/api/problems/{problemId}/share-to-school` | → 201 `ProblemResponse` | JUDGE-05 |
| PUT | `/api/problem-versions/{versionId}` | `SaveProblemVersionRequest` → 200 `ProblemEditorResponse` | JUDGE-01, SEC-06 |
| PUT | `/api/problem-versions/{versionId}/test-cases` | `SaveTestCasesRequest` → 200 `ProblemEditorResponse` | JUDGE-02 |
| POST | `/api/problem-versions/{versionId}/publish` | → 200 `ProblemEditorResponse` | JUDGE-02~04 |

- 문제 출제 API는 2주에 `ProblemEditorResponse.verification` 필드를 더하고(호환), 공개 조건에 모범 답안 검증을 켭니다. 공개 조건은 [problems.md](problems.md) '공개'에 미리 정한 동작 변경이고, 그 값은 이미 `PublishBlocker`에 있습니다.
- 11/9에 동결 API를 포함한 모든 요청의 처리를 두 가지 바꿨습니다(SEC-06·07).
  - 스칼라 타입 자동 변환 끔(server f6edb29, 아래 '데이터 형식'): 위 표의 검증 강화라 깨지는 변경이지만, SEC-06 수용 기준(잘못된 타입의 요청은 모두 400)을 맞추려고 확장 → 전환 → 정리 없이 바로 적용했습니다. 선언한 타입대로 보내는 요청(orval 생성 타입을 따른 요청)은 그대로 받고, 다른 타입을 보내 server가 바꿔 받던 요청만 400 `INVALID_REQUEST`가 됩니다.
  - 읽지 못하는 쿼리 문자열과 와일드카드 `Content-Type`의 500을 400 `INVALID_REQUEST`로(server 6ede436·6d083ea, 아래 '오류'): 예상하지 못한 오류(500)를 형식 오류로 바꾼 것이라 호환되는 변경으로 봅니다(아래 '목록'의 `page` 상한과 같음).

## 확장

- **다음 단계 기능은 자리만 둡니다.** '다음 단계'·'구현하지 않는 범위' 항목은 엔드포인트를 설계하지 않고, 각 영역 문서의 '확장 지점'에 들어올 자리와 지금 설계가 그 기능을 막지 않는 이유만 적습니다.
- **권한은 권한 키로 검사합니다.** 학교 관리자를 도입하면 코드를 고치지 않고 권한 키 배정 표만 바꿉니다(아래 '권한').
- **목록은 처음부터 객체로 감쌉니다**(`{ "items": [...] }`). 나중에 합계 같은 값을 붙여도 깨지지 않습니다.
- **늘어날 값은 API에서 받습니다.** 언어 목록처럼 늘어나는 값을 web이 고정 목록으로 들고 있지 않습니다(JUDGE-10, OPS-05).
- **만들지 않는 것:** 범용 필터·검색 문법, HATEOAS 링크, 범용 일괄 처리 API, 전역 ETag, 역할별 경로 분리(`/api/student/...`). 필요가 생기면 그 엔드포인트에만 추가합니다.

## 공통 규칙

### 경로와 메서드

- 기본 경로는 `/api`. 자원 이름은 복수형 kebab-case입니다(`/api/sections/{sectionId}/members`).
- 만들기와 목록은 권한 범위를 정하는 부모 아래에 둡니다(`POST /api/sections/{sectionId}/assignments`). 하나를 다루는 요청은 자기 ID로 바로 접근합니다(`GET /api/assignments/{assignmentId}`). 중첩은 한 단계까지입니다.
- 예외는 셋뿐입니다.
  - 부모마다 하나뿐인 하위 자원과 화면 묶음은 단수형입니다(`/settings`, `/state`, `/editor`, `/lessons/current`).
  - 자기 ID가 없는 복합 키 자원은 `/부모/{id}/하위/{키}`로 접근하고, 그 아래에는 동사 하나까지 둡니다(`POST /api/sections/{sectionId}/members/{userId}/move`).
  - 여러 종류 대상에 같은 동작을 할 때만 `POST /api/<묶음>/<동사>`에 본문 `targetType`·`targetId`를 씁니다(신고·숨김, → [community.md](community.md)).
- 본인 기준 목록은 `/api/me/...`에 둡니다(예: `/api/me/sections`). 해당 자원의 영역 문서가 정합니다.
- 역할별로 경로를 나누지 않습니다. 같은 경로에서 server가 호출자 범위에 따라 학생용·교사용 응답을 고릅니다(기존 `forStudent`·`forTeacher`). 화면 목적이 다른 묶음 응답(예: 학생 풀이 화면, 교사 출제 화면)은 다른 경로로 둡니다.
- 메서드
  - GET: 조회. 상태를 바꾸지 않습니다(SEC-02). 응답에 실명을 담아 남기는 열람 감사(`IDENTITY_VIEWED`)는 상태 변경으로 보지 않습니다. 확인하는 행위 자체가 목적인 동작(익명 작성자 확인)은 POST입니다.
  - POST: 만들기, CRUD로 나타내기 어려운 동작. 동작은 `POST /자원/{id}/동사`로 씁니다(예: `POST /api/lessons/{lessonId}/end`).
  - PUT: 통째로 저장하는 것(설정, 순서, 수정 양식).
  - DELETE: 삭제·해제.
  - PATCH는 쓰지 않습니다. Kotlin DTO에서 '보내지 않음'과 `null`을 구분하기 어렵기 때문입니다.
- 화면 하나를 그리려고 요청을 여러 번 보내야 하면 그 화면용 묶음 응답 하나를 둡니다. 테이블마다 엔드포인트를 기계적으로 만들지 않습니다.

### 상태 코드

| 상태 | 쓰는 곳 |
| --- | --- |
| 200 | 조회, 동작 결과를 돌려줄 때 |
| 201 | 만들기. 만든 자원을 본문으로 |
| 202 | 비동기 접수(제출, 서버 실행, 모범 답안 검증). 접수한 자원을 본문으로, 결과는 STOMP 알림과 GET |
| 204 | 본문 없음 |
| 400 | `VALIDATION_FAILED`(입력 칸 문제, `fieldErrors`), `INVALID_REQUEST`(형식 문제) |
| 401 | `UNAUTHENTICATED` + 영역별 코드(예: `BAD_CREDENTIALS`) |
| 403 | `FORBIDDEN`, `CSRF_INVALID`, `PASSWORD_CHANGE_REQUIRED` + 영역별 코드(예: `ACCOUNT_LOCKED`) |
| 404 | `RESOURCE_NOT_FOUND`(없거나 볼 수 없는 자원), `NOT_FOUND`(없는 경로) |
| 409 | 상태 때문에 할 수 없는 요청. 영역별 코드(예: `LESSON_ALREADY_RUNNING`) |
| 411 | `LENGTH_REQUIRED` - 길이를 알 수 없는 본문(chunked, SEC-13) |
| 413 | `REQUEST_TOO_LARGE` - 본문이 4 MiB를 넘음(읽기 전에 거부, SEC-13). 파일 올리기(multipart)는 영역별 상한 |
| 429 | `RATE_LIMITED` + 영역별 코드(예: `LOGIN_TEMPORARILY_LOCKED`). 코드와 상관없이 `Retry-After` 헤더(초)를 붙입니다 |
| 503 | 외부 서비스 장애. 영역별 코드(예: `AI_UNAVAILABLE`), 아무것도 저장하지 않으므로 다시 보내도 안전 |

### 오류

- 본문은 지금과 같은 `{code, message, fieldErrors?}`입니다. `code`가 약속이고, `message`는 화면 문구라 바꿔도 됩니다.
- 입력 칸 하나의 문제는 400 `VALIDATION_FAILED`와 `fieldErrors[].field`(요청 JSON 경로, 예 `functionSignature.params[0].type`)로, 상태 때문에 안 되는 요청은 409와 영역별 코드로 답합니다.
- 요청 형식의 문제는 400 `INVALID_REQUEST`입니다. 예: 깨진 JSON, 모르는 필드, 다른 타입의 스칼라 값(아래 '데이터 형식'), JSON 본문에서 필수 필드가 빠지거나 `null`인 경우(multipart 폼에서 빠진 칸만 예외로 400 `VALIDATION_FAILED`와 `fieldErrors`), 문자열의 NUL 문자(U+0000), 읽지 못하는 쿼리 문자열(잘못된 퍼센트 인코딩·UTF-8, 매개변수 1000개 초과, server 6ede436), 본문 요청의 와일드카드 `Content-Type`(type이나 subtype이 `*`, 로그인 전 요청 포함, server 6d083ea), 방화벽(`StrictHttpFirewall`)이 막는 경로(`;`·`%25`·줄 구분 문자 - 보안 헤더와 함께, 11/26). 인코딩한 `/`(`%2F`)는 11/29 사용자 결정으로 Tomcat 이 보안 헤더 없는 HTML 400 으로 막지 않고 넘겨(`SecurityConfig.encodedSlashPassThrough`) 방화벽이 같은 JSON 400 으로 막습니다(server `81de199`). 인코딩한 `\`(`%5C`)는 아직 Tomcat HTML 400 입니다. REST API 퍼징은 server CI `api-fuzz.yml`(11/29, push·PR 마다 Schemathesis 4.33.1 로 로그인 안 함·학생·교사 역할마다 60초, SEC-07)과 로컬 infra `api-fuzz.sh`입니다.
- **볼 수 없는 자원은 없는 것처럼 404 `RESOURCE_NOT_FOUND`로 답합니다.** 다른 학생의 제출 ID로 존재 여부를 알아낼 수 없게 하기 위해서입니다(SEC-08). 볼 수는 있지만 그 동작을 할 권한이 없으면 403 `FORBIDDEN`입니다.
- 영역 문서에는 공통 오류(400 `VALIDATION_FAILED`, 401, 403 `FORBIDDEN`, 404 `RESOURCE_NOT_FOUND`)를 반복하지 않고, 그 엔드포인트에만 있는 코드만 적습니다.
- 새로 추가하는 공통 코드

| 코드 | 상태 | 문구 |
| --- | --- | --- |
| `RESOURCE_NOT_FOUND` | 404 | 찾는 내용이 없거나 볼 수 없어요. |
| `RATE_LIMITED` | 429 | 요청이 너무 많아요. 잠시 뒤 다시 시도해 주세요. |
| `LENGTH_REQUIRED` | 411 | 요청 길이를 알 수 없어요. 다시 시도해 주세요. |
| `REQUEST_TOO_LARGE` | 413 | 보낸 내용이 너무 커요. 줄여서 다시 보내 주세요. |

### 데이터 형식

- JSON. 필드는 camelCase, 열거형은 UPPER_SNAKE 문자열입니다.
- 요청 JSON 본문의 스칼라 값은 DTO에 선언한 타입 그대로 보냅니다. server는 다른 타입을 바꿔 받지 않고 400 `INVALID_REQUEST`로 답합니다(SEC-06, server f6edb29). 숫자·불리언 자리의 문자열(`"1"`·`"true"`·`""`), 숫자 자리의 불리언과 불리언 자리의 숫자, 문자열 자리의 숫자·불리언, 정수 자리의 소수(`5.9`, `5.0`도), 열거형 자리의 숫자·숫자 문자열(`0`·`"0"`)이 그렇습니다. 소수 자리의 정수(`1` → `1.0`)만 같은 값이라 받습니다.
- ID는 정수(`bigint`)입니다. 로그인 ID 외에 문자열 ID를 쓰지 않습니다.
- 차시 ID는 경로·요청·응답·STOMP·server 내부 이벤트 어디서나 `lessonId`라고 부릅니다. 로그인 세션과 헷갈리지 않게 하기 위해서이고, DB 컬럼 `session_id`와 Redis 키는 설계서대로 둡니다.
- 시각은 ISO 8601 UTC(`2026-11-16T01:00:00Z`), 단위는 필드 이름에 붙입니다(`timeLimitMs`, `memoryLimitKb`, `inactiveSeconds`).
- 응답의 nullable 필드는 빼지 않고 `null`로 보냅니다(오류 응답의 `fieldErrors`만 예외).
- 멱등 키는 요청 본문의 `idempotencyKey`(UUID, 클라이언트 생성)입니다. 같은 키로 다시 보내면 새로 만들지 않고 처음 만든 자원을 200으로 돌려줍니다(JUDGE-15, ADM-03).
- 요청·응답 DTO 이름과 검증은 server `CLAUDE.md`의 규칙을 따릅니다(`CreateXxxRequest`·`SaveXxxRequest`·`UpdateXxxRequest`, `XxxResponse`).

### 목록

| 종류 | 예 | 요청 | 응답 |
| --- | --- | --- | --- |
| 길이가 정해진 목록 | 분반 구성원, 과제, 언어, 활동 | 없음 | `{ "items": [...] }` |
| 계속 늘어나는 목록 | 게시글, 제출 기록, 신호, 신고, AI 대화, 감사 로그 | `?page=0&size=20`(`page` 0~100000, `size` 1~100. 넘으면 400 `VALIDATION_FAILED`) | `{ "items": [...], "page": 0, "size": 20, "totalCount": 135 }` |

- 어느 쪽인지는 처음에 정합니다. 전체를 주던 목록에 나중에 페이지를 붙이면 깨지는 변경입니다.
- 정렬·검색은 필요한 엔드포인트에만, 허용 목록 값으로 받습니다(예: `sort=createdAt,desc`, SEC-03).
- server는 `ListResponse<T>`·`PageResponse<T>` 두 개를 `shared`에 둡니다.
- `page` 상한(`PageResponse.MAX_PAGE`)은 `page × size`가 Int 범위를 넘어 500이 나는 것을 400으로 미리 거부하기 위해서입니다(server 4cb6a02).

### 빈도 제한

- `shared`의 고정 창 빈도 제한기 하나를 씁니다(Redis `INCR`, 결과가 1이면 창 길이로 `EXPIRE`). 키는 `rate:{이름}:{userId}`입니다.
- 넘으면 429 `RATE_LIMITED`이고 `Retry-After`는 키의 남은 TTL입니다. STOMP로 받는 메시지는 응답이 없으므로 버리고 경고 로그만 남깁니다(예: 활동 보고, → [dashboard.md](dashboard.md)).
- 영역 문서는 `이름 | 한도 | 창 | 넘을 때`만 표에 적고 구현을 다시 설명하지 않습니다. 로그인 잠금(→ [identity.md](identity.md))과 반복 제출 신호(→ [dashboard.md](dashboard.md))는 빈도 제한이 아니라 따로 둡니다.

### 권한

- 인증 API 외에는 모두 로그인이 필요하고, 임시 비밀번호 상태면 403 `PASSWORD_CHANGE_REQUIRED`입니다(구현됨, AUTH-06).
- 각 엔드포인트의 '권한' 칸은 `권한 키 @ 범위`로 적습니다. 수업 참여처럼 관리 기능이 아닌 동작은 범위만 적습니다(예: `분반 학생`, `본인`).
- 권한 키는 server가 계정 유형별로 배정합니다(`shared`의 열거형 하나와 배정 표 하나). 학교 관리자를 도입하면 이 표만 바꿉니다.

**범위**

| 범위 | 뜻 |
| --- | --- |
| 전체 | 플랫폼 관리자 |
| 학교 | 호출자의 학교(`app_user.school_id`)에 속한 자원 |
| 분반 교사 | 그 분반의 담당 교사(`section_member.role = TEACHER`) |
| 분반 운영 | 그 분반의 담당 교사·조교(`TEACHER`, `ASSISTANT`) |
| 분반 학생 | 그 분반의 수강 학생(`STUDENT`, `left_at IS NULL`) |
| 분반 구성원 | 분반 운영 + 분반 학생 |
| 본인 | 호출자 자신의 자원 |

영역 문서는 이 범위를 좁히거나 이어 붙인 범위(예: `본인 문제`, `볼 수 있는 문제`)를 자기 문서의 첫 절에 정의해 씁니다.

**권한 키(4주 범위)**

| 권한 키 | 하는 일 | 교사 | 플랫폼 관리자 | 요구사항 |
| --- | --- | --- | --- | --- |
| `SCHOOL_MANAGE` | 학교 등록 | — | 전체 | ADM-01 |
| `TEACHER_ACCOUNT_MANAGE` | 교사 계정 발급·상태 관리 | — | 전체 | ADM-02·05 |
| `ACCOUNT_LOOKUP` | 계정 후보 조회(교사 목록, 학생 검색) | 학교 | 전체 | ADM-02·05·08·09 |
| `STUDENT_ACCOUNT_CREATE` | 학생 계정 일괄 생성 | 학교 | 전체 | ADM-03 |
| `ACCOUNT_STATUS_MANAGE` | 학생 임시 비밀번호·일회용 로그인 코드·세션 해제·잠금 | 자기가 만든 학생, 분반 교사인 분반의 학생 | 전체 | ADM-05, AUTH-08 |
| `ACCOUNT_WITHDRAW` | 탈퇴 처리 | — | 전체 | ADM-05 |
| `SUBJECT_OPEN` | 과목 개설 | 학교 | 전체 | ADM-06 |
| `SECTION_OPEN` | 분반 개설 | 학교 | 전체 | ADM-07 |
| `ROSTER_MANAGE` | 분반 설정·조교 지정·수강 배정·이동 | 분반 교사 | 전체 | ADM-07~09 |
| `SECTION_TEACHER_REPLACE` | 담당 교사 교체(학교 대행) | — | 전체 | ADM-08 |
| `PROBLEM_AUTHOR` | 문제 출제·복제·학교 공개 | 본인 문제(편집·공개·학교 공개), 볼 수 있는 문제(목록·출제 화면·복제) | 전체 | JUDGE-01~05 |
| `ASSIGNMENT_MANAGE` | 과제 배정, 심화·보충 조건과 배정 | 분반 교사 | — | PRIMM-08·10 |
| `LESSON_OPERATE` | 수업 진행(화면 제어·원격 편집) | 분반 운영 | — | LIVE |
| `CLASS_RECORD_VIEW` | 대시보드·제출·AI 대화 열람, 신호 검토 | 분반 운영 | — | DASH, AI-04 |
| `CONTENT_MODERATE` | 게시물 숨김·복구·신고 처리 | 분반 운영 | 학교·전체 공개 게시물 | BOARD-07 |
| `ANONYMOUS_AUTHOR_REVEAL` | 익명 작성자 확인(감사 로그) | 분반 교사 | 신고된 게시물 | BOARD-02 |
| `CURATION_SELECT` | 우수 코드·잦은 오답 선정 | 분반 교사 | — | BOARD-05 |
| `AI_RULE_MANAGE` | AI 힌트 공개 규칙 | 분반 교사 | — | AI-03 |

학생은 관리 권한 키가 없고, 학생 동작(제출, 질문, 신고 등)은 범위로만 검사합니다. 학교 관리자를 도입하면 위 표에 열을 하나 더하고, 범위 '학교'를 쓰는 키를 넘겨받습니다. 다음 단계 기능의 키(`PROBLEM_REVIEW`, `BADGE_MANAGE` 등)는 그 기능을 만들 때 추가합니다.

### 실시간 메시지(STOMP)

- **연결:** `/ws`(WebSocket, SockJS 없음). 핸드셰이크는 세션 쿠키로 인증하고 `Origin`을 검사합니다. CONNECT 프레임에 `X-XSRF-TOKEN` 헤더를 보냅니다(SEC-02).
- **대상 이름**
  - 클라이언트 → server: `/app/...`
  - server → 여러 명: `/topic/...`. 구독할 때 server가 권한을 검사합니다. 학생이 교사용 대상을 구독하면 거부합니다.
  - server → 한 사람: `/user/queue/...`
- **본문:** JSON 객체이고 `type`(UPPER_SNAKE)이 있습니다. 한 대상에 여러 `type`이 올 수 있습니다.
- **STOMP는 알림이고 기준은 REST입니다.** 연결이 끊겼다 다시 붙으면 REST로 현재 상태를 다시 받습니다(LIVE-02). 순서가 중요한 상태에는 `version`을 붙이고, 이미 받은 것보다 낮은 버전은 버립니다. web(11/21)은 연결됐다가 끊기면 화면에 '연결이 끊겼어요' 띠를 보이고, 다시 붙으면 구독한 뒤 REST로 다시 받되 그 사이 받은 더 높은 버전은 남깁니다.
- **호환:** 받는 쪽은 모르는 `type`과 필드를 무시합니다. 의미가 바뀌면 기존 `type`을 고치지 않고 새 `type`을 만듭니다.
- **크기:** 클라이언트가 보내는 메시지는 16KB까지입니다(제안값, SEC-13).
- **계약 파일:** 영역 문서의 메시지 표가 설계이고, 구현할 때 `../contracts/`에 JSON Schema로 옮깁니다. 그 뒤로는 JSON Schema가 기준이고, 영역 문서의 표는 그 파일을 가리킵니다.

**server가 강제하는 규칙**

모든 영역에 공통이고 `shared`의 STOMP 설정 한 곳에서 검사합니다(SEC-08). Spring 기본 브로커는 클라이언트가 `/topic`으로 보낸 SEND도 구독자에게 중계하고 패턴 구독도 받아 주므로, 아래 규칙이 빠지면 학생이 반 전체에 가짜 수업 상태를 보낼 수 있습니다. 수업 채널에서 확인하는 방법은 [lesson.md](lesson.md) '수용 기준 확인'에 있습니다.

| 항목 | 규칙 |
| --- | --- |
| 연결 | `/ws` 핸드셰이크에 `/api/**`와 같은 검사(로그인한 `ACTIVE` 계정, `mustChangePassword = false`, AUTH-06). 서버 한 대당 사용자별 연결 5개까지(제안값, SEC-13) |
| SEND | `/app/**` 중 등록한 대상만 받습니다. `/topic/**`·`/queue/**`·`/user/**`로 보내면 거부합니다 |
| SUBSCRIBE | 기본 거부. 영역 문서가 등록한 대상 템플릿과 `/user/queue/**`만 허용하고, 템플릿마다 범위를 검사합니다. `*`가 든 대상과 `/queue/**` 직접 구독은 거부합니다 |
| 세션이 사라짐 | 연결마다 HTTP 세션 ID를 기억하고, 해제·만료되면 1분 안에 연결을 닫습니다(제안값). 서버 두 대면 요청을 처리한 server 는 바로, 다른 server 는 30초 확인으로 닫습니다(결정됨(11/29)). STOMP 메시지는 세션을 연장하지 않습니다 |
| 분반에서 빠짐 | `SectionMembershipChanged(REMOVED)`를 받으면 그 사용자의 연결을 닫습니다. 다시 연결하면 그 분반 구독은 거부됩니다 |

- 구현(11/10): server `shared/WebSocketConfig`·`StompRules`. 연결(로그인·비밀번호 변경 검사는 `/api/**`와 같은 `SecurityConfig` 규칙, `Origin`은 `primecode.websocket.allowed-origins`(환경 변수 `WEB_ORIGINS`, 기본 개발 web `http://localhost:5173`), CONNECT의 `X-XSRF-TOKEN`은 핸드셰이크 때의 `XSRF-TOKEN` 쿠키 값과 비교), SEND는 등록한 `/app` 대상이 아직 없어 모두 거부(11/15: 명령 이름 대신 메시지 종류로 검사 - 클라이언트가 보낸 서버 명령 `MESSAGE` 프레임으로 다른 사용자의 `/user/{id}/queue/...`에 알림을 넣던 우회와 CSRF 토큰 없는 `STOMP` 별칭 연결을 막음), SUBSCRIBE는 `/user/queue/{이름}`만, 클라이언트 메시지 16KB입니다. 연결 사용자 이름은 `userId`입니다. 어기면 ERROR 프레임 뒤 연결이 닫힙니다. 11/16에 분반 수업 채널 구독(현재 구성원), 11/18에 SEND 활동 보고 `/app/lessons/{id}/activity` 하나(본문 검사는 받는 쪽이 하고 통과하지 못하면 연결을 닫지 않고 버림)와 분반 대시보드 채널 `/topic/sections/{id}/dashboard` 구독(분반 운영만, 학생 거부)을 더했습니다([dashboard.md](dashboard.md)).
- 11/16: 등록한 `/topic` 대상 템플릿으로 분반 수업 채널 `/topic/sections/{id}/lesson`(현재 구성원만)을 더했습니다([lesson.md](lesson.md)).
- 11/19(AUTH-04): 세션이 사라지면 닫기 - server `shared/StompConnections`가 핸드셰이크 때의 HTTP 세션 ID 를 연결마다 기억하고 30초마다(세션 해제 이벤트 `SessionsReleased` 뒤에는 바로) 세션 저장소에 없으면 연결을 닫습니다(1분 안). web 은 연결됐던 STOMP 가 끊기면 `/api/auth/me`로 세션을 확인해 401 이면 로그인 화면으로 갑니다.
- 분반에서 빠지면 닫기(11/22, SEC-08): server `shared/StompConnections`가 `SectionMembershipChanged(REMOVED)`를 커밋 뒤 받아 그 사용자의 이 서버 STOMP 연결을 모두 `POLICY_VIOLATION`('분반에서 빠짐')으로 닫습니다(다른 분반 화면의 연결 포함, web 이 다시 붙음). 다시 연결하면 빠진 분반 구독은 거부됩니다.
- 서버 사이 전달(11/27, NFR-04): 브로커는 서버 JVM 안(`enableSimpleBroker`) 그대로이고, server 가 보내는 알림은 모두 `shared/StompRelay`가 Redis Pub/Sub 채널 `stomp:relay`에 `{destination, userId, body}`로 올립니다(requirements 기술 표의 Redis Pub/Sub 중계, 11/27 사용자 결정 - 외부 브로커 릴레이는 쓰지 않음). 모든 server(보낸 server 포함)가 받아 자기 브로커로 넘기므로 어느 server 에 붙은 사용자에게나 닿고, 사용자 대상(`userId` 있음)은 그 사용자 연결이 있는 server 에서만 닿습니다. 클라이언트가 받는 프레임(대상·content-type·본문)은 전과 같습니다. Redis 가 끊긴 동안의 알림은 잃고, 다시 연결하면 REST 로 다시 받습니다. 분반에서 빠진 사용자의 연결 닫기도 `stomp:left-section`으로 모든 server 에 알립니다. 두 채널의 메시지 형식은 11/29 사용자 결정으로 `../contracts/redis/stomp-relay.schema.json`·`stomp-left-section.schema.json`에 두었습니다(버전이 다른 server 가 섞이는 배포에서 지킬 약속). 세션 해제 뒤 바로 닫기는 요청을 처리한 server 만 하고, 다른 server 의 연결은 30초 확인이 닫습니다(1분 안). 2대 측정은 infra `load/README.md` '결과(11/27)'입니다.
- 아직 없는 것: 사용자별 연결 5개. 핸드셰이크는 HTTP 세션을 Tomcat에 넘기지 않습니다(Tomcat이 연결 객체를 세션 속성에 넣으면 Redis 세션(JSON)에 저장됐다 맵으로 읽혀 다음 연결이 끊김) - 세션 만료 때 닫기는 server가 따로 합니다.

### 내부 API(collab → server)

- `/internal/collab/**`. Nginx가 바깥에 열지 않고, 서비스 토큰 헤더(`X-Internal-Token`, 환경 변수 값)로 인증합니다. 세션·CSRF를 쓰지 않습니다.
- collab과 server는 따로 배포하므로 위 하위 호환 규칙이 그대로 적용되고, server를 먼저 배포합니다.

## 영역 문서 형식

각 영역 문서는 아래 순서로 씁니다. 합니다체, 표 중심으로 짧게 씁니다.

1. **머리:** 요구사항 ID, server 패키지, 관련 테이블, 주차.
2. **개요:** 자원과 흐름을 2~5줄로.
3. **엔드포인트 요약 표:** `메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태`. 상태는 `구현됨`, `1주`~`4주`, `4주 조건부`.
4. **엔드포인트 상세:** 엔드포인트마다 요청·응답 DTO, 그 엔드포인트에만 있는 오류, 규칙(멱등, 동시성, 감사 로그, 학생에게 숨기는 값)을 적습니다. 기존 DTO를 그대로 쓰면 이름만 적고 필드를 다시 나열하지 않습니다.
5. **실시간 메시지 표**(있으면): `방향 | 대상 | type | 필드 | 요구사항`.
6. **새로 만들거나 바꿀 DTO:** 기존 DTO와 달라지는 것만, 필드 표로.
7. **오류 코드:** 이 영역에서 추가하는 코드 `코드 | 상태 | 문구(해요체) | 언제`.
8. **확장 지점:** 다음 단계 기능이 들어올 자리.
9. **결정과 이유:** 짧게.
10. **폐기 예정**(있을 때만): `대상 | 대신 쓸 것 | 정리할 배포`.
