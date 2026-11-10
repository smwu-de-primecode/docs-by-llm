# 학교·과목·분반·수강 API

2026-11-02 작성 · 공통 규칙(경로, 상태 코드, 오류, 목록, 권한 표기, 하위 호환)은 [README](README.md)를 따릅니다.

| 항목 | 내용 |
| --- | --- |
| 요구사항 | ADM-01·06~09 (분반 설정 키는 DASH-03~06과 함께 씀) |
| server 패키지 | `organization` |
| 관련 테이블 | 쓰기: `school`, `subject`, `section`, `section_member` · identity 서비스로 읽기: `app_user`, `academic_record`, `pii.user_identity` · audit 서비스로 쓰기: `audit_log` |
| 주차 | 1주 (설정 변경 방송은 3주) |

## 개요

- 플랫폼 관리자가 학교를 등록하고, 교사는 자기 학교에 과목을 열어 과목 책임 교사가 됩니다. 같은 학교 교사는 기존 과목 아래에 자기 분반을 열고 그 분반의 담당 교사가 됩니다.
- 담당 교사는 조교를 지정하고, 학생을 학년·반 단위로 일괄 배정하거나 한 명씩 넣고 빼고 다른 분반으로 옮깁니다. 담당 교사 교체는 플랫폼 관리자가 합니다.
- 구성원은 `section_member` 한 행(분반, 사용자)이고 지우지 않습니다. 탈퇴·이동·교체는 `left_at`을 채웁니다. 모든 영역의 호출자 범위 검사는 현재 구성원(`left_at IS NULL`)을 기준으로 하고, 떠난 학생의 기록은 원래 분반의 분반 운영이 계속 봅니다.
- 분반 설정은 `section.settings`(JSONB)이고, 학생에게는 허용 목록에 있는 키(`blockPaste`)만 값을 보냅니다.
- 교사 첫 화면(분반 고르기)과 학생 앱 막대의 분반 머리글은 `GET /api/me/sections` 하나로 그립니다.

## 엔드포인트 요약

