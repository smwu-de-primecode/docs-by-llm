# 게시판·커뮤니티 API

2026-11-02 작성 · 공통 규칙(경로, 상태 코드, 오류, 목록, 권한 표기, 하위 호환)은 [README](README.md)를 따릅니다.

| 항목 | 내용 |
| --- | --- |
| 요구사항 | BOARD-01~07·09 (BOARD-09는 4주 조건부. 함께 지키는 것: SEC-01·03·08·13·14, NFR-06) |
| server 패키지 | `community` |
| 관련 테이블 | 쓰기: `question`, `question_problem`, `question_reaction`, `question_reply`, `curation`, `content_report`, `user_badge`(4주 조건부) · 읽기: `badge`(시드) · 다른 패키지 서비스로: `assignment`(`board_released_at` 쓰기 포함), `submission`, `problem`, `section_member`, `app_user`, `pii.user_identity`, `pii.consent_record` · audit 서비스로 쓰기: `audit_log` |
| Redis | `rate:board:{userId}` (게시판 쓰기 빈도, README '빈도 제한') |
| 스키마 변경 | 결정됨(11/18 사용자 결정): db-artifacts `V4__curation_section.sql`로 `curation.section_id`(원 분반, NOT NULL, FK `section`, 인덱스 `curation_section_idx`)를 더했습니다('결정과 이유') |
| 주차 | 3주 (BOARD-09는 4주 조건부) |
| 구현 상태 | 11/16: 질문 목록·작성·상세(BOARD-01·02)와 작성자 표시(`PostAuthors`), 숨긴 질문·답변 제외(BOARD-07 읽기 쪽). 모든 분반을 보는 관리자는 분반 구성원이 아니라 질문 경로가 403입니다(볼 수 없는 분반 404와 구분). 11/17: 답변·채택·공감(BOARD-03), 제출 게시판과 교사 공개·취소(BOARD-04). 11/18: 선정·선정 목록·하나(BOARD-05, 코드 잠금 BOARD-04), 신고·분반·관리자 신고 목록과 처리 기록·조치 없음 처리(BOARD-06·07), 숨김·복구(답변이면 질문 상태 다시 계산, 미처리 신고 `HIDDEN`, 감사 `POST_HIDDEN`·`POST_RESTORED`), 별명 표시 선정 코드 작성자 확인(감사 1행). 범위 판정은 `PostAccess` 한 곳(아래 '11/18 구현 메모'). 11/19 web: 학생 질문 목록(분반 고르기·찾기·연결 문제 거르기·KLAS 글 번호)·질문 쓰기(여러 문제 연결·코드 붙여 넣기·실명·익명)·질문 화면(공감·답변·채택·신고), 교사 게시판(질문·신고·처리 기록 탭, 숨기기·다시 보이기·조치 없이 끝내기·별명 표시 선정 코드 작성자 확인)·교사 질문 화면(아래 '11/19 구현 메모'). 11/22 web: 학생·교사 제출 게시판, 선정 창, 학생 '우수 코드'·교사 '선정 코드' 탭과 선정 코드 화면(아래 '11/22 구현 메모'). 11/23: 뱃지 축소판(BOARD-09) - db-artifacts V7 기본 뱃지 시드 6개, 통과·채택·우수 코드 선정 커밋 뒤 자동 부여, `GET /api/me/badges`, `AuthorResponse.badges`, web 게시판 작성자 뱃지와 학생 내 메뉴의 내 뱃지(아래 '11/23 구현 메모'). 관리 화면(OPS-06)은 다음 단계 |

## 개요

- **질문 게시판:** 질문은 분반 하나에 속하고, 그 분반 과제의 문제 0~5개에 연결하며 코드를 첨부합니다. 목록은 한 줄 목록 + 검색 + 페이지이고, 상세 하나에 답변을 함께 담습니다. 공감은 사용자당 1회, 채택은 질문 작성자가 합니다.
- **작성자 표시:** 실명 글은 실명, 익명 글은 학생에게 별명, 분반 교사에게 실명으로 보이고, 분반 교사에게 익명 글 실명이 가는 응답마다 감사 로그가 남습니다(BOARD-02, 11/16 결정). 조교·관리자에게 익명 글은 '익명'입니다. 별명 표시 선정 코드는 '작성자 확인' 동작으로만 실명을 봅니다.
- **제출 게시판:** 과제별 공개 기준(본인 통과 후·마감 후·교사 공개 시)을 충족한 학생만 다른 학생의 통과 코드를 봅니다. 공개 기준 값은 learning.md가 저장하고, 공개 판정과 교사 공개 동작은 이 문서가 정합니다.
- **선정 코드:** 담당 교사가 제출을 우수 코드·잦은 오답으로 선정하고(이유 필수), 공개 범위와 작성자 표시를 정합니다.
- **운영:** 질문·답변·선정 코드(이하 '게시물')의 신고·숨김·복구·작성자 확인은 본문의 `(targetType, targetId)`로 받아, 동작마다 엔드포인트 하나로 세 종류를 함께 다룹니다.

### 게시물 범위 판정(이 영역의 범위)

| 게시물 | 기준 분반 | 볼 수 있는 사람 | 운영 범위(숨김·복구·신고 처리) | 작성자 확인 |
| --- | --- | --- | --- | --- |
| 질문 | `question.section_id` | 분반 구성원 | 분반 운영 | 분반 교사 |
| 답변 | 질문의 분반 | 질문을 볼 수 있는 사람 | 분반 운영 | 분반 교사 |
| 선정 코드 | `curation.section_id`(원 분반) | 아래 공개 범위 | 원 분반 운영, 관리자(공개 범위 `SCHOOL`·`PUBLIC`) | 원 분반 교사, 관리자(`SCHOOL`·`PUBLIC`이고 신고가 있는 것) |

- **숨긴 게시물**(`hidden_at` 있음)은 운영 범위의 사람에게만 보입니다. 그 밖의 사람(작성자 본인 포함)에게는 목록에서 빠지고, 상세·답변·공감·신고가 404입니다. 숨긴 질문의 답변도 함께 보이지 않습니다.
- 볼 수 없는 게시물은 404, 볼 수 있지만 권한 키가 없으면 403입니다(README '오류'). 예: 조교의 작성자 확인, 학생의 숨김.
- 분반 판정은 organization `SectionAccess.require(user, sectionId, 범위)`를 씁니다. 분반을 떠난 학생의 글은 그대로 남고, 그 학생은 그 분반의 모든 경로에서 404를 받습니다.
- 관리자는 분반 구성원이 아니므로 질문·답변을 보지 않습니다. 관리자가 보는 게시물은 공개 범위 `SCHOOL`·`PUBLIC`인 선정 코드뿐입니다.
- 이 판정은 `community` 서비스 한 곳(`PostAccess`, 가칭)에 두고 모든 엔드포인트가 지납니다(SEC-08).

**11/18 구현 메모**(server `community/service/PostAccess`·`CurationService`·`ModerationService`)

- 질문·답변의 범위는 기존 질문 경로와 같게 `SectionAccess.requireRole`로 봅니다. 그래서 모든 분반을 보는 관리자가 질문·답변을 신고·숨김·작성자 확인 대상으로 보내면 404가 아니라 403입니다(질문 경로와 같은 구분).
- 선정 응답의 `selectedBy`(선정한 교사 계정 ID)도 운영 범위에게만 채우고 그 밖에는 null 입니다('학생에게 보내지 않는 값'의 교사 계정 ID 규칙을 따름, DTO 표에는 없던 변경).
- 신고 대상 요약(`target.author`)은 운영 조회자에게도 익명 질문·답변을 이름 없이 보내고 감사하지 않습니다(실명은 목록·상세 또는 작성자 확인으로).
- 코드 잠금(`codeLocked`)은 목록에서도 같은 규칙으로 계산합니다(목록은 원래 `sourceCode` null).
- 전체 공개 동의는 identity `pii.consent_record` 엔티티(`ConsentRecord`)를 새로 두고 `Consents.has`로 읽습니다. 동의를 쓰는 화면은 그대로 확장 지점입니다.

**11/19 구현 메모**(web `src/board/`, 학생 `/s/board`, 교사 `/t/sections/{id}/board`)

