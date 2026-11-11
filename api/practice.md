# 자유 연습 API

2026-11-23 작성 · 공통 규칙(경로, 상태 코드, 오류, 목록, 빈도 제한, 권한 표기, 하위 호환)은 [README](README.md)를 따릅니다.

| 항목 | 내용 |
| --- | --- |
| 요구사항 | PRAC-01~06 (함께 지키는 것: PRIMM-01 제작 전용 문제, JUDGE-07·09~11·13~15, LIVE-02 조작 잠금, DASH-01·05 집계 제외, SEC-04·08·13) |
| server 패키지 | `practice` |
| 관련 테이블 | 쓰기: `practice_code`(새, V8) · identity 서비스로 쓰기: `app_user.practice_shared`(새, V8) · execution 서비스로 쓰기: `submission`(`assignment_id`·`session_id` NULL), `code_run`(`session_id` NULL) · 다른 패키지 서비스로 읽기: `problem`, `problem_version`, `problem_activity`, `test_case`, `programming_language`, `section_member`, `lesson_session`과 수업 상태 |
| Redis | `rate:practice-code:{userId}`(연습 코드 저장 빈도). 실행·제출은 execution의 `rate:run`·`rate:submit`·`exec:*`를 그대로 씁니다 |
| 스키마 변경 | db-artifacts `V8__practice_code_and_sharing.sql`: `practice_code`(기본 키 `(user_id, problem_id, language)`)와 `app_user.practice_shared`(boolean, NULL = 아직 고르지 않음). requirements.md '데이터 모델 변경 사항'의 자유 연습 문단대로입니다 |
| 주차 | 4주 조건부(11/23~11/25, 세션 C - 뱃지 축소판 다음) |
| 구현 상태 | 11/23 server: 목록·풀이 화면·연습 코드 저장·실행 기록·서버 실행·제출·내 연습 제출과 수업 잠금(PRAC-01·02·03·06), 문제 통계(PRAC-04), 풀이 공개 고르기·교사 열람과 `GET /api/submissions/{id}` 범위 추가(PRAC-05). 11/23 web: 학생 앱 막대 섹션 메뉴·자유 연습 목록·풀이 화면·풀이 공개 고르기·바꾸기·학생 상세의 연습 기록(아래 '11/23 web 구현 메모') |

## 개요

- 학생은 과제와 별개로 **템플릿 문제 중 제작 전용 문제**를 골라 마감·점수 없이 풉니다. 문제는 늘 **최신 공개 버전**으로 열고, 처음 코드는 언어별 템플릿 코드입니다(PRAC-02, 2026-11-11 사용자 결정 - 전에는 빈 코드).
- 코드는 **학생·문제·언어마다 한 행**(`practice_code`)으로 서버에 저장합니다. 버전이 아니라 문제 단위라 새 버전이 나와도 이어 씁니다. 과제 코드(`code_document`, workspace)와는 따로입니다(PRAC-03).
- 실행·제출은 **과제와 같은 실행·채점 대기열**을 쓰고 기록도 같은 테이블(`code_run`, `submission`)에 남기되, 과제·차시와 연결하지 않습니다(`assignment_id`·`session_id` NULL). 그래서 과제 진도·대시보드 집계·확인 필요 신호·제출 게시판에 들어가지 않습니다(PRAC-02).
- 목록의 상태(안 푼·풀고 있는·푼 문제)는 저장하지 않고 제출·연습 코드에서 셉니다. 같은 문제(문제 ID)를 과제에서 통과해도 '푼 문제'입니다(PRAC-03).
- 학생이 수강하는 분반의 수업이 **조작 잠금**(LIVE-02 `controlLocked`)이면 목록·열기·실행·제출을 거부하고, 코드 저장만 받습니다(PRAC-06).
- 풀이 공개(PRAC-05)는 계정 칸 하나(`app_user.practice_shared`)이고, 공개한 학생만 수강 분반의 운영이 연습 코드·제출을 봅니다. 문제 통계(PRAC-04)는 저장하지 않고 `submission`에서 계산합니다.
- 선생님 추천과 AI 도우미는 만들지 않습니다(requirements.md '구현하지 않는 범위').

**범위**(README 범위에 더하는 것)

| 범위 | 뜻 |
| --- | --- |
| 연습 학생 | 학생 계정(`account_type = STUDENT`). 수강 분반이 없어도 됩니다. 교사·관리자가 학생 경로를 부르면 403 |
| 연습 문제 | 템플릿 문제(`owner_scope = PLATFORM`) 중 보관하지 않았고(`archived_at IS NULL`), 최신 공개 버전의 활동이 하나 이상이며 모두 `MAKE`(제작 전용, PRIMM-01)이고, 그 버전의 허용 언어 중 켜진 언어가 하나 이상인 문제. 아니면 404(교사 문제·학교 문제·초안뿐인 문제·보관한 문제·수정 활동이 있는 문제) |
| 수업 잠금 중 | 학생이 지금 수강하는 분반(organization `sectionIdsOf(userId, [STUDENT])`) 중 하나에 진행 중 차시가 있고, 그 수업 상태가 `controlLocked = true`(화면 모드와 무관) |
| 학생의 수강 분반 운영 | 학생이 지금 수강하는 분반의 담당 교사·조교(`CLASS_RECORD_VIEW @ 분반 운영`). 떠난 분반의 운영은 아님(PRAC-05) |