권한 칸의 범위는 교사 기준입니다. 플랫폼 관리자는 README 권한 키 표대로 같은 키를 '전체' 범위로 가지며, 분반 구성원이 아니어도 됩니다.

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/schools` | 학교 등록 | `SCHOOL_MANAGE` @ 전체 | ADM-01 | 구현됨 |
| GET | `/api/schools` | 학교 목록(이름 검색) | `SCHOOL_MANAGE` @ 전체 | ADM-01 | 구현됨 |
| POST | `/api/schools/{schoolId}/subjects` | 과목 개설 | `SUBJECT_OPEN` @ 학교 | ADM-06 | 구현됨 |
| GET | `/api/schools/{schoolId}/subjects` | 학교·학년도의 과목과 그 분반 | `SUBJECT_OPEN` @ 학교 | ADM-06·07·08 | 구현됨 |
| POST | `/api/subjects/{subjectId}/sections` | 분반 개설 | `SECTION_OPEN` @ 학교 | ADM-07 | 구현됨 |
| GET | `/api/me/sections` | 내 분반과 내 역할 | 본인 | ADM-07·09 | 구현됨 |
| GET | `/api/sections/{sectionId}` | 분반 하나 | 분반 구성원 | ADM-07 | 구현됨 |
| PUT | `/api/sections/{sectionId}/settings` | 분반 설정 저장 | `ROSTER_MANAGE` @ 분반 교사 | ADM-07, DASH-03~06 | 구현됨 |
| GET | `/api/sections/{sectionId}/members` | 분반 명단(나간 구성원 포함 선택) | 분반 운영 | ADM-08·09 | 구현됨 |
| POST | `/api/sections/{sectionId}/members` | 조교 지정, 학생 개별 추가 | `ROSTER_MANAGE` @ 분반 교사 | ADM-08·09 | 구현됨 |
| DELETE | `/api/sections/{sectionId}/members/{userId}` | 조교 해제, 수강 탈퇴 | `ROSTER_MANAGE` @ 분반 교사 | ADM-08·09 | 구현됨 |
| POST | `/api/sections/{sectionId}/enroll-class` | 학년·반 일괄 배정 | `ROSTER_MANAGE` @ 분반 교사 | ADM-09 | 구현됨 |
| POST | `/api/sections/{sectionId}/members/{userId}/move` | 분반 이동 | `ROSTER_MANAGE` @ 분반 교사(두 분반 모두) | ADM-09 | 구현됨 |
| POST | `/api/sections/{sectionId}/replace-teacher` | 담당 교사 교체 | `SECTION_TEACHER_REPLACE` @ 전체 | ADM-08 | 구현됨 |

## 엔드포인트 상세

### 범위 판정(이 영역과 다른 영역 공통)

| 범위 | 판정 |
| --- | --- |
| 학교 | 호출자의 `LoginUser.schoolId`(identity) = 경로의 `schoolId` 또는 과목의 `school_id` |
| 분반 구성원 | 그 분반에 현재 행(`left_at IS NULL`)이 있음 |
| 분반 운영 | 현재 행의 `role`이 `TEACHER`·`ASSISTANT` |
| 분반 교사 | 현재 행의 `role`이 `TEACHER` |

- 분반을 볼 수 없는 호출자(구성원도 관리자도 아님)는 그 분반의 모든 경로에서 404 `RESOURCE_NOT_FOUND`입니다. 구성원이거나 플랫폼 관리자인데 그 경로의 권한 키·범위가 모자라면 403 `FORBIDDEN`입니다(학생의 명단 조회, 조교의 설정 저장·구성원 변경, 관리자의 대시보드·AI 대화 목록).
- '모든 분반을 보는 관리자'는 `ROSTER_MANAGE` 전체 범위로 판정합니다. 분반 하나·명단 조회에서 구성원이 아닌 관리자가 통과하는 기준입니다(구현에서 정함(11/6)).
- **대상 계정 규칙**(구성원으로 넣거나 과목 책임 교사·담당 교사로 정할 계정, 아래에서 '대상 계정 규칙'으로 가리킴)
  - `WITHDRAWN` 계정은 없는 계정처럼 404입니다. `LOCKED` 계정은 넣을 수 있습니다(잠금은 일시적).
  - 대상 계정의 학교가 호출자가 볼 수 있는 범위(교사는 본인 학교, 플랫폼 관리자는 전체) 밖이면 404입니다(ID로 존재를 알 수 없게, SEC-08). 범위 안인데 경로·과목의 학교와 다르면 409 `SCHOOL_MISMATCH`입니다(지금은 플랫폼 관리자만 해당).
  - 계정 유형이 역할과 맞지 않으면 409 `MEMBER_ROLE_NOT_ALLOWED`입니다. 조교·담당 교사·과목 책임 교사는 `TEACHER` 계정, 수강생은 `STUDENT` 계정만 됩니다.
  - 검사 순서는 없음·탈퇴·볼 수 없음(404) → 계정 유형(409 `MEMBER_ROLE_NOT_ALLOWED`) → 학교(409 `SCHOOL_MISMATCH`)입니다. 그래서 관리자 계정을 대상으로 보내면 관리자 호출자에게는 `MEMBER_ROLE_NOT_ALLOWED`, 교사 호출자에게는 404입니다(구현에서 정함(11/6)).
  - 대상 계정은 identity `Accounts.lockForAssignment`로 행을 잠그고 읽습니다(아래 '잠금'). 호출자의 계정 유형·학교는 `LoginUser.accountType`·`schoolId`로 읽습니다.
- **관리자 대행:** 과목·분반 개설이 대행인지는 권한 범위가 아니라 호출자 `accountType`이 `TEACHER`인지로 판정합니다(아래 과목·분반 개설의 '교사 계정이 부르면'을 따름). 대행인데 `teacherId`가 없으면 400 `VALIDATION_FAILED`(`fieldErrors[0].field = "teacherId"`)입니다.
- **잠금**(SEC-04, 구현에서 정함(11/6))
  - 모든 배정(과목 책임 교사·담당 교사·구성원 추가·교체)은 대상 계정 행을 `SELECT … FOR UPDATE`로 잠근 뒤 상태를 읽습니다. 같은 계정의 탈퇴(행 잠금 뒤 담당 분반 확인)와 차례로 처리해, 탈퇴 처리 중인 교사가 담당 교사·조교가 되지 않게 하기 위해서입니다.
  - 구성원 변경(추가·탈퇴·일괄 배정·이동, `enrollStudents`)은 과목 행을 잠급니다. 한 학생이 같은 과목의 두 분반에 동시에 들어가거나 일괄 배정이 기본 키 중복을 내지 않게 하기 위해서입니다.
  - 담당 교사 교체는 과목 행을 잠근 뒤 분반 행을 잠급니다. 이전 담당 교사가 보낸 구성원 변경(과목 행 잠금)이 교체한 행을 덮어쓰거나 교체 뒤에 반영되지 않게 하기 위해서입니다(server 8f780fe).
  - 구성원 변경(추가·탈퇴·일괄 배정·이동)은 과목 행을 잠근 뒤 호출자의 `ROSTER_MANAGE`를 다시 판정합니다. 잠금을 기다리는 사이 커밋된 교체로 권한을 잃었으면 404·403이고 아무것도 바꾸지 않습니다(server 8f780fe, 예: 교체가 커밋되기 전에 이전 담당 교사가 보낸 조교 해제는 404).
  - 잠금 순서는 대상 계정 → 과목 → 분반입니다(교착 방지).
- 탈퇴·이동·교체는 커밋하는 순간부터 REST 권한이 사라집니다. 이미 열린 STOMP 연결은 README 'server가 강제하는 규칙'의 '분반에서 빠짐'대로, collab 연결은 분반 운영(교사·조교)의 것만 workspace가 아래 이벤트를 받아 닫습니다. 학생의 collab 연결은 본인 문서라 남기고, 탈퇴는 세션 해제로 닫힙니다(→ [workspace.md](workspace.md)).
- 다른 영역은 아래 서비스로 범위를 판정하고 다시 구현하지 않습니다(이름은 제안).

| 서비스(내부) | 하는 일 | 쓰는 영역 |
| --- | --- | --- |
| `SectionAccess.require(user, sectionId, 범위)` | 위 판정, 404·403 규칙 포함 | 모든 영역 |
| `schoolInfo(schoolId)` | 학교 `name`·`schoolLevel`과 학교급의 학년 범위 `grades`(초등·기타 1~6, 중·고 1~3, 구현에서 정함(11/7)), 없으면 `null` | identity(ADM-02 학교 존재 확인, ADM-03 학년 범위) |
| `sectionInfo(sectionId)` | `schoolId`·`subjectId`·`subjectOwnerId`(`subject.created_by`)·`schoolYear`·`teacherUserId`(현재 담당 교사)·`archivedAt` | lesson(자료 과목, 과목 책임 교사), community(원 분반 학교·담당 교사), identity(일괄 생성 분반의 학교·학년도, 교사 탈퇴의 마감 여부) |
| `sectionIdsOf(userId, roles)` | 그 사용자가 현재 구성원이고 역할이 `roles`인 분반 ID(마감 분반 포함) | workspace(문서의 분반 운영, 잠금을 볼 분반), community(`TEACHER` 공개 범위), identity(교사 탈퇴 409, `manageable`), lesson(자료 과목의 분반 운영, 그 자료를 수업에서 본 분반 학생) |
| `openSectionIdsOf(userId, role)` | 그 사용자가 현재 구성원이고 역할이 `role`인 마감되지 않은 분반 ID(`/api/me/sections`와 같은 기준, 구현에서 정함(11/14)) | learning(학생 홈 `GET /api/me/assignments`) |
| `sectionIdsOfSchool(schoolId)` | 학교의 분반 ID | community(`SCHOOL` 공개 범위) |
| `wasStudent(sectionId, userId)` | 그 분반에 학생으로 속했던 적이 있는지(`left_at` 무관) | learning(활동 응답 조회), monitoring(학생 상세) |
| `currentStudentIds(sectionId)` | 현재 수강 학생 ID | lesson(AUTH-04 일괄 해제), monitoring, identity(`manageable`) |
| `settings(sectionId)` | 기본값을 채운 분반 설정 | monitoring(신호 임계값) |
| `enrollStudents(sectionId, userIds, actorId)` | 학생 수강 배정과 사용자별 결과(`ADDED`·`ALREADY_MEMBER`·`IN_OTHER_SECTION`). 넣은 학생마다 `MEMBER_ADDED`(`detail {role}`, `bulkJobId` 없음). 부르는 쪽 트랜잭션 안에서만 돌고, 과목 행을 잠그되 권한·대상 계정은 검사하지 않습니다. identity가 그 뒤 분반 권한을 다시 판정합니다(구현에서 정함(11/7)) | identity(ADM-03 반영) |
| `isTeacherOfStudent(teacherId, studentId)` | 교사가 담당 교사인 분반에 그 학생이 현재 있는지 | identity(ADM-05 범위) |
| `SectionMembershipChanged(sectionId, userId, role, change)` | 커밋 뒤 이벤트, `change` = `ADDED`·`REMOVED` | monitoring, workspace, shared STOMP 설정(README '분반에서 빠짐') |

workspace의 '문서의 분반 운영'은 새 함수를 두지 않고, 두 사람의 `sectionIdsOf`가 겹치는 분반 중 learning `assignmentsOf`에 문서의 문제 버전(기본 과제 또는 진로 대상)이 있는 분반이 있는지로 봅니다(SEC-08).

### POST `/api/schools` · 학교 등록

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `CreateSchoolRequest` → 201 `SchoolResponse` |
| 오류 | 409 `SCHOOL_CODE_DUPLICATE` |
| 규칙 | 이름·코드는 앞뒤 공백을 지우고, 빈 코드는 `null`로 저장합니다. 고유한 것은 학교 코드뿐이고 같은 이름의 학교는 허용합니다(실제로 있음). 감사 로그 대상이 아닙니다. |
| 수용 기준 | ADM-01 '등록한 학교에 교사 계정 발급 가능': 응답의 `id`로 identity.md의 교사 계정 발급이 성공합니다. |

### GET `/api/schools` · 학교 목록

| 항목 | 내용 |
| --- | --- |
| 요청 | `?q=&page=0&size=20`. `q`는 이름 부분 일치(최대 50자, 없으면 전체) |
| 응답 | 200 `PageResponse<SchoolResponse>`, 이름순 |
| 규칙 | `q`는 파라미터 바인딩하고 `%`·`_`를 이스케이프합니다(SEC-03). |
| 쓰는 화면 | 관리자 '학교·교사 계정'(교사 발급 때 학교 고르기, 담당 교사를 바꿀 분반 찾기) |

### POST `/api/schools/{schoolId}/subjects` · 과목 개설

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `CreateSubjectRequest`(필드 추가) → 201 `SubjectResponse`(`sections`는 빈 목록) |
| 오류 | 409 `SUBJECT_DUPLICATE`, 대행이면 409 `MEMBER_ROLE_NOT_ALLOWED`·`SCHOOL_MISMATCH` |
| 범위 | 교사는 본인 학교(`LoginUser.schoolId`)만 되고, 다른 학교는 404입니다. |
| 과목 책임 교사 | 교사 계정이 부르면 본인입니다. `teacherId`는 비우거나 본인 ID여야 하며, 다르면 403입니다. 교사 계정이 아닌 호출자(학교 대행)는 `teacherId`가 필수(없으면 400 `VALIDATION_FAILED`)이고 대상 계정 규칙을 따릅니다(학교는 경로의 학교와 비교). `subject.created_by` = 과목 책임 교사입니다. |
| 중복 | 이름 앞뒤 공백을 지운 뒤 DB의 `UNIQUE NULLS NOT DISTINCT (school_id, school_year, term, name)`로 판정합니다. 학기가 `null`인 과목끼리도 중복입니다. 고유 제약 위반을 잡아 409로 답하므로 동시에 두 번 보내도 1개만 생깁니다. |
| 수용 기준 | ADM-06 '같은 학년도·학기·이름 중복 거부': 같은 요청 두 번째가 409(`term: null`로 두 번 보내도 409). |

### GET `/api/schools/{schoolId}/subjects` · 과목과 분반

| 항목 | 내용 |
| --- | --- |
| 요청 | `?schoolYear=2026`(필수, 없거나 형식이 틀리면 400 `INVALID_REQUEST`, 2000~2100 밖이면 400 `VALIDATION_FAILED`). 교사는 본인 학교만 되고, 다른 학교는 404입니다. |
| 응답 | 200 `ListResponse<SubjectResponse>`. 과목마다 `sections`(`SectionSummaryResponse`, 이름순). 정렬은 학기(`null`은 0으로 보아 맨 앞), 이름, `id` |
| 규칙 | 같은 학교 교사는 다른 교사의 과목·분반 이름과 담당 교사 ID까지만 봅니다. 명단·설정은 보지 않습니다. 학생은 403입니다. |
| 쓰는 화면 | 교사 '과목·분반 개설'(기존 과목을 골라 자기 분반 추가, ADM-06), 관리자 담당 교사 교체(ADM-08). 담당 교사 이름은 identity.md의 교사 후보 목록과 `teacherUserId`로 맞춰 보여 줍니다. |

### POST `/api/subjects/{subjectId}/sections` · 분반 개설

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `CreateSectionRequest`(필드 추가) → 201 `SectionResponse`(운영용) |
| 오류 | 409 `SECTION_NAME_DUPLICATE`(`UNIQUE (subject_id, name)`), 대행이면 409 `MEMBER_ROLE_NOT_ALLOWED`·`SCHOOL_MISMATCH` |
| 범위 | 과목이 호출자의 학교가 아니면 404입니다. |
| 담당 교사 | 교사 계정이 부르면 본인입니다(`teacherId`는 비우거나 본인 ID, 다르면 403). 교사 계정이 아닌 호출자는 `teacherId`가 필수(없으면 400 `VALIDATION_FAILED`)이고 대상 계정 규칙을 따릅니다(학교는 과목의 학교와 비교). |
| 규칙 | 한 트랜잭션에서 `section` 행과 담당 교사의 `section_member`(`TEACHER`) 행을 만듭니다. 다른 교사가 연 과목에도 열 수 있고, 과목 책임 교사는 바뀌지 않습니다. `settings`는 아래 기본값으로 저장합니다. 담당 교사 구성원 행에는 감사·이벤트를 남기지 않습니다(구현에서 정함(11/6)). |
| 수용 기준 | ADM-07 '분반당 담당 교사 1명 유지'의 시작점입니다. 담당 교사는 이 요청과 교체로만 생기고, 구성원 추가로는 넣을 수 없습니다. |

### GET `/api/me/sections` · 내 분반

| 항목 | 내용 |
| --- | --- |
| 응답 | 200 `ListResponse<SectionResponse>`. 호출자가 현재 구성원이고 마감되지 않은(`archived_at IS NULL`) 분반만. 정렬은 학년도↓, 학기↓(`null`은 0으로 보아 맨 뒤), 과목 이름, 분반 이름, `id` |
| 규칙 | 학생·교사·조교 모두 씁니다. 각 분반을 호출자의 역할에 맞춰 만듭니다(학생에게는 학생용). 관리자는 빈 목록입니다. 탈퇴·이동·교체로 나간 분반은 나오지 않습니다. |
| 쓰는 화면 | 교사 첫 화면: 과목별로 묶고, `myRole`로 '조교' 표시, `studentCount`. '수업 중' 표시는 이 응답이 아니라 `GET /api/sections/{id}/lessons/current`로 알아냅니다. 학생 앱 막대: 분반 머리글(`subjectName` · `name`), 분반이 둘 이상이면 고르기. |

### GET `/api/sections/{sectionId}` · 분반 하나

| 항목 | 내용 |
| --- | --- |
| 응답 | 200 `SectionResponse`(호출자 역할에 맞춘 것) |
| 규칙 | 구성원이 아니면 404입니다(관리자 제외). 분반 화면 진입, 설정 화면, STOMP 재연결 뒤와 `SECTION_SETTINGS_CHANGED`를 받은 뒤 설정을 다시 받을 때 씁니다. |

### PUT `/api/sections/{sectionId}/settings` · 분반 설정 저장

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `UpdateSectionSettingsRequest`(그대로) → 200 `SectionResponse`(운영용) |
| 규칙 | 요청 DTO에 있는 키만 `settings`에 덮어쓰고 JSON의 다른 키는 그대로 둡니다. 나중에 추가하는 설정 필드는 nullable이고 `null`이면 지금 값을 유지합니다(README '하위 호환'). 조교는 403입니다. 커밋 뒤 `SECTION_SETTINGS_CHANGED`를 보냅니다(11/19 구현 - 이벤트 `SectionSettingsChanged`를 lesson 수업 채널이 받아 보냄). 감사 로그 대상이 아닙니다. |
| 수용 기준 | DASH-03·05·06의 임계값과 DASH-04 붙여넣기 차단을 이 값으로 정합니다(판정은 dashboard.md). |

분반 설정 키입니다. JSON에 키가 없으면 기본값으로 읽으므로, 설정을 추가해도 기존 분반의 데이터를 고치지 않습니다.

| 키 | 기본값(제안) | 허용 범위 | 학생에게 | 쓰는 곳 |
| --- | --- | --- | --- | --- |
| `blockPaste` | `false` | — | 보냄 | 편집기 붙여넣기 차단, 차단된 붙여넣기 수 보고(DASH-04) |
| `largeInsertChars` | 200 | 20~5000 | `null` | `LARGE_INSERT` 신호(DASH-03) |
| `frequentSubmitCount` | 5 | 2~50 (3분 창) | `null` | `FREQUENT_SUBMISSION` 신호(DASH-05) |
| `inactiveSeconds` | 300 | 30~3600 | `null` | `INACTIVE` 표시(DASH-06) |

### GET `/api/sections/{sectionId}/members` · 분반 명단

| 항목 | 내용 |
| --- | --- |
| 요청 | `?includeLeft=false`(기본). `true`면 나간 구성원(`leftAt` 있음)도 넣습니다. 값이 틀리면 400 `INVALID_REQUEST` |
| 응답 | 200 `ListResponse<SectionMemberResponse>`. 기본은 현재 구성원만. 정렬은 역할(`TEACHER`, `ASSISTANT`, `STUDENT`), 학년·반·번호(`null`은 맨 뒤), `loginId` |
| 권한 | 분반 운영. 관리자는 `ROSTER_MANAGE` @ 전체로 보고, 실명도 같은 감사 규칙으로 받습니다(구현에서 정함(11/6), identity.md 실명 표). 학생은 403입니다. |
| 규칙 | `realName`은 이 명단에서만 채우고, 채울지와 `IDENTITY_VIEWED` 기록은 identity.md의 실명 조회 규칙을 따릅니다. 학년·반·번호는 과목 학년도의 학적입니다. `accountStatus`·`mustChangePassword`·`lastLoginAt`·`manageable`은 명단에서 identity.md의 계정 조치(ADM-05)를 고를 때 씁니다. `manageable`은 identity `Accounts.manageableIds`로 판정합니다(학생 검색·계정 조치와 같음). |
| 쓰는 화면 | 교사 '학생'(명단, 기본), 대시보드 스냅샷(기본). 떠난 학생의 기록이 남는 화면(제출 목록, 학생 상세, 신호 목록, AI 대화 목록)은 `includeLeft=true`로 받아 `userId`로 이름을 잇습니다(ADM-09) |

### POST `/api/sections/{sectionId}/members` · 조교 지정, 학생 개별 추가

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `AddSectionMemberRequest`(그대로) → 201 `SectionMemberResponse`(`realName`은 `null`) |
| 오류 | 409 `MEMBER_ROLE_NOT_ALLOWED`, 409 `ALREADY_SECTION_MEMBER`, 409 `ALREADY_IN_SUBJECT`(학생, 제안), 409 `SCHOOL_MISMATCH`(대상 계정 규칙) |
| 역할·대상 | `role: TEACHER`는 400 `VALIDATION_FAILED`(`role`)이고, 분반 권한 검사보다 먼저 합니다(분반 존재와 무관한 값이라 정보가 새지 않음, 구현에서 정함(11/6)). 담당 교사는 개설과 교체로만 생깁니다. 대상은 대상 계정 규칙을 따릅니다(`ASSISTANT`는 교사 계정, `STUDENT`는 학생 계정, 분반과 같은 학교). |
| 중복 | 이미 현재 구성원이면 409 `ALREADY_SECTION_MEMBER`(동시 요청의 기본 키 위반도 같은 코드). 학생이 같은 과목의 다른 분반에 현재 있으면 409 `ALREADY_IN_SUBJECT`이고 분반 이동으로 안내합니다(제안). |
| 다시 넣기 | 나갔던 사람(`left_at` 있음)은 같은 행을 되살립니다(`left_at = null`, `role` 갱신, `joined_at` = 지금). |
| 기록 | `MEMBER_ADDED`(`section_id`, `target_user_id`, `detail {role}`), 커밋 뒤 `SectionMembershipChanged(ADDED)` |
| 대상 고르기 | identity.md의 교사 후보·학생 후보 검색 결과의 `userId` |
| 수용 기준 | ADM-08 '학생 계정은 조교로 지정 불가': 학생 계정을 `ASSISTANT`로 넣으면 409 `MEMBER_ROLE_NOT_ALLOWED`. |

### DELETE `/api/sections/{sectionId}/members/{userId}` · 조교 해제, 수강 탈퇴

| 항목 | 내용 |
| --- | --- |
| 응답 | 204 |
| 오류 | 409 `TEACHER_NOT_REMOVABLE`(담당 교사는 교체로만 바꿈) |
| 규칙 | 행을 지우지 않고 `left_at`을 지금으로 채웁니다. 이미 나간 구성원이면 그대로 204(재시도 안전), 구성원이었던 적이 없으면 404입니다. 학생의 제출·코드·게시글은 그대로 원래 분반에 남고, 학생은 바로 이 분반의 모든 경로에서 404를 받습니다. |
| 기록 | `MEMBER_REMOVED`(`detail {role}`), 커밋 뒤 `SectionMembershipChanged(REMOVED)` |

### POST `/api/sections/{sectionId}/enroll-class` · 학년·반 일괄 배정

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `EnrollClassRequest` → 200 `EnrollClassResponse` |
| 대상 | `academic_record`(학교 = 과목 학교, 학년도 = 과목 학년도, `grade`, `class_no`)가 있는 학생 계정 중 `WITHDRAWN`이 아닌 계정 |
| 규칙 | 한 트랜잭션에서 동기로 처리합니다. 현재 구성원은 `alreadyMemberCount`로 세고, 같은 과목 다른 분반의 현재 학생은 넣지 않고 `inOtherSection`에 담습니다. 나머지는 넣고, 나갔던 행은 되살립니다. 같은 요청을 다시 보내도 중복이 생기지 않습니다. 학적이 없으면 `addedCount: 0`이고 오류가 아닙니다. |
| 기록 | 넣은 학생마다 `MEMBER_ADDED`(`detail {role, grade, classNo}`)와 이벤트 |
| 수용 기준 | ADM-09 '일괄 배정 결과가 학적과 일치': 이 요청 뒤 명단의 학생 집합이 그 학년·반 학적의 학생 집합과 같습니다(탈퇴 계정과 `inOtherSection`에 나온 학생만 빠짐). |

### POST `/api/sections/{sectionId}/members/{userId}/move` · 분반 이동

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `MoveSectionMemberRequest` → 200 `SectionMemberResponse`(옮겨 간 분반의 구성원, `realName`은 `null`) |
| 오류 | 409 `MEMBER_ROLE_NOT_ALLOWED`(학생 구성원이 아님), 409 `DIFFERENT_SUBJECT`, 409 `ALREADY_SECTION_MEMBER`(옮길 분반에 이미 있음, `toSectionId`가 원래 분반인 경우 포함). 원래 분반의 현재 구성원이 아니면 404. 옮길 학생에도 대상 계정 규칙을 적용해 탈퇴 계정은 404입니다(server 28abcd8). 검사 순서는 두 분반 권한(404·403) → 원래 분반의 현재 구성원 아님(404) → 대상 계정 규칙(404·409) → 과목 행 잠금과 권한 재판정 → `DIFFERENT_SUBJECT` → `ALREADY_SECTION_MEMBER`입니다(server 4f7775e). 둘 다 구현에서 정함(11/6) |
| 권한 | 원래 분반과 옮길 분반 모두 `ROSTER_MANAGE`가 필요합니다. 옮길 분반을 볼 수 없으면 404, 보지만 담당 교사가 아니면 403입니다. |
| 규칙 | 같은 과목의 분반으로만 옮깁니다(제안대로 구현, 결정됨(11/29)). 한 트랜잭션에서 원래 행의 `left_at`을 채우고 옮길 분반에 `STUDENT` 행을 넣거나 되살립니다. |
| 기록 이어 받기(11/29) | `carryOverRecords = true`면 같은 트랜잭션에서 assignment `ProgressCarryOver.carryOver`가 원래 분반 과제의 MAIN 진행 행(처음 연 시각·통과 시각·시도 수)을 새 분반의 같은 문제 버전 과제에 복사합니다(11/29 사용자 결정 - 분반 옮기기 창의 '같은 문제 기록 이어 받기' 체크 상자, 기본 꺼짐, server `a74bd64`, web `c568285`). 새 분반 과제에 이미 기록이 있으면 덮지 않고, 원래 분반의 진행·제출·활동 응답은 그대로입니다. 예측·조사 응답, 코드 문서, 제출 목록, 진로 행은 옮기지 않습니다(진로는 새 분반 규칙으로 30초 주기 작업이 다시 판정). 진행 갱신은 이어 받은 통과 시각을 지우지 않고 시도 수는 큰 쪽을 씁니다(server `3ce72ab`). 끄면(기본) 새 분반에서 0부터입니다 |
| 기록 | `MEMBER_REMOVED`(`detail {movedToSectionId}`), `MEMBER_ADDED`(`detail {movedFromSectionId}`, 이어 받았으면 `carryOverRecords: true`도), 이벤트 둘. `detail`에 `role`은 넣지 않습니다 |
| 수용 기준 | ADM-09 '기존 제출 기록은 원래 분반에'와 '이동 후 두 분반 대시보드에 각각 올바르게': 원래 분반은 명단·실시간 대시보드에서 학생이 빠지고, 과제별 제출 목록에는 기존 제출이 남습니다(이름은 `includeLeft=true` 명단으로 표시). 옮겨 간 분반은 명단·대시보드에 학생이 나타나고, 진행률은 그 분반 과제의 제출로만 셉니다(기록 이어 받기를 켜면 같은 문제 버전 과제의 MAIN 진행도, 11/29). 제출은 `submission.assignment_id`(분반별 과제)로 원래 분반에 묶여 있으므로 데이터를 옮기지 않습니다. |

### POST `/api/sections/{sectionId}/replace-teacher` · 담당 교사 교체

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `ReplaceSectionTeacherRequest` → 200 `SectionResponse`(운영용, `myRole: null`) |
| 오류 | 409 `MEMBER_ROLE_NOT_ALLOWED`(교사 계정이 아님), 409 `SCHOOL_MISMATCH`(대상 계정 규칙) |
| 순서 | ① 새 교사 계정 행을 잠그고 대상 계정 규칙을 검사합니다. ② 과목 행을 잠근 뒤 `section` 행을 `SELECT … FOR UPDATE`로 잠가 같은 분반의 교체를 차례로 처리합니다. 과목 행 잠금은 이전 담당 교사의 구성원 변경과 차례로 처리하기 위해서입니다(위 '잠금', server 8f780fe). ①을 먼저 하는 것은 잠금 순서(대상 계정 → 과목 → 분반)를 지켜, 분반 행 잠금과 구성원 INSERT의 FK 잠금이 엇갈려 교착이 나지 않게 하기 위해서입니다(구현에서 정함(11/6)). ③ 새 교사가 이미 담당 교사면 아무것도 바꾸지 않고 200입니다(재시도 안전). ④ 현재 담당 교사 행의 `left_at`을 채우고 flush한 뒤, 새 교사 행을 만듭니다(조교였으면 `role`만 `TEACHER`로 바꾸고 `joined_at`은 그대로, 나갔던 행이면 되살리고 `joined_at` = 지금). ⑤ 현재 담당 교사가 없어도(계정 탈퇴 등) 새 교사만 넣습니다. 부분 고유 인덱스 `section_member_one_teacher`가 마지막 방어선입니다. |
| 바꾸지 않는 것 | 과목 책임 교사(`subject.created_by`), 이전 교사가 만든 문제·과제·규칙. 진행 중인 차시는 그대로 이어지고 새 교사가 끝낼 수 있습니다. |
| 기록 | `TEACHER_REPLACED` 1행(`section_id`, `target_user_id` = 새 교사, `detail {previousTeacherId}`)만 남기고 `MEMBER_ADDED`·`MEMBER_REMOVED`는 남기지 않습니다. 이벤트 `REMOVED`(이전)·`ADDED`(새) |
| 수용 기준 | ADM-08 '교체 후 이전 담당 교사의 분반 권한 해제': 이전 교사의 `GET /api/sections/{id}`·명단·설정 저장이 404이고 `/api/me/sections`에서 빠집니다. ADM-07 '분반당 담당 교사 1명 유지': 교체를 동시에 두 번 보내도 현재 `TEACHER` 행이 1개입니다. |

## 실시간 메시지

| 방향 | 대상 | type | 필드 | 요구사항 |
| --- | --- | --- | --- | --- |
| server → 분반 구성원 | `/topic/sections/{sectionId}/lesson`(수업 채널, → [lesson.md](lesson.md)) | `SECTION_SETTINGS_CHANGED` | `sectionId` | ADM-07, DASH-04 |

- 11/19에 만들었습니다(형식은 `contracts/stomp/lessons.schema.json`). 학생 web 은 대표 탭이 받아 분반을 다시 받고 보조 탭에 전합니다(DASH-04 붙여넣기 막기).
- 값을 싣지 않는 알림입니다. 받으면 `GET /api/sections/{sectionId}`로 현재 설정을 다시 받으므로, 알림 순서가 바뀌거나 겹쳐도 결과가 맞습니다. 신호 임계값은 어떤 메시지에도 싣지 않습니다.

## 새로 만들거나 바꿀 DTO

바꾸지 않는 것: `CreateSchoolRequest`, `SchoolResponse`, `AddSectionMemberRequest`, `UpdateSectionSettingsRequest`.

**`SectionResponse`** (바꿈. web이 아직 쓰지 않아 `settings` 타입도 바꿈. `from`을 `forOperator`·`forStudent`로 나눔)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `settings` | `SectionSettingsResponse` | `Map`에서 바꿈 |
| `subjectName` | String | |
| `schoolYear` | Short | 과목 학년도 |
| `term` | Short? | 학기, 구분 없으면 `null` |
| `myRole` | `SectionRole`? | 호출자의 역할. 구성원이 아닌 관리자는 `null` |
| `studentCount` | Int? | 현재 수강 학생 수. 학생에게 `null` |

`activeLessonId`(진행 중인 차시)는 싣지 않습니다. 구현하지 않았고, 학생·교사는 `GET /api/sections/{sectionId}/lessons/current`와 수업 채널 `/topic/sections/{sectionId}/lesson`([lesson.md](lesson.md))으로 진행 중인 차시를 압니다.

담당 교사 정보(실명·ID)는 싣지 않습니다. 학생 화면의 '선생님' 표시는 제안대로 구현(11/6), 결정됨(11/29)입니다(server `SectionResponse.forStudent` 주석에는 '결정 대기'가 남아 있음).

**`SectionSettingsResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `blockPaste` | Boolean | 모든 구성원 |
| `largeInsertChars` | Int? | 학생에게 `null` |
| `frequentSubmitCount` | Int? | 학생에게 `null` |
| `inactiveSeconds` | Int? | 학생에게 `null` |