- 학생 게시판은 분반 범위라 내 분반이 둘 이상이면 목록 위에서 고르고(`?section=`), 연결 문제 고르기는 학생 `/api/me/assignments`의 이 분반 문제입니다(같은 문제는 한 번). 글 번호는 설계대로 web 이 `totalCount − page × size − 순서`로 매깁니다.
- 질문 쓰기의 코드 첨부는 붙여 넣는 칸입니다. 디자인 대지의 '내 코드 함께 올리기'(지금 코드 문서를 붙임)는 코드 문서를 따로 불러와야 해 11/19 에는 하지 않았습니다. 익명은 저장 버튼이 따로 있는 양식이라 web 규칙대로 체크 상자입니다(대지는 스위치).
- 교사 신고 탭은 같은 게시물의 미처리 신고를 한 카드로 묶습니다(숨김·조치 없음 처리가 같은 대상의 신고를 함께 처리하기 때문). 목록은 미처리 신고를 100건까지 한 번에 받습니다(분반 규모). 처리 기록의 처리한 사람은 계정 이름 대신 '내가'·'다른 선생님이'로 보입니다(명단 실명 조회와 감사를 더 늘리지 않으려고).
- 작성자 확인 버튼은 별명 표시 선정 코드(`CURATION`, 대상 작성자 `NICKNAME`)의 신고 카드에만, 담당 교사 화면에만 둡니다(질문·답변은 목록·상세에서 이미 실명, server 409).

**11/22 구현 메모**(web `src/board/SubmissionBoardView`·`CurationDialog`·`CurationList`·`CurationView`)

- 제출 게시판 API 가 과제 단위라 화면도 과제별 경로입니다: 학생 `/s/assignments/{id}/board`(풀이 화면 위 '친구 코드 보기', 기본 과제만), 교사 `/t/sections/{id}/assignments/{id}/board`(분반 과제 표의 '제출 게시판' 열 - 링크와 공개 기준). 디자인 Board 대지는 게시판 안의 잠긴 '제출 게시판' 탭이지만 과제를 고르는 단계가 필요해 경로로 두고, 닫힘 안내 모양(자물쇠 줄)만 대지를 따랐습니다.
- 닫혀 있으면 기준별 안내(`boardText.boardClosedText`: 통과하면 / 마감(날짜) 뒤에 - 마감일이 없으면 '선생님이 마감일을 정하면 열려요' / 선생님이 공개하면). 열리면 학생에게는 이름·번호·순위 없이 언어 배지와 읽기 전용 코드, 본인 항목은 '내 코드'. 교사 화면은 `userId`를 분반 명단(떠난 학생 포함)에 이어 이름을 붙이고, `TEACHER_RELEASE`면 담당 교사에게 '게시판 공개하기'·'공개 취소하기'(누른 뒤 다시 받음, 조교에게는 없음).
- 선정 창은 제출 판정으로 종류가 하나로 정해져 고르지 않습니다(통과 = 우수 코드, 판정된 오답 = 잦은 오답, '선정할 수 있는 제출'). 이유는 필수 500자, 공개 범위 기본 '이 분반', '작성자 이름 보이기' 기본 꺼짐이고 전체 공개면 꺼지고 막히며 '학교 밖 공개는 별명으로만 보여요'. 409 `PUBLIC_SHARING_CONSENT_REQUIRED`는 공개 범위 칸 오류로, `CURATION_DUPLICATE`·`SUBMISSION_NOT_CURATABLE`은 창 안 띠(server 문구)로 보입니다. 여는 곳은 교사 제출 게시판 카드와 대시보드 학생 상세의 제출 코드이고 담당 교사에게만 보입니다(조교는 server 403).
- 학생 게시판은 '질문'·'우수 코드' 탭(`?tab=curations`, 안에서 전체·우수 코드·잦은 오답 거르기), 교사 게시판은 '선정 코드' 탭(숨김 배지)을 더했고 교사 탭은 주소 `?tab=`에 남아 뒤로 가기·새로 고침에도 유지됩니다. 선정 코드 화면(학생 `/s/board/curations/{id}`, 교사 `/t/sections/{id}/board/curations/{id}`)은 이유를 마크다운으로, `codeLocked`면 코드 대신 '이 문제를 통과하면 볼 수 있어요' 안내, 학생은 신고(`CURATION`), 원 분반 운영은 숨기기·다시 보이기(목록 카드는 링크라 화면에서)입니다.
- 작성자를 숨긴 선정 코드는 교사·조교 화면에서 '익명'으로 보입니다(server 가 `name` null, '작성자 표시' 표대로 - 실명은 신고 카드의 작성자 확인으로). 목록의 이유 앞부분은 마크다운 원문 글자입니다.

**11/23 구현 메모**(db-artifacts `V7__default_badges.sql`, server `community/service/BadgeAwards`·`BadgeService`·`PostAuthors`, web `src/board/AuthorBadges`·`MyBadgeList`)

- 기본 뱃지는 V7 시드 6개입니다: `SOLVED_1`·`SOLVED_5`·`SOLVED_10`(통과한 기본 과제 1·5·10개), `HELPER_1`·`HELPER_3`(채택된 답변 1·3개), `EXEMPLARY_1`(우수 코드 선정 1번). 조건은 `{"metric", "op": ">=", "value"}`만 쓰고 기간·속도 지표는 없습니다. 지표·연산·기간은 '뱃지 부여'의 제안대로 구현(11/23), 결정됨(11/29)입니다(속도 지표 제외는 plan.md 2절 권장안). 익명 답변 채택·별명으로 보인 선정도 세는 지표도 그대로 둡니다(결정됨(11/29) '뱃지 지표와 작성자 추정').
- 부여는 근거 이벤트 커밋 뒤 새 트랜잭션에서 그 학생만 다시 셉니다. `SubmissionJudged`는 learning 진행 갱신(통과 시각)이 먼저 돌도록 순서를 정했고(`ProgressUpdates`가 `@Order(HIGHEST_PRECEDENCE)`), 채택·우수 코드 선정은 community 이벤트 `BadgeEvidenceAdded`로 받습니다. 학생 계정만 받고(선생님 답변이 채택돼도 없음), `INSERT … ON CONFLICT (user_id, badge_id) DO NOTHING`이라 다시 통과하거나 동시에 판정해도 한 행입니다. `source_ref`에는 근거 하나(`submissionId`·`replyId`·`curationId`)를 남깁니다. 우수 코드 선정 수는 execution `acceptedSubmissionIds(userId)`(학생의 통과 제출 ID)로 센 숨기지 않은 우수 코드 선정입니다.
- 키가 `metric`·`op`·`value` 밖이거나(`period` 포함) 연산이 `>=`가 아니거나 모르는 지표인 뱃지는 부여하지 않고 경고 로그를 남깁니다. 꺼진 뱃지(`is_active = false`)는 새로 부여하지 않고, 이미 받은 것은 내 뱃지에 그대로 보입니다.
- `AuthorResponse.badges`는 학생이 실명으로 쓴 질문·답변과 이름을 보인 선정 코드에만 붙습니다(받은 최근 순). 실명 옆에만 붙이는 것은 '결정과 이유'의 제안대로 구현(11/23), 결정됨(11/29)이고 requirements BOARD-09 문구도 11/29 에 '실명 표시 옆'으로 고쳤습니다. 익명 글은 분반 교사에게 실명(`REAL_NAME`)으로 가도 뱃지를 붙이지 않습니다(수용 기준 '익명 글에는 뱃지를 표시하지 않음'을 조회자와 무관하게 지킴, 결정됨(11/29)). 선생님 글·별명 표시는 늘 `[]`입니다.
- `UserBadgeResponse`는 기존 필드(`userId`·`badgeId`·`level`·`awardedAt`)에 `code`·`name`·`description`을 더했습니다. 내 뱃지는 받은 최근 순이고 학생이 아니면 빈 목록입니다.
- web: 게시판 목록·질문 화면·답변·선정 코드 목록·화면의 작성자 이름 옆에 뱃지 칩(award 아이콘)을 둘까지 이름으로, 나머지는 '외 n개'(마우스를 올리면 이름)로 보입니다. 학생 프로필 화면이 없어 '내 뱃지'는 학생 앱 막대 내 메뉴의 이름 아래에 두었고 메뉴를 열 때마다 받습니다(위 표의 '쓰는 화면: 학생 프로필'과 다름).

**선정 코드 공개 범위**

| `visibility` | 볼 수 있는 사람 |
| --- | --- |
| `SECTION` | 원 분반 구성원 |
| `TEACHER` | 원 분반 구성원 + 선정한 교사가 지금 담당 교사인 분반의 구성원(organization `sectionIdsOf(selectedBy, [TEACHER])`) |
| `SCHOOL` | 원 분반 학교(organization `sectionInfo(sectionId).schoolId`)의 모든 계정(조회자 `LoginUser.schoolId`), 관리자 |
| `PUBLIC` | 로그인한 모든 사용자 |

