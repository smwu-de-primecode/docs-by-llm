# 코드 문서·원격 편집 API

2026-11-02 작성 · 공통 규칙(경로, 상태 코드, 오류, 데이터 형식·차시 ID, 목록, 빈도 제한, 권한 표기, 하위 호환, 내부 API)은 [README](README.md)를 따릅니다.

| 항목 | 내용 |
| --- | --- |
| 요구사항 | LIVE-05~07 (함께 지키는 것: PRIMM-07 시작 코드, DASH-03 제외 규칙, AUTH-05, NFR-02·04·05, SEC-02·04·06·08·13) |
| server 패키지 | `workspace` (내부 API 보안 설정은 `shared`) |
| 관련 테이블 | 쓰기: `code_document` / audit 서비스로 쓰기: `audit_log`의 `CODE_LOCKED`·`CODE_UNLOCKED` / 다른 서비스로 읽기: `problem_version`, `programming_language`, `assignment`, `section_member`, `lesson_session` / `code_snapshot`은 다음 단계(LIVE-08·DASH-07) |
| Redis | `lesson:{lessonId}:edit-lock`(집합, 설계서의 `lesson:{sessionId}:edit-lock`), `collab:token:{token}`(문자열, TTL), Pub/Sub 채널 `collab:control` |
| 주차 | 3주차(11/16~11/17). 잠금을 강제하는 collab 쪽 방식은 1주차 스파이크 S2와 ADR-002를 따릅니다 |
| 구현 상태 | 11/16: 엔드포인트 요약의 공개 API 7개·내부 API 4개, 편집 잠금·차시 종료 자동 해제·`ACCESS_REVOKED`, 학생 web 수정·제작 편집기(동시 편집·커서·내 변경만 실행 취소·잠기면 읽기 전용과 Y.Doc 새로 만들기·언어 바꾸기 확인). 11/17: 교사 원격 편집 화면(web `RemoteEditPage` - 함께 고치기, 잠금·해제, 내 변경 되돌리기)과 학생 '선생님이 내 코드를 고치고 있어요' 띠. 디자인의 교사 실행 결과·학생 상태(접속·막은 입력 수)·학생에게 남길 메모는 API 가 없어 넣지 않았습니다. 메시지 형식은 `../contracts/stomp/code-documents.schema.json`·`../contracts/redis/collab-control.schema.json`. 11/21(엣지 케이스 web, server 그대로): 학생 collab 이 끊기면 수정·제작 편집기는 계속 쓰게 두고(다시 붙으면 Yjs 가 보냄) 제출만 막으며 한 줄 안내, 다시 붙은 `code-documents` 알림 연결에서 문서 조회의 `editLocked`로 끊긴 동안의 잠금·해제를 바로잡음(테스트·브라우저 확인). 교사 원격 편집 화면은 커서 정보(awareness)에 학생('학생' 이름표)이 없으면 '학생이 이 코드를 열고 있지 않아요 · 고친 내용은 저장돼요' 띠 - 디자인의 '오프라인'은 대시보드 접속 값이라 API 를 더 부르지 않고 이 문서 연결 여부로 대신함. 봇 리허설: 학생 30명 문서를 교사 스크립트가 잠그고 고침 → 잠긴 동안 학생 입력 30/30 거부, 해제 뒤 30/30 이어 씀, 교사 입력을 받은 지연 30건 p95 4ms(로컬 맥). 11/22: collab 코드 문서 5만 자 상한(`beforeHandleMessage`, `OWNER`만 - 넘은 문서에 보내면 그 연결을 닫고 교사는 줄일 수 있음)과 같은 사용자·문서 연결 3개(`onAuthenticate`), web 편집기 한도 5만 자(`CodeEditor` - 사용자 입력이 넘기면 버림), 보조 탭(AUTH-05)의 수정·제작 언어 바꾸기 막음, 커서 반대 방향(학생 → 교사 원격 편집 화면 '학생', 잠금 중 포함)을 브라우저로 확인, 시연 배포에 collab(`COLLAB_HOST=127.0.0.1`)·nginx `/collab`(동작 확인은 원격) |

## 개요

- **코드 문서**는 학생 한 명·문제 버전 하나에 하나입니다(`UNIQUE (user_id, problem_version_id)`). 학생이 수정·제작 활동에 들어가면 web이 문서를 확보하고(없으면 템플릿으로 만듦), 편집 중인 내용은 collab(Hocuspocus·Yjs)이 들고 있다가 내부 API로 server에 저장합니다. collab은 DB에 쓰지 않습니다.
- web은 연결할 때마다 **1회용 단기 토큰**을 REST로 받아 collab에 붙고, collab은 그 토큰을 server에 확인해 연결을 허락합니다(역할 `OWNER`·`OPERATOR`, 읽기 전용 여부).
- **원격 편집(LIVE-05):** 분반 운영이 학생 문서를 열고 진행 중인 차시에서 그 학생의 편집을 잠그면, server는 Redis 집합에 넣고 collab에 Pub/Sub로, 학생에게 STOMP로 알립니다. collab은 그 학생 연결을 읽기 전용으로 바꿔 학생의 변경을 거부합니다.
- 커서(LIVE-06)와 사용자별 실행 취소(LIVE-07)는 collab·web 몫이라 server API가 없고, server·collab이 보장할 것만 적습니다.

**범위**(README 범위 표에 더하는 것)

| 범위 | 뜻 |
| --- | --- |
| 문서의 분반 운영 | 두 사람(호출자 `TEACHER`·`ASSISTANT`, 문서 주인 `STUDENT`)의 organization `sectionIdsOf(userId, roles)`가 겹치는 분반 중 learning `assignmentsOf(sectionId)`에 문서의 문제 버전(기본 과제 또는 진로 대상)이 있는 분반의 운영. 그 버전을 과제로 두지 않은, 학생이 듣는 다른 과목 분반의 운영은 해당하지 않습니다(SEC-08). 문서 하나 조회·토큰 발급·토큰 확인의 `OPERATOR` 재확인이 이 판정 함수 하나를 씁니다 |