학생에게 값을 보내는 키는 허용 목록(`blockPaste`)으로 정합니다. 새 설정은 기본으로 학생에게 `null`입니다.

**`SectionMemberResponse`** (필드 추가)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `loginId` | String | |
| `accountStatus` | `AccountStatus` | |
| `mustChangePassword` | Boolean | 임시 비밀번호를 아직 바꾸지 않음 |
| `realName` | String? | 명단 조회에서만, identity.md 실명 조회 규칙에 따라 채움 |
| `grade`, `classNo`, `studentNo` | Short? | 과목 학년도 학적. 교사·조교와 학적이 없는 학생은 `null` |
| `lastLoginAt` | Instant? | 마지막 로그인(구현에서 정함(11/6)) |
| `manageable` | Boolean | 호출자가 이 계정에 계정 조치(ADM-05)를 할 수 있는지(구현에서 정함(11/6)) |

- `lastLoginAt`·`manageable`은 교사 명단 화면이 11/5 `AccountResponse`로 하던 계정 조치를 이 API로 하려고 더했습니다.

별명(`nickname`)은 싣지 않습니다. 실명과 한 응답에 두면 익명 글 작성자를 감사 없이 이을 수 있기 때문입니다(→ [community.md](community.md) '작성자 표시').

**`SubjectResponse`** (필드 추가)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `sections` | `List<SectionSummaryResponse>` | 이름순. 만들기 응답은 빈 목록 |