## 엔드포인트 요약

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/sections/{sectionId}/questions` | 질문 목록(검색·연결 문제·페이지) | 분반 구성원 | BOARD-01·02·07 | 3주 |
| POST | `/api/sections/{sectionId}/questions` | 질문 작성 | 분반 학생 | BOARD-01·02 | 3주 |
| GET | `/api/questions/{questionId}` | 질문 상세(답변 포함) | 분반 구성원 | BOARD-01~03·07 | 3주 |
| POST | `/api/questions/{questionId}/replies` | 답변 작성 | 분반 구성원 | BOARD-02·03 | 3주 |
| POST | `/api/question-replies/{replyId}/accept` | 답변 채택 | 본인(질문 작성자) | BOARD-03 | 3주 |
| POST | `/api/questions/{questionId}/reactions` | 공감 | 분반 구성원 | BOARD-03 | 3주 |
| GET | `/api/assignments/{assignmentId}/board-submissions` | 제출 게시판 | 분반 구성원(학생은 공개 기준 충족 때만 항목) | BOARD-04 | 3주 |
| POST | `/api/assignments/{assignmentId}/board-release` | 제출 게시판 교사 공개 | `ASSIGNMENT_MANAGE` @ 분반 교사 | BOARD-04 | 3주 |
| DELETE | `/api/assignments/{assignmentId}/board-release` | 교사 공개 취소 | `ASSIGNMENT_MANAGE` @ 분반 교사 | BOARD-04 | 3주 |
| POST | `/api/submissions/{submissionId}/curations` | 우수 코드·잦은 오답 선정 | `CURATION_SELECT` @ 분반 교사 | BOARD-05 | 3주 |
| GET | `/api/sections/{sectionId}/curations` | 이 분반에서 보이는 선정 코드 목록 | 분반 구성원 | BOARD-05·07 | 3주 |
| GET | `/api/curations/{curationId}` | 선정 코드 하나(코드 포함) | 공개 범위 안의 사용자('선정 코드 공개 범위') | BOARD-04·05 | 3주 |
| POST | `/api/reports` | 신고 | 대상을 볼 수 있는 사용자(관리자 제외) | BOARD-06 | 3주 |
| GET | `/api/sections/{sectionId}/reports` | 분반 신고 목록·처리 기록 | `CONTENT_MODERATE` @ 분반 운영 | BOARD-06·07 | 3주 |
| GET | `/api/reports` | 학교·전체 공개 게시물의 신고 목록·처리 기록 | `CONTENT_MODERATE` @ 학교·전체 공개 게시물(관리자) | BOARD-06·07 | 3주 |
| POST | `/api/reports/{reportId}/resolve` | 신고 처리(조치 없음) | `CONTENT_MODERATE` @ 분반 운영 (관리자: 학교·전체 공개 선정 코드) | BOARD-07 | 3주 |
| POST | `/api/posts/hide` | 게시물 숨김 | `CONTENT_MODERATE` @ 분반 운영 (관리자: 학교·전체 공개 선정 코드) | BOARD-07 | 3주 |
| POST | `/api/posts/restore` | 게시물 복구 | `CONTENT_MODERATE` @ 분반 운영 (관리자: 학교·전체 공개 선정 코드) | BOARD-07 | 3주 |
| POST | `/api/posts/reveal-author` | 별명 표시 선정 코드의 작성자 확인 | `ANONYMOUS_AUTHOR_REVEAL` @ 분반 교사 (관리자: 신고된 학교·전체 공개 선정 코드) | BOARD-02 | 3주 |
| GET | `/api/me/badges` | 내 뱃지 | 본인 | BOARD-09 | 4주 조건부 |

권한 칸의 '분반'은 게시물의 기준 분반입니다(위 '게시물 범위 판정'). 관리자는 README 권한 키 표대로 학교·전체 공개 선정 코드에만 같은 키를 가집니다.

## 엔드포인트 상세

### 작성자 표시(BOARD-02·05·09)

질문·답변·선정 코드·신고 대상의 작성자는 `AuthorResponse` 하나로 보내고, 아래 표를 생성 함수 한 곳에서 조회자 기준으로 적용합니다. 제출 게시판 항목은 작성자를 싣지 않습니다(`SubmissionBoardItemResponse`).

| 게시물 | 학생 조회자: `kind` · `name` · `userId` | 교사·조교·관리자 조회자: `kind` · `name` · `userId` |
| --- | --- | --- |
| 학생의 실명 질문·답변 | `REAL_NAME` · 실명 · 있음 | `REAL_NAME` · 실명 · 있음 |
| 교사·조교 답변(늘 실명) | `REAL_NAME` · null · null (web은 '선생님') | `REAL_NAME` · 실명 · 있음 |
| 익명 질문·답변 | `NICKNAME` · 별명 · null | 분반 교사: `REAL_NAME` · 실명 · 있음(응답마다 감사 `ANONYMOUS_AUTHOR_REVEALED` 1행, 글의 `isAnonymous`는 true) / 조교: `NICKNAME` · null · null (web은 '익명') |
| 선정 코드, `showAuthor = true`이고 조회자가 원 분반과 같은 학교 | `REAL_NAME` · 실명 · 있음 | `REAL_NAME` · 실명 · 있음 |
| 선정 코드, `showAuthor = false`이거나 조회자가 다른 학교(관리자 포함) | `NICKNAME` · 별명 · null | `NICKNAME` · null · null |

- **별명은 학생 조회자에게만 보내고, 실명·계정 ID·`submissionId`와 이어지지 않게 합니다.** 별명이 한 번 사람과 이어지면 그 사람의 익명 글이 모두 드러나기 때문입니다. 교사·조교·관리자는 별명이 필요 없고, 분반 운영은 제출 기록(`submissionId`·`userId`)으로 별명 표시 선정 코드의 작성자를 알 수 있으므로 별명을 받지 않습니다. 학생에게 가는 응답에는 여러 응답을 이을 공통 키(`submissionId`)를 싣지 않습니다.
- 뱃지(4주 조건부)는 학생 작성자의 `REAL_NAME` 표시에만 붙입니다. 드문 뱃지도 별명을 사람과 잇는 단서가 되기 때문입니다(결정됨(11/29) - requirements BOARD-09 문구를 '실명 표시 옆'으로 고침). 분반 교사에게 실명으로 가는 익명 글에도 붙이지 않습니다('11/23 구현 메모').
- 게시판에 싣는 실명은 identity `RealNames.display(userIds)`로 읽고 감사하지 않습니다(identity.md 실명 조회 규칙의 게시판 두 행). 교사 여부는 identity `Accounts.summaries(userIds, schoolId, schoolYear)`(학교·학년도는 기준 분반)의 `accountType`, 별명은 identity `Accounts.nicknames(userIds)`(identity가 별명을 실명·계정과 한 응답에 싣지 않으려고 따로 둠), 같은 학교 판정은 조회자 `LoginUser.schoolId`와 원 분반 `sectionInfo(sectionId).schoolId` 비교입니다.
- 교사·조교 계정은 익명으로 쓸 수 없습니다(답변의 `isAnonymous: true`는 400). 익명 작성자의 실명은 `POST /api/posts/reveal-author`로만 봅니다.

### 학생에게 보내지 않는 값

| 값 | 학생 | 분반 운영 |
| --- | --- | --- |
| 익명 게시물 작성자의 실명·계정 ID·로그인 ID | 없음 | 익명 질문·답변은 분반 교사에게 실명·계정 ID(감사), 조교는 없음. 별명 표시 선정 코드는 작성자 확인으로만. 로그인 ID는 작성자 확인 응답에만 |
| 작성자 별명 | 익명 질문·답변, 별명 표시 선정 코드에만 | 없음(`name` null) |
| 교사·조교 작성자의 실명·계정 ID | 없음('선생님') | 있음 |
| 별명으로 표시한 작성자의 뱃지 | 없음 | 없음 |
| 숨긴 게시물 | 없음(목록 제외, 상세 404) | 운영 범위면 `hiddenAt`과 함께 |
| `hiddenBy`(숨긴 사람) | null | 있음 |
| 공개 기준 전 다른 학생의 제출 코드·수 | 없음(`isOpen: false`, `items: []`) | 있음 |
| 제출 게시판 항목·선정 코드의 `submissionId`, 제출 게시판 항목의 작성자 | 없음(공개 뒤에도 null, 본인 표시는 `isMine`) | 있음(선정 코드는 원 분반 운영만) |
| 공개 기준 전 같은 문제의 우수 코드 원문 | 없음(`codeLocked: true`) | 있음 |
| 신고 목록·신고자·처리 메모 | 없음(403) | 있음 |
| 공감한 사람 | 없음(`reactionCount`·`reactedByMe`만) | 없음 |
| 도전·연습 문제(진로 대상) | 질문 연결·제출 게시판·선정의 대상이 아님 | 같음 |
| 확인 필요 신호 | 이 영역 응답에 없음 | 없음 |

### 크기·빈도 제한(SEC-13, 수치는 제안값)

| 대상 | 한도 | 넘으면 |
| --- | --- | --- |
| 질문 제목·본문·첨부 코드 | 100·5,000·20,000자(`CreateQuestionRequest` 그대로) | 400 `VALIDATION_FAILED` |
| 연결 문제 | 5개, 중복 없음 | 400 (`problemIds`) |
| 답변 본문 | 5,000자 | 400 |
| 신고 사유·선정 이유·처리 메모·조치 메모 | 500자 | 400 |
| 검색어 `q` | 50자 | 400 |

| 이름(README '빈도 제한') | 한도 | 창 | 넘을 때 |
| --- | --- | --- | --- |
| `board` | 질문·답변·신고 합산 사용자당 10회 | 1분 | 429 `RATE_LIMITED` |

- 공감은 (질문, 사용자) 기본 키가 막으므로 세지 않습니다.
- 질문·답변 본문과 선정 이유는 마크다운 원문으로 저장합니다. server는 HTML로 바꾸지 않고, web은 공통 렌더러(DOMPurify)로만 그립니다(SEC-01).

### GET `/api/sections/{sectionId}/questions` · 질문 목록

| 항목 | 내용 |
| --- | --- |
| 요청 | `?q=&problemId=&page=0&size=20`. `q`는 제목·본문 부분 일치(최대 50자), `problemId`는 연결 문제로 거르기 |
| 응답 | 200 `PageResponse<QuestionSummaryResponse>`, `createdAt` 내림차순 고정 |
| 규칙 | 학생에게는 숨긴 질문을 빼고, 분반 운영에게는 `hiddenAt`과 함께 넣습니다. `q`는 파라미터 바인딩하고 `%`·`_`를 이스케이프합니다(SEC-03). 분반 단위라 건수가 적어 `ILIKE`로 찾고 인덱스를 더하지 않습니다(제안). `replyCount`·`hasAcceptedReply`는 조회자에게 보이는 답변 기준입니다. |
| 쓰는 화면 | 학생·교사 게시판 목록. 글 번호는 web이 `totalCount − page × size − 순서`로 매깁니다(KLAS 형식). 연결 문제 고르기는 학생 `/api/me/assignments`, 교사 `/api/sections/{sectionId}/assignments`(learning.md)의 문제 ID·제목 |

### POST `/api/sections/{sectionId}/questions` · 질문 작성

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `CreateQuestionRequest`(그대로) → 201 `QuestionResponse`(`replies: []`) |
| 오류 | 429 `RATE_LIMITED` |
| 권한 | 분반 학생. 분반 운영은 403(교사는 답변으로 참여) |
| 연결 문제 | `problemIds`의 각 문제가 이 분반 과제의 기본 문제(learning `assignmentsOf(sectionId)`의 `problemId`, `opensAt`이 없거나 지난 과제. 도전·연습 문제 제외)여야 합니다. 아니면 400 `VALIDATION_FAILED`(`problemIds[1]`). 같은 ID가 두 번이어도 400. 0개도 됩니다 |
| 저장 | 한 트랜잭션에서 `question`(`status = OPEN`)과 `question_problem` 행. 제목·본문은 앞뒤 공백을 지웁니다 |
| 수용 기준 | BOARD-01 '질문 하나를 문제 두 개에 연결': `problemIds: [A, B]`로 만든 질문의 상세 `problems`가 둘이고, 목록 `?problemId=A`와 `?problemId=B`에 모두 나옵니다 |

### GET `/api/questions/{questionId}` · 질문 상세

| 항목 | 내용 |
| --- | --- |
| 응답 | 200 `QuestionResponse`(학생 `forStudent`, 분반 운영 `forTeacher`). `replies`는 `createdAt` 오름차순 |
| 규칙 | 숨긴 질문은 학생에게 404, 숨긴 답변은 학생 응답의 `replies`에서 빠집니다. 조회수가 없고 상태를 바꾸지 않습니다. 분반 규모라 답변은 페이지 없이 모두 담습니다 |
| 수용 기준 | BOARD-02 '학생에게 가는 API 응답에 익명 작성자의 실명·계정 ID가 없음': 학생 세션으로 받은 목록·상세·답변 작성 응답에서 익명 질문·답변의 `author.userId`가 null, `name`이 별명이고, 응답 JSON 어디에도 작성자의 계정 ID·로그인 ID·실명이 없습니다. BOARD-07 '숨긴 게시물은 학생에게 보이지 않음': 숨긴 뒤 학생 목록에서 빠지고 상세가 404입니다 |

### POST `/api/questions/{questionId}/replies` · 답변 작성

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `CreateQuestionReplyRequest`(그대로) → 201 `QuestionReplyResponse` |
| 오류 | 429 `RATE_LIMITED` |
| 권한 | 질문을 볼 수 있는 분반 구성원(학생·교사·조교) |
| 익명 | 분반 운영이 `isAnonymous: true`로 보내면 400 `VALIDATION_FAILED`(`isAnonymous`) |
| 질문 상태 | 숨기지 않은 답변이 있으면 `ANSWERED`, 없으면 `OPEN`으로 다시 계산합니다. 답변을 숨기거나 복구할 때도 같은 계산을 합니다(숨김은 `status`가 아니라 `hidden_at`, DB 주석) |

### POST `/api/question-replies/{replyId}/accept` · 답변 채택

| 항목 | 내용 |
| --- | --- |
| 응답 | 200 `QuestionReplyResponse` |
| 오류 | 409 `REPLY_ALREADY_ACCEPTED`, 409 `OWN_REPLY_NOT_ACCEPTABLE` |
| 권한 | 질문 작성자 본인(익명 질문도 server는 작성자를 압니다). 답변을 볼 수 있는 그 밖의 사람은 403입니다(교사가 대신 채택하지 않음, 제안) |
| 규칙 | 질문 행을 `SELECT … FOR UPDATE`로 잡아 차례로 처리합니다. 이미 이 답변을 채택했으면 그대로 200입니다. 질문당 하나이고 바꿀 수 없습니다(다른 답변이 채택돼 있으면 409, 제안). 자기 답변은 409입니다(채택 답변 수가 뱃지 지표라 부풀리지 않게) |

### POST `/api/questions/{questionId}/reactions` · 공감

| 항목 | 내용 |
| --- | --- |
| 응답 | 204 |
| 오류 | 409 `ALREADY_REACTED` |
| 권한 | 질문을 볼 수 있는 분반 구성원 |
| 규칙 | 먼저 조회하지 않고 `question_reaction`에 넣은 뒤 기본 키(질문, 사용자) 위반을 409로 바꿉니다. 공감 수와 내 공감 여부는 질문 응답의 `reactionCount`·`reactedByMe`입니다. 공감 취소는 없습니다(확장 지점) |
| 수용 기준 | BOARD-03 '같은 사용자의 두 번째 공감 거부': 두 번째 요청이 409이고, 동시에 두 번 보내도 204는 하나, 행은 1개입니다(SEC-04 병렬 테스트) |

### GET `/api/assignments/{assignmentId}/board-submissions` · 제출 게시판

| 항목 | 내용 |
| --- | --- |
| 응답 | 200 `SubmissionBoardResponse` |
| 권한 | 과제 분반의 분반 구성원. 학생에게 공개일 전 과제(`opensAt > now`)는 404입니다(learning.md와 같음) |
| 공개 판정 | 아래 표(learning `assignmentInfo(assignmentId)`의 `boardPolicy`·`dueAt`·`boardReleasedAt`). 분반 운영에게는 언제나 열려 있습니다 |
| 항목 | 학생마다 대표 제출 1건: 과제 기본 문제 버전(`assignmentInfo`의 `problemVersionId`)의 가장 최근 `ACCEPTED` 제출(제안, execution `latestAccepted(assignmentId, problemVersionId)`). 도전·연습 문제 제출은 같은 `assignment_id`여도 넣지 않습니다. 본인 것도 넣고 `isMine`으로 표시합니다. 분반을 떠난 학생의 제출도 원래 분반에 남으므로 넣습니다 |
| 정렬·표시 | 요청마다 섞은 순서(server 메모리). 학생에게는 작성자·`submissionId`·제출 시각·순위를 싣지 않아, 순서나 다른 응답으로 작성자·통과 순서를 짐작하지 못합니다(속도 경쟁 요소 없음, plan.md 2절). 분반 운영에게는 `submissionId`·`userId`를 채우고 web이 명단 이름을 붙입니다 |
| 목록 형식 | 학생 수로 길이가 정해지므로 페이지 없이 `items`입니다(README '목록') |
| 닫혀 있으면 | `isOpen: false`, `items: []`. 다른 학생의 코드·제출 ID·수를 보내지 않습니다 |
| 수용 기준 | BOARD-04 '기준을 충족하기 전에는 다른 학생의 코드를 API로도 조회할 수 없음': 닫힌 학생의 이 응답은 `items: []`, 다른 학생 제출 ID로 `GET /api/submissions/{id}`는 404(execution.md), 같은 문제의 우수 코드 상세는 `codeLocked: true`입니다. 통과·마감·교사 공개 뒤 같은 요청은 항목을 줍니다 |

**공개 판정(학생)**

| `boardPolicy` | 열리는 조건 |
| --- | --- |
| `AFTER_SOLVE` | 본인이 이 과제를 통과함(learning `hasPassed(userId, assignmentId)`, MAIN `passedAt`) |
| `AFTER_DUE` | `dueAt`이 있고 지금 ≥ `dueAt`. 마감일이 없으면 열리지 않습니다(제안) |
| `TEACHER_RELEASE` | `boardReleasedAt`이 있음 |

`boardReleasedAt`은 `TEACHER_RELEASE`일 때만 봅니다. 다른 기준의 과제를 교사 공개로 열면 통과 전 학생이 답을 보게 되기 때문입니다.

### POST·DELETE `/api/assignments/{assignmentId}/board-release` · 교사 공개와 취소

| 항목 | 내용 |
| --- | --- |
| 응답 | POST 200 `AssignmentResponse`(learning.md의 기존 DTO, `boardReleasedAt` 채움) · DELETE 204 |
| 오류 | POST 409 `BOARD_RELEASE_NOT_APPLICABLE`(공개 기준이 `TEACHER_RELEASE`가 아님) |
| 규칙 | POST는 `boardReleasedAt`이 null일 때만 지금으로 채우고, 이미 있으면 그대로 200입니다. DELETE는 null로 되돌리고, 이미 null이어도 204입니다. `assignment` 행은 learning `setBoardReleasedAt(assignmentId, at)`(DELETE는 `at` = null)으로 씁니다. 실시간 알림은 없고 학생은 게시판을 다시 열 때 받습니다. 감사 로그 대상이 아닙니다 |

### POST `/api/submissions/{submissionId}/curations` · 우수 코드·잦은 오답 선정

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `CreateCurationRequest`(바뀜: `submissionId`를 경로로) → 201 `CurationResponse` |
| 오류 | 409 `CURATION_DUPLICATE`, 409 `SUBMISSION_NOT_CURATABLE`, 409 `PUBLIC_SHARING_CONSENT_REQUIRED` |
| 권한 | 제출한 과제 분반의 분반 교사. 조교는 403. 관리자 선정(BOARD-05 권장)은 확장 지점입니다 |
| 선정할 수 있는 제출 | 과제 기본 문제 버전의 판정된 제출입니다(execution `submissions(ids)`의 상태·과제·문제 버전). `EXEMPLARY`는 `ACCEPTED`, `COMMON_MISTAKE`는 `ACCEPTED`·`QUEUED`·`JUDGING`·`SYSTEM_ERROR`가 아닌 제출(제안). 아니면 409 `SUBMISSION_NOT_CURATABLE` |
| 이유·범위 | `reason`은 앞뒤 공백을 지우고 비면 400입니다. `visibility = PUBLIC`이고 `showAuthor = true`면 400 `VALIDATION_FAILED`(`showAuthor`) |
| 전체 공개 동의 | `PUBLIC`은 작성자의 `PUBLIC_CODE_SHARING` 동의(취소되지 않은 것)가 있어야 합니다(`curation` 테이블 주석). 없으면 409 `PUBLIC_SHARING_CONSENT_REQUIRED`. server는 identity `Consents.has(userId, PUBLIC_CODE_SHARING)`로 읽기만 하고(11/18 구현), 4주는 동의 행을 테스트 픽스처와 시연 시드로 넣습니다(11/28 infra seed 가 1~5번 학생에게 보호자 동의 v1 - 제안대로 구현, 결정됨(11/29)). 동의 화면은 확장 지점입니다 |
| 저장 | `section_id` = 과제 분반, `selected_by_scope = TEACHER`, `selected_by` = 호출자. 고유 제약 (`submission_id`, `kind`) 위반은 409 `CURATION_DUPLICATE` |
| 수용 기준 | BOARD-05 '학교 밖으로 공개하면 작성자는 별명으로만 표시': `PUBLIC` + `showAuthor: true`는 400이고, 다른 학교 조회자의 응답은 `showAuthor`와 관계없이 언제나 `author.kind = NICKNAME`, `userId: null`입니다 |

### GET `/api/sections/{sectionId}/curations` · 선정 코드 목록

| 항목 | 내용 |
| --- | --- |
| 요청 | `?kind=&page=0&size=20`. `kind`는 `EXEMPLARY`·`COMMON_MISTAKE`, 없으면 둘 다 |
| 응답 | 200 `PageResponse<CurationResponse>`(`sourceCode`는 null), `createdAt` 내림차순 |
| 포함 | 이 분반 구성원이 볼 수 있는 것: 원 분반이 이 분반 / `TEACHER`이고 선정 교사가 이 분반의 담당 교사(organization `sectionInfo(sectionId).teacherUserId`) / `SCHOOL`이고 원 분반이 같은 학교(organization `sectionIdsOfSchool(schoolId)`) / `PUBLIC` |
| 숨김 | 학생에게는 빠집니다. 분반 운영에게는 원 분반이 이 분반인 숨긴 선정만 `hiddenAt`과 함께 넣습니다 |
| 쓰는 화면 | 학생 게시판 '우수 코드' 탭, 교사 게시판 '선정 코드' 탭(11/22) |

### GET `/api/curations/{curationId}` · 선정 코드 하나

| 항목 | 내용 |
| --- | --- |
| 응답 | 200 `CurationResponse`(코드 포함) |
| 권한 | 공개 범위 안의 사용자. 숨긴 선정은 운영 범위만 봅니다 |
| 코드 잠금 | 조회자가 학생이고 `kind = EXEMPLARY`이며, 조회자의 지금 분반 과제 중 기본 문제의 계보 루트가 선정 코드 문제의 계보 루트와 같은 과제가 있고 그 과제의 제출 게시판이 조회자에게 닫혀 있으면 `sourceCode: null`, `codeLocked: true`입니다. 조회자 분반 과제는 learning `assignmentsOf(sectionId)`, 계보 루트는 problems `lineageRootId(problemIds)`(`origin_problem_id`를 null이 될 때까지 따라간 문제 ID)라, 복제·학교 공개로 `problem_id`가 달라도 잠깁니다. 이유·문제·작성자는 보냅니다(BOARD-04 'API로도') |
| 규칙 | 관리자는 공개 범위 `SCHOOL`·`PUBLIC`만 봅니다. 언어·코드는 execution `submissions(ids)`로 읽습니다 |

### POST `/api/reports` · 신고

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `CreateContentReportRequest`(그대로) → 204 |
| 오류 | 409 `ALREADY_REPORTED`, 429 `RATE_LIMITED` |
| 권한 | 대상을 볼 수 있는 사용자. 관리자는 403입니다(신고 대신 숨김) |
| 규칙 | `targetType = PROBLEM`은 400(`targetType`, OPS-02 다음 단계)입니다. 대상을 볼 수 없으면(숨김 포함) 404입니다. 고유 제약 `content_report_once_per_user` 위반은 409이고, 처리가 끝난 신고가 있어도 같은 사용자는 같은 대상을 다시 신고하지 못합니다 |
| 수용 기준 | BOARD-06 '신고 목록에 사유와 함께 표시': 신고한 뒤 분반 신고 목록(대상이 `SCHOOL`·`PUBLIC` 선정 코드면 관리자 목록에도)에 `reason`과 함께 나옵니다 |

### GET `/api/sections/{sectionId}/reports`, GET `/api/reports` · 신고 목록과 처리 기록

| 항목 | 내용 |
| --- | --- |
| 요청 | `?status=OPEN&page=0&size=20`. `status`는 `OPEN`(미처리, 기본)·`RESOLVED`(처리 기록) |
| 응답 | 200 `PageResponse<ContentReportResponse>`. `OPEN`은 `createdAt`, `RESOLVED`는 `resolvedAt` 내림차순 |
| 분반 목록 | 대상이 이 분반의 질문·답변, 또는 원 분반이 이 분반인 선정 코드인 신고. `CONTENT_MODERATE` @ 분반 운영, 학생은 403 |
| 관리자 목록 | 대상이 공개 범위 `SCHOOL`·`PUBLIC`인 선정 코드인 신고. `CONTENT_MODERATE` @ 학교·전체 공개 게시물(관리자), 교사는 403 |
| 규칙 | 신고 행마다 대상 요약(`target`)을 붙입니다. 같은 패키지 테이블(`question`, `question_reply`, `curation`)만 조인합니다 |
| 수용 기준 | BOARD-07 '처리 기록 조회': `?status=RESOLVED`가 처리 결과·메모·처리자·시각을 돌려줍니다 |

### POST `/api/reports/{reportId}/resolve` · 신고 처리

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `ResolveContentReportRequest`(그대로) → 200 `ContentReportResponse` |
| 오류 | 409 `REPORT_ALREADY_RESOLVED` |
| 권한 | 기준 분반의 분반 운영, 관리자는 학교·전체 공개 선정 코드 |
| 규칙 | 조치 없음 처리만 합니다. `resolution`은 `DISMISSED`만 받고 `HIDDEN`·`FIXED`(문제 신고용)는 400 `VALIDATION_FAILED`(`resolution`)입니다. 신고 목록에서 숨길 때는 `POST /api/posts/hide`(`note`)를 부르고, 그쪽이 미처리 신고를 `HIDDEN`으로 처리합니다. 같은 대상의 미처리 신고를 모두 같은 결과·메모·처리자·시각으로 처리합니다(`UPDATE … WHERE resolution IS NULL`). 이 신고가 이미 처리됐으면(동시 처리 포함) 409입니다 |

### POST `/api/posts/hide`, POST `/api/posts/restore` · 숨김·복구

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `PostActionRequest` → 204 |
| 권한 | 기준 분반의 분반 운영, 관리자는 학교·전체 공개 선정 코드 |
| 숨김 | `hidden_at` = 지금, `hidden_by` = 호출자. 그 대상의 미처리 신고를 같은 트랜잭션에서 `HIDDEN`, `note`, 호출자, 지금으로 함께 처리합니다(신고 처리 기록, BOARD-07). 답변이면 질문 `status`를 다시 계산합니다. 이미 숨겼으면 아무것도 바꾸지 않고 204. 숨김 경로는 이것 하나입니다 |
| 복구 | `hidden_at`·`hidden_by`를 null로 되돌립니다. 처리된 신고는 바꾸지 않습니다. 이미 보이면 204 |
| 기록 | `POST_HIDDEN`·`POST_RESTORED`(`section_id` = 기준 분반, `target_user_id` = 작성자, `detail {targetType, targetId, note, reportIds}`) |
| 수용 기준 | BOARD-07 '숨긴 게시물은 학생에게 보이지 않음': '게시물 범위 판정'의 숨김 규칙 |

### POST `/api/posts/reveal-author` · 익명 작성자 확인

| 항목 | 내용 |
| --- | --- |
| 요청 → 응답 | `PostActionRequest`(`note`는 확인 사유, 선택) → 200 `RevealedAuthorResponse` |
| 오류 | 409 `AUTHOR_NOT_ANONYMOUS` |
| 권한 | 분반 교사. 조교·학생은 403. 관리자는 공개 범위 `SCHOOL`·`PUBLIC`이고 신고가 있는 선정 코드만 |
| 대상 | 익명 질문·답변, 별명으로 표시하는 선정 코드(`showAuthor = false`). 실명 게시물은 409입니다. 숨긴 게시물도 됩니다 |
| 기록 | 실명은 identity `RealNames.find(viewer, [작성자], ANONYMOUS_AUTHOR_REVEALED, sectionId, {targetType, targetId, note})`(`sectionId` = 기준 분반)로 읽고, 이 호출이 감사를 정확히 1행(`target_user_id` = 작성자) 씁니다. community는 감사를 따로 쓰지 않습니다 |
| 규칙 | 응답에는 계정 ID·로그인 ID·실명만 담습니다('작성자 표시'의 별명 규칙을 지킴). 확인 자체가 목적인 동작이라 POST입니다(README '경로와 메서드') |
| 수용 기준 | 이 요청마다 `audit_log` 1행. 익명 질문·답변은 목록·상세에서 분반 교사에게 이미 실명이 가므로(11/16 결정) 이 동작의 대상은 별명 표시 선정 코드입니다(질문·답변은 409 `AUTHOR_NOT_ANONYMOUS`) |

### GET `/api/me/badges` · 내 뱃지(4주 조건부)

| 항목 | 내용 |
| --- | --- |
| 응답 | 200 `ListResponse<UserBadgeResponse>`, `awardedAt` 내림차순 |
| 규칙 | 뱃지 정의는 마이그레이션 시드입니다(관리 화면 OPS-06은 다음 단계). 게시판 이름 옆 표시는 `AuthorResponse.badges`입니다 |
| 쓰는 화면 | 학생 프로필. 11/23 구현: 프로필 화면이 없어 학생 앱 막대 내 메뉴의 '내 뱃지'(아래 '11/23 구현 메모') |

### 뱃지 부여(server 작업, 4주 조건부)

| 항목 | 규칙 |
| --- | --- |
| 대상 | 학생 계정, `is_active = true`인 뱃지 |
| 지표(시드 `criteria.metric`) | `SOLVED_PROBLEMS`(통과한 기본 과제 수, learning `passedCount(userId)`), `ACCEPTED_REPLIES`(채택된 답변 수, 숨긴 답변 제외), `EXEMPLARY_SELECTED`(우수 코드 선정 수, 숨긴 선정 제외). 연산은 `>=`만, 기간은 쓰지 않습니다(제안). 속도 지표는 넣지 않습니다(plan.md 2절 권장안). 제안대로 구현(11/23, V7 시드), 결정됨(11/29) |
| 판정 시점 | execution `SubmissionJudged`(`ACCEPTED`), 채택, 선정이 커밋된 뒤 그 학생만 다시 셉니다(`AFTER_COMMIT`) |
| 한 번만 | `INSERT … ON CONFLICT (user_id, badge_id) DO NOTHING`. `level`은 1 |
| 모르는 지표 | 부여하지 않고 경고 로그를 남깁니다(시드 실수 방어) |
| 수용 기준 | BOARD-09 '조건을 만족하면 뱃지 부여, 익명 글에는 뱃지를 표시하지 않음': 위 판정과 '작성자 표시' 표 |

### 수용 기준 대응

| 요구사항 | 수용 기준 | 만족하는 곳 |
| --- | --- | --- |
| BOARD-01 | 질문 하나를 문제 두 개에 연결 | 질문 작성 `problemIds`, 상세 `problems`, 목록 `problemId` |
| BOARD-02 | 학생에게 가는 API 응답에 익명 작성자의 실명·계정 ID가 없음 | '작성자 표시' 표의 `NICKNAME` 규칙을 목록·상세·답변·신고 대상·선정이 함께 씀. 학생 세션으로 받은 제출 게시판·선정 코드 응답을 이어도 별명과 실명·`userId`가 연결되지 않음(제출 게시판 항목에 작성자 없음, `submissionId` null) |
| BOARD-02 | (요구사항 본문) 교사에게 실명, 교사가 실명을 확인하면 기록 | 질문 목록·상세가 분반 교사에게 익명 작성자 실명을 줄 때 응답마다 `ANONYMOUS_AUTHOR_REVEALED` 1행(`PostAuthors` → `RealNames.find`) |
| BOARD-03 | 같은 사용자의 두 번째 공감 거부 | `question_reaction` 기본 키 → 409 `ALREADY_REACTED` |
| BOARD-04 | 기준 충족 전에는 다른 학생의 코드를 API로도 조회할 수 없음 | `board-submissions`의 `isOpen`·빈 `items`, execution.md 제출 상세 404, 선정 코드 `codeLocked` |
| BOARD-05 | 학교 밖으로 공개하면 작성자는 별명으로만 | `PUBLIC` + `showAuthor` 400, 다른 학교 조회자는 언제나 `NICKNAME` |
| BOARD-06 | 신고 목록에 사유와 함께 표시 | 신고 목록의 `reason` |
| BOARD-07 | 숨긴 게시물은 학생에게 보이지 않음 | '게시물 범위 판정'의 숨김 규칙 |
| BOARD-07 | 처리 기록 조회 | 신고 목록 `?status=RESOLVED` |
| BOARD-09 | 조건 만족 시 부여, 익명 글에 표시 안 함 | '뱃지 부여', `AuthorResponse.badges`는 학생이 실명으로 쓴 글과 이름을 보인 선정 코드만(익명 글은 분반 교사에게 `REAL_NAME`으로 가도 `[]`) |
| SEC-08 | 권한·분반 소속 검사 | '게시물 범위 판정' 한 곳 |
| SEC-13 | 상한을 넘는 요청 거부 | '크기·빈도 제한' |

## 실시간 메시지

이 영역에는 4주 범위의 STOMP 메시지가 없습니다. 새 답변·신고 알림은 확장 지점이고, 화면은 들어올 때 REST로 받습니다. 교사 공개 뒤 학생은 게시판을 다시 열어 받습니다.

## 새로 만들거나 바꿀 DTO

바꾸지 않는 것: `CreateQuestionRequest`, `CreateQuestionReplyRequest`, `CreateContentReportRequest`, `ResolveContentReportRequest`(검증만: `resolution`은 `DISMISSED`), `BadgeResponse`(OPS-06 전까지 쓰지 않음). 엔티티 `Curation`에 `val sectionId: Long`을 더했습니다(V4, 11/18 결정됨, 머리 표). 아래 기존 응답 DTO는 web이 아직 쓰지 않아 지금 바꿉니다.

**`CreateCurationRequest`** (바뀜): `submissionId`를 뺍니다(경로로 받음).

**`AuthorResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `kind` | `AuthorDisplayKind` | `REAL_NAME`·`NICKNAME` |
| `name` | String? | 실명, 별명(학생 조회자만), null('작성자 표시' 표) |
| `userId` | Long? | `REAL_NAME`이고 `name`이 있을 때만. `NICKNAME`이면 모든 조회자에게 null |
| `isTeacher` | Boolean | 교사 계정(교사·조교의 답변). `NICKNAME`이면 false |
| `isMine` | Boolean | 조회자 본인의 글 |
| `badges` | `List<BadgeChipResponse>` | 4주 조건부로 추가. 학생이 실명으로 쓴 질문·답변과 이름을 보인 선정 코드만(익명 글이 분반 교사에게 `REAL_NAME`으로 가도 `[]` - 11/23 구현), 그 밖에는 `[]` |