## 엔드포인트 요약

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/assignments/{assignmentId}/code-documents` | 내 코드 문서 확보(없으면 만듦) | 분반 학생 | LIVE-05, PRIMM-07 | 3주 |
| GET | `/api/assignments/{assignmentId}/code-documents?userId=` | 학생 한 명의 이 과제 문서 | `CLASS_RECORD_VIEW @ 분반 운영` | LIVE-05 | 3주 |
| GET | `/api/code-documents/{documentId}` | 문서 하나(저장된 코드, 언어, 잠금 여부) | 본인, `CLASS_RECORD_VIEW @ 문서의 분반 운영` | LIVE-05 | 3주 |
| PUT | `/api/code-documents/{documentId}/language` | 언어 바꾸기 | 본인 | JUDGE-01 | 3주 |
| POST | `/api/code-documents/{documentId}/collab-tokens` | collab 연결 토큰 발급 | 본인, `LESSON_OPERATE @ 문서의 분반 운영` | LIVE-05~07, SEC-08 | 3주 |
| POST | `/api/lessons/{lessonId}/edit-locks` | 학생 편집 잠금 | `LESSON_OPERATE @ 분반 운영` | LIVE-05 | 3주 |
| DELETE | `/api/lessons/{lessonId}/edit-locks/{userId}` | 편집 잠금 해제 | `LESSON_OPERATE @ 분반 운영` | LIVE-05 | 3주 |
| POST | `/internal/collab/tokens/verify` | 연결 토큰 확인(1회 소비) | `X-Internal-Token` | LIVE-05, SEC-08 | 3주 |
| GET | `/internal/collab/documents/{documentId}` | 문서 상태 읽기 | `X-Internal-Token` | LIVE-05, NFR-05 | 3주 |
| PUT | `/internal/collab/documents/{documentId}` | 문서 상태 저장 | `X-Internal-Token` | NFR-05 | 3주 |
| GET | `/internal/collab/users/{userId}/edit-lock` | 학생 잠금 여부 다시 읽기 | `X-Internal-Token` | LIVE-05 | 3주 |

- 본인도 문서의 분반 운영도 아니면 404입니다(README '오류'). 학생 동작(확보·언어 바꾸기)을 분반 운영이 부르거나, 교사 동작(학생 문서 목록·잠금)을 학생이 부르면 403입니다.
- 내부 API는 README '내부 API'대로 세션·CSRF 없이 `X-Internal-Token`만 봅니다. 지금 `SecurityConfig`는 `/api/**`와 몇몇 공개 경로 밖을 모두 막으므로(`anyRequest().denyAll()`), `/internal/collab/**`용 `SecurityFilterChain`을 따로 두고(세션 없음, CSRF 끔) 헤더 값을 `MessageDigest.isEqual`로 비교합니다. 헤더가 없거나 틀리면 401 `UNAUTHENTICATED`입니다.

**빈도 제한**(제안값, SEC-13)

| 이름 | 한도 | 창 | 넘을 때 |
| --- | --- | --- | --- |
| `collab-token` | 사용자당 30회 | 60초 | 429 `RATE_LIMITED` |
| `edit-lock` | 사용자당 5회 | 1초 | 429 `RATE_LIMITED` |

## 엔드포인트 상세

### 내 문서 확보 `POST /api/assignments/{assignmentId}/code-documents`

- **요청·응답:** `CreateCodeDocumentRequest` → 201 `CodeDocumentResponse`(새로 만듦), 200(이미 있음).
- **오류:** 409 `PROBLEM_VERSION_NOT_AVAILABLE`(execution.md 코드).
- **범위:** execution.md '공통 접수 조건'과 같은 순서입니다. 과제 분반(learning `assignmentInfo(assignmentId)`)의 분반 구성원이 아니면 404, 분반 운영이면 403, 공개 전 과제면 404, learning `canSolve(호출자, assignmentId, problemVersionId)`가 `NONE`이면 404, `CANCELLED`(취소된 도전·연습 문제)면 409 `PROBLEM_VERSION_NOT_AVAILABLE`입니다.
- **규칙**
  1. (호출자, `problemVersionId`) 문서가 있으면 그대로 200입니다. 요청의 `language`는 무시합니다(언어는 아래 PUT으로만 바꿈).
  2. 없으면 언어를 정합니다. `language`, 또는 null이면 허용 ∩ 활성 언어 중 `allowed_languages`의 첫 번째입니다. 허용 밖이면 400 `VALIDATION_FAILED`(`language`).
  3. 시작 코드는 그 언어의 `starter_code`(없으면 빈 문자열)입니다(PRIMM-07). 11/28 까지는 learning `codeStart`가 `EMPTY`(제작만 있는 버전)면 빈 문자열이었고, 11/29 사용자 결정으로 활동과 관계없이 템플릿 코드로 만듭니다(server `bb4daa7`). 이미 있는 문서는 그대로 200 입니다.
  4. `yjs_state` = 빈 바이트, `plain_text` = 시작 코드로 `INSERT … ON CONFLICT (user_id, problem_version_id) DO NOTHING` 한 뒤 다시 읽습니다. 두 탭이 동시에 불러도 문서는 하나이고, 실제로 넣은 요청만 201입니다(SEC-04).
- 빈 `yjs_state`는 'Yjs 상태가 아직 없음' 표시입니다. server는 Yjs를 해석하거나 만들지 않고, collab이 처음 불러올 때 `plain_text`로 채웁니다(아래 '문서 상태 읽기').
- **부르는 때(web):** 학생이 풀이 화면의 수정·제작 활동에 처음 들어갈 때(제안). 예측·실행·조사 단계는 `solve-view`의 `starterCode`를 읽기 전용으로 씁니다(→ [learning.md](learning.md)).

### 학생 문서 목록 `GET /api/assignments/{assignmentId}/code-documents?userId={studentId}`

- **응답:** 200 `{ "items": CodeDocumentResponse[] }`. 그 학생 문서 중 이 과제의 문제 버전들(learning `assignmentInfo(assignmentId)`의 `problemVersionId`와 진로 대상 버전들)에 해당하는 것만입니다. 길이가 정해진 목록(최대 3개)입니다. 순서는 기본 과제 문서가 먼저이고 그 뒤에 진로 대상 문서입니다(11/23 PRIMM-10 검토 - web 원격 편집이 첫 문서를 열어서, 순서가 없으면 진로 문서가 먼저 올 수 있었음).
- `userId`는 필수(없으면 400 `VALIDATION_FAILED`)이고, 이 과제 분반의 현재 수강 학생이 아니면 404입니다.
- 학생이 아직 수정·제작 활동에 들어가지 않았으면 `items`가 비어 있고, web은 '아직 코드를 쓰지 않았어요'를 보여 줍니다. 분반 운영은 학생 문서를 만들지 않습니다.
- **교사 원격 편집 순서(web):** 이 목록 → 토큰 발급 → collab 연결(`OPERATOR`) → 고칠 때 잠금 → 다 고치면 해제.

### 문서 하나 `GET /api/code-documents/{documentId}`

- **응답:** 200 `CodeDocumentResponse`. `plainText`는 마지막 저장 시점의 코드라 collab의 현재 내용보다 최대 저장 주기만큼 늦습니다.
- `editLocked`는 문서 주인이 지금 진행 중인 차시에서 잠겨 있는지입니다. 학생 web은 STOMP를 다시 연결했거나 대표 탭이 바뀐 뒤 이 값으로 '선생님이 고치는 중' 띠를 맞춥니다(README 'STOMP는 알림이고 기준은 REST').
- 학생에게 숨길 값이 없습니다(본인 코드). 잠근 사람과 실명은 싣지 않습니다.

### 언어 바꾸기 `PUT /api/code-documents/{documentId}/language`

- **요청·응답:** `UpdateCodeLanguageRequest` → 200 `CodeDocumentResponse`.
- **오류:** 409 `EDIT_LOCKED`.
- **규칙**
  - 문서 주인만 부릅니다. 문서 문제 버전의 허용 ∩ 활성 언어가 아니면 400 `VALIDATION_FAILED`(`language`), 같은 언어면 바꾸지 않고 200입니다.
  - server는 `language` 컬럼만 바꿉니다. 문서가 문제 버전당 하나라 코드는 새 언어의 템플릿으로 바뀌고, 그 텍스트는 web이 넣습니다(아래 '템플릿 초기화'). web은 먼저 '지금 코드가 지워져요' 확인 대화상자를 띄우고, 200을 받은 뒤에 텍스트를 바꿉니다.
  - 응답의 `plainText`는 아직 이전 코드이고, collab이 새 텍스트를 저장하면 바뀝니다.
  - `CodeDocument.language`를 `val`에서 `var`로 바꿉니다.

### 템플릿 초기화 (API 없음)

- 학생이 '처음 코드로'를 누르거나 언어를 바꾸면, web이 `solve-view`의 `starterCode[language]`(11/29 부터 `codeStart`가 늘 `STARTER`)로 편집기 내용을 통째로 바꿉니다. REST 호출은 없습니다.
- 편집기 트랜잭션으로 넣되 `userEvent`를 붙이지 않습니다. 그래서 DASH-03 측정에서 빠지고(아래 'DASH-03 제외 규칙'), 학생 본인의 실행 취소로 되돌릴 수 있습니다(LIVE-07).
- 잠긴 동안에는 편집기가 읽기 전용이고, 조작한 클라이언트가 보내도 collab이 거부합니다.

### 연결 토큰 발급 `POST /api/code-documents/{documentId}/collab-tokens`

- **요청·응답:** 본문 없음 → 201 `CollabTokenResponse`.
- **오류:** 429 `RATE_LIMITED`(`collab-token`).
- **역할:** 문서 주인이면 `OWNER`, 아니고 `LESSON_OPERATE @ 문서의 분반 운영`이면 `OPERATOR`, 둘 다 아니면 404입니다. 진행 중인 차시가 없어도 발급합니다(제안).

| 항목 | 값 |
| --- | --- |
| 형식 | `SecureRandom` 32바이트를 base64url로 만든 불투명 문자열. 서명·JWT를 쓰지 않음 |
| 담는 것 | Redis `collab:token:{token}` = `{documentId, documentName, userId, role}`(JSON). 만료는 키 TTL |
| 수명 | 60초(제안값). 연결을 시작할 때만 쓰고, 연결이 열린 뒤에는 토큰과 무관 |
| 재사용 | 1회용. 확인할 때 `GETDEL`로 지우므로 같은 토큰으로 두 번째 연결은 401 |
| 전달 | Hocuspocus 인증 메시지로 보냄. URL에 넣지 않아 접속 로그에 남지 않음 |

- web은 Hocuspocus provider의 `token`에 이 API를 부르는 함수를 넘겨, 다시 연결할 때마다 새 토큰을 받습니다.
- **여러 탭(AUTH-05):** server는 탭을 구분하지 않습니다. 대표 탭만 토큰을 받아 collab에 연결하고, 보조 탭은 편집기를 읽기 전용으로 둡니다(web). collab은 같은 사용자·문서 연결을 3개까지만 받습니다(제안값, 대표 탭이 바뀌는 순간과 교사 창 여러 개 허용. 11/22 구현: `onAuthenticate`에서 이미 3개면 거절, collab 한 대 안에서만 세어 2대면 근사값). 11/18 구현: 보조 탭은 `useCollabCode({ connect: false })`로 문서만 확보해 저장된 `plainText`를 읽기 전용 편집기로 보이고(collab·잠금 알림 연결 없음), 제출 버튼을 막고 '다른 탭에서 수업에 참여하고 있어요' 띠를 보입니다. 대표 탭을 닫아 이 탭이 대표가 되면 연결해 편집할 수 있습니다. 보조 탭의 코드는 연 때의 저장본이라 대표 탭 입력이 실시간으로 보이지 않습니다. 11/22: 보조 탭은 수정·제작 언어 세그먼트도 지금 언어 외를 막아 코드 문서 언어를 바꾸지 못합니다.

### 편집 잠금 `POST /api/lessons/{lessonId}/edit-locks`

- **요청·응답:** `CreateEditLockRequest` → 204.
- **오류:** 409 `LESSON_ALREADY_ENDED`(→ [lesson.md](lesson.md) 코드), 429 `RATE_LIMITED`(`edit-lock`).
- **규칙**
  1. 호출자가 차시 분반의 분반 운영인지, 차시가 진행 중인지 lesson `lessonInfo(lessonId)`(`lesson.sectionId`, `lesson.endedAt`)로 확인합니다. `userId`가 그 분반의 현재 수강 학생이 아니면 404입니다.
  2. 이미 집합에 있으면(`SISMEMBER`) 아무것도 하지 않고 204입니다(멱등).
  3. 없으면 한 트랜잭션에서 감사 로그 `CODE_LOCKED`(`target_user_id`, `section_id`, `detail` `{"lessonId": 12}`)를 넣고 `SADD lesson:{lessonId}:edit-lock {userId}`(키 TTL 12시간, lesson 상태 키와 같은 제안값)를 한 뒤 커밋합니다. 동시에 두 번 오면 감사 로그가 두 줄 남을 수 있습니다(허용).
  4. 커밋 뒤 알립니다: Pub/Sub `EDIT_LOCK_CHANGED`, 학생 STOMP `EDIT_LOCK_CHANGED`(`locked: true`).
- 잠금 단위는 '그 차시의 그 학생'입니다(설계서 키). 그 학생의 모든 문서가 읽기 전용이 됩니다.
- 교사·조교 모두 잠그고 풀 수 있고, 누가 잠갔든 한 번 풀면 풀립니다.

### 잠금 해제 `DELETE /api/lessons/{lessonId}/edit-locks/{userId}`

- **응답:** 204. 권한·범위 검사는 잠금과 같고, 끝난 차시면 아무것도 하지 않고 204입니다(멱등). web이 화면을 닫으며 보내는 해제가 실패로 보이지 않게 하기 위해서입니다.
- 잠금과 같은 순서로 감사 로그 `CODE_UNLOCKED`, `SREM`, 커밋 뒤 알림(`locked: false`)입니다.
- 진행 중인 차시면 잠금 집합에 없어도 학생 STOMP `EDIT_LOCK_CHANGED`(`locked: false`)와 Pub/Sub `collab:control` `EDIT_LOCK_CHANGED`를 늘 보냅니다(11/29 사용자 결정, server `cd99c59`). Redis 가 잠금 집합을 잃으면 collab 은 다시 읽어 쓰기 가능이 되지만, STOMP 가 끊기지 않은 학생 화면은 해제 알림을 받지 못해 읽기 전용 표시가 남던 것(11/28 확인)을 교사의 해제 한 번으로 맞추기 위해서입니다. 집합에 없을 때의 해제는 바뀐 잠금이 없어 감사 `CODE_UNLOCKED`를 남기지 않습니다. 메시지 형식(contracts)은 그대로입니다.
- **자동 해제:** `LessonEndedEvent`를 받으면 그 차시 집합의 학생마다 해제 알림을 보내고 키를 지웁니다. 두 번 받아도 집합이 비어 있어 결과가 같습니다. 이때 감사 로그는 남기지 않습니다(차시 종료 기록으로 충분, 제안). `SectionMembershipChanged`(`REMOVED`, `STUDENT`)를 받으면 그 분반 진행 중 차시의 집합에서도 뺍니다.
- web은 교사가 원격 편집 화면을 닫을 때 해제합니다. 잊어도 차시가 끝나면 풀립니다.

### 연결 토큰 확인(내부) `POST /internal/collab/tokens/verify`

- **부르는 곳:** collab `onAuthenticate`. **요청·응답:** `VerifyCollabTokenRequest` → 200 `CollabConnectionResponse`.
- **오류:** 401 `COLLAB_TOKEN_INVALID`(없음·만료·이미 씀·문서 이름 불일치), 403 `FORBIDDEN`(발급 뒤 권한이 사라짐). collab은 둘 다 연결을 거절합니다.
- **규칙**
  1. `GETDEL collab:token:{token}`. 없으면 401입니다. 요청의 `documentName`이 토큰의 것과 다르면 401입니다(토큰은 이미 지워짐).
  2. 권한을 다시 봅니다. `OWNER`는 계정이 `ACTIVE`인지, `OPERATOR`는 아직 문서의 분반 운영인지(위 '문서의 분반 운영' 판정).
  3. `readOnly` = 역할이 `OWNER`이고 문서 주인이 진행 중인 차시에서 잠겨 있음. `OPERATOR`는 항상 쓰기 가능입니다.
- 응답에 실명·닉네임을 넣지 않습니다. 커서 이름표는 web이 역할로 정하고('선생님'·'학생'), collab 이 awareness 의 `user` 가 그 연결 역할의 고정 값(이름·색)인지 검사해 다르면 다른 연결에 전달하기 전에 그 연결을 닫습니다(LIVE-06·SEC-01, 11/11 침해 테스트에서 학생이 '선생님'으로 바꿀 수 있던 것을 막음). 연결 하나는 자기 awareness clientID(처음 올린 것 하나)의 상태만 올릴 수 있어 다른 clientID 를 올리면 그 연결이 닫히고, 다른 사용자가 먼저 올린 clientID 를 올려도 보낸 연결이 닫힙니다. 남의 clientID 를 지우는 갱신은 정식 클라이언트도 보내므로 연결을 닫지 않고 그 부분만 뺍니다. 이 주인 기록은 collab 한 대 안에서만이라, collab 이 2대일 때 다른 collab 에만 붙은 사람의 clientID 로 새 연결이 처음 올리는 것은 막지 못하는 틈이 남습니다(시연 서버는 한 대, ADR-004).

### 문서 상태 읽기(내부) `GET /internal/collab/documents/{documentId}`

- **부르는 곳:** collab `onLoadDocument`. **응답:** 200 `CollabDocumentResponse`.
- `yjsState`가 비어 있으면(처음 여는 문서) collab이 `plainText`로 Yjs 문서를 채웁니다. clientID를 0으로 고정한 임시 Y.Doc에 텍스트를 넣어 만든 업데이트를 적용하므로, collab 두 대가 동시에 처음 불러와도 같은 항목이라 텍스트가 두 번 들어가지 않습니다. 채운 내용은 다음 저장 때 `yjsState`로 남습니다.
- **문서 이름과 구조(web·collab 약속):** 문서 이름은 `code-document:{documentId}`, 내용은 `Y.Text('code')` 하나입니다. 다른 공유 타입은 쓰지 않고, 늘릴 때 이름을 더합니다.

### 문서 상태 저장(내부) `PUT /internal/collab/documents/{documentId}`

- **부르는 곳:** collab `onStoreDocument`. **요청·응답:** `SaveCollabDocumentRequest` → 204.
- `yjs_state`, `plain_text`(`Y.Text('code')` 내용), `updated_at = now()`을 덮어씁니다. 상태 전체를 보내므로 같은 요청을 다시 보내도 결과가 같습니다.
- 크기는 `plainText` 200,000자, `yjsState` 4MB까지입니다(제안값). 넘으면 400 `VALIDATION_FAILED`입니다. 편집기 한도(50,000자, web이 입력을 막고 제출에서 검사 - 11/22 web `CodeEditor`가 사용자 입력이 한도를 넘게 늘리면 그 입력을 버림, 지우기·원격 편집은 그대로)보다 넉넉히 두어 정상 편집이 저장 실패로 사라지지 않게 합니다.
- collab 두 대가 같은 문서를 들고 있으면 자기 연결에서 변경을 받은 collab 만 저장합니다(11/27 Hocuspocus Redis 확장 4.7.1 - 다른 collab 에서 Redis 로 온 변경으로는 저장하지 않음). 두 대가 같은 문서를 함께 저장하려 하면 Redis 잠금(`{접두어}:code-document:{id}:lock`, 1초)을 못 잡은 쪽이 저장을 건너뛰고 다시 시도하지 않습니다. 상태 전체를 덮어쓰므로(나중 쓰기, 낙관적 락 없음) 건너뛴 변경은 다음 변경 때의 저장에 들어가지만, 즉시 저장(마지막 연결 끊김·종료·계속 입력 중 10초)이 겹친 뒤 아무도 더 고치지 않으면 그 마지막 변경이 DB 에 남지 않을 수 있습니다(collab `test/scale.test.ts` '(알려진 동작)', 보완하지 않고 그대로 두기로 결정됨(11/29)).
- 저장에서는 잠금을 검사하지 않습니다. 저장 내용에는 교사 변경이 섞여 있어 구분할 수 없고, 잠금은 collab이 연결 단위로 강제합니다.

### 잠금 다시 읽기(내부) `GET /internal/collab/users/{userId}/edit-lock`

- **응답:** 200 `EditLockStatusResponse`. 그 학생이 수강 중인 분반의 진행 중 차시 집합 중 하나에 있으면 `locked: true`입니다.
- **부르는 때:** collab이 Pub/Sub `EDIT_LOCK_CHANGED`를 받았을 때, 학생(`OWNER`) 연결이 생긴 직후(Hocuspocus `connected` 훅), collab의 Redis 구독이 다시 붙었을 때. 알림에는 값을 싣지 않고 이 API로 현재 값을 읽으므로 알림 순서가 바뀌거나 겹쳐도 결과가 맞습니다.

### 잠금 강제 흐름 (LIVE-05)

| 순서 | 누가 | 하는 일 |
| --- | --- | --- |
| 1 | 교사 web | 학생 문서 목록 → 토큰 → collab 연결(`OPERATOR`) → '고치기'를 누르면 잠금 POST |
| 2 | server | 감사 로그·Redis 집합 → 커밋 뒤 Pub/Sub `collab:control`에 `EDIT_LOCK_CHANGED {userId}`, STOMP `/user/queue/code-documents` |
| 3 | collab(모든 인스턴스) | 그 `userId`의 `OWNER` 연결이 있으면 잠금 다시 읽기 → `connection.readOnly = locked`. 그 뒤 그 연결이 보낸 문서 업데이트는 적용·전달하지 않음. awareness는 그대로 전달(LIVE-06) |
| 4 | 학생 web | 띠 표시, 편집기 읽기 전용, Y.Doc·provider·편집기를 새로 만듦(필수, ADR-002). 새 연결은 토큰 확인에서 `readOnly: true` |
| 5 | 교사 web | 고친 내용이 collab을 거쳐 학생 화면에 반영(NFR-02 p95 1초) |
| 6 | 해제 | DELETE → 같은 알림 → collab이 `readOnly = false` → 학생 web 띠 내림, 편집기 쓰기 가능 |

- 편집기 읽기 전용을 무시하고 Yjs 업데이트를 보내는 조작한 클라이언트도 3에서 막힙니다. 수용 기준의 확인 지점입니다.
- 잠금 뒤에 새로 붙는 학생 연결은 토큰 확인의 `readOnly`로 처음부터 읽기 전용입니다.
- **연결 직후 잠금 다시 읽기(필수, ADR-002):** 학생 연결이 생기면 collab이 잠금을 한 번 더 읽어 `readOnly`에 적용합니다. 토큰 확인 때는 잠기지 않았는데 문서를 불러오는 사이에 잠금 알림이 오면, 알림 때 그 연결이 아직 없어 적용할 곳이 없기 때문입니다. S2에서 이 다시 읽기를 끄면 그 학생 변경이 교사에게 전파되는 것을 확인했습니다.
- **Y.Doc 새로 만들기(필수, ADR-002):** 한 번 거부당한 Y.Doc은 해제 뒤에도 쓸 수 없습니다. Yjs는 클라이언트별 순번이 이어져야 적용하므로, 거부된 변경 뒤의 변경은 collab에서 대기하고 교사에게 보이지 않다가 그 Y.Doc이 다시 동기화하면 거부된 내용까지 함께 들어옵니다. 잠금 알림이 늦게 온 학생도 해당하므로 4의 학생 web은 잠금 알림을 받으면 새로 만듭니다.
- 연결 중 `readOnly` 바꾸기는 S2에서 통과해 채택했습니다(ADR-002, 잠금 발행부터 적용까지 p95 4.7ms). 연결을 닫고 읽기 전용으로 다시 붙이는 plan.md S2 대안은 쓰지 않습니다. Hocuspocus를 올렸을 때 `readOnly`가 새면 `beforeHandleMessage` 훅에서 메시지 종류를 보고 막는 방법(시험 안 함)을 씁니다.

### collab에 알리기 (Redis Pub/Sub)

- 채널 `collab:control`, 본문 JSON `{type, userId}`(→ '실시간 메시지'). 모든 collab 인스턴스가 구독하고 자기 연결에만 적용하며, 모르는 `type`은 버립니다(README '받는 쪽 규칙').
- collab은 Hocuspocus Redis 확장 때문에 이미 Redis에 붙어 있어 새 연결이 필요 없고, server 2대·collab 2대 어느 조합에서도 모든 collab이 받습니다(NFR-04). server가 collab에 HTTP로 알리지 않는 이유는 어느 인스턴스가 그 연결을 들고 있는지 server가 모르기 때문입니다.
- collab은 server의 Redis 키(`lesson:*`, `collab:token:*`)를 직접 읽지 않습니다. 둘 사이 약속은 이 채널과 내부 API뿐입니다.
- 구독이 끊긴 동안 온 알림은 사라지므로, 구독이 다시 붙으면 collab은 자기 `OWNER` 연결의 잠금을 모두 다시 읽습니다.
- `ACCESS_REVOKED {userId}`를 받으면 collab은 그 사용자의 연결을 모두 닫습니다. web은 새 토큰으로 다시 붙으려 하고, REST가 허락할 때만 붙습니다. server는 organization `SectionMembershipChanged`(`REMOVED`, `TEACHER`·`ASSISTANT`)와 identity `SessionsReleased(userIds)`(`AFTER_COMMIT`, AUTH-04 차시 종료 일괄 해제와 ADM-05 세션 해제·잠금·탈퇴·임시 비밀번호)를 받으면 보냅니다.

### 저장 주기와 복구 (NFR-05)

| 상황 | 동작 |
| --- | --- |
| 저장 주기 | Hocuspocus `debounce` 2초, `maxDebounce` 10초(제안값). 마지막 연결이 끊기면 바로 저장 |
| collab 한 대가 죽음 | 브라우저가 Y.Doc을 들고 있으므로 다른 collab에 다시 붙으며 빠진 변경을 보냄. 잃는 것 없음 |
| collab과 브라우저가 함께 사라짐 | 마지막 저장 이후, 최대 `maxDebounce`(10초) 분량을 잃음 |
| server 재시작·저장 실패 | collab은 1·2·4초 간격으로 3번 다시 저장(11/16 구현). 그래도 실패하면 오류 로그만 남기고 던지지 않음(던지면 Hocuspocus가 문서를 내리지 못해 종료가 멈춤). 연결이 남아 있으면 다음 변경 때 전체 상태로 다시 저장. 마지막 연결이 끊긴 뒤 끝내 실패하면 문서가 메모리에서 내려가 그 변경을 잃음 - 메모리에 두지 않고 지금대로(결정됨(11/29)) |
| Redis 재시작 | 토큰이 사라짐 → web이 새 토큰을 받음. 잠금 집합이 사라짐 → 잠금이 풀린 것으로 보고 복구하지 않음(제안). collab이 다시 붙은 뒤 `collab:control`을 다시 구독하고 연결 중인 학생 잠금을 모두 다시 읽어(11/16 구현, 끊긴 동안의 `ACCESS_REVOKED`는 보충하지 않음) 쓰기 가능이 되고, 교사 화면은 문서 하나 조회의 `editLocked`로 확인해 다시 잠금. 학생 화면에 남은 읽기 전용 표시는 교사가 해제를 한 번 누르면 풀림(11/29 - 집합에 없어도 해제 알림). 11/29 부터 Redis 는 AOF 라 강제 종료에도 1초 안팎만 잃음 |
| server 메모리 | 공유 상태 없음(NFR-04). 토큰·잠금은 Redis, 문서는 DB |

### DASH-03 제외 규칙 ([dashboard.md](dashboard.md)와 맞춤)

활동 보고의 `maxInsertChars`는 그 학생 브라우저에서 사용자가 직접 입력한 편집기 트랜잭션(`tr.isUserEvent("input")`)만 잽니다. 그래서 아래 변경은 server·collab에 따로 표시를 보내지 않아도 빠집니다.

| 변경 | 학생 브라우저에서 보이는 모습 | 세는가 |
| --- | --- | --- |
| 교사 원격 편집 | collab에서 온 원격 변경(y-codemirror 동기화, `userEvent` 없음) | 안 셈 |
| 처음 여는 문서 채우기 | collab이 넣은 원격 변경 | 안 셈 |
| 템플릿 초기화·언어 바꾸기 | web이 코드로 넣는 트랜잭션(`userEvent` 없음) | 안 셈 |
| 실행 취소·다시 실행 | `undo`·`redo` | 안 셈 |
| 학생의 타이핑·붙여넣기 | `input.type`·`input.paste` | 셈 |

- 교사·조교 브라우저는 활동 보고를 보내지 않습니다(→ dashboard.md, 분반 학생만 보고).
- 조작한 클라이언트는 보고 자체를 바꿀 수 있습니다. DASH-03은 판정이 아닌 '확인 필요' 신호라 클라이언트 보고에 기댑니다(DASH-09).

### 커서·실행 취소 (LIVE-06·07) — server·collab이 보장할 것

| 요구사항 | 맡는 곳 | server·collab이 보장할 것 |
| --- | --- | --- |
| LIVE-06 커서 | Yjs awareness(collab이 전달, web y-codemirror가 표시) | 잠긴 학생 연결의 awareness도 전달. collab 2대 사이 awareness도 Redis 확장으로 전달. awareness에 실명을 넣지 않음. 커서 이름표(`user`)는 연결 역할(`OWNER` '학생'·`OPERATOR` '선생님')의 고정 값만 받고(collab `src/collabServer.ts` 의 `CURSOR_USERS`, web `collabSession.ts` 와 같은 값), 다른 값이면 적용·전달 전에 그 연결을 닫음(11/11). 연결 하나는 자기 clientID(처음 올린 것) 하나만 올릴 수 있고, 다른 사용자가 먼저 올린 clientID 는 쓸 수 없으며(보낸 연결을 닫음), 남의 clientID 지우기는 닫지 않고 그 부분만 뺌. 주인 기록은 collab 한 대 안이라 2대일 때 틈이 남음(NFR-04). 커서 위치 등 `user` 밖의 칸과 이름표 없는 상태는 그대로 통과. 다른 collab 에서 Redis 로 온 것은 그 collab 이 이미 검사함 |
| LIVE-07 사용자별 실행 취소 | web `Y.UndoManager`(자기 편집기에서 낸 변경만 추적, y-codemirror 기본) | collab은 받은 업데이트를 바꾸거나 다시 쓰지 않음(서식 정리·정규화 금지). 문서 채우기는 clientID 0의 원격 변경이라 누구의 실행 취소 대상도 아님 |

### 실행·제출 코드의 출처 ([execution.md](execution.md)와의 경계)

- 실행·제출은 클라이언트가 보낸 `sourceCode`·`language`를 씁니다(기존 `CreateSubmissionRequest`·`CreateServerRunRequest`·`RecordBrowserRunRequest`). execution은 `code_document`를 읽지 않습니다.
- `plain_text`는 저장 주기(최대 10초)만큼 늦어서, 고친 직후 제출하면 이전 코드가 채점될 수 있기 때문입니다. 학생이 화면에서 본 코드가 채점 대상입니다.
- 문서 `language`와 제출 `language`가 달라도 막지 않습니다(제출 언어는 execution의 허용 언어 검사).
- 잠긴 동안의 실행·제출을 server가 막지 않습니다(제안).

### 다른 영역과 주고받는 것

이름은 가칭입니다.

| 종류 | 이름 | 상대 | 내용 |
| --- | --- | --- | --- |
| 부름 | `assignmentInfo(assignmentId)`, `canSolve(userId, assignmentId, problemVersionId)` | learning | 문서 확보 범위(분반·공개일, 풀 수 있는 버전), 학생 문서 목록의 버전(기본 과제·진로 대상). 시작 코드 방식 `codeStart`는 11/29 에 지움(늘 템플릿) |
| 부름 | `assignmentsOf(sectionId)` | learning | 문서의 분반 운영 판정(분반 과제의 기본 과제·진로 대상 버전) |
| 부름 | `solveContent(problemVersionId)` | problems | 허용 ∩ 활성 언어(순서 유지, 활성 여부를 따로 묻지 않음), 언어별 템플릿 |
| 부름 | `SectionAccess.require`, `sectionIdsOf(userId, roles)` | organization | 범위 판정, 문서의 분반 운영(두 사람의 분반이 겹치는지), 잠금 여부를 볼 분반 |
| 부름 | `findActiveLessonId(sectionId)`, `lessonInfo(lessonId)` | lesson | 잠금 대상 차시, 잠금 요청 차시의 분반·진행 여부(`lesson.sectionId`, `lesson.endedAt`) |
| 부름 | 감사 기록 | audit | `CODE_LOCKED`·`CODE_UNLOCKED` |
| 받음 | `LessonEndedEvent(lessonId, sectionId)` | lesson | 그 차시 잠금 모두 해제와 알림 |
| 받음 | `SectionMembershipChanged(sectionId, userId, role, REMOVED)` | organization | `STUDENT`: 진행 중 차시 잠금에서 뺌. `TEACHER`·`ASSISTANT`: `ACCESS_REVOKED` |
| 받음 | `SessionsReleased(userIds)`(`AFTER_COMMIT`) | identity | 대상마다 `ACCESS_REVOKED` |
| 줌 | `savedCode(userId, problemVersionId)` | ai | 저장된 `plainText`·`language`(AI 맥락). 문서가 없으면 null |

### collab이 지킬 것 (collab 저장소)

| 항목 | 규칙 |
| --- | --- |
| 연결 | `Origin` 검사(SEC-02), 문서 이름 `^code-document:[0-9]+$`만, 토큰 확인 실패 시 거절 |
| 크기 | WebSocket 메시지 256KB, 같은 사용자·문서 연결 3개(제안값, SEC-13), 코드 문서 50,000자(`OWNER` 연결만 - 넘은 문서에 보내면 그 연결을 닫음, 교사는 줄일 수 있음). 11/22 구현 |
| server 응답 | 런타임 스키마로 검증하되 추가 필드 허용, `__proto__`·`constructor` 거부(SEC-06, README) |
| 잠금 | `OWNER` 연결은 `readOnly`를 따름. `OPERATOR`는 항상 쓰기 |
| 저장 | 위 '저장 주기와 복구' |
| 공유 상태 | 메모리에 두지 않고 Hocuspocus Redis 확장 사용(NFR-04) |

### 수용 기준 확인

| 요구사항 | 수용 기준 | 확인 방법 |
| --- | --- | --- |
| LIVE-05 | 잠금 중 학생 클라이언트가 보낸 변경을 서버가 거부(조작한 클라이언트) | 학생 토큰으로 붙은 테스트 클라이언트(Node, 편집기 없이 `Y.Text.insert`) → 잠금 POST → 계속 insert → 교사 연결에 도착하지 않고, 저장 뒤 문서 하나 조회의 `plainText`에도 없음. 잠금 뒤 새 토큰으로 붙은 연결도 같음(`readOnly: true`) |
| LIVE-05 | 교사 변경이 학생 화면에 실시간 반영 | 교사 연결 insert → 학생 연결 수신 p95 1초(NFR-02, 봇) |
| LIVE-05 | 해제 뒤 다시 편집 | DELETE → 같은 학생 연결의 insert가 교사 연결에 도착 |
| LIVE-06 | 상대방 커서가 1초 안에 표시 | 두 연결의 awareness 수신 시간(collab `test/latency.test.ts` - 교사 → 학생·학생 → 교사 각 200회와 잠긴 학생, 11/22 브라우저 양방향). collab 2대 사이는 11/27 collab `test/scale.test.ts`(같은 Redis 의 collab 두 개, 양방향 1초·잠금 중 전달)와 로컬 2대 부하(infra `load/README.md` '결과(11/27)') |
| LIVE-07 | 학생의 실행 취소가 교사 입력을 지우지 않음 | web 통합 테스트(Vitest): 교사 "X" 입력 → 학생 "Y" 입력 → 학생 실행 취소 → "X" 남음 |
| DASH-03 | 교사 편집으로는 신호 없음 | web 통합 테스트(Vitest): 교사 원격 편집·템플릿 초기화 500자 → 학생 보고 `maxInsertChars` 0(→ dashboard.md) |
| PRIMM-07 | 수정 과제는 시작 코드가 미리 채워짐 | MODIFY가 있는 버전에서 확보 → `plainText` = 템플릿. MAKE만 있으면 빈 문자열 |
| NFR-05 | 마지막 저장 이후 몇 초만 잃음 | 입력 중 collab 강제 종료 → 다른 collab에 다시 붙은 뒤 내용 그대로. collab과 브라우저를 함께 끝내면 잃은 분량 10초 이하 |
| SEC-08 | 다른 학생의 코드를 ID로 볼 수 없음 | 학생 A가 B 문서의 조회·토큰·언어 → 404. 다른 분반 교사 → 404. 학생이 듣는 다른 과목 분반의 교사가 이 과제 문서를 조회·토큰 발급 → 404. 다른 문서 이름으로 토큰 사용 → 401 |
| SEC-04 | 동시 확보에도 문서 1개 | 같은 확보 요청 병렬 10번 → 201 하나, 나머지 200, 행 1개 |
| SEC-13 | 상한을 넘는 요청 거부 | 토큰 발급 1분 31번째 429, 4MB 넘는 저장 400 |
| AUTH-05 | 보조 탭에서 편집 불가 | web 통합 테스트(Vitest - 대표 탭만 연결, 보조 탭 편집기 읽기 전용, 수정·제작 언어 바꾸기·예측·조사 답 내기 막음, `SolvePage.test`·`StudentLessonProvider.test`)와 브라우저 탭 두 개(11/18·11/22). 브라우저 E2E 도구는 두지 않음 |

## 실시간 메시지

| 방향 | 대상 | type | 필드 | 요구사항 |
| --- | --- | --- | --- | --- |
| server → 학생 | `/user/queue/code-documents` | `EDIT_LOCK_CHANGED` | `lessonId`, `locked` | LIVE-05 |
| server → collab | Redis Pub/Sub `collab:control` | `EDIT_LOCK_CHANGED` | `userId` | LIVE-05 |
| server → collab | Redis Pub/Sub `collab:control` | `ACCESS_REVOKED` | `userId` | SEC-08, AUTH-04 |

- 학생 알림은 본인에게만 갑니다. 다른 학생이 누가 잠겼는지 알 필요가 없어 분반 수업 채널에 싣지 않습니다. 잠근 사람도 싣지 않습니다.
- 버전을 붙이지 않습니다. 강제는 collab이 현재 값을 다시 읽어 순서와 무관하고, 학생 띠는 다시 연결할 때 문서 하나 조회의 `editLocked`로 바로잡습니다.
- 교사 쪽에는 잠금 메시지를 보내지 않습니다. 교사 원격 편집 화면은 잠금·해제 응답 뒤나 화면을 다시 열 때 `CodeDocumentResponse.editLocked`(학생 문서 목록·문서 하나 조회)로 확인합니다.
- 11/16 `../contracts/stomp/code-documents.schema.json`과 `../contracts/redis/collab-control.schema.json`으로 옮겼습니다. collab 은 지금 코드(`src/controlChannel.ts`)에서 같은 모양을 검사합니다.

## 새로 만들거나 바꿀 DTO

**`CodeDocumentResponse`(바꿈)** 필드 추가. 나머지 필드는 그대로이고, `from(document, editLocked)`로 만듭니다.

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `editLocked` | `Boolean` | 문서 주인이 지금 진행 중인 차시에서 편집 잠금 상태인지 |

**`CreateCodeDocumentRequest`(새)**

| 필드 | 타입 | 검증 | 뜻 |
| --- | --- | --- | --- |
| `problemVersionId` | `Long` | `@Positive` | `solve-view`의 `problemVersionId`(기본 과제 또는 진로 대상) |
| `language` | `String?` | `@Pattern(regexp = "^[a-z0-9]{1,20}$")` | 새로 만들 때의 언어. null이면 허용 언어 첫 번째. 이미 있으면 무시 |

**`UpdateCodeLanguageRequest`(새)**

| 필드 | 타입 | 검증 | 뜻 |
| --- | --- | --- | --- |
| `language` | `String` | `@Pattern(regexp = "^[a-z0-9]{1,20}$")` | 바꿀 언어 |

**`CollabTokenResponse`(새)**

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `token` | `String` | 1회용 연결 토큰 |
| `documentName` | `String` | collab 문서 이름(`code-document:{documentId}`). web이 직접 만들지 않음 |
| `role` | `CollabRole` | `OWNER`·`OPERATOR` |
| `expiresAt` | `Instant` | 이 시각이 지나면 연결에 쓸 수 없음 |

**`CreateEditLockRequest`(새)**

| 필드 | 타입 | 검증 | 뜻 |
| --- | --- | --- | --- |
| `userId` | `Long` | `@Positive` | 잠글 학생 |

**내부 API DTO(새, collab 전용)**

| DTO | 필드 | 검증·뜻 |
| --- | --- | --- |
| `VerifyCollabTokenRequest` | `token: String`, `documentName: String` | 둘 다 `@NotBlank`, `@Size(max = 100)` |
| `CollabConnectionResponse` | `documentId: Long`, `userId: Long`, `role: CollabRole`, `readOnly: Boolean` | collab 연결 문맥에 그대로 둠 |
| `CollabDocumentResponse` | `documentId: Long`, `language: String`, `yjsState: ByteArray`, `plainText: String` | `yjsState`는 JSON에서 base64 문자열(Jackson `ByteArray` 기본 처리). 비어 있으면 `plainText`로 채움 |
| `SaveCollabDocumentRequest` | `yjsState: ByteArray`, `plainText: String` | `yjsState` `@Size(min = 1, max = 4_194_304)`(빈 상태 저장은 거부, 다시 채우기 방지), `plainText` `@Size(max = 200_000)` |
| `EditLockStatusResponse` | `locked: Boolean` | |

**새 열거형**(`workspace` 패키지)

| 열거형 | 값 | 비고 |
| --- | --- | --- |
| `CollabRole` | `OWNER`, `OPERATOR` | `OWNER` = 문서 주인 학생(잠금 대상), `OPERATOR` = 문서의 분반 운영(항상 쓰기) |

**엔티티(바꿈):** `CodeDocument.language`를 `var`로(언어 바꾸기).

## 오류 코드

| 코드 | 상태 | 문구(해요체) | 언제 |
| --- | --- | --- | --- |
| `EDIT_LOCKED` | 409 | 선생님이 코드를 고치고 있어요. 잠금이 풀린 뒤 다시 해 주세요. | 잠긴 학생이 언어를 바꿀 때 |
| `COLLAB_TOKEN_INVALID` | 401 | 편집기 연결이 만료됐어요. 다시 연결해 주세요. | 내부 API 토큰 확인: 없음·만료·이미 씀·문서 이름 불일치(collab만 받음) |

다른 영역 코드를 그대로 씁니다: `PROBLEM_VERSION_NOT_AVAILABLE`(execution.md), `LESSON_ALREADY_ENDED`(lesson.md), `RATE_LIMITED`(README).

## 확장 지점

| 기능 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| LIVE-08 교사 입력 비율 | collab이 연결 역할로 글자 수를 세어 저장 요청에 nullable `teacherInsertedChars`·`studentInsertedChars`를 더함 → server가 `code_snapshot`에 기록 → execution이 제출 때 비율 계산(→ execution.md 확장 지점) | collab이 연결마다 역할을 알고, 요청 필드 추가는 호환. `code_snapshot`과 `submission.teacher_edit_ratio`(지금 0)가 이미 있음 |
| DASH-07 표절·작성 과정 | 저장 때 일정 간격으로 `code_snapshot`에 `plain_text`를 남김 | 저장이 server 한 곳을 지나고 스냅샷 테이블이 있음 |
| ADM-11 학기 마감 | 마감 분반만 수강하는 학생 문서는 토큰 확인의 `readOnly`를 참으로, 확보·언어 바꾸기는 409(코드는 organization.md) | 읽기 전용 판정이 토큰 확인·잠금 다시 읽기 두 곳에만 있음 |
| ADM-10 과목 복제 | 변경 없음 | 코드 문서는 학생 기록이라 복사하지 않음 |
| OPS-04 시스템 상태 | collab 연결 수·저장 실패 수 지표(collab의 Prometheus), 내부 API 지연 | 연결과 저장이 각각 한 경로를 지남 |
| 학교 관리자 | `LESSON_OPERATE`·`CLASS_RECORD_VIEW` 배정 표에 열 추가 | 권한 키로 검사 |
| 개인정보 파기 | 계정 파기 작업이 `code_document`를 지움(`code_snapshot`은 연쇄 삭제) | 문서가 `user_id` 하나에만 매임 |
| 언어별 코드 보관 | db-artifacts 고유 키를 (사용자, 문제 버전, 언어)로 바꾸고 확보 요청의 `language`로 문서를 고름. 언어 바꾸기 PUT은 '폐기 예정' 절(README '영역 문서 형식' 10)에 적음 | 확보 요청에 이미 `language`가 있음 |
| 다른 공동 편집 문서(교사 시연 코드, 짝 프로그래밍) | 문서 이름에 새 접두어, `CollabRole`에 값 추가(예: `VIEWER`) | 토큰 API가 문서 이름·역할을 응답으로 주고, 열거형 값 추가는 호환 |
| 잠금 복구(Redis 유실) | 진행 중 차시의 `CODE_LOCKED`·`CODE_UNLOCKED` 감사 로그로 집합을 다시 채움 | 잠금마다 `section_id`·`lessonId`가 감사 로그에 남음 |

## 결정과 이유

| 결정 | 이유 |
| --- | --- |
| 문서 확보는 과제 아래 POST, 있으면 200 | 과제가 범위(분반, 풀 수 있는 버전)를 정하는 부모. web이 '있나 보고 만들기'를 두 번 부르지 않음. 고유 제약으로 동시 요청에도 하나 |
| server는 Yjs를 만들지 않음(빈 상태 + `plain_text`로 채우기) | Kotlin에서 Yjs 바이너리를 만들 쉬운 방법이 없고 알아보기 어려움. 채우기를 collab 한 곳에 두고, clientID 0 고정으로 두 대가 동시에 채워도 한 번 |
| 템플릿 초기화·언어 바꾸기의 텍스트는 web이 넣음 | 열린 문서는 collab 메모리에 있어 server가 DB만 바꾸면 덮어써짐. server가 collab에 넣게 하면 collab 여러 대가 두 번 넣을 위험. web은 템플릿을 `solve-view`로 이미 가짐 |
| 언어를 바꾸면 템플릿으로 바뀜 | 문서가 문제 버전당 하나(V1 고유 키)이고, 다른 언어 코드는 쓸모가 없음 |
| 토큰은 불투명 난수 + Redis `GETDEL` | collab이 어차피 server에 확인하므로 서명(JWT)의 이점이 없음. 1회용·만료·서버 2대 공유가 Redis 명령 하나로 됨 |
| 토큰 1회용·60초 | 새어도 다시 쓸 수 없음. 다시 연결은 provider가 함수로 새 토큰을 받아 불편이 없음 |
| 잠금은 차시의 학생 단위(설계서 키) | 학생은 한 번에 한 과제를 풀고, 띠도 학생 화면 하나. 차시 종료가 잠금을 모두 정리 |
| 알림은 Pub/Sub에 사용자 ID만, 값은 내부 API로 다시 읽음 | server 2대·collab 2대에서 알림 순서가 바뀌어도 현재 값으로 맞음. collab이 server Redis 키 구조를 몰라도 됨 |
| 잠금 강제는 collab 연결 단위 | 저장 요청에는 교사·학생 변경이 섞여 server가 구분할 수 없음. 명세대로 동시 편집 서버가 강제 |
| 교사 연결은 항상 쓰기 가능 | 요구사항은 학생 쪽 거부. 교사 쓰기를 잠금에 묶으면 검사가 늘고 얻는 것이 적음. '잠근 뒤 고치기' 순서는 web 화면이 안내 |
| 저장은 상태 전체 PUT, 낙관적 락 없음 | 멱등. collab 두 대 중 변경을 받은 쪽이 저장하고, 겹치면 한 대만(11/27 Redis 확장의 저장 잠금) |
| 저장 2초·최대 10초 | NFR-05 '몇 초'. 브라우저가 Y.Doc을 들고 있어 collab만 죽으면 잃지 않음 |
| 실행·제출 코드는 클라이언트가 보냄 | `plain_text`는 저장 주기만큼 늦음. 학생이 본 코드가 채점 대상 |
| DASH-03은 '사용자 입력만 센다' 한 규칙 | 교사 편집·처음 채우기·초기화를 따로 표시하지 않고 편집기에서 바로 구분 |
| 학생 잠금 알림은 `/user/queue` | 누가 잠겼는지 다른 학생이 알 필요가 없음 |
| Redis 잠금은 복구하지 않음(제안) | 잠금은 몇 분짜리이고 Redis 재시작은 드묾. 교사가 다시 잠그면 되고, 복구 자리는 확장 지점에 둠 |