**`SectionSummaryResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | Long | |
| `name` | String | |
| `teacherUserId` | Long? | 현재 담당 교사, 없으면 `null` |
| `archivedAt` | Instant? | |

**`CreateSubjectRequest`, `CreateSectionRequest`** (필드 추가)

| 필드 | 타입 | 검증 | 설명 |
| --- | --- | --- | --- |
| `teacherId` | Long? | `@Positive` | 과목 책임 교사·담당 교사. 교사 계정이 아닌 호출자(대행)는 필수, 교사 계정은 비우거나 본인 ID |

**`ReplaceSectionTeacherRequest`** (새)

| 필드 | 타입 | 검증 |
| --- | --- | --- |
| `teacherId` | Long | `@Positive` |

**`EnrollClassRequest`** (새)

| 필드 | 타입 | 검증 |
| --- | --- | --- |
| `grade` | Short | 1~6 (`academic_record` CHECK와 같음) |
| `classNo` | Short | 1~99 |

**`EnrollClassResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `addedCount` | Int | 새로 넣거나 되살린 학생 수 |
| `alreadyMemberCount` | Int | 이미 현재 구성원 |
| `inOtherSection` | List | 같은 과목 다른 분반에 있어 넣지 않은 학생 |
| `inOtherSection[].userId` | Long | |
| `inOtherSection[].loginId` | String | |
| `inOtherSection[].studentNo` | Short? | 번호 |
| `inOtherSection[].sectionId` | Long | 지금 있는 분반 |
| `inOtherSection[].sectionName` | String | |