**`BadgeChipResponse`** (새, 4주 조건부): `code` String, `name` String, `level` Short

**`LinkedProblemResponse`** (새): `id` Long(문제 ID), `title` String. 질문 연결은 problems `problemTitles(problemIds)`, 선정 코드는 `problemSummaries(problemVersionIds)`(버전 → 문제 ID·제목)로 채웁니다.

**`QuestionSummaryResponse`** (새, 목록 항목)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | Long | |
| `title` | String | |
| `author` | `AuthorResponse` | |
| `isAnonymous` | Boolean | |
| `status` | `QuestionStatus` | |
| `problems` | `List<LinkedProblemResponse>` | |
| `hasCode` | Boolean | 첨부 코드 있음 |
| `replyCount` | Int | 조회자에게 보이는 답변 수 |
| `hasAcceptedReply` | Boolean | 조회자에게 보이는 채택 답변 있음 |
| `reactionCount` | Long | |
| `hiddenAt` | Instant? | 학생에게는 언제나 null |
| `createdAt` | Instant | |

**`QuestionResponse`** (바뀜)

| 필드 | 타입 | 바뀌는 점 |
| --- | --- | --- |
| `author` | `AuthorResponse` | `authorId`를 대신함 |
| `problems` | `List<LinkedProblemResponse>` | `problemIds`를 대신함 |
| `reactedByMe` | Boolean | 추가 |
| `replies` | `List<QuestionReplyResponse>` | 추가. 학생에게는 숨긴 답변 제외 |

