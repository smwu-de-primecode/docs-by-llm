# 인증·계정 API

2026-11-02 작성 · 공통 규칙(경로, 상태 코드, 오류, 목록, 권한 표기, 하위 호환)은 [README](README.md)를 따릅니다.

| 항목 | 내용 |
| --- | --- |
| 요구사항 | AUTH-01~03·06~08, ADM-02·03·05 (함께 지키는 보안: SEC-02·09·11·13·14) |
| server 패키지 | `identity`(실명은 `identity.pii`에서만 읽음), `audit` |
| 관련 테이블 | `app_user`, `pii.user_identity`, `pii.consent_record`(읽기), `academic_record`, `bulk_job`, `login_history`, `audit_log` |
| Redis | `session:user:{userId}`(그 계정의 세션 ID 집합), `login:fail:{loginId}`(연속 로그인 실패 수), `login:code:{userId}`(일회용 로그인 코드) |
| 파일 저장소 | 일괄 생성 업로드를 정리한 CSV(버킷 `primecode-bulk-jobs`, 키 `학교 ID/UUID.csv`. 반영·취소 뒤 삭제, 늦어도 1일 뒤 수명 규칙으로 삭제. 수명 규칙은 결정됨(11/29) - infra `s3-lifecycle.sh`가 SeaweedFS filer TTL 1일로 겁니다) |
| 주차 | 1주 (차시 종료 때 세션 일괄 해제는 3주, → [lesson.md](lesson.md)) |

## 개요

- 로그인은 세션 쿠키 방식이고 `/api/auth/**`는 구현되어 동결입니다(README '이미 구현된 API'). 11/4에 기존 경로에 동시 세션 경고(AUTH-02)와 로그인 실패 잠금(AUTH-07)을 더하고, 교사가 발급하는 일회용 로그인 코드(AUTH-08)는 새 경로 `login-code`로 두었습니다. 기존 응답에는 필드 하나와 오류 코드만 추가한 호환 변경입니다.
- 계정은 두 경로로 생깁니다. 플랫폼 관리자가 교사 계정을 발급하고(ADM-02), 교사가 CSV·엑셀로 학생 계정을 일괄 생성합니다(ADM-03: 업로드 → 미리보기 → 반영 → 안내문 인쇄). 임시 비밀번호는 응답으로 한 번만 주고 어디에도 평문으로 남기지 않습니다.
- 만든 계정은 `/api/users/{userId}/...` 조치로 관리합니다(임시 비밀번호, 세션 해제, 잠금·해제, 탈퇴. ADM-05). 조치마다 `audit_log`에 남깁니다.
- 실명을 누가 언제 받고 언제 감사 로그를 남기는지 이 문서가 정하고, 다른 영역(분반 명단, 게시판 작성자 표시·익명 확인)이 따릅니다.
- 계정 목록(교사 목록, 학교 학생 검색)도 여기서 정합니다. 조교 지정·수강 배정 화면은 이 목록에서 고른 `userId`를 [organization.md](organization.md)의 배정 API로 보냅니다.

**범위**(README 범위에 더함)

| 범위 | 뜻 |
| --- | --- |
| 관리 학생 | `app_user.created_by`가 호출자인 학생, 또는 호출자가 담당 교사(`TEACHER`, `left_at IS NULL`)인 분반의 현재 수강 학생 |
| 본인(작업 요청자) | `bulk_job.requested_by`가 호출자 |

## 엔드포인트 요약