**`MoveSectionMemberRequest`** (새)

| 필드 | 타입 | 검증 |
| --- | --- | --- |
| `toSectionId` | Long | `@Positive` |
| `carryOverRecords` | Boolean? | 선택(11/29 추가, `null`은 `false`) - 새 분반의 같은 문제 버전 과제에 원래 분반의 MAIN 진행을 이어 받음 |

## 오류 코드

| 코드 | 상태 | 문구(해요체) | 언제 |
| --- | --- | --- | --- |
| `SCHOOL_CODE_DUPLICATE` | 409 | 이미 등록된 학교 코드예요. | 학교 코드가 겹칠 때 |
| `SUBJECT_DUPLICATE` | 409 | 같은 학년도·학기에 같은 이름의 과목이 이미 있어요. | 과목 중복(ADM-06) |
| `SECTION_NAME_DUPLICATE` | 409 | 이 과목에 같은 이름의 분반이 이미 있어요. | 분반 이름 중복 |
| `MEMBER_ROLE_NOT_ALLOWED` | 409 | 교사 역할은 교사 계정만, 수강생은 학생 계정만 맡을 수 있어요. | 조교에 학생 계정, 수강생에 교사 계정, 학생이 아닌 구성원 이동, 교사 계정이 아닌 교체·대행 개설 대상 |
| `SCHOOL_MISMATCH` | 409 | 같은 학교의 계정만 지정할 수 있어요. | 호출자 범위 안의 다른 학교 계정을 구성원·담당 교사·과목 책임 교사로 정할 때(지금은 플랫폼 관리자만, 범위 밖이면 404) |
| `ALREADY_SECTION_MEMBER` | 409 | 이미 이 분반에 있는 사용자예요. | 현재 구성원을 다시 넣거나 그 분반으로 옮길 때 |
| `ALREADY_IN_SUBJECT` | 409 | 같은 과목의 다른 분반에서 수강 중이에요. 분반 이동을 이용해 주세요. | 학생 개별 추가(제안 규칙) |
| `TEACHER_NOT_REMOVABLE` | 409 | 담당 교사는 뺄 수 없어요. 관리자에게 담당 교사 교체를 요청해 주세요. | 담당 교사를 DELETE로 뺄 때 |
| `DIFFERENT_SUBJECT` | 409 | 같은 과목의 분반으로만 옮길 수 있어요. | 다른 과목 분반으로 이동할 때 |