- `author`는 '작성자 표시' 생성 함수가 조회자 기준으로 만들고, `forTeacher`도 익명 글의 작성자 ID·별명을 싣지 않습니다(기존 주석 '익명 글도 작성자 포함'을 바꿈). 두 함수의 차이는 `hiddenBy`와 숨긴 답변 포함 여부입니다.

**`QuestionReplyResponse`** (바뀜): `authorId`를 `author`(`AuthorResponse`)로 바꿉니다. 그 밖은 같습니다.

**`CurationResponse`** (바뀜)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `submissionId` | Long? | 바뀜(Long → Long?). 원 분반 운영에게만, 그 밖에는 null |
| `sectionId` | Long | 추가. 원 분반 |
| `author` | `AuthorResponse` | '작성자 표시' 표 |
| `problem` | `LinkedProblemResponse` | 제출한 문제 |
| `language` | String | |
| `sourceCode` | String? | 목록에서, 그리고 `codeLocked`면 null |
| `codeLocked` | Boolean | 공개 기준 전이라 코드를 뺌 |

- `author`와 `codeLocked`는 서비스가 조회자 기준으로 계산해 생성 함수에 넘깁니다. `hiddenBy`는 운영 범위가 아니면 null입니다.

**`SubmissionBoardResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `assignmentId` | Long | |
| `boardPolicy` | `BoardPolicy` | |
| `dueAt` | Instant? | |
| `boardReleasedAt` | Instant? | |
| `isOpen` | Boolean | 호출자 기준. 분반 운영은 언제나 true |
| `items` | `List<SubmissionBoardItemResponse>` | `isOpen = false`면 `[]` |

**`SubmissionBoardItemResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `submissionId` | Long? | 분반 운영만(선정할 때 씀), 학생에게는 null |
| `userId` | Long? | 분반 운영만(web이 명단 이름을 붙임), 학생에게는 null |
| `isMine` | Boolean | 조회자 본인의 제출 |
| `language` | String | |
| `sourceCode` | String | |