## 엔드포인트 요약

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/practice-problems` | 연습 문제 목록(찾기·거르기·정렬·상태 탭과 탭 개수, 풀이 공개 설정, 문제 통계) | 연습 학생 | PRAC-01·03·04·05·06 | 구현됨(11/23) |
| GET | `/api/practice-problems/{problemId}` | 풀이 화면 묶음(최신 공개 버전, 저장한 코드, 문제 통계) | 연습 학생 | PRAC-02·04·06 | 구현됨(11/23) |
| PUT | `/api/practice-problems/{problemId}/codes/{language}` | 언어별 연습 코드 저장(잠금 중에도) | 연습 학생 | PRAC-02·06 | 구현됨(11/23) |
| POST | `/api/practice-problems/{problemId}/browser-runs` | 브라우저 실행 결과 기록 | 연습 학생 | PRAC-02·06, JUDGE-07 | 구현됨(11/23) |
| POST | `/api/practice-problems/{problemId}/server-runs` | 서버 실행 접수(202). 결과는 기존 `GET /api/server-runs/{id}` | 연습 학생 | PRAC-02·06, JUDGE-07·11 | 구현됨(11/23) |
| POST | `/api/practice-problems/{problemId}/submissions` | 연습 제출 접수(202, 같은 멱등 키면 200). 결과는 기존 `GET /api/submissions/{id}` | 연습 학생 | PRAC-02·03·06, JUDGE-09·11·15 | 구현됨(11/23) |
| GET | `/api/practice-problems/{problemId}/submissions` | 내 연습 제출 목록(그 문제, 최근 순) | 연습 학생 | PRAC-02 | 구현됨(11/23) |
| PUT | `/api/me/practice-sharing` | 풀이 공개 고르기·바꾸기 | 연습 학생(본인) | PRAC-05 | 구현됨(11/23) |
| GET | `/api/sections/{sectionId}/practice-records?userId=` | 학생 한 명의 연습 요약(공개 설정, 푼 문제 수, 공개면 문제별 상태) | `CLASS_RECORD_VIEW @ 분반 운영` | PRAC-05 | 구현됨(11/23) |
| GET | `/api/sections/{sectionId}/practice-codes?userId=&problemId=` | 그 학생의 연습 코드(공개한 학생만) | `CLASS_RECORD_VIEW @ 분반 운영` | PRAC-05 | 구현됨(11/23) |
| GET | `/api/sections/{sectionId}/practice-submissions?userId=&problemId=` | 그 학생의 연습 제출 목록(공개한 학생만) | `CLASS_RECORD_VIEW @ 분반 운영` | PRAC-05 | 구현됨(11/23) |
| GET | `/api/submissions/{submissionId}`(기존) | 연습 제출 상세 - 범위에 '공개한 학생의 수강 분반 운영'을 더함 | 본인 · 공개한 학생의 수강 분반 운영 | PRAC-05 | 범위 추가 구현됨(11/23) |

**11/23 구현 메모**(db-artifacts `V8__practice_code_and_sharing.sql`, server `practice` 패키지와 problem `TemplateProblems`·execution·lesson·identity의 새 함수. PRAC-04·05는 같은 날 뒤이어 구현)

- 위 설계대로 구현했고, 아래 '제안'이라고 적은 동작은 제안대로 구현(11/23)한 뒤 11/29 사용자 결정으로 그대로 정했습니다(결정됨(11/29)). 새 버전이 공개된 뒤의 이전 버전 실행·제출만 11/29 에 바꿨습니다(아래).
- 연습 문제 판정은 problem `TemplateProblems`(네이티브 쿼리 `ProblemVersionRepository.findPracticeVersions` 하나 - 보관하지 않은 템플릿의 최신 공개 버전 중 활동이 하나 이상이고 모두 `MAKE`) 뒤 허용 ∩ 켜진 언어가 비면 뺍니다. 활동이 없는 템플릿은 '제작 전용'이 아니라 빠집니다(제안).
- 목록은 server가 연습 문제 전체를 읽어 거르고 세고 자릅니다(`PracticeService.listProblems`). 상태 탭 개수는 `status` 밖 조건으로 센 것이라 각 탭 목록의 `totalCount`와 같습니다(테스트 `PracticeListApiTest`가 거르기 여섯 가지마다 확인). 최신순은 문제 ID 내림차순(제안), 난이도순은 난이도 오름차순·없으면 뒤·같으면 최신순입니다.
- 상태: `SOLVED`는 그 문제 어느 버전이든 `ACCEPTED` 제출(과제·진로·연습)이 있을 때라 맞춤 진로 문제를 통과해도 푼 문제입니다(제안). `IN_PROGRESS`는 연습 코드 행이나 연습 제출이 있을 때이고, 빈 코드를 저장한 행도 셉니다(제안 - web은 바뀌지 않은 코드를 보내지 않음).
- 풀이 공개는 identity `Accounts.practiceSharing`(칸 하나 읽기)·`setPracticeSharing`(칸 하나 `UPDATE`)으로 읽고 씁니다. 고르기 전이면 목록만 `sharing = null`·빈 목록입니다(제안).
- 실행·제출은 execution 새 함수(`createPracticeSubmission`·`createPracticeServerRun`·`recordPracticeBrowserRun`, 언어 검사는 `ExecutionTargets.requireVersion`)로 과제와 같은 대기열·빈도·대기 1건·멱등 키를 쓰고, `assignment_id`·`session_id` NULL과 단계 `MAKE`로 남깁니다. 연습은 `SubmissionAccepted`·`CodeRunRecorded`를 내지 않습니다. 서버 실행 작업 `ServerRunJob`의 `assignmentId`·`sectionId`는 nullable로 바꿨습니다(Redis 작업 JSON, 읽는 곳 없음).
- 그사이 새 버전이 공개되어도 같은 문제의 공개 버전이면 이전 버전으로 낸 실행·제출을 받습니다(11/29 사용자 결정, server `c6dfaf7` - 11/23 에는 409 `PRACTICE_PROBLEM_UPDATED`). 그 문제의 공개 버전이 아니면(다른 문제·초안) 404 `RESOURCE_NOT_FOUND`입니다(과제 경로의 '다른 버전 ID 404' 관례, 전에는 409). `PRACTICE_PROBLEM_UPDATED`는 오류 코드에 남기되 더 내지 않습니다. 연습 문제 자격(활동이 모두 `MAKE` 등)은 최신 공개 버전으로만 보고, 이전 공개 버전으로 낸 것도 단계는 `MAKE`로 남깁니다. 학생은 화면을 다시 열거나 통과해 묶음을 다시 받을 때까지 이전 지문·이전 버전 케이스로 채점됩니다(새 버전을 알리는 장치 없음).
- 수업 잠금은 lesson `ActiveLessons.isControlLocked(sectionIds)`(새 함수)로 요청마다 보고, 목록·열기·실행·제출에 더해 내 연습 제출 목록도 거부합니다(제안 - 자유 연습 화면 전체가 잠기므로). 코드 저장만 받습니다. 학생이 떠난 분반·수강하지 않는 분반의 잠금은 막지 않습니다.
- 수업 중 자유 연습의 입력·실행·제출은 그 차시의 반응으로 세지 않습니다(제안 - 연습 실행·제출은 이벤트를 내지 않고, web은 자유 연습 화면의 입력을 활동 보고에 넣지 않음). 잠그지 않은 수업 중 자유 연습만 한 학생은 무반응 신호를 받을 수 있습니다.
- 경로의 `{language}`(코드 저장)는 제약 어노테이션 없이 서비스가 이 문제 언어와 대조합니다(400 `language`). 경로 매개변수에 제약을 붙이면 메서드 검증으로 바뀌어 본문 검사 오류의 `field`가 `sourceCode`가 아니라 `body`로 나오기 때문입니다.
- **문제 통계(PRAC-04):** execution 새 함수 `SubmissionService.firstAcceptCounts(problemIds)`(네이티브 쿼리 하나)가 문제마다 '처음 통과까지 낸 제출 수'별 학생 수를 주고, practice가 합(푼 학생 수)과 최빈값(학생 수가 같으면 작은 값)을 냅니다. 목록은 **그 페이지의 문제만** 한 번에 세므로 쿼리 수가 문제 수와 무관합니다(설계의 '연습 문제 전체'보다 좁음 - 응답에 싣는 것은 그 페이지뿐). 문제 ID로 묶으려고 `submission`에 `problem_version`을 조인합니다(execution 쿼리가 problems 테이블을 읽는 첫 사례, 문제 ID 한 칸만). `SYSTEM_ERROR`에 더해 아직 판정이 없는 `QUEUED`·`JUDGING`도 셈에서 빼고, 첫 통과 뒤 제출은 세지 않습니다. 학생 계정만 제출할 수 있어 계정 유형은 다시 거르지 않습니다(제안). 캐시는 두지 않았습니다.
- **풀이 공개 고르기(PRAC-05):** `PUT /api/me/practice-sharing`은 학생만(교사·관리자 403), 잠금 중에도 받고, 값은 `TEACHERS`·`PRIVATE`뿐입니다(그 밖·null은 400 `INVALID_REQUEST`). 감사 로그는 남기지 않습니다.
- **교사 열람(PRAC-05):** 세 분반 경로는 `PracticeAccess.requireRecordViewer`(분반 운영 `CLASS_RECORD_VIEW` - 분반 학생·관리자 403, 볼 수 없는 분반 404, `userId`가 그 분반의 지금 학생이 아니면 404) 뒤, 코드·제출은 `TEACHERS`가 아니면 403 `PRACTICE_NOT_SHARED`, 연습 문제가 아니면 404입니다(제안 - 보관 등으로 연습 문제에서 빠진 문제의 지난 기록도 보이지 않음). **고르기 전(null)은 나만 보기와 같게** 봅니다(요약은 푼 문제 수만, 코드·제출 403 - 제안). 요약의 `problems`는 문제 ID 내림차순(목록의 최신순과 같음, 제안), `lastSubmittedAt`은 마지막 **연습** 제출(과제 제출 제외), `codeUpdatedAt`은 언어와 상관없이 마지막 저장입니다. `solvedCount`는 학생 목록의 '푼 문제' 탭과 같은 기준(지금 연습 문제 중 `SOLVED`)입니다.
- **제출 상세 범위(PRAC-05):** 기존 `GET /api/submissions/{id}`에서 연습 제출(`assignmentId = null`)은 본인, 또는 학생이 `TEACHERS`이고 학생의 지금 수강 분반(STUDENT) 중 호출자가 담당 교사·조교인 분반이 있을 때 `forTeacher`입니다. 그 밖은 404이고, execution이 identity `practiceSharing`·organization `sectionIdsOf`로 직접 판정합니다(practice를 부르지 않음).
- 테스트는 server `practice/` 여덟 클래스입니다: `PracticeListApiTest`·`PracticeSolveApiTest`·`PracticeSubmissionApiTest`·`PracticeLockApiTest`·`PracticeIsolationApiTest`·`PracticeStatsApiTest`·`PracticeSharingApiTest`('수용 기준 대응' 표)와 실제 go-judge 엔진으로 하는 `PracticeLiveTest`(`engineTest`로만 - 숨김 케이스를 틀린 오답, 학생 응답에 숨김 입력·출력 없음, 통과하면 푼 문제, Java 서버 실행·제출).
- web은 같은 날 이어서 구현했습니다(아래 '11/23 web 구현 메모').

**11/23 web 구현 메모**(web `src/practice/`, `pages/student/PracticeListPage`·`PracticeSolvePage`, `layouts/SectionMenu`, `dashboard/PracticeRecord`)

- 경로는 목록 `/s/practice`, 풀이 `/s/practice/{problemId}`입니다. 학생 앱 막대에 섹션 메뉴(내 과제·자유 연습·게시판)와 펼침 메뉴를 두고(design-system.md 결정, 11/29 구현 - 자유 연습 펼침 메뉴는 문제 모음 4개와 `statusCounts` 개수, 단원별, 언어별로 목록의 `?status=`·`?unit=`·`?language=` 주소 거르기로 감), 자유 연습 공간은 막대 색 brand indigo(`--appbar-practice`, 디자인 시스템 bundle.css)입니다. 풀이 화면(과제·자유 연습)은 ☰ 전체 메뉴 하나로 접고, 큰 글자 150% 이상·폭 720 이하도 CSS로 접습니다.
- 목록: 응답 `sharing`이 null이면 목록 대신 고르기 화면(두 줄 중 하나를 골라 '고르고 시작하기', 저장 뒤 목록 다시 받기)이고, 고른 뒤에는 목록 오른쪽 스위치('선생님에게 풀이 보여 주기', 누르면 바로 `PUT /api/me/practice-sharing`)로 언제든 바꿉니다. 탭 개수는 `statusCounts` 그대로이고(0이면 숫자 없음 - 기존 탭 관례), 전체 탭은 셋의 합입니다. 난이도·언어·단원은 고르기 칸, 정렬은 최신순·난이도순 세그먼트이고, 거르기를 바꾸면 첫 쪽부터 받습니다. 한 줄에 Lv(없으면 '—')·단원·언어 이름과 '푼 사람 n명 · 보통 k번 만에 통과'(최빈값이 null이면 표시하지 않음)를 보입니다.
- 풀이 화면: 처음 언어는 `codes` 첫 항목(마지막 저장), 없으면 첫 언어입니다. 저장한 코드가 없는 언어는 `starterCode`의 템플릿 코드로 엽니다(2026-11-11). 코드는 collab 코드 문서 없이 편집기에 두고 **입력이 2초 멈추면·언어를 바꾸기 전·화면을 떠날 때(수업 잠금으로 닫힐 때 포함)·탭을 닫을 때(`pagehide`, `keepalive`)** 저장하며, server에 있는 코드(저장한 적 없으면 템플릿 코드)와 같으면 보내지 않습니다. 제안대로 구현(11/23), 결정됨(11/29). 실행·제출 결과는 과제와 같은 실행 결과·대기 순번(QueueStatus)·채점 결과(TestResult)·내 제출 부품이고, 통과하면 묶음을 다시 받아 '푼 문제'가 됩니다. 11/23 에 있던 409 `PRACTICE_PROBLEM_UPDATED`의 '새 문제 받기' 띠는 11/29 에 server 가 이전 공개 버전을 받게 되어 지웠습니다(web `528d475`).
- 수업 잠금(PRAC-06): web은 내 분반 중 어느 진행 중 수업이든 `controlLocked`이면(server 판정과 같음) 목록·풀이 대신 잠김 안내를 그리고 섹션 메뉴의 자유 연습에 자물쇠(누를 수 없음, 펼침 메뉴도 열리지 않음)를 답니다. 풀이 화면은 닫히면서 쓰던 코드를 저장합니다. 수업 채널로 잠금이 풀리면 화면을 다시 그려 바로 다시 받습니다. web이 늦어 server 409 `PRACTICE_LOCKED`를 먼저 받으면 같은 안내에 '다시 들어가기'입니다. 자료 모드와 잠긴 과제 화면(LIVE-04 고정)에서는 기존대로 섹션 메뉴 자체를 숨기므로, 자물쇠는 코딩 모드에서 연 과제 없이 잠근 경우에 보입니다(결정됨(11/29)).
- 활동 보고: 자유 연습 화면(`/s/practice/*`)의 키 입력은 수업 활동 보고에 세지 않고(화면 이탈은 셈), 편집기 입력(붙여넣기·한 번에 넣은 글자)도 보내지 않습니다. 제안대로 구현(11/23), 결정됨(11/29).
- 교사 열람: 대시보드 학생 상세 맨 아래 '자유 연습'에서 `practice-records`로 푼 문제 수를 늘 보이고, 보여 주기면 문제별 상태·마지막 연습 제출·코드 저장 시각과 펼쳐 보는 언어별 연습 코드·연습 제출(누르면 기존 제출 상세 - 연습 제출은 선정 버튼 없음)을 보입니다. 나만 보기·고르기 전은 수와 안내 한 줄이고 코드·제출을 요청하지 않습니다.

- 경로는 README '경로와 메서드'대로 자원(`practice-problems`) 아래 한 단계입니다. `{problemId}`는 문제 ID이고 버전 ID가 아닙니다(학생은 늘 최신 공개 버전을 풂).
- 학생 경로의 공통 순서: 학생이 아니면 403 → 수업 잠금 중이면 409 `PRACTICE_LOCKED`(코드 저장 제외) → 연습 문제가 아니면 404 → 엔드포인트별 검사.

## 엔드포인트 상세

### 연습 문제 목록 `GET /api/practice-problems`

- 쿼리
  - `q`(1~50자): 제목 부분 일치(대소문자 무시, 앞뒤 공백 무시)
  - `difficulty`(1~5): 그 난이도만
  - `language`(`^[a-z0-9]{1,20}$`): 그 언어로 풀 수 있는 문제(허용 ∩ 켜진 언어에 있음). 모르는 언어면 빈 결과
  - `unit`: 단원 하나 - 문제 태그 중 `변수와 입력`·`조건문`·`반복문`·`리스트`·`문자열`·`함수`(PRAC-01). 그 밖이면 400 `VALIDATION_FAILED`(`unit`)
  - `status`(`TODO`·`IN_PROGRESS`·`SOLVED`, 없으면 전체): 상태 탭
  - `sort`(`NEWEST` 기본·`DIFFICULTY`): 최신순은 문제 ID 내림차순(최근 만든 순, `GET /api/problems`와 같음, 제안), 난이도순은 난이도 오름차순·난이도 없는 문제는 뒤·같으면 최신순
  - `page`, `size`(README '목록')
- → 200 `PracticeProblemPageResponse`(아래 DTO)
- 규칙
  - **탭 개수 = 거른 결과 개수(PRAC-01):** `statusCounts`는 `status`를 뺀 나머지 조건(`q`·`difficulty`·`language`·`unit`)으로 거른 문제를 상태별로 센 것이고, 같은 조건에 `status`를 붙인 목록의 `totalCount`와 늘 같습니다. 셋을 더하면 `status` 없는 `totalCount`입니다. 같은 데이터에서 한 번에 세도록, 연습 문제 전체(템플릿이라 수십~수백 개)를 읽어 server가 거르고 세고 정렬합니다(SQL 문자열 조합 없음, SEC-03).
  - **상태**(학생마다, 문제 ID 기준 - 버전은 따지지 않음)
    - `SOLVED`: 그 문제의 어떤 버전이든 `ACCEPTED` 제출이 있음(과제 제출·진로 제출·연습 제출 모두, PRAC-03 '과제를 통과하면 푼 문제'). 교사가 복제한 문제는 문제 ID가 달라 세지 않습니다.
    - `IN_PROGRESS`: `SOLVED`가 아니고, 그 문제의 연습 코드 행이 있거나 연습 제출(`assignment_id IS NULL`)이 있음. 과제에서 통과하지 못한 제출만 있으면 `TODO`입니다(명세 정의 '연습 코드나 연습 제출').
    - `TODO`: 그 밖.
  - **풀이 공개를 고르기 전(PRAC-05):** `practice_shared`가 NULL이면 `sharing = null`이고 `items`는 빈 목록, 개수는 모두 0입니다. web은 목록 대신 고르기 화면을 그립니다. 열기·코드 저장·실행·제출은 막지 않습니다(고르기 화면을 건너뛴 클라이언트가 얻는 것이 없음 - 고르지 않으면 '나만 보기'와 같게 교사에게 보이지 않음).
  - 난이도가 없는 문제는 `difficulty = null`이고 web이 '—'로 그립니다. 난이도 거르기를 쓰면 빠집니다.
  - 문제 통계(PRAC-04)는 항목의 `solvedCount`·`typicalSubmitCount`입니다(아래 '문제 통계').
  - 수업 잠금 중이면 409 `PRACTICE_LOCKED`.

### 풀이 화면 묶음 `GET /api/practice-problems/{problemId}`

- → 200 `PracticeSolveViewResponse`
- 규칙
  - 최신 공개 버전 하나로 채웁니다. 지문·입력 방식·함수 시그니처·제한·공개 예제는 problems `solveContent(problemVersionId)`, 할 일은 그 버전 `MAKE` 활동의 `task`(마크다운, seq 순)입니다.
  - 언어는 허용 ∩ 켜진 언어(허용 순서, JUDGE-10). `starterCode`는 그 언어들의 템플릿 코드입니다(problems `solveContent`의 `starterCode`, 과제 풀이 화면과 같은 모양). 2026-11-11 사용자 결정으로 과제처럼 템플릿 코드로 엽니다(PRAC-02 - 전에는 싣지 않고 빈 코드).
  - `codes`는 저장한 연습 코드 중 지금 언어 목록에 있는 것만, 마지막 저장 순입니다. web은 첫 항목의 언어로 열고(없으면 첫 언어), 언어를 바꾸면 그 언어 코드를 씁니다. 저장한 코드가 없는 언어는 템플릿 코드입니다. 새로 고쳐도 서버에 저장된 마지막 코드입니다(PRAC-02).
  - 다른 학생의 코드·제출, 숨김 케이스, 모범 답안, 활동 정답은 없습니다.
  - 수업 잠금 중이면 409 `PRACTICE_LOCKED`.

### 연습 코드 저장 `PUT /api/practice-problems/{problemId}/codes/{language}`

- 요청 `SavePracticeCodeRequest`(`sourceCode`, 0~50,000자 - 빈 코드도 저장) → 200 `PracticeCodeResponse`
- 오류: 400 `VALIDATION_FAILED`(`language` - 이 문제의 허용 ∩ 켜진 언어가 아님, `sourceCode` - 길이), 429 `RATE_LIMITED`
- 규칙
  - `INSERT … ON CONFLICT (user_id, problem_id, language) DO UPDATE`(코드·저장 시각) 한 문장이라 두 탭이 동시에 저장해도 한 행이고, 마지막에 도착한 것이 남습니다(SEC-04).
  - **수업 잠금 중에도 받습니다(PRAC-06 '쓰던 코드를 잃지 않게').** 잠금 판정을 하지 않는 유일한 학생 경로입니다.
  - web은 입력이 멈추고 2초 뒤·언어를 바꾸기 전·화면을 떠나기 전에 저장합니다(제안). 바뀌지 않은 코드는 보내지 않습니다. 제안대로 구현(11/23), 결정됨(11/29) - 탭을 닫을 때(`pagehide`)도 `keepalive`로 저장합니다.

### 실행 기록·서버 실행·제출 `POST /api/practice-problems/{problemId}/browser-runs`·`server-runs`·`submissions`

- 요청·응답
  - 브라우저 실행: `RecordPracticeBrowserRunRequest`(`RecordBrowserRunRequest`에서 `stage`를 뺀 것) → 201 `CodeRunResponse`
  - 서버 실행: `CreatePracticeServerRunRequest`(`CreateServerRunRequest`에서 `stage`를 뺀 것) → 202 `ServerRunResponse`
  - 제출: `CreateSubmissionRequest`(기존 그대로) → 202 `SubmissionResponse`, 같은 멱등 키면 200
- 오류: 409 `PRACTICE_LOCKED`, 404 `RESOURCE_NOT_FOUND`(`problemVersionId`가 그 문제의 공개 버전이 아님 - 11/29, 전에는 최신 공개 버전이 아니면 409 `PRACTICE_PROBLEM_UPDATED`), 그리고 과제 경로와 같은 400(`language`·`runMode`·`outcome`·`stdinData`·길이)·409(`SERVER_RUN_ALREADY_QUEUED`·`SERVER_RUN_BLOCKED_BY_SUBMISSION`·`SUBMISSION_ALREADY_PENDING`)·429
- 접수 조건(execution.md '공통 접수 조건'을 과제 대신 문제로)

| 순서 | 검사 | 실패하면 |
| --- | --- | --- |
| 1 | 학생 계정 | 403 `FORBIDDEN` |
| 2 | 수업 잠금 중이 아님 | 409 `PRACTICE_LOCKED` |
| 3 | 연습 문제 | 404 `RESOURCE_NOT_FOUND` |
| 4 | `problemVersionId`가 그 문제의 공개 버전(최신이 아니어도 됨, 11/29) | 404 `RESOURCE_NOT_FOUND` |
| 5 | (제출만) 같은 멱등 키의 제출이 있으면 그 제출 200 | — |
| 6 | `language`가 그 버전의 허용 ∩ 켜진 언어 | 400 `VALIDATION_FAILED`(`language`) |
| 7 | 실행별 검사(브라우저 엔진 유무, `TRACE`는 `live_trace` 언어, `STEP_LIMIT`은 `TRACE`만, 함수형 서버 실행 입력 형식) | 400 |
| 8 | 빈도(과제와 합산) → 학생당 처리 중 1건(제출·서버 실행 합쳐) | 429 → 409 |

- 기록
  - 단계(`stage`)는 server가 `MAKE`로 채웁니다(제작 전용 문제).
  - `submission.assignment_id`·`session_id`, `code_run.session_id`는 NULL입니다. 진행 중 수업이 있어도 차시를 채우지 않습니다(PRAC-02 '과제·차시와 연결하지 않음').
  - 제출은 과제와 같은 채점 대기열(`exec:queue:grade`)·채점(`SubmissionGrader`)·학생당 대기 1건·멱등 키를 그대로 씁니다. 알림도 같은 `/user/queue/executions`(`SUBMISSION_UPDATED`의 `assignmentId = null`)입니다.
  - **이벤트:** 연습 실행·제출은 `CodeRunRecorded`·`SubmissionAccepted`를 내지 않습니다(대시보드 구간 수·반응·반복 제출 신호에 넣지 않음, DASH-01·05). `SubmissionJudged`는 그대로 내고 `assignmentId = null`이라 받는 곳(learning 진행 갱신·맞춤 진로, community 뱃지)이 건너뜁니다.
- 멱등 키는 과제 제출과 같은 `(user_id, idempotency_key)` 고유 제약이라, 과제 제출에 쓴 키를 다시 보내면 그 과제 제출이 200으로 옵니다(기존 규칙 '본문이 달라도 처음 것'). 접수 조건 1~4(잠금·문제·버전)를 멱등 조회보다 먼저 보므로, 잠금 중 재전송은 200이 아니라 409입니다(접수된 제출은 그대로 채점되고 내 연습 제출 목록에 남음).

### 내 연습 제출 목록 `GET /api/practice-problems/{problemId}/submissions`

- 쿼리 `page`, `size` → 200 `PageResponse<SubmissionSummaryResponse>`(`submittedAt`·`id` 내림차순)
- 그 문제(모든 버전)의 내 연습 제출(`assignment_id IS NULL`)만입니다. 과제 제출은 기존 `GET /api/me/submissions?assignmentId=`입니다. 기존 `GET /api/me/submissions`를 `assignmentId` 없이 부르면 연습 제출(`assignmentId = null`)도 섞여 옵니다(본인 기록이라 그대로 둠).
- 수업 잠금 중이면 409 `PRACTICE_LOCKED`(자유 연습 화면 전체가 잠기므로 같게).

### 풀이 공개 `PUT /api/me/practice-sharing` (PRAC-05)

- 요청 `SavePracticeSharingRequest`(`sharing`: `TEACHERS` 선생님에게 보여 주기·`PRIVATE` 나만 보기) → 200 `PracticeSharingResponse`(`sharing`)
- 학생만(그 밖 403). 잠금 중에도 받습니다. 지금 값은 목록 응답의 `sharing`으로 받습니다(따로 GET 없음).
- identity가 `app_user.practice_shared` 한 칸만 `UPDATE`합니다(`AppUser` 엔티티에 넣지 않음 - 엔티티를 고쳐 저장하는 계정 조치가 모든 칸을 UPDATE 해 동시에 바꾼 공개 설정을 이전 값으로 덮어쓰지 않게, server `CLAUDE.md` '`AppUser`에는 `@DynamicUpdate`가 없어').
- 감사 로그는 남기지 않습니다(학생 본인 설정, 계정 조치가 아님).

### 교사 열람 `GET /api/sections/{sectionId}/practice-records`·`practice-codes`·`practice-submissions` (PRAC-05)

- 범위: `CLASS_RECORD_VIEW @ 분반 운영`이고, `userId`가 그 분반의 지금 학생(`left_at IS NULL`)이어야 합니다. 아니면 404(떠난 분반의 운영은 보지 못함 - 명세 '학생이 수강하는 분반의 운영'). 학생·관리자는 403.
- `practice-records?userId=` → 200 `StudentPracticeResponse`: `sharing`(null·`TEACHERS`·`PRIVATE`), `solvedCount`(늘 - 명세 '나만 보기면 푼 문제 수만'), `problems`(`TEACHERS`일 때만 연습 코드나 연습 제출이 있거나 푼 연습 문제의 `problemId`·`title`·`difficulty`·`status`·`lastSubmittedAt`·`codeUpdatedAt`, 그 밖은 빈 목록).
- `practice-codes?userId=&problemId=` → 200 `ListResponse<PracticeCodeResponse>`, `practice-submissions?userId=&problemId=&page&size` → 200 `PageResponse<SubmissionSummaryResponse>`. 공개(`TEACHERS`)가 아니면 403 `PRACTICE_NOT_SHARED`(학생은 보이지만 이 기록은 볼 수 없음, README '오류').
- 기존 `GET /api/submissions/{submissionId}`: 연습 제출(`assignmentId = null`)은 본인, 또는 그 학생이 지금 수강하는 분반 중 호출자가 분반 운영인 분반이 있고 학생이 `TEACHERS`일 때 `forTeacher`, 그 밖은 404입니다(기존 '그 밖은 404'와 같음). execution이 identity `practiceSharing`·organization `SectionMembers`로 판정합니다(practice 패키지를 부르지 않음 - 패키지 순환 방지).
- **나만 보기로 바꾸면 지난 기록도 숨김:** 기록마다 공개 여부를 저장하지 않고 지금 설정으로만 판정하므로, 바꾸는 즉시 지난 코드·제출이 거부되고 다시 `TEACHERS`로 바꾸면 지난 기록도 보입니다(PRAC-05 수용 기준).
- 열람은 감사 로그를 남기지 않습니다(기존 제출·코드 문서 열람과 같음). 실명은 싣지 않습니다(이름은 분반 명단으로).
- 구현(11/23): 위 설계대로이고, 고르기 전(null) 학생은 나만 보기와 같게(요약은 푼 문제 수만, 코드·제출 403), 코드·제출 경로의 `problemId`가 연습 문제가 아니면 404, 요약 `problems`는 문제 ID 내림차순입니다. 제안대로 구현(11/23), 결정됨(11/29).

### 문제 통계 (PRAC-04)

- 목록 항목과 풀이 화면에 `solvedCount`(푼 학생 수)·`typicalSubmitCount`(처음 통과까지 낸 제출 수의 최빈값, 통과한 학생이 없으면 null)를 더합니다(응답 필드 추가 - 호환).
- 계산(저장하지 않음, requirements.md '데이터 모델 변경 사항'): 그 문제의 모든 버전 제출을 학생마다 `submitted_at`·`id` 순으로 세고, `SYSTEM_ERROR`(채점 서버 오류)·`QUEUED`·`JUDGING`은 셈에서 뺍니다. 첫 `ACCEPTED`까지의 수(그 제출 포함)가 그 학생의 값이고, 값마다 학생 수를 세어 가장 많은 값, 같으면 작은 값입니다. 과제·진로·연습 제출을 모두 셉니다(명세 '과제·연습 모두'). 플랫폼 전체 학생이고 학생 한 명의 정보는 내보내지 않습니다.
- 목록은 그 페이지의 문제만 한 쿼리(`GROUP BY problem_id`, 인덱스 `submission_problem_status_idx`·`submission_user_problem_idx`)로 셉니다. 느려지면 결과를 Redis에 짧게(예 1분) 두는 것을 그때 정합니다.
- 구현(11/23): 그 페이지 문제만 쿼리 하나(execution `firstAcceptCounts`, `submission` ⨝ `problem_version`, `ROW_NUMBER() OVER (PARTITION BY problem_id, user_id ORDER BY submitted_at, id)`)로 셉니다. 제안대로 구현(11/23), 결정됨(11/29).
- 예: 세 학생이 1·2·2번 만에 통과하면 2, 1·2번이면 1(같은 수면 작은 값), 통과한 학생이 없으면 null(web은 표시하지 않음).

### 수업 잠금 (PRAC-06)

- 판정은 요청마다 합니다(lesson `isControlLocked(sectionIds)` - 학생 수강 분반의 진행 중 차시들의 현재 상태 중 `controlLocked = true`가 있는지, Redis 키가 없으면 lesson '상태 저장과 복구'대로 채움). 잠금이 풀리거나 차시가 끝나면 다음 요청부터 바로 들어갑니다(PRAC-06 '잠금이 풀리면 바로 다시 들어감').
- 학생 메뉴 자물쇠는 web이 이미 구독하는 분반 수업 채널(`/topic/sections/{id}/lesson`, lesson.md)의 상태로 그립니다. 새 STOMP 메시지는 없습니다. web이 늦게 알아도 server가 거부하므로, 조작한 클라이언트도 잠금 중에는 실행·제출할 수 없습니다.
- 잠기면 web은 자유 연습 화면을 떠나기 전에 쓰던 코드를 저장합니다(저장은 잠금 중에도 받음).

### 학생에게 빼는 값

| 값 | 목록 | 풀이 화면 | 비고 |
| --- | --- | --- | --- |
| 숨김 테스트케이스·모범 답안·활동 정답 | 없음 | 없음 | problems `solveContent`는 공개 예제만 |
| 다른 학생의 코드·제출·상태 | 없음 | 없음 | 통계는 학생 수·최빈값만(PRAC-04) |
| 다른 학생의 풀이 공개 설정 | 없음 | 없음 | 본인 것만 `sharing` |

### 크기·빈도 제한 (SEC-13, 수치는 제안값)

| 대상 | 한도 | 넘으면 | 비고 |
| --- | --- | --- | --- |
| 연습 코드 길이 | 50,000자 | 400 `VALIDATION_FAILED` | 실행·제출 코드와 같은 값 |
| 표준 입력 길이 | 10,000자 | 400 | 과제와 같음 |
| 대기·실행 중 서버 실행 / 대기·채점 중 제출 | 학생당 처리 중 1건(과제와 합치고, 제출과 서버 실행도 합쳐 - 11/11, JUDGE-11) | 409 | `exec:run:pending:{userId}`, `submission_one_pending_per_user`. 채점 중 제출이 있을 때의 서버 실행은 `SERVER_RUN_BLOCKED_BY_SUBMISSION`, 서버 실행 중일 때의 제출은 `SERVER_RUN_ALREADY_QUEUED` |

| 이름 | 한도 | 창 | 넘을 때 |
| --- | --- | --- | --- |
| `practice-code` | 학생당 60회 | 1분 | 429 `RATE_LIMITED` |
| `run`(과제 실행과 합산) | 학생당 30회 | 1분 | 429 `RATE_LIMITED` |
| `submit`(과제 제출과 합산) | 학생당 10회 | 1분 | 429 `RATE_LIMITED` |

### 다른 영역과 주고받는 것

이름은 구현 이름입니다(새로 더한 것은 '새').

| 종류 | 이름 | 상대 | 내용 |
| --- | --- | --- | --- |
| 부름 | 새 `TemplateProblems.practiceProblems()`·`practiceProblem(problemId)` | problems | 연습 문제와 최신 공개 버전(난이도·태그·허용 ∩ 켜진 언어). '제작 전용'·'최신 공개 버전'·보관 판정은 problems가 함 |
| 부름 | 새 `TemplateProblems.problemIdsOf(versionIds)`·`versionIdsOf(problemId)` | problems | 제출 버전 → 문제(상태), 문제의 버전 전체(내 연습 제출 목록) |
| 부름 | `SolveContents.solveContent(versionId)`·`activities(versionId)` | problems | 풀이 화면의 지문·예제·언어, `MAKE` 할 일 |
| 부름 | 새 `SubmissionService.createPracticeSubmission`·`myPracticeSubmissions`·`acceptedProblemVersionIds`·`practiceProblemVersionIds` | execution | 연습 제출 접수(과제 없음, 이벤트 `SubmissionAccepted` 없음), 내 연습 제출, 상태 계산 |
| 부름 | 새 `ServerRunService.createPracticeServerRun`, `BrowserRunService.recordPracticeBrowserRun` | execution | 연습 실행(과제·차시 없음, `CodeRunRecorded` 없음) |
| 부름 | 새 `ActiveLessons.isControlLocked(sectionIds)` | lesson | 수업 잠금 판정 |
| 부름 | `SectionMembers.sectionIdsOf(userId, [STUDENT])` | organization | 잠금을 볼 분반, PRAC-05 학생의 수강 분반 |
| 부름 | 새 `Accounts.practiceSharing(userId)`, `setPracticeSharing(userId, shared)`(PRAC-05) | identity | 풀이 공개 설정 읽기·쓰기(칸 하나) |
| 부름 | 새 `SubmissionService.firstAcceptCounts(problemIds)`(PRAC-04)·`lastPracticeSubmittedAt(userId)`(PRAC-05) | execution | 문제별 '처음 통과까지 제출 수'별 학생 수(쿼리 하나), 학생의 버전별 마지막 연습 제출 시각 |
| 부름 | `SectionAccess.require(user, sectionId, CLASS_RECORD_VIEW)`, `SectionMembers.currentStudentIds(sectionId)` | organization | 교사 열람 범위(PRAC-05) |
| 받음 | 없음 | — | 연습은 이벤트를 받지 않습니다 |
| 줌 | 없음(PRAC-05 교사 열람은 이 영역의 REST) | — | — |

execution은 practice를 부르지 않습니다. 연습 제출의 교사 열람 범위(`GET /api/submissions/{id}`)는 execution이 identity·organization으로 직접 판정합니다.

### 수용 기준 대응

| ID | 수용 기준 | 만족하는 곳 |
| --- | --- | --- |
| PRAC-01 | 교사 문제·학교 문제·초안·보관한 문제는 목록에 없음 | '연습 문제' 범위(템플릿·보관 아님·최신 공개 버전 제작 전용). 수정 활동이 있는 템플릿, 최신 공개 버전이 제작 전용이 아닌 문제, 켜진 언어가 없는 문제도 빠짐. 테스트 `PracticeListApiTest` 'PRAC-01 교사 문제·학교 문제·초안·보관한 문제는 목록에 없음'(11/23) |
| PRAC-01 | 거른 결과 개수와 탭에 표시한 개수가 일치 | `statusCounts`를 `status` 밖 조건으로 거른 같은 목록에서 셈. 테스트 'PRAC-01 PRAC-03 거른 결과 개수와 탭에 표시한 개수가 일치'(11/23). web은 탭에 `statusCounts`를 그대로 보임 - web `PracticeListPage.test` 'PRAC-01 탭에 server 가 센 개수를 그대로 보이고, 탭·찾기·난이도·언어·단원·정렬을 바꾸면 그 조건으로 첫 쪽부터 다시 받는다'(11/23) |
| PRAC-02 | 언어를 바꿨다가 돌아와도 앞 언어의 코드가 그대로, 새로 고쳐도 마지막으로 저장한 코드 | 언어별 `practice_code` 행, 풀이 화면 `codes`(마지막 저장 순). 테스트 `PracticeSolveApiTest` 같은 이름(11/23). web은 언어별 코드를 따로 들고 언어를 바꾸기 전에 저장 - web `PracticeSolvePage.test` 같은 이름(11/23) |
| PRAC-02 | 연습 제출이 과제 진도와 대시보드 집계에 들어가지 않음 | `assignment_id`·`session_id` NULL, `SubmissionAccepted`·`CodeRunRecorded` 없음, 진행 갱신이 `assignmentId = null`을 건너뜀. 테스트 `PracticeIsolationApiTest`(같은 버전을 과제로도 배정한 수업 중 분반 - 과제 진도·대시보드 진행률·구간 실행·제출 수·반복 제출 신호·분반 제출 목록·뱃지, 같은 버전을 과제로 내면 들어감까지)와 '연습 제출은 제출 게시판과 우수 코드 선정에 들어가지 않는다'(11/23) |
| PRAC-03 | 과제를 통과하면 연습 목록에서 '푼 문제' | 상태 `SOLVED`는 그 문제 어느 버전이든 `ACCEPTED` 제출(과제 포함). 테스트 `PracticeIsolationApiTest`(이전 버전 과제 통과도 푼 문제, 복제한 문제의 통과는 원본과 다른 문제, 11/23) |
| PRAC-03 | 연습에서 통과해도 같은 문제의 과제는 미통과이고 과제의 템플릿 코드로 열림 | 과제 진행(`assignment_progress`)은 과제 제출만 갱신, 과제 코드 문서(`code_document`)는 `practice_code`를 읽지 않음. 테스트 `PracticeIsolationApiTest` 같은 이름(학생 홈·풀이 화면 미통과, 코드 문서는 연습 코드가 아닌 템플릿 코드, 11/23) |
| PRAC-04 | 세 학생이 1·2·2번 만에 통과하면 2번, 1·2번이면 1번, 통과한 학생이 없으면 표시하지 않음 | '문제 통계'. 테스트 `PracticeStatsApiTest` 'PRAC-04 세 학생이 1·2·2번 만에 통과하면 2번', '두 학생이 1·2번 만에 통과하면 같은 수라 작은 값 1번', '통과한 학생이 없으면 표시하지 않음', '채점 서버 오류 제출은 셈에서 빼고, 과제·연습과 버전에 상관없이 그 문제의 제출을 접수 시각 순으로 센다'(목록 항목과 풀이 화면 모두, 11/23). web은 최빈값이 null이면 표시하지 않음 - web `practiceText.test`·`PracticeListPage.test` 'PRAC-01 PRAC-04 … 통과한 학생이 없으면 통계를 표시하지 않는다'(11/23) |
| PRAC-05 | 나만 보기 학생의 연습 코드·제출을 교사가 API로 요청하면 거부 | `practice-codes`·`practice-submissions` 403 `PRACTICE_NOT_SHARED`, `GET /api/submissions/{id}` 404. 테스트 `PracticeSharingApiTest` 'PRAC-05 나만 보기 학생의 연습 코드·제출을 교사가 API로 요청하면 거부하고 푼 문제 수만 보이며, 고르기 전도 같다'(11/23). web 학생 상세는 나만 보기·고르기 전이면 코드·제출을 요청하지 않음 - web `PracticeRecord.test`(11/23) |
| PRAC-05 | 다시 보여 주기로 바꾸면 지난 기록도 보임 | 기록별 공개 여부 없이 지금 설정으로 판정. 테스트 'PRAC-05 다시 보여 주기로 바꾸면 지난 기록도 보임'·'연습 제출 상세는 … 나만 보기면 지난 제출도 404'(11/23) |
| PRAC-05 | 고르기 전에는 목록 대신 고르기 화면 | 목록 `sharing = null`·빈 목록. 테스트 `PracticeListApiTest`·`PracticeSharingApiTest` 'PRAC-05 고르기 전에는 목록 대신 고르기 화면이고, 고르면 바로 목록이 오며 언제든 바꾼다'(11/23). web `PracticeListPage.test` 'PRAC-05 고르기 전에는 목록 대신 고르기 화면이고, 고르지 않고 누르면 칸 오류, 고르면 바로 목록이 온다'(11/23) |
| PRAC-06 | 잠금 중 연습 실행·제출 요청이 거부(조작한 클라이언트로 테스트) | 요청마다 server가 잠금 판정, 409 `PRACTICE_LOCKED`. 테스트 `PracticeLockApiTest`(API를 바로 불러 목록·열기·내 연습 제출·브라우저 실행·서버 실행·제출 모두 409, 기록·대기열 없음, 코드 저장 200, 자료 모드 잠금·Redis 키 유실도 거부, 11/23) |
| PRAC-06 | 잠금이 풀리면 바로 다시 들어감 | 잠금 상태를 저장·캐시하지 않고 요청마다 수업 상태를 읽음. 테스트 `PracticeLockApiTest`(잠금 해제·차시 종료 바로 다음 요청 200, 11/23). web은 수업 채널로 잠금이 풀리면 화면을 다시 그려 바로 다시 받음 - web `PracticeListPage.test` 'PRAC-06 내 분반 수업이 잠기면 학생 메뉴의 자유 연습에 자물쇠와 목록 대신 잠김 안내이고, 잠금이 풀리면 바로 목록을 다시 받아 들어간다', `PracticeSolvePage.test` 'PRAC-06 풀던 중 수업이 잠기면 쓰던 코드를 저장하고 잠김 안내로 바뀌며, 잠금이 풀리면 바로 다시 들어가 저장한 코드로 연다'(11/23) |
| SEC-08 | 학생 A가 학생 B의 연습 제출·코드를 볼 수 없음 | 연습 코드는 본인 경로와 공개한 학생의 수강 분반 운영 경로뿐, 제출 상세는 본인·공개한 학생의 수강 분반 운영만(그 밖 404). 테스트 `PracticeSubmissionApiTest`·`PracticeSolveApiTest`의 SEC-08, `PracticeSharingApiTest`의 SEC-08 세 가지(같은 반 학생·관리자 403, 다른 분반 교사·떠난 학생·연습 문제 아님 404, 공개한 학생의 제출 상세도 같은 반 학생·다른 분반·떠난 분반 교사·관리자 404, 풀이 공개는 학생 본인만, 11/23) |

## 실시간 메시지

새 메시지는 없습니다. 제출·서버 실행 알림은 execution의 `/user/queue/executions`(연습 제출은 `SUBMISSION_UPDATED.assignmentId = null`), 잠금은 lesson의 분반 수업 채널을 씁니다.

## 새로 만들거나 바꿀 DTO

**`PracticeProblemPageResponse`(새)** - `PageResponse`의 네 필드에 셋을 더한 것

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `sharing` | `PracticeSharing?` | 내 풀이 공개 설정. null이면 아직 고르지 않음 - `items` 빈 목록, 개수 0 |
| `units` | `List<String>` | 단원 거르기 칩(정해진 여섯 가지, 순서대로) |
| `statusCounts` | `PracticeStatusCounts` | `todo`·`inProgress`·`solved`(Long) - `status` 밖 조건으로 거른 수 |
| `items` | `List<PracticeProblemItemResponse>` | |
| `page`, `size` | Int | |
| `totalCount` | Long | `status`까지 거른 수 |

**`PracticeProblemItemResponse`(새)**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `problemId` | Long | |
| `title` | String | |
| `difficulty` | Short? | 1~5, 없으면 null('—') |
| `units` | `List<String>` | 태그 중 단원(정해진 순서) |
| `languages` | `List<String>` | 허용 ∩ 켜진 언어 코드(허용 순서). 이름은 `GET /api/languages` |
| `status` | `PracticeStatus` | `TODO`·`IN_PROGRESS`·`SOLVED` |
| `solvedCount` | Long | (PRAC-04) 푼 학생 수 |
| `typicalSubmitCount` | Int? | (PRAC-04) 처음 통과까지 제출 수의 최빈값, 없으면 null |

**`PracticeSolveViewResponse`(새)**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `problemId`, `problemVersionId` | Long | 실행·제출 요청에 `problemVersionId`를 씀 |
| `title` | String | |
| `difficulty` | Short? | |
| `units` | `List<String>` | |
| `status` | `PracticeStatus` | |
| `statementMd` | String | |
| `tasks` | `List<String>` | `MAKE` 활동의 할 일(마크다운, seq 순) |
| `entryType`, `functionSignature`, `timeLimitMs`, `memoryLimitKb` | | learning `AssignmentSolveViewResponse`와 같음 |
| `languages` | `List<ProgrammingLanguageResponse>` | 허용 ∩ 켜진 언어 |
| `sampleTests` | `List<SampleTestResponse>` | 공개 예제만(learning과 같은 DTO) |
| `codes` | `List<PracticeCodeResponse>` | 저장한 코드, 마지막 저장 순 |
| `solvedCount`, `typicalSubmitCount` | | (PRAC-04) 목록 항목과 같음 |

**`PracticeCodeResponse`(새)**: `language`, `sourceCode`, `updatedAt`

**요청(새)**: `SavePracticeCodeRequest`(`sourceCode`), `RecordPracticeBrowserRunRequest`(`problemVersionId`, `language`, `runMode`, `sourceCode`, `stdinData?`, `outcome`, `errorType?`, `errorLine?`, `durationMs?` - 검증은 `RecordBrowserRunRequest`와 같음), `CreatePracticeServerRunRequest`(`problemVersionId`, `language`, `sourceCode`, `stdinData?`), `SavePracticeSharingRequest`(`sharing`)

**PRAC-05(새)**: `PracticeSharingResponse`(`sharing`), `StudentPracticeResponse`(`userId`, `sharing`, `solvedCount`, `problems`), `StudentPracticeProblemResponse`(`problemId`, `title`, `difficulty`, `status`, `lastSubmittedAt?`, `codeUpdatedAt?`)

**열거형(새)**

| 이름 | 값 | 설명 |
| --- | --- | --- |
| `PracticeStatus` | `TODO`, `IN_PROGRESS`, `SOLVED` | 안 푼·풀고 있는·푼 문제 |
| `PracticeSort` | `NEWEST`, `DIFFICULTY` | 최신순·난이도순 |
| `PracticeSharing` | `TEACHERS`, `PRIVATE` | 선생님에게 보여 주기(`practice_shared = true`)·나만 보기(`false`) |

## 오류 코드

| 코드 | 상태 | 문구 | 언제 |
| --- | --- | --- | --- |
| `PRACTICE_LOCKED` | 409 | 수업 화면이 잠겨 있어 지금은 자유 연습을 할 수 없어요. 잠금이 풀리면 다시 들어올 수 있어요. | 수업 잠금 중의 목록·열기·실행·제출·내 연습 제출 목록 |
| `PRACTICE_PROBLEM_UPDATED` | 409 | 문제가 새 버전으로 바뀌었어요. 새로 고친 뒤 다시 해 주세요. | 11/29 부터 내지 않음(코드는 남김 - 이전 공개 버전도 받음, 공개 버전이 아니면 404) |
| `PRACTICE_NOT_SHARED` | 403 | 이 학생은 자유 연습 풀이를 공개하지 않았어요. | (PRAC-05) 공개하지 않은 학생의 연습 코드·제출 목록 |

## 확장 지점

| 기능 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| 선생님 추천·AI 도우미(구현하지 않는 범위) | 추천: 분반에 연습 문제 ID 목록을 두는 새 테이블과 교사 화면. AI: ai.md 대화에 '연습' 맥락 | 연습 문제가 문제 ID로만 정해지고, AI 대화는 과제에 묶여 있어(V6) 연습 대화는 새 칸으로 더함 |
| 학교 문제·교사 문제의 연습 | '연습 문제' 범위의 소유 범위 조건 | 범위 판정이 problems `TemplateProblems` 한 곳 |
| 연습 코드 이력·과정 재생 | `practice_code`와 같은 키의 이력 테이블 | 지금은 마지막 코드 한 행만 |
| 통계 캐시 | Redis 짧은 TTL | 계산 함수 하나 |
| JUDGE-08 Runno | `browser-runs`가 언어 데이터로 받음 | execution과 같음 |

## 결정과 이유

- **과제와 같은 테이블·대기열, 연결만 비움:** 명세가 정한 대로 `submission`(`assignment_id` NULL)·`code_run`을 씁니다. 채점·멱등·대기 1건·알림을 다시 만들지 않고, 과제 쪽 집계는 이미 과제 ID나 차시 ID로 거르므로 비워 두는 것만으로 빠집니다. 그래도 이벤트(`SubmissionAccepted`·`CodeRunRecorded`)는 아예 내지 않아, 받는 곳이 늘어도 연습이 섞이지 않게 합니다.
- **차시도 비움:** 수업 중 자유 연습을 해도 `session_id`를 채우지 않습니다. 차시에 묶이면 대시보드·학생 상세(DASH-02)가 그 차시 기록으로 셀 수 있기 때문입니다(PRAC-02 '과제·차시와 연결하지 않음').
- **코드는 문제 단위:** 학생은 늘 최신 공개 버전을 풀므로, 새 버전이 나와도 쓰던 코드를 잃지 않게 버전이 아니라 문제에 묶습니다. 제출은 버전을 기록하므로 채점 기준은 그 제출의 버전입니다.
- **같은 문제의 공개 버전이면 받음(11/29 사용자 결정, requirements PRAC-02):** 11/23 설계는 새 버전이 공개되면 이전 버전으로 낸 실행·제출을 409 `PRACTICE_PROBLEM_UPDATED`로 돌려 새 지문을 보게 했지만, 푸는 중인 학생이 막히지 않게 이전 공개 버전도 받기로 바꿨습니다. 코드는 문제 단위라 그대로 남습니다. 과제의 '진행 중인 학생은 기존 버전으로'(design-system.md 가정)와 다른 것은, 과제는 배정한 버전에 고정되지만 자유 연습은 고정할 대상이 없기 때문입니다.
- **목록은 server가 한 번에 거르고 셈:** 탭 개수와 목록이 같은 데이터에서 나오게 하려는 것이고, 템플릿 문제 수가 적어 충분합니다. SQL에 조건을 이어 붙이지 않습니다(SEC-03).
- **상태는 저장하지 않음:** 제출·연습 코드에서 셉니다. 과제 통과도 `ACCEPTED` 제출로 보므로 맞춤 진로(도전·연습 문제) 통과도 그 문제의 '푼 문제'가 됩니다.
- **잠금은 409, 저장은 허용:** 잠금은 권한이 아니라 지금 상태 때문이라 409입니다(README '상태 코드'). 잠기는 순간 쓰던 코드를 잃지 않게 저장만 받습니다(PRAC-06).
- **풀이 공개 설정은 계정 칸 하나, 엔티티 밖:** 명세의 `app_user.practice_shared`이고, 칸 하나만 읽고 쓰는 쿼리로 다룹니다(위 '풀이 공개').
- **고르기 전 목록은 빈 목록:** 고르기 화면을 server가 강제하지는 않습니다. 고르지 않은 학생은 교사에게 기록이 보이지 않으므로(가장 보수적), 건너뛰어도 개인정보가 새지 않습니다.
- **최신순은 문제 ID 내림차순(제안):** 기존 문제 목록과 같고, 새 버전을 공개해도 순서가 바뀌지 않습니다.