## 확장 지점

| 기능 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| 나이스 학교 검색(ADM-01 선택) | `GET /api/schools/neis-search?q=`. server가 나이스 API를 불러 이름·학교 코드를 돌려주고, 등록은 `POST /api/schools` 그대로 | `schoolCode`가 이미 선택 필드이고 고유 |
| 학년도 전환(ADM-04) | identity.md의 `bulk_job`(`SCHOOL_YEAR_TRANSITION`) | 학적이 학년도별 행이고 일괄 배정·명단은 과목 학년도의 학적을 읽으므로 새 학년도 과목에 그대로 맞음. 지난 분반 구성원 행은 남음 |
| 과목 복제(ADM-10) | `POST /api/subjects/{subjectId}/copy`, 범위 '과목 책임 교사'(`subject.created_by`) | `copied_from_subject_id`·`created_by`가 있고, 분반 설정은 JSON을 그대로 복사하면 되며 없는 키는 기본값으로 읽음 |
| 학기 마감(ADM-11) | `POST /api/sections/{sectionId}/close`·`reopen`, `POST /api/subjects/{subjectId}/close`·`reopen`, 보관 목록 `GET /api/me/archived-sections` → `PageResponse<SectionResponse>`(`archivedAt` 내림차순), 오류 `SECTION_ARCHIVED`(409) | `archived_at`과 응답의 `archivedAt`이 이미 있음. `/api/me/sections`는 처음부터 마감 안 된 분반만 주고 쿼리를 더하지 않으므로 기본 동작·응답 모양이 바뀌지 않음. 해마다 늘어나는 보관 목록은 처음부터 페이지. 쓰기 차단은 `SectionAccess` 한 곳에 더하고, 오류 코드 추가는 호환되는 변경. 감사 `SECTION_CLOSED` 등이 이미 있음 |
| 학교 관리자 | README 권한 키 표에 열을 더해 `SUBJECT_OPEN`·`SECTION_TEACHER_REPLACE` 등을 '학교' 범위로 | 엔드포인트가 역할이 아니라 권한 키로 검사하고, 다른 학교 계정의 404·409도 범위로 정하므로(대상 계정 규칙) 경로·응답이 그대로 |
| 교육청 관리자 | 관리자-학교 범위 테이블, `GET /api/schools`에 범위 조건 | 학교 목록이 처음부터 페이지 응답 |
| 과목 책임 교사 교체, 분반 이름 변경, 학교 정보 수정(범위 밖) | 새 동작 경로 추가 | 기존 경로·응답을 바꾸지 않음 |
| 외부 연동(나이스·SSO 명단 동기화) | identity가 계정·학적을 채움 | 일괄 배정은 학적만 읽으므로 학적의 출처가 바뀌어도 그대로 |
| 개인정보 동의·파기 | identity의 실명 조회 규칙 | 명단의 `realName`을 identity 규칙 한 곳에서 채우므로 이 영역은 고치지 않음 |