**`ContentReportResponse`** (필드 추가): `target` (`ReportTargetResponse`)

**`ReportTargetResponse`** (새)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `sectionId` | Long | 기준 분반 |
| `questionId` | Long? | 질문·답변이면 질문 ID(화면 열기용) |
| `excerpt` | String | 질문 제목, 답변 본문 앞 100자, 선정 이유 앞 100자 |
| `author` | `AuthorResponse` | 익명이면 `name` null(실명은 작성자 확인으로) |
| `hiddenAt` | Instant? | |

**`PostActionRequest`** (새, 숨김·복구·작성자 확인)

| 필드 | 타입 | 검증 |
| --- | --- | --- |
| `targetType` | `ReportTargetType` | `PROBLEM`은 400 |
| `targetId` | Long | `@Positive` |
| `note` | String? | `@Size(max = 500)`. 숨김·복구 메모, 작성자 확인 사유. 감사 로그 `detail`에만 저장 |

**`RevealedAuthorResponse`** (새)

| 필드 | 타입 |
| --- | --- |
| `userId` | Long |
| `loginId` | String |
| `realName` | String |

**`UserBadgeResponse`** (필드 추가, 4주 조건부): `code` String, `name` String, `description` String. 11/23 구현(기존 `userId`·`badgeId`·`level`·`awardedAt` 유지)