권한 칸의 범위는 교사 기준입니다. 플랫폼 관리자는 README 권한 키 표대로 같은 키를 '전체' 범위로 가집니다.

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/auth/csrf` | CSRF 쿠키 발급 | 누구나 | SEC-02 | 구현됨 |
| POST | `/api/auth/login` | 로그인 | 누구나(CSRF 토큰 필요) | AUTH-01·02·03·07, SEC-09 | 구현됨 |
| POST | `/api/auth/logout` | 로그아웃 | 본인 | AUTH-01·02 | 구현됨 |
| GET | `/api/auth/me` | 내 계정 | 본인 | AUTH-01·06 | 구현됨 |
| POST | `/api/auth/password` | 비밀번호 변경 | 본인 | AUTH-06 | 구현됨 |
| POST | `/api/auth/login-code` | 일회용 코드로 로그인 | 누구나(CSRF 토큰 필요) | AUTH-08 | 구현됨 |
| POST | `/api/schools/{schoolId}/teachers` | 교사 계정 발급(1~50명) | `TEACHER_ACCOUNT_MANAGE` @ 전체 | ADM-02 | 구현됨 |
| GET | `/api/schools/{schoolId}/teachers` | 교사 목록(계정 관리, 조교 후보) | `ACCOUNT_LOOKUP` @ 학교(관리 정보는 `TEACHER_ACCOUNT_MANAGE` 호출자에게만) | ADM-02·05·08 | 구현됨 |
| GET | `/api/schools/{schoolId}/students` | 학생 계정 검색(계정 관리, 수강 배정 후보) | `ACCOUNT_LOOKUP` @ 학교 | ADM-05·09 | 구현됨 |
| POST | `/api/users/{userId}/reset-password` | 임시 비밀번호 발급 | `ACCOUNT_STATUS_MANAGE` @ 관리 학생, 교사 계정은 `TEACHER_ACCOUNT_MANAGE` @ 전체 | ADM-05, AUTH-06 | 구현됨 |
| POST | `/api/users/{userId}/login-code` | 일회용 로그인 코드 발급 | 위와 같음 | AUTH-08, ADM-05 | 구현됨 |
| POST | `/api/users/{userId}/release-session` | 그 계정의 세션 모두 해제 | 위와 같음 | ADM-05, AUTH-02 | 구현됨 |
| POST | `/api/users/{userId}/lock` | 계정 잠금 | 위와 같음 | ADM-05 | 구현됨 |
| POST | `/api/users/{userId}/unlock` | 잠금 해제(로그인 실패 잠금 포함) | 위와 같음 | ADM-05, AUTH-07 | 구현됨 |
| POST | `/api/users/{userId}/withdraw` | 탈퇴 처리 | `ACCOUNT_WITHDRAW` @ 전체 | ADM-05 | 구현됨 |
| POST | `/api/schools/{schoolId}/bulk-jobs` | 학생 명단 업로드와 미리보기 | `STUDENT_ACCOUNT_CREATE` @ 학교 | ADM-03, SEC-11 | 구현됨 |
| GET | `/api/schools/{schoolId}/bulk-jobs` | 일괄 작업 기록 | `STUDENT_ACCOUNT_CREATE` @ 학교(교사는 본인 작업만) | ADM-03 | 구현됨 |
| GET | `/api/bulk-jobs/{jobId}` | 작업 상세 | `STUDENT_ACCOUNT_CREATE` @ 본인(작업 요청자) | ADM-03 | 구현됨 |
| POST | `/api/bulk-jobs/{jobId}/apply` | 반영과 초기 비밀번호 | `STUDENT_ACCOUNT_CREATE` @ 본인(작업 요청자) | ADM-03 | 구현됨 |
| POST | `/api/bulk-jobs/{jobId}/cancel` | 미리보기 취소 | `STUDENT_ACCOUNT_CREATE` @ 본인(작업 요청자) | ADM-03 | 구현됨 |
| POST | `/api/bulk-jobs/{jobId}/reissue-passwords` | 안내문 다시 만들기(비밀번호 새로 발급) | `STUDENT_ACCOUNT_CREATE` @ 본인(작업 요청자) | ADM-03·05 | 구현됨 |

로그인·로그아웃·비밀번호 변경에 AUTH-02·07 동작을 11/4에 더했습니다(경로·요청 그대로, `UserResponse`에 `otherSessionCount` 하나 추가). 본인 화면의 실명 표시(NFR-06)로 `UserResponse`에 `realName`을 더했습니다(필드 추가). 일괄 생성(ADM-03) 여섯 경로는 11/7에 구현했습니다.

## 엔드포인트 상세

### 이 영역의 공통 규칙

#### 관리 범위와 거부

| 대상 계정 | 조치 | 권한 키 | 교사의 범위 | 플랫폼 관리자 |
| --- | --- | --- | --- | --- |
| 학생 | 임시 비밀번호, 일회용 로그인 코드, 세션 해제, 잠금·해제 | `ACCOUNT_STATUS_MANAGE` | 관리 학생(위 '범위') | 전체 |
| 교사 | 위와 같은 조치 | `TEACHER_ACCOUNT_MANAGE` | 없음 | 전체 |
| 학생·교사 | 탈퇴 | `ACCOUNT_WITHDRAW` | 없음 | 전체 |
| 플랫폼 관리자, 본인 | 모든 조치 | — | 403(관리자 계정은 볼 수 없어 404) | 403 |

- 조교는 계정 조치를 할 수 없습니다(명세 '역할과 권한').
- 거부는 README '오류'를 따릅니다. 교사가 볼 수 있는 계정은 같은 학교 학생·교사(탈퇴 포함)와 본인이고, 관리자는 모두 봅니다(구현에서 정함(11/5)). 그래서 탈퇴한 관리 학생에 대한 조치는 404가 아니라 409 `ACCOUNT_WITHDRAWN`입니다(세션 해제는 204).
  - ID로 대상을 고르는 경로(`/api/users/{userId}/**`, `/api/bulk-jobs/{jobId}/**`): 볼 수 없으면 404 `RESOURCE_NOT_FOUND`(학생 호출자, 다른 학교 계정, 남의 일괄 작업), 볼 수 있지만 범위 밖이면 403 `FORBIDDEN`(관리 학생이 아닌 학생, 교사 계정, 조교).
  - 학교 아래 목록·만들기(`/api/schools/{schoolId}/...`): 다른 학교면 404, 같은 학교인데 권한 키가 없으면(학생) 403.
- '담당 교사인 분반의 학생' 판정은 계정 하나면 organization `isTeacherOfStudent(teacherId, studentId)`, 목록의 `manageable`은 `Accounts.manageableIds`가 `sectionIdsOf(호출자, [TEACHER])` 분반마다 `currentStudentIds(sectionId)`를 한 번씩 읽어 판정합니다(학생 검색과 분반 명단이 같이 씀).

#### 실명 조회 규칙

- 실명·이메일은 `pii.user_identity`에만 있고, 읽는 코드는 `identity.pii`의 실명 조회 서비스 하나입니다. 다른 패키지는 이 서비스로만 실명을 받습니다.
- **응답에 실명을 넣으면 그 응답 하나마다 `audit_log` 1행**을 같은 트랜잭션에 남깁니다(사람 수만큼이 아님). 행은 실명 조회 서비스가 쓰고, 호출자는 `action`·`detail`만 넘깁니다(아래 '다른 영역이 쓰는 identity 서비스').

| 칸 | 값 |
| --- | --- |
| `action` | 익명 작성자 확인이면 `ANONYMOUS_AUTHOR_REVEALED`, 그 밖에는 `IDENTITY_VIEWED` |
| `target_user_id` | 한 명이면 그 사람, 여러 명이면 `null` |
| `section_id` | 분반 화면이면 그 분반 |
| `detail` | `IDENTITY_VIEWED`는 `{"purpose":"ROSTER","userIds":[101,102]}`, 익명 작성자 확인은 community.md가 정한 `{targetType, targetId, note}`, 질문 게시판은 `{"purpose":"QUESTION_BOARD","userIds":[…]}` |

- 실명을 받는 사람과 경로(이 표에 없는 경로는 실명을 넣지 않음)

| 받는 사람 | 누구의 실명 | 경로 | 감사(`purpose`) |
| --- | --- | --- | --- |
| 플랫폼 관리자 | 교사(이메일 포함)·학생 | 교사 목록, 학생 검색 | `TEACHER_LIST`, `STUDENT_SEARCH` |
| 같은 학교 교사 | 같은 학교 교사(이메일 제외)·학생 | 교사 목록(조교 후보), 학생 검색(계정 관리·수강 배정 후보) | `TEACHER_LIST`, `STUDENT_SEARCH` |
| 분반 운영(교사·조교), 플랫폼 관리자(`ROSTER_MANAGE` 전체 범위로 명단을 봄, 구현에서 정함(11/6)) | 그 분반 구성원(명단 `includeLeft=true`면 나간 구성원 포함) | 분반 명단(→ [organization.md](organization.md)) | `ROSTER` |
| 일괄 작업 요청자 | 비밀번호를 다시 발급한 학생 | 안내문 다시 만들기 | `CREDENTIAL_SHEET` |
| 분반 교사(신고된 선정 코드는 관리자) | 익명 질문·답변 작성자, 별명 표시 선정 코드 작성자 | 질문 목록·상세(응답 하나에 1행, 11/16 결정), 선정 코드 작성자 확인(→ [community.md](community.md), BOARD-02) | `ANONYMOUS_AUTHOR_REVEALED` 동작 |
| 본인 | 자기 실명(실명이 없는 계정은 `null`) | 로그인·`/api/auth/me`·비밀번호 변경 응답 `UserResponse.realName`(NFR-06) | 감사 없음(본인 정보, 사용자 결정) |
| 분반 구성원 | 실명 공개를 고른 학생 질문·답변 작성자. 교사·조교 답변 작성자는 분반 운영 조회자에게만 실명이고, 학생에게는 이름 없이(`name` null, web은 '선생님') | 질문·답변(→ [community.md](community.md), BOARD-02) | 감사 없음(작성자의 선택) |
| 선정 코드를 볼 수 있는 같은 학교 계정 | `showAuthor = true` 선정 코드 작성자(분반 교사가 고름). 다른 학교 조회자는 별명 | 선정 코드 목록·상세(→ [community.md](community.md), BOARD-05) | 감사 없음(공개 결정은 `curation.selected_by`에 남음) |

- 학생은 마지막 두 행의 학생 작성자 말고는 다른 사람의 실명을 받지 않습니다(본인 실명은 받음). 학생에게 가는 응답에는 교사 실명을 넣지 않습니다(화면 표시는 '선생님').
- 감사하지 않는 경우: 본인이 자기 실명을 받을 때(`UserResponse.realName`, `RealNames.own`. 화면을 열 때마다 남기면 감사 로그가 넘침), 요청자가 방금 보낸 이름을 그대로 돌려줄 때(교사 발급 응답, 일괄 생성의 업로드·반영 응답. pii를 읽지 않음), 서버 안에서 비교만 하고 내보내지 않을 때(일괄 생성의 이름 대조, `RealNames.matchingNames`), 작성자나 분반 교사가 공개를 고른 게시판 이름(위 표 마지막 두 행. 공개 결정이 게시물·선정 행에 남고, 조회마다 남기면 감사 로그가 넘침).
- 대시보드, 제출 목록, AI 대화 열람처럼 자주 오는 응답은 실명 대신 `userId`(필요하면 `loginId`)만 담고, web이 분반 명단에서 받은 이름을 붙여 보여 줍니다. 실명을 넣는 경로를 늘리려면 이 표에 `purpose`와 함께 추가합니다.
- 별명(`nickname`)은 실명·계정 ID와 한 응답에 싣지 않습니다. 별명이 사람과 이어지면 그 사람의 익명 글이 모두 드러나기 때문입니다(→ community.md '작성자 표시'). 예외는 본인 계정인 `UserResponse`(`nickname`과 본인 `realName`)뿐이고, 서비스도 별명은 `Accounts.nicknames`로만 따로 줍니다.
- `UserIdentityResponse.email`은 플랫폼 관리자에게만 채우고 그 밖에는 `null`입니다. 로그·오류 메시지에는 실명을 남기지 않습니다(SEC-14).

#### 동시 세션 경고 (AUTH-02)

- 키 `session:user:{userId}` = 그 계정의 세션 ID 집합(Redis 집합). **세션이 살아 있는지는 세션 저장소(Spring Session, Redis)에 그 ID가 있는지로 판단하고**, 없는 ID는 읽을 때 집합에서 뺍니다. 키 TTL 24시간은 정리용이고 로그인과 인증된 요청마다(`SessionUserFilter`) 새로 정합니다(제안값, server 0d27151). 오래 이어 쓰는 세션이 있는 동안 키가 만료로 사라져 해제에서 빠지지 않게 하기 위해서입니다.
- 로그인(비밀번호나 일회용 코드 확인이 끝난 뒤): 지금처럼 기존 세션을 무효화하고 새 세션을 만든 뒤 새 세션 ID를 집합에 더합니다(`SADD`). 집합에 살아 있는 다른 세션이 있어도 **거부하지 않고** 200이며, 응답 `UserResponse.otherSessionCount`가 그 수이고 `login_history.result`는 `SUCCESS_CONCURRENT`입니다.
- `GET /api/auth/me`도 `otherSessionCount`를 채웁니다. 먼저 로그인해 있던 브라우저도 화면을 다시 불러올 때 경고를 봅니다(실시간 알림은 없음). web은 0보다 크면 '다른 곳에도 로그인되어 있어요. 내가 아니라면 선생님께 알려 주세요.'를 보입니다.
- 새 세션 ID는 계정 행을 잠가 상태를 다시 보기 전에 더합니다. 그사이 끝난 잠금·탈퇴의 해제가 이 세션도 지우게 하기 위해서입니다. 다시 본 상태로 거부되면(403 `ACCOUNT_LOCKED`·401 `BAD_CREDENTIALS`) 그 세션 ID를 집합에서 뺍니다. 남겨 두면 사용자 없이 저장소에 남은 그 세션이 비활동 만료(60분) 전까지 다음 로그인의 다른 세션으로 잡힙니다(server c50f5c0).
- 거부가 없으므로 동시 로그인 경합 처리도 없습니다. 같은 브라우저에서 다른 계정으로 로그인하면(AUTH-03) 이전 계정의 세션 ID는 집합에 남지만, 저장소에 없어 다음에 읽을 때 빠집니다.
- 로그아웃: 내 세션 ID를 집합에서 뺀 뒤(`SREM`) 세션을 무효화합니다.
- 해제: 집합에서 읽은 세션 ID를 모두 세션 저장소에서 지우고, 읽은 ID만 집합에서 뺍니다(`SREM`). 키를 통째로 지우지 않는 것은 그사이 로그인한 새 세션 ID를 남기기 위해서입니다(server bf86269). 빈 집합은 Redis가 지웁니다. 세션 해제·잠금·탈퇴·임시 비밀번호 발급과 차시 종료 일괄 해제(→ [lesson.md](lesson.md))가 같은 해제 동작(세션 삭제와 `SessionsReleased` 이벤트)을 씁니다. 감사는 조치마다 자기 `action` 1행이고, `SESSION_RELEASED`는 세션 해제 조치와 일괄 해제에서만 남깁니다(잠금·탈퇴·임시 비밀번호는 그 행을 더 남기지 않음). 해제된 세션의 REST 요청은 401 `UNAUTHENTICATED`, 열린 STOMP 연결은 README 'server가 강제하는 규칙'의 '세션이 사라짐'대로 닫히고, collab 연결은 `SessionsReleased` 이벤트를 받은 workspace가 닫습니다(→ [workspace.md](workspace.md)).
- 적용 대상은 모든 계정입니다.
- **DB 변경 반영됨:** V1 `login_history.result`의 `REJECTED_CONCURRENT`(거부)를 `SUCCESS_CONCURRENT`(다른 세션이 있는 채로 로그인)로 바꾸고 테이블 주석도 고쳤습니다(db-artifacts ad8243f). server `LoginHistory`의 열거형도 함께 바꿨습니다.

#### 로그인 실패 잠금 (AUTH-07)

- 키 `login:fail:{loginId}` = 연속 실패 수. 값이 최대 실패 수 이상이고 TTL이 남아 있으면 잠김입니다.
- 실패 수는 비밀번호를 비교하기 전에 미리 1 셉니다. 잠금 확인과 `INCR`·TTL 다시 걸기(잠금 시간, 마지막 시도부터)를 Lua 스크립트 하나로 해서, 동시에 온 요청도 최대 실패 수까지만 비교로 넘어갑니다(server e80d485, SEC-04).
- 미리 센 1은 결과에 따라 정리합니다. 로그인 비밀번호가 맞으면 키를 지우고, 해시 자리를 못 얻거나(429 `RATE_LIMITED`) 관리자·교사가 잠근 계정(403 `ACCOUNT_LOCKED`)이면 1을 되돌립니다(0이 되면 키 삭제). 비밀번호 변경은 현재 비밀번호가 맞으면 되돌리고, 변경에 성공하면 키를 지웁니다.
- IP가 아니라 로그인 ID 기준이라 같은 교실(같은 공인 IP)의 다른 학생은 영향이 없습니다. 없는 로그인 ID도 똑같이 세고 잠가, 잠금 응답으로 계정이 있는지 드러나지 않습니다.
- 수치는 5번·10분(AUTH-07)이고 설정값 `primecode.auth.login-lock.max-failures`·`primecode.auth.login-lock.duration`으로 둡니다. API 계약에는 넣지 않고, web은 `Retry-After`로 남은 시간을 보여 줍니다.
- **해시 동시 실행 제한:** 비밀번호 해시 계산(비교·생성)은 서버마다 동시에 N개까지만 합니다(`Semaphore`, 제안: CPU 코어 수). 자리를 짧게(제안 2초) 기다려도 못 얻으면 미리 센 실패 1을 되돌리고 429 `RATE_LIMITED`, `Retry-After: 1`입니다. 로그인 ID를 바꿔 가며 보내는 요청은 계정 잠금에 걸리지 않는데, Argon2id가 해시마다 19MiB를 쓰므로(`SecurityConfig`) 이 제한이 없으면 메모리·CPU가 바닥날 수 있습니다(SEC-09·13).
- 로그인 순서(1 다음의 비밀번호 확인은 위 자리를 얻은 뒤 함)

| 순서 | 조건 | 응답 | `login_history.result`(계정이 있을 때) |
| --- | --- | --- | --- |
| 1 | 잠겨 있음(Lua 스크립트의 잠금 확인). 비밀번호를 확인하지 않음 | 429 `LOGIN_TEMPORARILY_LOCKED`, `Retry-After` = 키 TTL(초) | `LOCKED` |
| 2 | 없는 ID, 틀린 비밀번호, 탈퇴 계정. 미리 센 실패 수 +1을 남김 | 401 `BAD_CREDENTIALS`(지금과 같음) | `BAD_CREDENTIALS` |
| 3 | 관리자·교사가 잠근 계정(`status = LOCKED`). 미리 센 1을 되돌림 | 403 `ACCOUNT_LOCKED`(지금과 같음) | `LOCKED` |
| 4 | 비밀번호가 맞음. 실패 수 삭제 → 세션 등록(동시 세션 경고) | 200(`otherSessionCount`) | `SUCCESS` 또는 `SUCCESS_CONCURRENT` |

- 비밀번호 변경의 현재 비밀번호 오류(400 `WRONG_CURRENT_PASSWORD`)도 같은 키에 더하고, 잠기면 비밀번호 변경도 429 `LOGIN_TEMPORARILY_LOCKED`입니다. 비밀번호 변경에 성공하면 실패 수를 지웁니다(11/2 결정). 세션을 가진 사람이 현재 비밀번호를 무한히 맞춰 보지 못하게 하기 위해서입니다.
- 잠금은 시간이 지나거나 교사·관리자의 잠금 해제·임시 비밀번호 발급(키 삭제), 일회용 로그인 코드로 로그인(키 삭제)하면 풀립니다. 잠긴 동안에도 일회용 코드 로그인은 됩니다(아래).
- `login_history`는 응답 뒤 server의 전용 스레드가 별도 트랜잭션으로 씁니다(오류 응답으로 롤백되지 않음). 있는 계정만 기록해도 실패 응답 시간이 같게 하기 위해서입니다(11/2 결정, 계정 유무 비노출). 없는 로그인 ID는 `user_id`가 없어 기록하지 않습니다. `client_type`은 지금 항상 `WEB`입니다.

#### 일회용 로그인 코드 (AUTH-08)

수업 중에 잠금(AUTH-07)이나 비밀번호 분실로 로그인하지 못하는 학생을 교사가 바로 들여보내는 경로입니다. 비밀번호를 바꾸지 않습니다.

| 항목 | 규칙 |
| --- | --- |
| 발급 | `POST /api/users/{userId}/login-code`, 요청 본문 없음 → 201 `LoginCodeResponse`(`code`, `expiresAt`). 권한은 다른 계정 조치와 같고(학생은 `ACCOUNT_STATUS_MANAGE @ 관리 학생`), 탈퇴 계정은 409 `ACCOUNT_WITHDRAWN`. 코드는 이 응답에서만 줍니다 |
| 코드 | `SecureRandom` 숫자 6자리(제안값). 학생이 교사 화면을 보고 바로 칠 수 있게 짧게 둡니다 |
| 저장 | Redis 해시 `login:code:{userId}`: 코드의 SHA-256과 남은 시도 수, TTL 10분(제안값). 다시 발급하면 덮어써서 계정당 코드는 하나입니다 |
| 로그인 | `POST /api/auth/login-code`, `LoginCodeRequest`(`loginId`, `code`) → 200 `UserResponse`. CSRF 토큰이 필요하고, 세션 처리는 비밀번호 로그인과 같습니다(기존 세션 무효화, 새 세션, CSRF 토큰 새로 발급, 동시 세션 경고) |
| 성공하면 | 코드 키와 실패 잠금 키 `login:fail:{loginId}`를 지웁니다. `must_change_password`는 바꾸지 않습니다(임시 비밀번호 상태였으면 그대로 변경 강제, AUTH-06) |
| 틀리면 | 남은 시도 수를 하나 줄이고, 5번 틀리면(제안값) 코드를 지웁니다. 교사가 다시 발급합니다. 비밀번호 실패 수에는 더하지 않습니다 |
| 동시 요청 | 코드 확인·시도 차감·삭제를 Lua 스크립트 하나로 합니다. 같은 코드를 동시에 보내도 키를 지운 요청 하나만 성공하고, 동시에 온 틀린 코드도 코드당 시도 수까지만 비교합니다(server 91320ff, SEC-04) |
| 거부 응답 | 없는 로그인 ID, 탈퇴 계정, 코드 없음·만료·틀림은 모두 401 `LOGIN_CODE_INVALID`(계정·코드가 있는지 드러내지 않음). 없는 로그인 ID도 코드 확인을 한 번 해 응답 시간을 맞춥니다. 관리자·교사가 잠근 계정(`status = LOCKED`)은 403 `ACCOUNT_LOCKED` |
| 기록 | 발급은 `audit_log` `LOGIN_CODE_ISSUED`(아래 '감사 로그'). 로그인은 비밀번호 로그인과 같은 `login_history` 결과값(틀리면 `BAD_CREDENTIALS`) |
| 빈도 제한 | `login-code` · 30회 · 1분 · 429 `RATE_LIMITED`(제안값). 발급하는 사람당(관리자 포함)이고, 권한·상태 검사에서 거부된 요청(404·403·409)은 세지 않습니다(구현에서 정함(11/5)). 로그인 쪽은 코드마다 시도 수로 막습니다 |

- 비밀번호를 잊은 학생은 코드로 그 수업에 들어가고, 수업 뒤 교사가 임시 비밀번호(AUTH-06)를 발급합니다.
- 임시 비밀번호 상태(`must_change_password = true`)에서 코드로 들어온 학생도 비밀번호 변경에 현재(임시) 비밀번호가 필요합니다. 안내문을 잃어버렸으면 교사가 임시 비밀번호를 다시 발급합니다(11/2 결정, 코드 로그인만으로 비밀번호를 바꾸게 하지 않음). web의 임시 비밀번호 칸 안내도 이렇게 알립니다.
- Argon2id 해시를 쓰지 않으므로 해시 동시 실행 제한(위)에 걸리지 않습니다.

#### 임시 비밀번호, 로그인 ID, 별명

| 값 | 규칙 |
| --- | --- |
| 임시 비밀번호 | `SecureRandom`으로 8자, 영문 소문자·숫자에서 헷갈리는 문자(`0`·`o`·`1`·`l`·`i`)를 뺌(제안). Argon2id 해시만 저장하고 평문은 그 응답에서 한 번만 줌. 발급하면 `must_change_password = true`(AUTH-06) |
| 학생 로그인 ID | 입학년도 4자리 + `SecureRandom` 숫자 5자리(`00000`~`99999`). 입학년도 = 학년도 − 학년 + 1(2026학년도 3학년 → `2024`). 이미 있거나 같은 작업에서 뽑은 ID면 다시 뽑고, 20번 실패하면 그 행을 ERROR. 마지막 보장은 `app_user.login_id` 고유 제약. 실명을 넣지 않음 |
| 교사 로그인 ID | 관리자가 정함. 영문 소문자로 시작하는 4~30자라 학생 ID(숫자 9자리)와 겹치지 않음 |
| 별명(`nickname`) | 계정을 만들 때 서버가 정해진 단어 목록(형용사 + 동물, 예: 졸린 고래)에서 무작위로 정함. 실명·로그인 ID를 넣지 않음 |

- 비밀번호가 담긴 응답은 Spring Security 기본 헤더(`Cache-Control: no-store`)를 유지하고, 비밀번호를 로그에 남기지 않습니다(SEC-14).

#### 감사 로그

| 조치 | `action` | `target_user_id` | `detail` 예 |
| --- | --- | --- | --- |
| 교사 계정 발급 | `ACCOUNT_CREATED` | 새 교사(계정마다 1행) | `{"schoolId":5}` |
| 임시 비밀번호 발급 | `PASSWORD_RESET` | 대상 | `{}`, 안내문 다시 만들기는 `{"bulkJobId":3}` |
| 일회용 로그인 코드 발급 | `LOGIN_CODE_ISSUED` | 대상 | `{}` |
| 세션 해제 | `SESSION_RELEASED` | 대상 | `{}`, 차시 종료 일괄 해제는 `{"lessonId":12}`(→ lesson.md) |
| 잠금 / 잠금 해제 | `ACCOUNT_LOCKED` / `ACCOUNT_UNLOCKED` | 대상 | 해제는 `{"loginLockCleared":true}`. 실패 잠금(실패 수가 최대 실패 수 이상이고 잠금 시간이 남음)이 걸려 있었는지(구현에서 정함(11/5)) |
| 탈퇴 | `ACCOUNT_WITHDRAWN` | 대상 | `{}` |
| 일괄 반영 | `BULK_ACCOUNTS_CREATED` | `null` | `{"bulkJobId":3,"createdCount":28}` |
| 실명 응답 | `IDENTITY_VIEWED` | 한 명이면 대상 | `{"purpose":"STUDENT_SEARCH","userIds":[101,102]}` |

- 조치와 같은 트랜잭션에 씁니다. 성공한 요청마다 1행(교사 발급은 계정마다 1행)이고, 이미 같은 상태(잠긴 계정 잠금 등)여도 남깁니다.
- **DB 변경 반영됨:** `LOGIN_CODE_ISSUED`(AUTH-08)와 `ACCOUNT_CREATED`(ADM-02)를 V1 `audit_log.action` CHECK에 더했습니다(11/2 사용자 결정, db-artifacts 2587f90). 학생 일괄 생성은 작업 하나에 `BULK_ACCOUNTS_CREATED` 1행입니다.

#### 다른 영역이 쓰는 identity 서비스

`SessionRelease`·`SessionsReleased`·`RealNames`·`Accounts`(`nicknames` 제외)는 구현된 코드의 이름·시그니처입니다(`Accounts`는 11/6 분반 구현에서 정함). `Consents.has`·`Accounts.nicknames`는 아직 구현하지 않은 제안입니다.

| 서비스(내부) | 하는 일 | 쓰는 영역 |
| --- | --- | --- |
| `SessionRelease.release(userIds, actorId, sectionId, detail)` | 대상 계정의 세션 모두 해제와 대상마다 `SESSION_RELEASED`. 실제로 지운 세션 수를 돌려줌 | lesson(AUTH-04) |
| 이벤트 `SessionsReleased(userIds)` | `release`의 커밋 뒤(`AFTER_COMMIT`), 대상 전체 | workspace(collab `ACCESS_REVOKED`) |
| `RealNames.find(viewer, userIds, action, sectionId, detail)` | 실명 조회와 감사 정확히 1행(`action`·`detail`은 호출자가 넘김, 위 '감사 칸' 표) | organization(명단, `IDENTITY_VIEWED`), community(익명 작성자 확인, `ANONYMOUS_AUTHOR_REVEALED`. 감사를 따로 쓰지 않음) |
| `RealNames.display(userIds)` | 감사 없는 실명. 실명 표의 게시판 두 행(실명 공개 글, `showAuthor = true` 선정 코드)에만 | community |
| `RealNames.own(userId)` | 감사 없는 본인 실명(없으면 `null`). `UserResponse.realName`에만 | identity(인증) |
| `Consents.has(userId, type)` | 취소되지 않은 동의가 있는지(`pii.consent_record`) | community(`PUBLIC` 선정의 `PUBLIC_CODE_SHARING`) |
| `Accounts.summaries(userIds, schoolId, schoolYear)` | `loginId`·`accountType`·`schoolId`·`status`·`mustChangePassword`·`lastLoginAt`와 그 학교·학년도 학적(별명 없음). 전학한 학생은 한 학년도에 학적이 둘일 수 있어 학교로도 거름 | organization(명단), community(작성자 표시의 계정 유형) |
| `Accounts.lockForAssignment(userId)` | 배정할 계정을 행 잠금(`SELECT … FOR UPDATE`)으로 읽은 요약(학적 없음). 같은 계정의 탈퇴와 차례로 처리 | organization(대상 계정 규칙) |
| `Accounts.manageableIds(viewer, userIds)` | 호출자가 계정 조치(ADM-05)를 할 수 있는 계정 ID. 계정 조치의 판정과 같음 | identity(학생 검색), organization(명단의 `manageable`) |
| `Accounts.classStudentIds(schoolId, schoolYear, grade, classNo)` | 그 학교·학년도·학년·반 학적이 있는 탈퇴하지 않은 학생 계정 ID(번호·로그인 ID 순) | organization(학년·반 일괄 배정) |
| `Accounts.nicknames(userIds)` | 별명만 | community(학생 조회자에게 보내는 별명 표시) |
| `Accounts.practiceSharing(userId)`(11/23 구현) | 자유 연습 풀이 공개 칸 `app_user.practice_shared`(true·false·null) 하나를 쿼리로 읽음. `AppUser` 엔티티에 넣지 않음(엔티티를 고쳐 저장하는 계정 조치가 덮어쓰지 않게). 쓰기는 `Accounts.setPracticeSharing(userId, shared)`(11/23 구현)로 칸 하나만 `UPDATE` | practice(PRAC-05, → [practice.md](practice.md)) |

- 인증 주체 `LoginUser`에 `accountType`·`schoolId`(플랫폼 관리자는 `null`)를 더합니다. `SessionUserFilter`가 요청마다 계정을 이미 읽으므로 추가 조회가 없고, 모든 영역이 권한 키 배정과 학교 범위 판정에 이 값을 씁니다.

### 인증 (구현됨, 동결)

경로·요청·응답을 바꾸지 않습니다(README '이미 구현된 API'). 지금 동작은 `AuthController`·`AuthService`·`SessionUserFilter`·`SecurityConfig` 기준입니다.

| 엔드포인트 | 지금 동작 | 1주에 더함 |
| --- | --- | --- |
| GET `/api/auth/csrf` | `XSRF-TOKEN` 쿠키가 없을 때만 발급하고 204(HttpOnly 아님, SameSite=Lax, Secure는 설정값). 로그인 전 첫 화면에서 부름 | — |
| POST `/api/auth/login` | `LoginRequest` → 200 `UserResponse`. `X-XSRF-TOKEN` 필요. Argon2id로 비교하고, 없는 ID도 가짜 해시와 비교해 응답 시간을 맞춤. 없는 ID·틀린 비밀번호·탈퇴 계정은 401 `BAD_CREDENTIALS`, 비밀번호가 맞은 잠긴 계정은 403 `ACCOUNT_LOCKED`. 성공하면 `last_login_at` 갱신, 기존 세션 무효화 후 새 세션(속성은 `userId`만, AUTH-03·SEC-09), CSRF 토큰 새로 발급 | 실패 잠금(429), 해시 동시 실행 제한(429 `RATE_LIMITED`), 동시 세션 경고(`otherSessionCount`, 거부 없음), `login_history` 기록 |
| POST `/api/auth/logout` | 세션 무효화, CSRF 토큰 새로 발급, 204. 로그인하지 않았으면 401 | `session:user` 집합에서 내 세션 ID 제거 |
| GET `/api/auth/me` | 200 `UserResponse`. 임시 비밀번호 상태에서도 허용 | `otherSessionCount`·`realName` 채움 |
| POST `/api/auth/password` | `ChangePasswordRequest` → 200 `UserResponse`. 현재 비밀번호 오류 400 `WRONG_CURRENT_PASSWORD`, 같은 비밀번호 400 `SAME_AS_CURRENT_PASSWORD`. 성공하면 `must_change_password = false`, 세션 유지 | 현재 비밀번호 오류를 실패 수에 더함, 잠겼으면 429(제안), 해시 동시 실행 제한. 저장 전에 계정 행을 잠그고 상태·해시를 다시 봄: 그사이 잠금·탈퇴면 401 `UNAUTHENTICATED`, 임시 비밀번호가 발급됐으면 400 `WRONG_CURRENT_PASSWORD`(발급을 덮어쓰지 않게, 구현에서 정함(11/7)) |

- 요청마다 세션의 `userId`로 DB에서 계정을 읽습니다. `status`가 `ACTIVE`가 아니면(잠금·탈퇴) 로그인하지 않은 것으로 보고 401 `UNAUTHENTICATED`입니다.
- `must_change_password = true`면 csrf·me·password·logout 외의 `/api/**`가 403 `PASSWORD_CHANGE_REQUIRED`입니다(AUTH-06). STOMP 연결도 `/ws` 핸드셰이크 때 `/api/**`와 같은 검사를 받습니다(→ README 'server가 강제하는 규칙').
- 상태를 바꾸는 요청에 CSRF 토큰이 없거나 틀리면 403 `CSRF_INVALID`. 비활동 만료는 60분(제안값, AUTH-04 → lesson.md)입니다.

| 수용 기준 | 이 API로 확인하는 방법 |
| --- | --- |
| AUTH-02 두 번째 로그인이 성공하고 경고를 받음, 동시 세션 기록 | 쿠키가 다른 두 클라이언트로 로그인 → 둘 다 200, 두 번째 응답과 첫 클라이언트의 `/me`가 `otherSessionCount = 1`, `login_history`에 `SUCCESS_CONCURRENT` 1행 |
| AUTH-02 해제 후 해제된 브라우저는 재로그인 요구 | `POST /api/users/{id}/release-session` 뒤 두 클라이언트 모두 401 |
| AUTH-07 5번 연속 실패 후 10분 잠금, 같은 IP의 다른 학생은 영향 없음 | 같은 `loginId`로 5번 틀린 뒤 맞는 비밀번호도 429(`Retry-After` ≤ 600), 같은 클라이언트의 다른 `loginId`는 200 |
| AUTH-08 잠긴 계정이 코드로 로그인 | 위 잠금 뒤 교사가 코드 발급 → `login-code` 200, 이어서 비밀번호 로그인도 200(잠금 풀림) |
| AUTH-08 쓴 코드·만료 코드·여러 번 틀린 코드 거부, 발급 기록 | 같은 코드 두 번째 401, TTL이 지난 코드 401, 5번 틀린 뒤 맞는 코드도 401 `LOGIN_CODE_INVALID`. 발급마다 `audit_log` `LOGIN_CODE_ISSUED` 1행 |
| AUTH-01·03·06 | 구현됨(`AuthApiTest`) |

### 교사 계정 (ADM-02)

**POST `/api/schools/{schoolId}/teachers` · 교사 계정 발급**

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `CreateTeachersRequest` → 201 `ListResponse<CredentialResponse>`(요청 순서) |
| 오류 | 409 `LOGIN_ID_TAKEN`(`fieldErrors[].field` 예 `teachers[2].loginId`). 요청 안에서 로그인 ID가 겹치면 400 `VALIDATION_FAILED`. 학교가 없으면 404 |
| 규칙 | 한 명이든 여러 명이든 이 경로 하나(1~50명)이고, 전부 만들거나 하나도 만들지 않습니다. `app_user`(`TEACHER`, 경로의 학교, `must_change_password = true`, `created_by` = 관리자, 별명)와 `pii.user_identity`(실명·이메일)를 만들고, 계정마다 감사 `ACCOUNT_CREATED`(아래 '감사 로그')를 남깁니다. 학교는 organization `schoolInfo(schoolId)`로 확인하고 `null`이면 404입니다. |
| 수용 기준 | ADM-02 '발급받은 교사가 첫 로그인 때 비밀번호 변경': 응답의 임시 비밀번호로 로그인하면 `mustChangePassword = true`이고, 다른 API가 403 `PASSWORD_CHANGE_REQUIRED`, 비밀번호 변경 뒤 200. |

**GET `/api/schools/{schoolId}/teachers` · 교사 목록**

| 항목 | 내용 |
| --- | --- |
| 응답 | 200 `ListResponse<AccountResponse>`, 로그인 ID 순 |
| `TEACHER_ACCOUNT_MANAGE` 호출자(관리자) | 그 학교의 모든 교사(탈퇴 포함), 이메일, `manageable = true` |
| 그 밖의 `ACCOUNT_LOOKUP` 호출자(같은 학교 교사) | 조교 후보와 담당 교사 이름 표시용. 탈퇴 계정 제외, 이메일은 `null`, `manageable = false`. 다른 학교면 404 |
| 감사 | `IDENTITY_VIEWED` 1행(`TEACHER_LIST`) |
| 쓰는 화면 | 관리자 '학교·교사 계정', 교사 조교 지정(→ organization.md ADM-08) |

### 학생 계정 검색

**GET `/api/schools/{schoolId}/students`** → 200 `PageResponse<AccountResponse>`

| 매개변수 | 뜻 |
| --- | --- |
| `schoolYear` | 학적 학년도. 없으면 현재 학년도(3월 1일 기준, Asia/Seoul) |
| `grade`, `classNo` | 선택. 학년·반 고르기 |
| `q` | 선택, 2~30자. 숫자만이면 로그인 ID 앞부분 일치, 아니면 실명 부분 일치. `LIKE`의 `%`·`_`는 이스케이프(SEC-03) |
| `page`, `size` | README '목록' |

- 대상은 그 학년도 학적이 있는 학생이고, 정렬은 학년·반·번호·로그인 ID로 고정입니다. 교사 호출자에게는 탈퇴 계정을 빼고 보여 줍니다.
- `manageable`은 호출자의 관리 학생인지입니다(판정은 위 '관리 범위와 거부'). 범위 밖 학생도 목록에는 나오지만(수강 배정 후보) 계정 조치는 403입니다.
- 감사: `IDENTITY_VIEWED` 1행(`STUDENT_SEARCH`, 그 페이지의 `userIds`).
- 쓰는 화면: 관리자·교사의 계정 관리(교사가 만든 학생 찾기 포함), 수강 개별 추가(→ organization.md ADM-09). 학년·반 일괄 배정은 organization이 학적을 직접 읽으므로 이 목록을 거치지 않습니다.

### 계정 조치 (ADM-05)

권한과 거부는 위 '관리 범위'를 따릅니다. 요청 본문은 없습니다.

| 경로 | 바꾸는 것 | 응답 | 이 경로의 오류 |
| --- | --- | --- | --- |
| POST `/api/users/{userId}/reset-password` | 새 임시 비밀번호, `must_change_password = true`, 활성 세션 해제, 실패 잠금 삭제 | 200 `TemporaryPasswordResponse` | 409 `ACCOUNT_WITHDRAWN` |
| POST `/api/users/{userId}/login-code` | 일회용 로그인 코드(→ 위 'AUTH-08') | 201 `LoginCodeResponse` | 409 `ACCOUNT_WITHDRAWN` |
| POST `/api/users/{userId}/release-session` | 그 계정의 세션 모두 해제. 세션이 없어도, 탈퇴 계정이어도 성공(재시도 안전) | 204 | — |
| POST `/api/users/{userId}/lock` | `status = LOCKED`, 활성 세션 해제. 이미 잠겼어도 204 | 204 | 409 `ACCOUNT_WITHDRAWN` |
| POST `/api/users/{userId}/unlock` | `LOCKED` → `ACTIVE`, 실패 잠금 삭제. 실패 잠금만 걸린 `ACTIVE` 계정도 이것으로 풂 | 204 | 409 `ACCOUNT_WITHDRAWN` |
| POST `/api/users/{userId}/withdraw` | `status = WITHDRAWN`, 활성 세션 해제. 되돌리는 API는 없음 | 204 | 409 `ACCOUNT_WITHDRAWN`, 409 `TEACHER_STILL_ASSIGNED` |

- 모든 조치는 '감사 로그' 표대로 1행을 남깁니다. 조치 응답에 실명이 담긴 계정 정보를 돌려주지 않는 것은 조치마다 `IDENTITY_VIEWED`가 생기지 않게 하기 위해서이고, web은 목록에서 상태만 바꿔 보여 줍니다.
- 상태를 바꾸는 조치(임시 비밀번호·잠금·해제·탈퇴)는 대상 `app_user` 행을 `SELECT … FOR UPDATE`로 잠그고 처리합니다. 같은 계정의 동시 조치를 차례로 처리하기 위해서입니다(SEC-04, 구현에서 정함(11/5)). 임시 비밀번호는 해시를 트랜잭션 밖에서 만들고, 행을 잠근 뒤 권한·탈퇴 여부를 다시 봅니다.
- 세션은 조치 트랜잭션 안에서 바로 지우고(Redis라 롤백되지 않음), `SessionsReleased` 이벤트만 커밋 뒤에 보냅니다(구현에서 정함(11/5)).
- 탈퇴해도 학적·분반 구성원·제출·게시물은 그대로 둡니다(기록 보존, 명단에는 `accountStatus`로 표시). 실제 삭제와 실명 파기는 범위 밖입니다(확장 지점).
- 교사 탈퇴: 마감되지 않은 분반의 현재 담당 교사면(organization `sectionIdsOf(userId, [TEACHER])` 중 `sectionInfo(sectionId).archivedAt`이 `null`인 분반이 있음) 409 `TEACHER_STILL_ASSIGNED`이고, 먼저 담당 교사를 교체합니다(→ organization.md ADM-08). 조교 행은 남아도 로그인할 수 없으므로 막지 않습니다.

| 수용 기준 | 이 API로 확인하는 방법 |
| --- | --- |
| ADM-05 조치마다 `audit_log` 기록 | 여섯 조치를 한 번씩 → `audit_log`에 해당 `action` 행이 각각 1개(`actor_id`, `target_user_id`) |
| ADM-05 권한 범위 밖 학생에 대한 요청은 거부 | 다른 교사가 만들고 다른 분반에 있는 같은 학교 학생 → 403, 다른 학교 학생 → 404, 조교 → 403, 교사의 탈퇴 요청 → 403, 학생 호출자 → 404. 상태와 감사 로그는 바뀌지 않음 |

### 학생 계정 일괄 생성 (ADM-03)

상태 흐름: 업로드(`PREVIEW`) → 반영(`COMPLETED`), 또는 취소(`CANCELLED`). `RUNNING`은 반영 트랜잭션 안에서만 보이고, `FAILED`는 학년도 전환(다음 단계)용으로 남깁니다.

**POST `/api/schools/{schoolId}/bulk-jobs` · 업로드와 미리보기**

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `multipart/form-data` → 201 `BulkJobDetailResponse`. 칸은 `file`(CSV·엑셀)과 `schoolYear`·`targetSectionId`·`idempotencyKey`(폼 칸)이고, 구현은 네 칸을 `CreateBulkJobRequest` 하나로 받습니다(아래 DTO, 구현에서 정함(11/7)) |
| 오류 | 파일 문제는 400 `VALIDATION_FAILED`(`fieldErrors[0].field = "file"`, 메시지에 사유), 파일 크기 초과와 `file` 칸이 없을 때도 같은 응답 |
| 폼 칸 오류(구현에서 정함(11/7)) | 폼 칸의 형식·범위 오류와 빠진 칸은 400 `VALIDATION_FAILED`(`field` = 칸 이름)이고, 타입 변환 실패 메시지는 내부 예외 문구 대신 공통 문구입니다. 빠진 칸은 Kotlin 생성자가 null을 거부한 메시지 끝의 매개변수 이름으로 `fieldErrors`를 만듭니다(메시지 형식이 바뀌면 `fieldErrors`만 빈 목록이 되고 오류 응답은 같음). NUL 문자 때문에 타입 변환이 실패하는 칸(`schoolYear`·`targetSectionId`)도 이 경우라 400 `VALIDATION_FAILED`(`field` = 그 칸)입니다. 깨진 multipart 본문, 그리고 폼 바인딩·검증을 통과한 요청의 네 칸 밖의 칸과 NUL 문자가 든 칸은 400 `INVALID_REQUEST`입니다(SEC-06·07). 뒤의 둘은 컨트롤러 본문이 검사하므로, 변환을 통과한 NUL(UUID 변환이 앞뒤 NUL을 지우고 받아들이는 `idempotencyKey`)과 다른 칸이 모두 올바를 때의 모르는 칸만 여기에 닿습니다(11/8 점검에서 구현·테스트대로 바로잡음) |
| 빈도 제한 | `bulk-upload` · 10회 · 1분 · 429 `RATE_LIMITED`(제안값, README '빈도 제한'). 요청자당이고, 같은 키로 다시 보낸 요청과 권한·분반 검사에서 거부된 요청(404·403·400)은 세지 않습니다. 로그인 확인 뒤의 검사 순서는 multipart 크기 상한(파일 512KB·요청 1MB, 넘으면 400 `VALIDATION_FAILED` `file`)과 본문 해석(깨지면 400 `INVALID_REQUEST`) → 폼 바인딩·검증(400 `VALIDATION_FAILED`) → 모르는 칸·NUL(400 `INVALID_REQUEST`) → 권한·학교(404·403) → 멱등 조회 → 분반 → 빈도 제한 → 파일 읽기입니다. 앞의 세 단계가 권한·학교 검사보다 먼저라, 학생이나 다른 학교 교사가 잘못된 폼을 보내면 404·403이 아니라 400을 받습니다(구현에서 정함(11/7)) |
| 멱등 | 같은 `idempotencyKey`(요청자 기준 고유 제약)면 파일을 다시 읽지 않고 처음 작업을 200 `BulkJobDetailResponse`(아래 GET 상세와 같은 내용)로 돌려줍니다. 동시에 같은 키가 오면 고유 제약 위반을 잡아 먼저 만든 작업을 돌려주고 방금 저장한 파일은 지웁니다. 이때 Hibernate가 고유 제약 위반을 WARN 로그로 남깁니다(ERROR 아님). |
| 분반 | 호출자가 `targetSectionId`에 `ROSTER_MANAGE`(그 분반의 담당 교사, 관리자)를 가져야 합니다. 볼 수 없는 분반은 404, 보지만 담당 교사가 아니면 403(organization `SectionAccess.require`). organization `sectionInfo(targetSectionId)`의 `schoolId`가 경로의 학교가 아니거나 `schoolYear`가 요청의 `schoolYear`와 다르면 400 `VALIDATION_FAILED`(`targetSectionId`) |
| 저장 | 원본 파일은 저장하지 않고 읽은 네 칸만 UTF-8 CSV로 정리해 파일 저장소에 둡니다(`file_storage_key`, `file_name`은 원래 이름). 정리본은 실명이 든 임시 파일(NFR-06 예외)이라 일괄 생성 버킷의 수명 규칙(1일, 결정됨(11/29))으로 반영·취소하지 않아도 지워집니다. 수명 규칙은 S3 수명 규칙 API 대신 SeaweedFS filer 설정(`locationPrefix /buckets/primecode-bulk-jobs/`, `ttl 1d`)으로 겁니다(infra `s3-lifecycle.sh`, 시연 서버는 `deploy.sh`가 `docker compose up -d` 뒤 실행 - 11/29). 규칙을 건 뒤 새로 쓰는 정리본에만 적용되고 이미 있던 객체는 남습니다. 로컬 공용 SeaweedFS(`primecode-s3-1`)와 시연 서버에는 11/29 까지 아직 걸지 않았습니다(사용자·배포 몫). 1일 만료는 같은 경로에 1분 TTL 을 걸어 사라짐과 `BULK_JOB_EXPIRED`로 대신 확인했습니다. `row_results`에는 행 번호·결과·사유(`SKIPPED`·`CREATED`는 계정 ID)만 넣고 실명은 넣지 않습니다(V1 COMMENT). |
| 저장 위치(구현에서 정함(11/7)) | 일괄 생성 전용 버킷 `primecode-bulk-jobs`(설정 `primecode.storage.bulk-job-bucket`, 환경 변수 `S3_BULK_JOB_BUCKET`로 바꿈), 키 `학교 ID/UUID.csv`. 버킷이 없으면 처음 저장할 때 서버가 만들고, 지우기에 실패하면 경고 로그만 남깁니다 |
| 파일 이름(구현에서 정함(11/7)) | `file_name`은 원래 이름에서 경로 부분을 떼고, 100자를 넘으면 확장자를 남기고 자릅니다. 제어 문자(NUL 포함)가 든 이름은 `file` 칸 오류입니다. multipart 칸 머리글 상한은 2KB(`server.tomcat.max-part-header-size`, 11/11 - 전에는 Tomcat 기본 512B 라 UTF-8 한글 파일 이름 약 137자부터 '파일이 너무 커요'로 거부됨)라 150자 한글 이름도 받아 100자로 줄여 저장하고, 머리글이 2KB 를 넘는 이름(실측으로 '.csv' 포함 한글 657자까지 받고 658자부터이며, 브라우저가 보내는 Content-Type 길이에 따라 몇 자 달라져 약 650자)은 올리기 자체가 400 `VALIDATION_FAILED`(`file` 칸)로 거부되고 문구는 크기 초과와 같은 '파일이 너무 커요'입니다 |
| 응답의 실명 | `rows`에 파일에서 읽은 학년·반·번호·이름이 들어갑니다. 요청자가 올린 값이라 감사하지 않습니다. |

파일 검사(SEC-11, 수치는 제안값)

| 항목 | 규칙 |
| --- | --- |
| 형식 | 확장자 `.csv`·`.xlsx`만. xlsx는 ZIP 시그니처(`PK\x03\x04`), csv는 NUL 바이트가 없는 텍스트. 브라우저가 보낸 Content-Type은 믿지 않음. `.xls`·`.xlsm` 거부 |
| 크기 | 파일 512KB(multipart 본문이 Nginx 기본 요청 한도 1MB 안에 들게, → lesson.md '요청 크기'), 데이터 300행. 빈 파일·데이터 행 0개도 거부 |
| CSV 인코딩 | UTF-8(BOM 허용), UTF-8로 읽히지 않으면 CP949(한국어 엑셀의 CSV 기본 저장). Java의 `CP949` 이름은 IBM 949로 연결되므로 마이크로소프트 949인 `x-windows-949`로 읽음(구현에서 정함(11/7)) |
| 엑셀 | 첫 시트만. 수식은 실행하지 않고 저장된 결과 값을 읽음. zip bomb 방어로 POI에 넘기기 전에 압축을 푼 크기 합 2MB·항목 100개를 넘으면 `file` 칸 오류(`ZipSecureFile`도 같은 상한, JVM 전역 값). 시트는 DOM 대신 SAX로 앞에서부터 읽음. 서식(styles.xml)은 읽지 않아 숫자 칸은 저장된 값 그대로이고 정수 `1.0`은 `1`(구현에서 정함(11/7) - 11/7 검토에서 512KB 안의 파일로 서버 힙이 모자라는 것을 재현해 바꿈) |
| 머리글 | 첫 행. `학년`·`반`·`번호`·`이름` 칸을 이름으로 찾고(순서 무관) 나머지 칸은 읽지 않음 |
| 행과 칸 값(구현에서 정함(11/7)) | 행 번호는 CSV가 레코드 번호(머리글 = 1, 빈 줄도 셈), 엑셀이 시트 행 번호. 네 칸이 모두 빈 행은 건너뛰고 300행에도 세지 않음. 칸 값은 앞뒤 공백을 지우고 NFC로 맞춤(macOS에서 저장한 분리형 한글). 학년·반·번호·이름 칸 값이 100자를 넘으면 행 번호와 함께 `file` 칸 오류(엑셀은 공유 문자열 하나를 여러 칸이 가리켜 정리본·응답이 커질 수 있어서) |

행 검사

| 결과 | 조건 | `message` 예 |
| --- | --- | --- |
| `ERROR` | 학년이 학교급(organization `schoolInfo(schoolId).schoolLevel`) 범위 밖(중학교 1~3), 반·번호가 1~99 정수가 아님, 이름이 비었거나 30자 초과·한글·영문·공백 밖의 문자·첫 글자가 `=`·`+`·`-`·`@`, 같은 파일 앞 행과 학년·반·번호가 같음, 같은 학교·학년도·학년·반·번호의 학적이 있는데 이름이 다름(제안대로 구현(11/7), 결정됨(11/29)) | 반이 비어 있어요 |
| `SKIPPED` | 같은 학교·학년도·학년·반·번호의 학적이 있고 이름도 같음(같은 파일을 다시 올린 경우) | 이미 있는 학생이에요 |
| `READY` | 그 밖. 반영하면 만들어짐 | — |

구현에서 정함(11/7)

- 학년 범위는 organization `SchoolInfo.grades`로 받습니다. 초등·기타 1~6, 중·고 1~3이고, identity가 organization의 학교급 열거형을 직접 쓰지 않게 하기 위해서입니다.
- 학년·반·번호는 숫자만 받습니다(앞의 0 허용, `1.0`은 `ERROR`).
- 이름에 쓸 수 있는 글자는 한글 음절(가~힣)·영문·공백(U+0020)입니다.
- 한 행에 오류가 여럿이면 앞 칸(학년 → 반 → 번호 → 이름)의 사유 하나만 줍니다.
- 같은 학년·반·번호의 학적이 여럿이면 이름이 같은 것이 하나라도 있을 때 `SKIPPED`입니다. 탈퇴 계정의 학적도 기존 학생으로 봅니다.

**GET `/api/schools/{schoolId}/bulk-jobs` · 작업 기록**

- 200 `PageResponse<BulkJobResponse>`, 최근 순. 교사는 본인이 요청한 작업만, 관리자는 그 학교 전체를 봅니다.

**GET `/api/bulk-jobs/{jobId}` · 작업 상세**

- 200 `BulkJobDetailResponse`. `rows`는 `row_results`로 만들고 `realName`은 항상 `null`입니다. `CREATED`·`SKIPPED` 행은 계정의 로그인 ID와 그 학년도 학적을 채웁니다. 요청자가 아니면 404(관리자 제외).
- 작업 ID 경로(상세·반영·취소·다시 만들기)의 볼 수 있는 범위는 한 판정입니다. 관리자는 모두, 교사는 자기 학교에서 자기가 요청한 작업이고, 그 밖(학생, 남의 작업, 다른 학교)은 404입니다(구현에서 정함(11/7)).

**POST `/api/bulk-jobs/{jobId}/apply` · 반영**

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | 본문 없음 → 200 `BulkJobApplyResponse` |
| 오류 | 409 `BULK_JOB_STATUS_CONFLICT`(`PREVIEW`가 아님), 409 `BULK_JOB_EXPIRED`(정리본이 수명 규칙으로 지워짐). 정리본이 없을 때는 작업 행을 잠가(`SELECT status … FOR UPDATE`, `BulkJobRepository.lockStatus`) 지금 상태를 다시 보고, 아직 `PREVIEW`면 `BULK_JOB_EXPIRED`, 같은 작업의 다른 반영·취소가 먼저 끝나 정리본을 지웠으면 `BULK_JOB_STATUS_CONFLICT`입니다(11/29 통합에서 고침, server `e00a488` - 전에는 동시에 반영하면 늦게 온 요청이 드물게 `BULK_JOB_EXPIRED`) |
| 1. 트랜잭션 밖 | 정리한 CSV를 다시 읽어(없으면 409 `BULK_JOB_EXPIRED`) 행 검사를 다시 하고, `READY` 행마다 임시 비밀번호와 해시를 미리 만듭니다(해시는 CPU 작업이라 DB 연결을 오래 잡지 않게). 그 전에 상태가 `PREVIEW`가 아니면 바로 409이고, `targetSectionId`가 있으면 호출자의 `ROSTER_MANAGE`를 한 번 봅니다(구현에서 정함(11/7)). |
| 2. 트랜잭션 안 | ① `UPDATE bulk_job SET status = 'RUNNING' WHERE id = ? AND status = 'PREVIEW'`가 0행이면 409(같은 작업을 두 번 반영할 수 없음). ② `pg_advisory_xact_lock`(키: 학교 ID)으로 같은 학교의 반영을 한 번에 하나씩(다른 작업과 같은 학생을 동시에 만들지 않게). ③ 행마다 학적을 다시 대조하고(그사이 생겼으면 `SKIPPED`), 로그인 ID를 뽑아 `app_user`(`STUDENT`, `must_change_password = true`, `created_by` = 요청자, 별명)·`pii.user_identity`(실명)·`academic_record`를 만듭니다. ④ `targetSectionId`가 있으면 `CREATED` 학생을 organization `enrollStudents`로 수강 배정합니다. ⑤ `row_results`(`READY` → `CREATED` + `userId`), `status = COMPLETED`, `finished_at`, 감사 `BULK_ACCOUNTS_CREATED` |
| 3. 커밋 뒤 | 정리한 CSV를 지웁니다(`file_storage_key`는 기록으로 남김). 지우기에 실패하면 로그만 남깁니다. |
| 구현에서 정함(11/7) | ③ `created_by`는 작업 요청자입니다. 관리자가 남의 작업을 반영해도 요청한 교사가 만든 학생이 되어, 그 교사의 관리 학생입니다. 로그인 ID를 20번 안에 뽑지 못한 행은 `ERROR`('로그인 아이디를 만들지 못했어요. 이 학생만 다시 올려 주세요.')입니다. ④ `enrollStudents`가 과목 행을 잠근 뒤 identity가 호출자의 `ROSTER_MANAGE`를 다시 판정합니다(`enrollStudents`는 권한을 검사하지 않음). 기다리는 사이 담당 교사에서 빠졌으면 404·403이고 전체 롤백되어 `PREVIEW`로 남습니다. 잠금 순서는 작업 행 → 학교 잠금 → 과목입니다. |
| 실패 | 예상하지 못한 오류는 전체 롤백되어 `PREVIEW`로 남고 다시 반영할 수 있습니다. 드물게 다른 학교의 작업과 로그인 ID가 겹쳐 고유 제약에 걸리면 서버가 한 번 다시 시도합니다. |
| 초기 비밀번호 | `credentials`는 이 응답에서 한 번만 나오고 어디에도 저장하지 않습니다. web은 이 응답으로 안내문 인쇄 화면을 그립니다. 잃어버리면 '안내문 다시 만들기'를 씁니다. |
| 시간 | 동기 처리라 해시 시간만큼 걸립니다. 300행 반영은 로컬에서 7.7~7.9초였습니다(11/7 측정 3번: 7,663·7,781·7,904ms, `BulkJobApplyApiTest`의 300행 테스트). 대부분 해시를 하나씩 만드는 시간입니다. |

**POST `/api/bulk-jobs/{jobId}/cancel` · 미리보기 취소**

- 200 `BulkJobResponse`. `PREVIEW` → `CANCELLED`, `finished_at`을 채우고 정리한 CSV를 지웁니다. `PREVIEW`가 아니면 409 `BULK_JOB_STATUS_CONFLICT`.

**POST `/api/bulk-jobs/{jobId}/reissue-passwords` · 안내문 다시 만들기**

- 200 `ListResponse<CredentialResponse>`(학년·반·번호 순). 본문 없음.
- `COMPLETED` 작업의 `CREATED` 계정 중 아직 한 번도 로그인하지 않은(`last_login_at IS NULL`) `ACTIVE` 계정에 임시 비밀번호를 새로 발급합니다. 이전 안내문의 비밀번호는 쓸 수 없게 됩니다. 이미 로그인한 학생은 빠지고, 필요하면 계정 조치의 임시 비밀번호를 씁니다.
- 실명을 pii에서 읽으므로 `IDENTITY_VIEWED` 1행(`CREDENTIAL_SHEET`), 계정마다 `PASSWORD_RESET`(`{"bulkJobId":3}`).
- `COMPLETED`가 아니면 409 `BULK_JOB_STATUS_CONFLICT`.
- 구현에서 정함(11/7): 해시는 트랜잭션 밖에서 만들고, 대상 계정 행을 ID 순으로 잠근 뒤 조건(`ACTIVE`, 로그인한 적 없음)을 다시 봅니다. 대상 계정의 로그인 실패 잠금도 지웁니다(계정 조치의 임시 비밀번호 발급과 같음). 대상이 없으면 200 빈 목록이고 감사도 남기지 않습니다.

**안내문과 내보내기 (SEC-11)**

- 안내문은 web이 반영·다시 만들기 응답으로 인쇄 화면을 그립니다. server는 이 영역에서 CSV·엑셀 파일을 내보내지 않습니다.
- web이 CSV 내려받기를 두면 `=`·`+`·`-`·`@`·탭·CR로 시작하는 칸 앞에 `'`를 붙입니다. server는 입력 단계에서 이런 이름을 막습니다(일괄 생성 `ERROR`, 교사 발급 `realName` 검증).
- 11/7 web은 CSV 내려받기를 만들지 않았습니다(CsvImport 대지에 머리글 양식 내려받기가 없음). 그래서 이스케이프를 적용할 곳이 아직 없고, 안내문은 인쇄 화면과 `window.print`로 냅니다.

| 수용 기준 | 이 API로 확인하는 방법 |
| --- | --- |
| ADM-03 30행 중 오류가 2행이면 28명 생성과 오류 사유 표시 | 업로드 응답 `rows`의 `ERROR` 2개와 `message`, 반영 응답 `credentials` 28개, `job.createdCount = 28`·`errorCount = 2` |
| ADM-03 같은 파일을 다시 올려도 중복 생성 없음 | 같은 키 → 같은 작업 200. 새 키로 같은 파일 → 모든 행 `SKIPPED`, 반영해도 `createdCount = 0`. 두 작업을 동시에 반영해도 학적 중복 없음(조건부 UPDATE, 학교 잠금) |
| ADM-03 작업 기록 저장 | `bulk_job` 행과 `row_results`, 감사 `BULK_ACCOUNTS_CREATED`, 작업 기록 목록에 나옴 |
| ADM-03 로그인 ID가 모두 `입학년도 4자리 + 숫자 5자리`이고 서로 다름 | `credentials[].loginId`가 모두 `^\d{9}$`, 앞 4자리 = 학년도 − 학년 + 1, 서로 다름 |
| SEC-11 수식으로 시작하는 이름이 실행되지 않음 | `=1+1` 이름 행이 `ERROR`, web 내보내기 이스케이프 테스트(web에 CSV 내보내기가 생길 때) |

## 실시간 메시지

이 영역은 STOMP 메시지를 보내거나 받지 않습니다. 해제된 세션의 STOMP 연결은 README 'server가 강제하는 규칙'의 '세션이 사라짐'대로 닫히고, 일괄 반영은 동기 응답이라 완료 알림이 없습니다.

## 새로 만들거나 바꿀 DTO

`LoginRequest`·`ChangePasswordRequest`는 동결이고, `UserResponse`에는 필드만 더합니다(README '호환되는 변경'). 아래 다른 기존 DTO는 web이 아직 쓰지 않아 지금 바꿉니다.

**`UserResponse`** (필드 추가)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `otherSessionCount` | Int | 이 계정의 다른 활성 세션 수(AUTH-02). 로그인·`/me`·비밀번호 변경 응답에서 채움. 0이면 경고 없음 |
| `realName` | String? | 본인 실명(NFR-06). 로그인·`/me`·비밀번호 변경 응답에서 채움. `pii.user_identity`에 실명이 없는 계정(플랫폼 관리자 등)은 `null`이고 web은 `nickname`을 씀. 감사 없음('실명 조회 규칙') |

**`LoginCodeRequest`** (새)

| 필드 | 타입 | 검증 |
| --- | --- | --- |
| `loginId` | String | `@NotBlank`, 30자 이하 |
| `code` | String | `^[0-9]{6}$` |

**`LoginCodeResponse`** (새) · 교사 화면에 크게 보여 줄 값

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `code` | String | 이 응답에서만 |
| `expiresAt` | Instant | 만료 시각(발급 + 10분, 제안값) |

**`CreateTeacherRequest`** (바꿈)

| 바꾸는 점 | 이유 |
| --- | --- |
| `schoolId` 제거 | 학교는 경로로 받음(README '경로와 메서드') |
| `loginId` 검증을 `^[a-z][a-z0-9._-]{3,29}$`로 | 학생 ID(숫자 9자리)와 겹치지 않게 |
| `realName` 첫 글자 `=`·`+`·`-`·`@`·공백·탭 금지, 줄바꿈 금지(`^[^=+@\s-].*$`, 구현에서 정함(11/5)) | SEC-11 |

**`CreateBulkJobRequest`** (필드 추가): multipart 폼 칸으로 받고, KDoc의 '학교 - 요청 교사의 학교'를 '학교 - 경로'로 고칩니다(관리자 대행).

| 필드 | 타입 | 검증 |
| --- | --- | --- |
| `file` | 파일(바이너리) | 필수. 위 '파일 검사' |
| `schoolYear` | Short | 필수, 2000~2100 |
| `targetSectionId` | Long? | 선택, 양수 |
| `idempotencyKey` | UUID | 필수 |

구현에서 `file`(`MultipartFile`) 칸을 더했습니다(구현에서 정함(11/7)). 파일과 나머지 칸을 `@RequestPart`·`@ModelAttribute`로 나눠 받으면 springdoc이 폼 칸을 객체 안에 넣거나 필수 표시를 빼서, web의 orval이 `FormData`로 보낼 수 없었기 때문입니다. 주고받는 multipart 칸의 이름과 형식은 설계와 같습니다.

**`BulkJobResponse`** (바꿈): `rowResults`를 빼고 아래 수를 더합니다. 행은 `BulkJobDetailResponse.rows`로 타입을 갖춰 주고, 목록 응답을 가볍게 합니다.

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `readyCount` | Int | `PREVIEW`일 때 만들 행 |
| `createdCount` | Int | |
| `skippedCount` | Int | |
| `errorCount` | Int | |

**`UserIdentityResponse`** (필드 그대로): 이메일을 `null`로 만드는 생성 함수를 더하고, KDoc의 '생성마다 감사'를 '실명 조회 서비스를 거쳐 응답 하나에 감사 1행'으로 고칩니다.

**`CreateTeachersRequest`** (새)

| 필드 | 타입 | 검증 |
| --- | --- | --- |
| `teachers` | `List<CreateTeacherRequest>` | 1~50개, `@Valid` |

**`CredentialResponse`** (새) · 안내문 한 줄(교사 발급, 일괄 반영, 다시 만들기)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `userId` | Long | |
| `loginId` | String | |
| `realName` | String | |
| `temporaryPassword` | String | 이 응답에서만 |
| `row` | Int? | 일괄 생성 파일 행 번호. 교사 발급은 `null` |
| `grade`, `classNo`, `studentNo` | Short? | 학생 학적. 교사는 `null` |

**`TemporaryPasswordResponse`** (새)

| 필드 | 타입 |
| --- | --- |
| `userId` | Long |
| `loginId` | String |
| `temporaryPassword` | String |

**`AccountResponse`** (새) · 계정 목록 한 줄. 실명과 함께 나가므로 `nickname`을 싣지 않습니다(`UserResponse`는 동결된 `/api/auth/**`에만).

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | Long | |
| `loginId` | String | |
| `accountType` | `AccountType` | |
| `status` | `AccountStatus` | |
| `mustChangePassword` | Boolean | |
| `lastLoginAt` | Instant? | |
| `createdBy` | Long? | 만든 교사·관리자 |
| `identity` | `UserIdentityResponse?` | 실명. 신원 정보가 없으면 `null`. `email`은 관리자에게만 |
| `academicRecord` | `AcademicRecordResponse?` | 학생은 요청 학년도 학적, 교사는 `null` |
| `manageable` | Boolean | 호출자가 이 계정에 ADM-05 조치를 할 수 있는지 |

활성 세션·실패 잠금 상태는 싣지 않습니다. 행마다 Redis를 불러야 하고, 세션 해제·잠금 해제가 '없어도 성공'이라 화면은 조치 버튼을 늘 보입니다. 필요해지면 필드 추가(호환)로 넣습니다.

**`BulkJobDetailResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `job` | `BulkJobResponse` | |
| `rows` | `List<BulkJobRowResponse>` | 행 번호 순 |

**`BulkJobApplyResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `job` | `BulkJobResponse` | |
| `rows` | `List<BulkJobRowResponse>` | 행 번호 순 |
| `credentials` | `List<CredentialResponse>` | `CREATED` 행만, 학년·반·번호 순 |

**`BulkJobRowResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `row` | Int | 파일 행 번호(머리글 = 1). CSV는 레코드 번호(빈 줄도 셈), 엑셀은 시트 행 번호(구현에서 정함(11/7)) |
| `result` | `BulkRowResult` | |
| `message` | String? | `ERROR`·`SKIPPED` 사유 |
| `userId`, `loginId` | Long?, String? | `CREATED`·`SKIPPED` 행 |
| `grade`, `classNo`, `studentNo` | Short? | 업로드·반영 응답은 파일 값(읽지 못했으면 `null`), GET 상세는 `CREATED`·`SKIPPED` 행의 학적 |
| `realName` | String? | 업로드·반영 응답에만(파일 값). GET 상세는 `null` |

**`BulkRowResult`** (새 열거형): `READY`, `CREATED`, `SKIPPED`, `ERROR`, `MATCHED`, `WITHDRAW_CANDIDATE`. 뒤의 둘은 학년도 전환용이라 지금 응답에 나오지 않지만, web은 README '받는 쪽 규칙'대로 기본 처리를 둡니다.

목록은 README의 `ListResponse<T>`·`PageResponse<T>`를 씁니다.

## 오류 코드

기존 `ACCOUNT_LOCKED`(403)는 관리자·교사가 잠근 계정이고, 시간이 지나면 풀리는 `LOGIN_TEMPORARILY_LOCKED`와 구분합니다. 화면 안내(문의 vs 기다리기)가 다르기 때문입니다.

| 코드 | 상태 | 문구(해요체) | 언제 |
| --- | --- | --- | --- |
| `LOGIN_TEMPORARILY_LOCKED` | 429 | 비밀번호를 여러 번 틀려서 잠시 로그인할 수 없어요. 선생님께 로그인 코드를 받으면 바로 들어갈 수 있어요. | 로그인, 비밀번호 변경. 연속 실패 잠금 중(AUTH-07), `Retry-After` 헤더 |
| `LOGIN_CODE_INVALID` | 401 | 로그인 코드가 맞지 않거나 시간이 지났어요. 선생님께 새 코드를 받아 주세요. | 일회용 코드 로그인. 없는 ID, 탈퇴 계정, 코드 없음·만료·틀림, 5번 틀려 지운 코드(AUTH-08) |
| `LOGIN_ID_TAKEN` | 409 | 이미 쓰고 있는 아이디예요. | 교사 계정 발급 |
| `ACCOUNT_WITHDRAWN` | 409 | 탈퇴한 계정이에요. | 탈퇴 계정에 임시 비밀번호·로그인 코드·잠금·해제·탈퇴 |
| `TEACHER_STILL_ASSIGNED` | 409 | 담당하는 분반이 있는 교사예요. 먼저 담당 교사를 바꿔 주세요. | 교사 탈퇴 |
| `BULK_JOB_STATUS_CONFLICT` | 409 | 지금 작업 상태에서는 할 수 없어요. 새로 고친 뒤 다시 확인해 주세요. | 반영·취소(`PREVIEW` 아님), 안내문 다시 만들기(`COMPLETED` 아님) |
| `BULK_JOB_EXPIRED` | 409 | 미리보기 기간이 지났어요. 파일을 다시 올려 주세요. | 반영. 정리본이 수명 규칙(1일, infra `s3-lifecycle.sh` - 11/29)으로 지워졌고 작업이 아직 `PREVIEW` |

## 확장 지점

| 다음 단계 기능 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| ADM-04 학년도 전환 | 업로드 요청에 nullable `jobType`(없으면 `ACCOUNT_CREATE`), 졸업·전출 후보 확인은 `POST /api/bulk-jobs/{jobId}/...` 동작 추가 | `bulk_job.job_type`, `BulkRowResult`의 `MATCHED`·`WITHDRAW_CANDIDATE` 자리가 있고, nullable 요청 필드 추가는 호환. 오래 걸리면 그 유형만 202 비동기로 |
| 학교 관리자 | 권한 키 배정 표에 열 추가(`TEACHER_ACCOUNT_MANAGE`·`ACCOUNT_STATUS_MANAGE`·`ACCOUNT_WITHDRAW`·`ACCOUNT_LOOKUP` @ 학교) | 만들기·목록이 `/api/schools/{schoolId}/...` 아래라 범위 검사만 바뀌고 경로는 그대로 |
| 개인정보 동의·파기 | 동의 화면과 `pii.consent_record` 쓰기, 탈퇴 계정 실명 파기 | 실명은 `identity.pii` 한 곳에서만 읽고, 동의 확인은 `Consents.has` 하나, 업로드 정리본은 수명 규칙으로 지워짐 |
| 외부 연동(SSO, 나이스 명단) | `/api/auth/` 아래 새 로그인 경로, 학적 채우기는 일괄 작업 유형 추가 | 활성 세션·실패 잠금·감사가 로그인 방식과 무관한 서비스라 그대로 재사용 |
| 태블릿 앱 | `login_history.client_type = TABLET_APP`을 요청 헤더(예: `X-Client-Type`)로 판별 | 동결된 `LoginRequest`를 바꾸지 않음 |
| ADM-11 학기 마감 | 마감 분반을 `targetSectionId`로 고르면 409 `SECTION_ARCHIVED`(organization.md 코드) | 분반 확인을 organization `SectionAccess`에 맡기고, 오류 코드 추가는 호환 |
| OPS-04 시스템 상태 | 활성 세션 수 | `session:user:*` 집합으로 셀 수 있음 |
| 보기 설정 계정 저장(design-system.md 가정) | `GET`·`PUT /api/me/preferences`, `app_user`에 JSON 컬럼 하나 | 4주는 web이 `localStorage`에 기기별로 둡니다(결정됨(11/29), 키에 `userId`를 넣어 같은 컴퓨터의 다른 학생과 섞지 않음). 경로·컬럼 추가라 호환 |

## 결정과 이유

- **반영은 동기 200:** 초기 비밀번호를 저장하지 않고 한 번만 주려면 반영과 응답이 같은 요청이어야 합니다. 300행 상한이면 10초 안에 끝나(11/7 로컬 측정 7.7~7.9초) 비동기 작업·상태 조회·재시작 복구가 필요 없습니다.
- **비밀번호를 잃어버리면 다시 발급:** Redis 임시 보관도 평문 보관이라 쓰지 않고, 아직 로그인하지 않은 계정만 새로 발급합니다.
- **업로드는 네 칸만, 반영·취소 뒤 삭제, 늦어도 1일:** 학교 명단 파일에는 생년월일 같은 칸이 있을 수 있습니다(NFR-06). 화면을 닫아 남은 미리보기도 저장소 수명 규칙이 지워, 정리 작업 코드 없이 실명 파일이 pii 밖에 기한 없이 남지 않습니다. 미리보기 실명이 업로드·반영 응답에만 있는 것도 GET 상세에서 다시 주려면 파일을 남기거나 pii를 읽어야 하기 때문입니다.
- **동시 세션은 거부하지 않고 경고(사용자 결정, 11/2):** 로그인을 막으면 수업 중 컴퓨터를 옮긴 학생이 교사의 해제를 기다려야 합니다. 살아 있는지는 세션 저장소로 판단하고(TTL만 믿으면 오래 쓰는 세션에서 키가 먼저 사라짐), `/me`에도 실어 먼저 로그인한 브라우저도 다음 화면에서 경고를 봅니다.
- **실패 잠금은 로그인 ID 기준, 수치는 설정값:** 명세(같은 공인 IP)와 계정 존재 비노출 때문입니다. 5번·10분(사용자 결정, 11/2)은 설정값으로 두고 API 계약에 넣지 않아, 바꿔도 web을 고치지 않습니다.
- **일회용 코드는 비밀번호와 따로(사용자 결정, 11/2):** 잠긴 학생이 그 수업에 바로 들어가게 하는 것이 목적이라 비밀번호 변경 화면을 거치지 않습니다. 코드가 6자리로 짧은 대신 10분·한 번·5번 오입력으로 묶고, 새 경로로 두어 동결된 `LoginRequest`를 바꾸지 않습니다.
- **로그인 폭주는 IP가 아니라 해시 동시 실행 수로 막음:** IP 제한은 한 교실(같은 공인 IP)을 함께 막을 수 있고, 계정 잠금은 ID를 바꾸는 요청을 막지 못합니다. `Semaphore` 하나라 Nginx 설정 없이 로컬에서도 같고, 한 반의 동시 로그인이 기다리는 시간은 1주에 측정합니다. 없는 ID의 `login:fail` 키는 잠금 시간 TTL로 사라집니다.
- **실명 경로를 몇 곳으로 줄이고 응답당 감사 1행:** 자주 오는 응답은 `userId`만 담아 감사 로그가 넘치지 않게 하고, 실명이 나가는 곳을 표 하나로 확인할 수 있게 했습니다.
- **실명 조회 GET의 감사 기록:** README '경로와 메서드'의 GET 규칙(열람 감사는 상태 변경이 아님)을 따릅니다(organization.md의 명단 GET도 같음).
- **목록은 identity, 배정은 organization:** 계정·학적·실명이 identity에 있으므로 후보를 고르는 목록은 여기서, 넣고 빼는 일은 organization이 합니다. 두 목록은 조회 전용 키 `ACCOUNT_LOOKUP`(README)으로 검사해, 계정 유형으로 거르지 않고 학교 관리자를 도입할 때 배정 표만 바꿉니다.
- **조치는 동사 경로 + 204:** README대로 PATCH를 쓰지 않고, 실명이 든 계정 정보를 돌려주지 않아 조치마다 실명 감사가 생기지 않습니다.
- **교사 발급은 한 경로, 전부 아니면 전무:** 관리자 화면에서 한 명과 여러 명을 같은 코드로 처리하고, 일부만 만들어진 상태를 화면이 다루지 않게 합니다.