## 결정과 이유

| 결정 | 이유 |
| --- | --- |
| `SectionResponse` 하나를 내 분반·분반 하나·개설·설정 저장이 함께 씀 | DTO 수를 줄이고, 학생에게 숨길 값은 `forStudent` 한 곳에서 처리 |
| 학생에게 보내는 설정은 허용 목록(`blockPaste`) | 임계값을 알면 학생이 신호를 피할 수 있음(DASH-09). 새 설정이 실수로 새지 않게 기본은 숨김 |
| 구성원은 지우지 않고 `left_at`, 다시 넣으면 같은 행을 되살림 | 이동·탈퇴 뒤에도 원래 분반 기록이 남아야 함(ADM-09). 기본 키가 (분반, 사용자)라 행이 하나뿐이므로 `SectionMember.joinedAt`은 `var`로 바꿈. 이력은 `audit_log` |
| 학년·반 일괄 배정은 동기 200, `bulk_job`을 쓰지 않음 | 한 반 40명 안팎이고 파일이 없음. 다시 보내도 중복이 생기지 않으므로 멱등 키도 필요 없음 |
| 담당 교사 교체는 POST 동작과 분반 행 잠금 | 이전 교사 해제와 새 교사 추가가 한 동작이고, 부분 고유 인덱스와 함께 동시 요청에서도 1명 |
| 다른 학교 계정은 호출자 범위 밖이면 404, 범위 안이면 409 `SCHOOL_MISMATCH` | 볼 수 없는 호출자가 ID로 존재를 알 수 없게 하고(SEC-08), 원래 볼 수 있는 호출자(지금은 플랫폼 관리자)에게는 이유를 알려 줌. 역할이 아니라 범위로 정해 학교 관리자를 들여도 같은 상황의 응답이 바뀌지 않음 |
| 과목은 학교 아래 경로, 학년도 필수 `{items}`. 학교 목록은 페이지 | 학교가 과목의 권한 범위라 관리자 대행도 같은 경로로 처리. 과목은 학교·학년도마다 수가 정해지고, 학교는 제품화하면 계속 늘어남 |
| 진행 중 차시 ID를 분반 응답에 넣음(3주) | 교사 첫 화면이 분반마다 차시 조회를 따로 보내지 않게 |
| 설정 변경 메시지는 값 없는 알림, `version` 없음 | 받으면 REST로 현재 값을 읽으므로 서버 2대에서 순서가 바뀌어도 틀린 값이 남지 않음. 임계값이 메시지로 샐 일도 없음 |
| 명단에 `includeLeft`를 1주부터 둠 | 제출·신호·AI 대화는 떠난 학생 기록을 원래 분반에 남기고 이름은 명단으로 이으므로(ADM-09), 현재 구성원만으로는 이름을 그릴 수 없음. 길이가 정해진 목록이라 `{items}` 그대로 |
| 이 영역에 빈도 제한 없음(SEC-13) | 교사·관리자의 드문 요청이고, 일괄 배정은 반 크기로 상한이 정해짐. 검색어는 50자 |
| 관리자 대행 개설은 `teacherId` 필드 하나로 | README 권한 키 표의 관리자 '전체'를 지키면서, 과목 책임 교사·담당 교사가 늘 교사 계정이 되게 함 |