**새 열거형** `AuthorDisplayKind`: `REAL_NAME`, `NICKNAME`. 대상 종류는 기존 `ReportTargetType`을 신고·숨김·작성자 확인이 함께 씁니다.

## 오류 코드

| 코드 | 상태 | 문구(해요체) | 언제 |
| --- | --- | --- | --- |
| `ALREADY_REACTED` | 409 | 이미 공감한 질문이에요. | 같은 사용자의 두 번째 공감(BOARD-03) |
| `REPLY_ALREADY_ACCEPTED` | 409 | 이미 채택한 답변이 있어요. | 다른 답변이 채택된 질문에서 채택 |
| `OWN_REPLY_NOT_ACCEPTABLE` | 409 | 내가 쓴 답변은 채택할 수 없어요. | 질문 작성자가 자기 답변을 채택 |
| `BOARD_RELEASE_NOT_APPLICABLE` | 409 | 공개 기준이 '선생님 공개'인 과제만 직접 공개할 수 있어요. | `TEACHER_RELEASE`가 아닌 과제의 교사 공개 |
| `CURATION_DUPLICATE` | 409 | 이 제출은 이미 같은 종류로 선정했어요. | (제출, 종류) 중복 선정 |
| `SUBMISSION_NOT_CURATABLE` | 409 | 이 제출은 이 종류로 선정할 수 없어요. | 채점 전·시스템 오류 제출, 통과하지 않은 우수 코드, 통과한 잦은 오답, 도전·연습 문제 제출 |
| `PUBLIC_SHARING_CONSENT_REQUIRED` | 409 | 작성자가 전체 공개에 동의하지 않아 전체 공개로 선정할 수 없어요. | `PUBLIC` 선정인데 작성자의 코드 공개 동의가 없음 |
| `ALREADY_REPORTED` | 409 | 이미 신고한 게시물이에요. | 같은 사용자의 같은 대상 두 번째 신고(BOARD-06) |
| `REPORT_ALREADY_RESOLVED` | 409 | 이미 처리된 신고예요. 목록을 새로 고쳐 주세요. | 처리된 신고를 다시 처리, 동시 처리 |
| `AUTHOR_NOT_ANONYMOUS` | 409 | 작성자가 이미 공개된 게시물이에요. | 실명 게시물의 작성자 확인 |

429 `RATE_LIMITED`는 README의 공통 코드를 씁니다.

## 확장 지점

| 기능 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| BOARD-08 금칙어 | 질문·답변 저장 직전의 공통 검사 한 곳. `BLOCK`이면 오류 `BANNED_WORD`(400), `MASK`면 가려 저장 | 쓰기 경로가 질문·답변 둘이고 저장 전 공통 지점이 있음. 오류 코드 추가는 호환. 테이블 `banned_word`가 이미 있음 |
| OPS-06 뱃지 관리 | `POST /api/badges`, `PUT /api/badges/{badgeId}`, 권한 키 `BADGE_MANAGE`, 아이콘 업로드 | 뱃지가 이미 데이터(시드)이고 표시는 `code`·`name`만 씀. `BadgeResponse`가 있음 |
| OPS-02 품질 점검 | `POST /api/reports`가 `PROBLEM`을 받고 `FIXED`로 처리, 관리자 목록 | 열거형·CHECK에 값이 있고, 지금 400인 값을 받는 것은 검증 완화(호환) |
| ADM-11 학기 마감 | 쓰기 엔드포인트(질문·답변·공감·채택·신고·선정)에 마감 409(코드는 organization.md) | 모든 요청이 '게시물 범위 판정' 한 곳을 지남. 읽기는 그대로 |
| ADM-10 과목 복제 | 변경 없음(게시판은 복사하지 않음) | 게시물이 분반에 매여 있음 |
| 학교 관리자 | `CONTENT_MODERATE`·`ANONYMOUS_AUTHOR_REVEAL`·`CURATION_SELECT`를 '학교' 범위로, 학교 단위 선정(`selected_by_scope = SCHOOL`) | 권한 키로 검사하고, 열거형에 `SCHOOL`이 있음 |
| 플랫폼 관리자 선정(BOARD-05 권장) | 같은 선정 POST, `selected_by_scope = PLATFORM`, 권한 키 표에 관리자 열 | 열거형·컬럼이 있음 |
| 개인정보 동의·파기 | 동의 화면이 `pii.consent_record`를 쓰고, `PUBLIC` 선정은 그대로 읽음 | 지금도 identity `Consents.has` 하나로 확인(4주는 픽스처 행과 시연 시드 1~5번 학생 동의 행, 제안대로 구현(11/28), 결정됨(11/29)). 실명은 identity 서비스 한 곳에서 읽음 |
| 공지(범위 밖) | 질문 목록의 고정 글 | 목록이 처음부터 페이지 응답이라 필드 추가가 호환 |
| 수정·삭제, 공감 취소, 채택 변경, 선정 수정 | `PUT /api/questions/{questionId}`, `DELETE /api/questions/{questionId}/reactions/me`, `PUT /api/curations/{curationId}` 등 | 새 경로 추가만 |
| 새 답변·신고 실시간 알림 | `/user/queue/board`의 새 `type` | 메시지 `type` 추가는 호환 |
| 첨부 코드 언어(문법 강조) | `question.code_language` 컬럼과 요청의 nullable 필드 | nullable 요청 필드 추가는 호환 |
| 운영 조치 기록 화면 | `GET /api/sections/{sectionId}/moderation-actions`(`audit_log` 읽기) | 숨김·복구·작성자 확인이 `section_id`·`detail`과 함께 이미 남음 |
| 외부 연동(SSO 등) | identity의 실명 출처 | 이 영역은 identity 서비스로만 실명을 읽음 |

## 결정과 이유

| 결정 | 이유 |
| --- | --- |
| 익명 질문·답변은 분반 교사에게 실명(응답마다 감사), 학생에게 별명, 조교·관리자에게 '익명' | 요구사항 BOARD-02 그대로(11/16 사용자 결정 - 이전 설계의 '작성자 확인으로만'을 바꿈). 조교는 작성자 확인 권한(`ANONYMOUS_AUTHOR_REVEAL`)이 없어 이름 없이 받음(README 권한 키 표). 교사에게 별명을 보내지 않으므로 별명 표시 선정 코드와 익명 글이 이어지지 않음. 목록을 볼 때마다 감사가 쌓이는 것은 받아들임(응답 하나에 1행, `question.is_anonymous` 주석 '교사에게는 항상 실명'과 같은 뜻) |
| 별명은 학생에게만, 학생 응답에 `submissionId` 없음, 제출 게시판 항목에 작성자 없음 | 별명이 한 번 사람과 이어지면 그 사람의 익명 글이 모두 드러남. 응답 하나가 아니라 여러 응답(제출 게시판, 실명 표시 선정 코드)을 이어 봐도 공통 키가 없어야 함 |
| 뱃지는 학생의 실명 표시에만 | 드문 뱃지가 별명을 사람과 잇는 단서가 됨. 결정됨(11/29): requirements BOARD-09 를 '게시판 작성자 이름(실명 표시) 옆, 별명·익명 표시에는 붙이지 않음'으로 고침 |
| 실명 글은 학생에게도 실명 | 작성자가 고른 공개. 별명으로 보이면 위 규칙이 깨짐 |
| 작성자를 `AuthorResponse` 하나로 | 질문·답변·선정·신고 대상의 표시를 한 함수에서 정해, 학생 응답의 실명 누출을 한 곳에서 테스트 |
| 신고·숨김·복구·작성자 확인은 `POST /api/reports`·`POST /api/posts/{동사}`에 본문 `(targetType, targetId)` | README '경로와 메서드'의 여러 종류 대상 예외. 대상별 경로면 9개 |
| 신고 처리는 대상 단위, 숨김은 `posts/hide` 한 경로(미처리 신고도 `HIDDEN`), `resolve`는 조치 없음만 | 같은 글을 여러 학생이 신고해도 한 번에 끝나고, 숨긴 글의 신고가 목록에 남지 않음. 숨김이 두 경로면 권한·감사·질문 상태 계산을 두 곳에서 맞춰야 함 |
| 질문·답변 수정·삭제와 공감 취소, 채택 변경 없음 | 명세에 없음. 신고 뒤 내용이 바뀌거나 지워지면 처리 근거가 사라짐. 문제 글은 숨김으로 대응 |
| 제출 게시판은 학생마다 최근 통과 1건, 작성자·시각·순위 없이 섞은 순서, 페이지 없음 | 서로 배우는 것이 목적이고, 오답 공개는 교사 선정(잦은 오답)으로만. 속도 경쟁을 만들지 않음. 길이는 학생 수로 정해짐 |
| 닫힌 게시판은 200 + `isOpen: false` | 화면을 요청 한 번으로 그리고, 닫혀 있을 때 다른 학생 정보가 하나도 가지 않음 |
| 교사 공개는 `TEACHER_RELEASE`에서만 | 다른 기준의 과제를 공개 동작으로 열면 통과 전 학생이 답을 봄 |
| 우수 코드도 같은 문제의 공개 기준을 따름(`codeLocked`), 같은 문제는 계보 루트로 판정 | BOARD-04 'API로도'. 같은 교사·같은 학교의 다른 분반에 답이 먼저 가지 않게. 교사마다 템플릿을 복제해 배정하므로 복제·학교 공개로 `problem_id`가 달라도 같은 계보면 잠금. 오답 코드는 답이 아니라 잠그지 않음 |
| 도전·연습 문제는 연결·게시판·선정에서 제외 | 다른 학생에게 진로가 드러나지 않게(PRIMM-10). 진로 제출도 `assignment_id`가 기본 과제라 문제 버전으로 거름 |
| 선정은 제출 아래 경로, `curation.section_id` 추가 | 제출이 범위를 정하는 부모. 원 분반이 숨김·신고 처리·목록의 범위라, 매번 다른 패키지의 제출 → 과제를 따라가지 않게 새 V 파일로 컬럼 하나를 더함(11/18 사용자 결정, V4) |
| 관리자는 `SCHOOL`·`PUBLIC` 선정 코드만 | 질문·답변은 분반 게시물이고, 관리자는 학습 기록을 일상적으로 조회하지 않음(요구사항 '역할과 권한') |
| 질문은 학생만, 교사·조교 답변은 실명만(학생에게는 이름 없이 '선생님') | 교사 글은 공지(범위 밖)에 가깝고, 교사 익명은 뜻이 없음. 학생 응답에 교사 실명을 넣지 않음(identity.md 실명 조회 규칙) |
| 채택은 질문 작성자만, 자기 답변 불가, 한 번만 | 채택 답변 수가 뱃지 지표라 부풀리지 않게. 바꾸기를 두지 않아 동시성 규칙이 단순함 |
| 쓰기 빈도 제한은 `board` 하나, 공감·신고는 204 | 질문·답변·신고를 따로 세면 키와 설명만 늘어남. 돌려줄 자원이 없고 web은 수를 더해 표시 |
| 이 영역에 STOMP 없음 | 수업 중 실시간 반영이 필요한 요구사항이 없음. 기준은 REST |
