# 실시간 수업 API

2026-11-02 작성 · 기준: [README](README.md)의 공통 규칙, [요구사항 명세서](../requirements.md), [4주 구현 계획](../plan.md) 3주차, db-artifacts의 `V1__init_schema.sql`, server `lesson` 패키지의 엔티티·DTO

| 항목 | 내용 |
| --- | --- |
| 요구사항 | LIVE-01~04, AUTH-04·05 (함께 지키는 것: NFR-02·05, AUTH-06, SEC-08·11·13) |
| server 패키지 | `lesson` (STOMP 연결·구독 검사는 `shared`의 STOMP 설정) |
| 관련 테이블 | `lesson_session`, `lesson_state_log`, `material` / 다른 영역 서비스로 읽기: `section`, `section_member`, `subject`(organization), `assignment`(learning) / `session_participant`는 → [dashboard.md](dashboard.md) |
| Redis 키 | `lesson:{lessonId}:state` (설계서의 `lesson:{sessionId}:state`와 같은 키) |
| 주차 | 3주차(11/16~11/20) |

차시 ID 이름은 README '데이터 형식'을 따릅니다.

## 개요

- 교사(또는 조교)가 분반에서 **차시**를 시작·종료합니다. 분반당 진행 중인 차시는 1개입니다.
- 차시 동안 **수업 상태**(화면 모드, 조작 잠금, 자료·쪽, 원격으로 연 과제)는 Redis 해시 하나에 있고, 바뀔 때마다 버전이 하나씩 오르며 `lesson_state_log`에 이력이 남습니다.
- 교사는 상태를 REST(`PUT .../state`)로만 바꾸고, server는 바뀐 상태 전체를 분반 수업 채널 `/topic/sections/{sectionId}/lesson`으로 방송합니다. 학생은 이 채널을 구독하고, 다시 연결하면 REST로 현재 상태를 받습니다.
- **수업 자료**(PDF)는 과목 단위로 공유하고, 파일은 권한을 확인한 뒤 Nginx `X-Accel-Redirect`로 같은 출처에서 전달합니다.
- 차시를 끝낼 때 분반 학생의 로그인 세션을 한 번에 해제할 수 있습니다(AUTH-04).

**범위**(README 범위에 더하는 것, 판정은 organization 서비스)

| 범위 | 뜻 |
| --- | --- |
| 자료 과목의 분반 운영 | 자료 과목(`material.subject_id`)의 분반 중 하나에서 분반 운영. `sectionIdsOf(호출자, [TEACHER, ASSISTANT])`의 분반 중 `sectionInfo(sectionId).subjectId`가 자료 과목인 것이 있음 |
| 과목 책임 교사 | 자료 과목을 연 교사. 위에서 찾은 분반의 `sectionInfo(sectionId).subjectOwnerId`가 호출자 |
| 그 자료를 수업에서 본 분반 학생 | `sectionIdsOf(호출자, [STUDENT])`의 분반 차시 `lesson_state_log`에 그 `materialId`가 있음 |

분반 과목(자료 올리기·목록, 상태 변경의 `materialId` 검사)은 `sectionInfo(sectionId).subjectId`입니다.

## 엔드포인트 요약

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/sections/{sectionId}/lessons` | 차시 시작 | `LESSON_OPERATE @ 분반 운영` | LIVE-01 | 3주 |
| GET | `/api/sections/{sectionId}/lessons/current` | 현재 차시와 수업 상태 | 분반 구성원 | LIVE-01·02 | 3주 |
| PUT | `/api/lessons/{lessonId}/state` | 수업 상태 변경(모드·잠금·자료 쪽·과제 원격 열기) | `LESSON_OPERATE @ 분반 운영` | LIVE-02~04 | 3주 |
| POST | `/api/lessons/{lessonId}/end` | 차시 종료, 학생 세션 일괄 해제(선택) | `LESSON_OPERATE @ 분반 운영`, 해제를 고르면 `ACCOUNT_STATUS_MANAGE @ 분반 교사`도 | LIVE-01, AUTH-04 | 3주 |
| POST | `/api/sections/{sectionId}/materials` | 수업 자료(PDF) 올리기 | `LESSON_OPERATE @ 분반 운영` | LIVE-03, SEC-11 | 3주 |
| GET | `/api/sections/{sectionId}/materials` | 분반 과목의 자료 목록 | `LESSON_OPERATE @ 분반 운영` | LIVE-03 | 3주 |
| GET | `/api/materials/{materialId}/file` | PDF 파일 전달 | 자료 과목의 분반 운영, 그 자료를 수업에서 본 분반 학생 | LIVE-03 | 3주 |
| DELETE | `/api/materials/{materialId}` | 수업 자료 삭제 | `LESSON_OPERATE @ 자료 과목의 분반 운영 중 올린 사람, 과목 책임 교사` | LIVE-03 | 3주 |

- 볼 수 없는 분반·차시·자료는 404, 분반 학생이 교사 동작을 요청하면 403입니다(README의 '오류').

## 엔드포인트 상세

### 차시 시작 `POST /api/sections/{sectionId}/lessons`

- **요청·응답:** `StartLessonRequest` → 201 `CurrentLessonResponse`(`lesson`, `state` 모두 채움).
- **오류:** 409 `LESSON_ALREADY_RUNNING`.
- **규칙**
  - 한 트랜잭션에 `lesson_session` 행과 `lesson_state_log` 버전 1을 넣습니다. 초기 상태는 `CODING`, 잠금 해제, 자료·과제 없음입니다(제안값).
  - 커밋한 뒤 Redis 상태 키를 채우고, `LESSON_STARTED`를 방송하고, `LessonStartedEvent`를 발행합니다.
  - '분반당 진행 중 1개'는 부분 고유 인덱스 `lesson_session_one_active`가 보장합니다. 위반 예외를 409로 바꾸므로 동시에 두 번 보내도 1개만 만들어집니다(SEC-04 병렬 테스트).
  - 409 본문에는 진행 중인 차시 ID가 없습니다(README 오류 형식). web은 현재 차시 조회로 ID를 얻어 '종료하고 새로 시작' 안내를 띄웁니다.

- **구현 상태(LIVE-01·02):** 차시 행과 상태 버전 1, 커밋 뒤 Redis 상태 키 채우기와 `LESSON_STARTED` 방송까지 구현했습니다. `LessonStartedEvent`는 받는 곳(dashboard, DASH-01)과 함께 더합니다.

### 현재 차시 `GET /api/sections/{sectionId}/lessons/current`

- **응답:** 200 `CurrentLessonResponse`. 진행 중인 차시가 없으면 `{"lesson": null, "state": null}`입니다. 404는 '볼 수 없음'과 구분되지 않으므로 쓰지 않습니다.
- **구현 상태(LIVE-02):** 상태를 Redis에서 읽고 키가 없으면 `lesson_state_log` 마지막 행으로 다시 채웁니다. 분반을 대신 여는 플랫폼 관리자도 조회할 수 있습니다(시작·종료·상태 변경은 403).
- 학생과 교사가 같은 응답을 받습니다. 이 영역의 응답에는 학생에게 숨길 값이 없습니다(실명·신호·편집 잠금 대상은 싣지 않음).
- 상태는 Redis에서 읽고, 키가 없으면 아래 '상태 저장과 복구'대로 다시 채웁니다. 캐시를 채우는 것이라 GET이 상태를 바꾸는 것은 아닙니다.
- **부르는 때:** 화면을 처음 열 때, STOMP 재연결 직후(구독을 먼저 하고 그다음 조회), 대표 탭이 바뀐 직후(AUTH-05), `LESSON_STATE_CONFLICT`를 받은 뒤.

### 수업 상태 변경 `PUT /api/lessons/{lessonId}/state`

- **요청·응답:** `ChangeLessonStateRequest`(상태 전체 + `baseVersion`) → 200 `LessonStateResponse`(새 버전).
- **오류:** 409 `LESSON_STATE_CONFLICT`, `LESSON_ALREADY_ENDED`, `ASSIGNMENT_NOT_OPEN` / 429 `RATE_LIMITED`(빈도 제한 `lesson-state`: 사용자당 5회 / 1초, 제안값, SEC-13).
- **입력 검사**(400 `VALIDATION_FAILED`, `fieldErrors[].field`에 필드 이름)
  - `materialId`: 이 분반 과목의 자료. 숨김 삭제한 자료는 지금 상태의 `materialId`와 같을 때만 받고(보여 주던 자료는 이어서 넘김), 새로 고르면 `materialId` 오류('지운 자료는 새로 고를 수 없어요.', 11/29).
  - `materialPage`: `materialId`가 있을 때만 필수, 1 이상. 11/29 사용자 결정으로 server 는 PDF 를 해석하지 않아 쪽 수 상한은 보지 않고, 교사 화면의 미리 보기 pdf.js 가 쪽 수를 알기 전이나 열지 못하면 다음 쪽 버튼을 막고 학생 화면은 쪽 수보다 큰 쪽이면 마지막 쪽을 보여 줍니다(web `7f2eeee`·`d327f6e`).
  - `assignmentId`: 이 분반의 과제(learning `findSectionAssignment(sectionId, assignmentId)`). 공개 전이면 409 `ASSIGNMENT_NOT_OPEN`.
- **처리 순서**
  1. 차시를 읽어 범위를 검사하고, 끝난 차시면 409 `LESSON_ALREADY_ENDED`.
  2. Redis Lua(`KEYS`·`ARGV`만 사용, SEC-03): 저장된 `version`이 `baseVersion`과 같으면 필드를 저장하고 `version`을 1 올려 돌려줍니다. 다르면 충돌, 키가 없으면 복구한 뒤 한 번만 다시 시도합니다.
  3. `lesson_state_log`에 새 버전 행을 넣습니다(`changed_by` = 호출자). 그 버전 행이 이미 있으면(Redis 가 옛 스냅숏으로 되살아남) 넣지 않고 충돌입니다. 충돌이면 Redis 를 이력 마지막 행까지 올린 뒤 409 를 돌려줍니다('상태 저장과 복구').
  4. 커밋한 뒤 `LESSON_STATE_CHANGED`를 방송합니다.
- **교사·조교가 동시에 바꿀 때:** 같은 `baseVersion`으로 두 요청이 오면 하나만 성공하고 다른 쪽은 409 `LESSON_STATE_CONFLICT`입니다. web은 최신 상태(받은 메시지 또는 현재 차시 조회)에 자기가 누른 변경 하나만 다시 얹어 보냅니다. 오래된 화면으로 남의 변경을 덮어쓰는 일이 없습니다.
- **같은 교사가 빠르게 넘길 때:** web은 이 요청을 한 번에 하나만 보내고, 응답을 기다리는 동안 누른 쪽 번호는 마지막 것만 보냅니다.
- 학생에게는 이 API가 없습니다(403). '잠금 중 학생은 페이지 이동 불가'는 web이 아래 상태 뜻대로 막습니다. server는 학생이 보는 쪽을 알지 못합니다.
- **구현 상태(11/16, LIVE-02~04 server):** 위 처리 순서와 입력 검사, 빈도 제한, 키가 없을 때 복구 뒤 한 번 다시까지 구현했습니다(server `lesson/service/LessonStates`·`LessonService.changeState`). `materialPage`만 보내도 400 `materialPage`입니다. 자료를 올리는 API(LIVE-03)는 아직 없어 자료 검사는 DB에 넣은 자료로만 확인했습니다. 교사 상단 제어(ClassControl)와 학생 화면 적용은 11/20 에 넣었습니다(아래 '구현 상태(11/20)').

**상태 필드의 뜻**(학생 화면에 적용하는 것은 web 몫)

| `screenMode` | `controlLocked` | 학생 화면 |
| --- | --- | --- |
| `MATERIAL` | `true` | `materialId`의 `materialPage`를 그대로 보여 주고, 쪽 넘김과 다른 화면 이동을 막음(LIVE-03) |
| `MATERIAL` | `false` | 자료를 `materialPage`부터 보여 주고 자유롭게 넘김 |
| `CODING` | `true` | `assignmentId` 과제 풀이 화면에 고정. 과제가 없으면 지금 화면에 고정 |
| `CODING` | `false` | `assignmentId`가 이전에 받은 값과 달라지면 그 과제로 한 번 이동(LIVE-04), 그 뒤 자유 |

- `MATERIAL`인데 `materialId`가 `null`이면 '자료를 준비하고 있어요' 빈 화면입니다.
- 이미 연 과제로 모두를 다시 데려오려면 잠금을 겁니다. 과제 화면은 → [learning.md](learning.md)의 학생 풀이 화면 묶음 응답으로 엽니다.
- **구현 상태(11/18, LIVE-04 web):** 학생 골격(`StudentLessonProvider`)이 내 분반의 수업 채널을 구독하고, 코딩 모드의 `assignmentId`가 이 탭이 그 차시에서 마지막으로 받은 값과 달라지면 그 과제 풀이 화면으로 한 번 이동합니다. 마지막 값은 탭마다 차시별로 `sessionStorage`에 두어 새로 고쳐도 같은 과제로 다시 끌려가지 않고, 새로 연 탭은 한 번 이동합니다(제안). 자료 모드로 바뀌는 것만으로는 이동하지 않습니다. 교사는 수업 화면의 '과제 열기' 카드(`RemoteOpenCard`)에서 과제를 골라 지금 상태 + `baseVersion`으로 PUT 하고, 409 `LESSON_STATE_CONFLICT`면 현재 차시를 다시 받습니다. 잠금(코딩 모드 고정)·자료 모드 학생 화면·상단 ClassControl 은 아래 11/20 입니다.
- **구현 상태(11/20, LIVE-02·03·04 web):** 교사 수업 화면의 과제 열기 카드를 진행 중 카드 안의 수업 제어 한 줄(`LessonControlBar`, 디자인 시스템 ClassControl - 학생 화면 모드 자료·코딩, 조작 잠금·자유, 자료 모드면 자료 고르기·이전·다음 쪽, 코딩 모드면 과제 고르기·'학생 화면에 열기', 수업 끝내기)로 모았습니다. 처음 자료 모드로 바꿀 때 고른 자료가 없으면 첫 자료 1쪽을 함께 보냅니다(제안). 위 '같은 교사가 빠르게 넘길 때'대로 한 번에 하나만 보내고 그동안 누른 것은 모아 마지막 값만 이어 보냅니다. 교사 화면도 분반 수업 채널을 구독해 조교·다른 창의 변경을 바로 반영하고(낮은 버전은 버림), 자료 모드면 '학생 화면 미리 보기'를 보입니다. ClassControl 의 반영 인원·버전(`synced`·`total`)은 학생별 반영 확인이 없어 그리지 않습니다(엣지 케이스 05 는 11/21). 학생은 자료 모드면 학생 골격이 본문 대신 자료 화면(`StudentMaterialView` - '선생님 화면을 보고 있어요 · 자료 n쪽', 잠금이면 넘기는 버튼 없이 선생님 쪽, 풀리면 직접 넘기고 상태 버전이 바뀌면 다시 선생님 쪽, 자료가 없으면 '자료를 준비하고 있어요')을 그리고, 풀이 화면은 숨겨 둔 채 남겨 코딩 모드로 돌아오면 쓰던 그대로 보입니다(대표·보조 탭 모두). 자료 모드에서는 활동 보고의 `stage`·`assignmentId`가 `null`입니다(dashboard.md '보내는 쪽 규칙'). 코딩 모드 + 잠금 + 연 과제면 학생이 다른 경로로 가도 그 풀이 화면으로 되돌리고, 자료 모드·잠금 중에는 앱 막대에 '선생님 화면 보는 중'과 함께 공간 바꾸기 링크를 숨깁니다. 과제 없는 코딩 잠금의 '지금 화면에 고정'은 링크를 숨기는 데까지입니다(주소를 직접 바꾸는 것은 막지 않음).

- **구현 상태(11/21, LIVE-01·02·04 엣지 케이스 web):** 디자인 '실시간 수업 엣지 케이스 9종'을 보고 빈 곳을 채웠습니다. server 는 바꾸지 않았습니다.
  - 끊김(01): web `openStompLink`가 연결됐다가 끊기면 `onDisconnect`를 부르고, 학생 골격은 막대 아래 '연결이 끊겼어요 · 다시 연결하는 중이에요' 띠(보조 탭에도 전함)를 보입니다. collab 이 끊기면 수정·제작 편집기는 계속 쓰게 두고(다시 붙으면 Yjs 가 보냄) 제출만 막으며 '계속 써도 돼요. 연결되면 자동으로 올려요. 제출은 연결된 뒤에 할 수 있어요.' 한 줄을 보입니다. 디자인의 '이 기기에 저장됨'은 브라우저 저장소에 남기지 않으므로 쓰지 않았습니다.
  - 다시 연결(02): 위 '부르는 때'대로 구독 먼저, 그다음 현재 차시를 다시 받습니다. 받는 쪽 순서 규칙대로 조회하는 사이에 받은 같은 차시의 높은 버전(과 더 나중 차시)은 덮어쓰지 않고, 진행 중 차시가 없다는 응답은 그대로 씁니다. 끊길 때 보던 수업과 비교해 '다시 연결됐어요.'와 끊긴 동안 바뀐 것(수업이 끝남·시작됨, 자료·코딩 화면으로 바꿈, 그 밖의 상태 변경)을 알립니다. 편집 잠금은 `code-documents` 알림 연결이 다시 붙을 때 문서 조회의 `editLocked`로 바로잡습니다(→ workspace.md).
  - 선생님이 다른 과제를 열었을 때(04): 원격으로 연 과제로 옮기면 풀이 화면 위에 '선생님이 ○○ 과제를 열었어요 · 쓰던 코드는 저장돼 있어요' 띠를 보입니다.
  - 늦게 들어온 학생: 처음 연결 때의 조회로 지금 상태(자료 모드·잠금 고정·연 과제)로 바로 맞춥니다(11/18·11/20 동작, 11/21 테스트와 브라우저 확인).
  - 교사 쪽 끊김(대시보드 상태 06 의 수업 제어 문구): 교사 수업 화면은 수업 채널이 끊기면 '다시 연결될 때까지 화면 전환과 잠금은 잠시 쓸 수 없어요' 띠와 함께 수업 제어를 막고, 다시 연결되면 다시 받고 알립니다.
  - 이미 진행 중인 수업(07): 디자인은 확인 창이지만 수업 화면이 곧 그 수업이라, 409 `LESSON_ALREADY_RUNNING`이면 '이미 진행 중인 수업이 있어요' 알림과 함께 현재 차시를 다시 받아 보여 줍니다. 자료를 불러오지 못했을 때(08)는 `PdfPage`에 '다시 시도'를 더했습니다(디자인의 '학생 화면은 바꾸지 않았어요'는 자료를 먼저 받은 뒤 상태를 바꾸는 흐름이 아니라 쓰지 않음). 03(보조 탭)·09(종료 확인)는 11/18·11/19 것 그대로입니다.
  - 넣지 않은 것: 반영되지 않은 학생(05, ClassControl `synced`·`total`)은 학생별 반영 버전을 주는 API·메시지가 설계에 없어 그리지 않았습니다. 끊긴 동안 수업이 끝나며 세션이 해제된 학생은 `LESSON_ENDED`를 받지 못해 로그인 화면 이유가 '오래 사용하지 않아'로 보입니다(server 가 해제 이유를 주지 않음).

### 차시 종료 `POST /api/lessons/{lessonId}/end`

- **요청·응답:** `EndLessonRequest` → 200 `EndLessonResponse`.
- **권한:** `LESSON_OPERATE @ 분반 운영`. `releaseStudentSessions = true`이면 `ACCOUNT_STATUS_MANAGE @ 분반 교사`도 필요하고, 조교가 `true`로 보내면 차시도 끝내지 않고 403입니다.
- **오류:** 409 `LESSON_ALREADY_ENDED`.
- **규칙**
  1. `ended_at IS NULL`인 행만 `ended_at = now()`로 바꿉니다. 바뀐 행이 없으면 409이므로 두 번 눌러도 한 번만 끝납니다.
  2. 커밋한 뒤 Redis 상태 키를 지우고, `LESSON_ENDED`를 방송하고, `LessonEndedEvent`를 발행합니다(편집 잠금·접속 집계 정리 → [workspace.md](workspace.md), [dashboard.md](dashboard.md)).
  3. 해제를 골랐으면 방송한 다음에 분반 학생(organization `currentStudentIds(sectionId)`)의 세션을 identity `SessionRelease.release(userIds, actorId, sectionId, detail)`로 해제합니다. 교사·조교 세션은 그대로 둡니다. 방송이 먼저라 학생 화면은 '수업이 끝나 로그아웃됐어요'를 띄울 수 있습니다.
  4. 해제는 학생마다 감사 로그 `SESSION_RELEASED`(`section_id`, `detail` `{"lessonId": 12}`)를 남깁니다(ADM-05와 같은 기록).
  5. 해제 중 오류가 나도 종료는 되돌리지 않습니다. `releasedStudentCount`가 실제로 해제한 학생 수이고, 남은 학생은 계정 관리의 세션 해제(→ [identity.md](identity.md))로 처리합니다.
- **구현 상태(LIVE-01·02):** 종료와 해제를 트랜잭션 두 개로 나눴습니다. 해제는 분반 학생 전체를 한 트랜잭션에서 처리하므로 `releasedStudentCount`는 성공하면 분반 학생 수, 실패하면 0(경고 로그)입니다. 커밋 뒤 Redis 상태 키를 지우고 `LESSON_ENDED`를 방송한 다음 해제합니다. `LessonEndedEvent`는 받는 곳(workspace 편집 잠금 정리)과 함께 더합니다.

### 자료 올리기 `POST /api/sections/{sectionId}/materials`

- **구현 상태(11/17, LIVE-03):** 올리기·목록·파일·지우기를 이 절대로 구현했습니다(server `MaterialService`, 11/17 에는 PDFBox 3.0.5 - 11/29 에 뺌, 아래 '파일 검사'). 파일 전달은 설정 `primecode.storage.material-x-accel`(기본 false = server 가 직접 보냄)이고, 시연 서버는 11/22 부터 true 입니다(infra `deploy/compose.yaml`의 server `MATERIAL_X_ACCEL`, `deploy/nginx.conf`의 `internal` `/_protected/materials/` - 아래 '파일 전달'). web 은 수업 화면의 자료 카드(올리기·미리 보기)와 pdf.js 쪽 보기(`PdfPage`, 잠금이면 넘기는 버튼 없음), 11/20 학생 자료 모드 화면(위 '구현 상태(11/20)')까지 있습니다.

- **요청:** `multipart/form-data`. `title`(텍스트, `CreateMaterialRequest` 규칙)과 `file`(PDF). **응답:** 201 `MaterialResponse`(`subjectId`는 `sectionInfo(sectionId).subjectId`).
- **파일 검사**(SEC-11). 실패하면 400 `VALIDATION_FAILED`, `fieldErrors[].field = "file"`
  - 크기 20MB 이하(제안값). Spring multipart 한도도 파일 20MB·요청 21MB로 두고, 한도를 넘는 예외도 같은 응답으로 바꿉니다.
  - 파일 이름은 저장하지 않지만 multipart 칸 머리글 상한(2KB, `server.tomcat.max-part-header-size`, 11/11 - 전에는 기본 512B 라 한글 이름 약 137자부터 '파일이 너무 커요'로 거부, SEC-11)이 같이 걸려, 이보다 긴 파일 이름은 올리기 자체가 거부됩니다([identity.md](identity.md) 일괄 등록의 파일 이름과 같은 설정).
  - 첫 바이트가 `%PDF-`. 클라이언트가 보낸 Content-Type과 확장자는 믿지 않습니다.
  - PDF 를 해석하지 않습니다(11/29 사용자 결정 - 서버 공격면을 줄이려고 크기와 매직 바이트만, server `2bbf589`·`5644c7a`). 11/17~11/28 에는 PDFBox 로 열리고 암호가 없고 1~300쪽인지 보고 쪽수를 `page_count`에 넣었습니다. 이제 깨진·암호 걸린 PDF 도 201 이고 `page_count`는 NULL 입니다(`MaterialResponse.pageCount`는 원래 `integer|null`). 쪽 수·암호·깨짐은 화면의 pdf.js 가 열 때 보고 안내합니다('이 PDF 는 열 수 없어요' 등, web `PdfPage`·`StudentMaterialView`).
- **요청 크기**(SEC-13): Nginx는 이 경로(`^/api/sections/[0-9]+/materials$`)에만 `client_max_body_size 21m`을 둡니다. 21MB를 넘으면 Nginx가 413으로 끊으므로 web은 올리기 전에 20MB를 확인합니다. 11/22 infra `deploy/nginx.conf`에 넣었습니다(전에는 전역 1m 이라 1MB 넘는 PDF 가 시연 서버에서 413). 나머지 `/api`는 11/29 사용자 결정으로 server 의 다른 요청 상한과 같은 `client_max_body_size 4m`입니다(전에는 Nginx 기본 1MB 라 1MB~4MiB 요청 - 큰 템플릿·테스트케이스 저장 - 이 413).
- **저장:** 저장소 키는 server가 `materials/{subjectId}/{UUID}.pdf`로 만들고 파일 이름을 쓰지 않습니다. 저장소에 먼저 올리고(트랜잭션 밖) 행을 저장하며, 행 저장이 실패하면 올린 객체를 지웁니다.

### 자료 목록 `GET /api/sections/{sectionId}/materials`

- **응답:** 200 `{ "items": MaterialResponse[] }`, 최근 올린 순. 분반 과목의 자료 전체(같은 과목의 다른 분반이 올린 것 포함)이고, 숨김 삭제한 자료(`deleted_at` 있음, 11/29)는 뺍니다.
- 과목당 수십 개 수준이라 길이가 정해진 목록으로 둡니다(페이지 없음).
- 학생 자료실 화면은 4주 범위에 없으므로 학생은 403입니다.

### 파일 전달 `GET /api/materials/{materialId}/file`

- **범위:** 자료 과목의 분반 운영은 모두, 학생은 '그 자료를 수업에서 본 분반 학생'일 때만(위 '범위'). 아직 보여 주지 않은 자료는 404입니다. 숨김 삭제한 자료도 같은 범위로 받습니다(수업 기록을 다시 볼 수 있게, 11/29).
- 상태 기록을 커밋한 뒤 방송하므로, 자료를 바꾼다는 메시지를 받은 학생은 바로 파일을 받을 수 있습니다.
- **응답:** 200, 본문 없이 아래 헤더를 보내고 Nginx가 저장소에서 파일을 이어 보냅니다.

| 헤더 | 값 |
| --- | --- |
| `X-Accel-Redirect` | `/_protected/materials/{storageKey}` (Nginx가 지우므로 브라우저에 가지 않음) |
| `Content-Type` | `application/pdf` |
| `Content-Disposition` | `inline; filename="material-{materialId}.pdf"` (사용자가 쓴 제목을 헤더에 넣지 않음) |
| `Cache-Control` | `private, max-age=86400` (객체는 바뀌지 않음) |
| `X-Content-Type-Options` | `nosniff` |
| `Cross-Origin-Resource-Policy` | `same-origin` |

- 같은 출처로 전달하므로 COEP(`require-corp`)에서도 pdf.js가 받습니다. 저장소의 서명 URL과 저장소 키를 JSON 응답에 넣지 않습니다(`MaterialResponse`에 없음).
- Nginx가 없는 로컬 개발에서는 설정값 하나로 server가 저장소에서 읽어 직접 보냅니다(제안).
- 시연 Nginx(11/22, infra `deploy/nginx.conf`): `internal` 위치 `/_protected/materials/`가 SeaweedFS filer `127.0.0.1:8888/buckets/primecode-materials/`에서 읽습니다. 저장소 키가 `materials/`로 시작해 실제 경로는 `/_protected/materials/materials/{subjectId}/{UUID}.pdf`입니다. X-Accel 로 넘기면 server 응답의 보안 헤더가 빠지므로 Nginx 가 위 표의 `X-Content-Type-Options`·`Cross-Origin-Resource-Policy`를 다시 붙이고, filer 가 붙이는 `Content-Disposition`(server 것과 두 개가 되면 Chrome 이 거부하고 저장소 키가 드러남)·CORS·소유자 헤더는 숨기며, 세션 쿠키는 저장소로 보내지 않습니다. 직접 요청은 404 입니다. 로컬 nginx 컨테이너로 확인했고 시연 서버 반영 확인은 남았습니다.
- web의 pdf.js는 쪽만 canvas 로 그리고 뷰어 스크립트를 쓰지 않아 PDF 안의 스크립트를 실행하지 않습니다. pdf.js 6 은 eval 을 쓰지 않아 `isEvalSupported` 같은 끌 옵션이 없습니다(`PdfPage` 주석). 화면 CSP(`script-src 'self'`) 아래에서 미리 보기가 그려지는 것을 확인했습니다(11/22, SEC-01·10).

### 자료 삭제 `DELETE /api/materials/{materialId}`

- **응답:** 204. **오류:** 이미 숨김 삭제한 자료는 404. 올린 사람이 아니고 과목 책임 교사도 아니면 403.
- 수업에서 보여 준 자료(`lesson_state_log`가 참조)는 숨김 삭제입니다: `material.deleted_at`을 채워(db-artifacts V9, 조건부 `UPDATE … WHERE deleted_at IS NULL`이라 동시에 지워도 한 번) 목록에서만 빠지고, 행·수업 기록·저장소 객체는 남습니다(11/29 사용자 결정, server `da02b7a` - 11/17~11/28 에는 409 `MATERIAL_IN_USE`). 보여 준 적 없는 자료는 지금처럼 행 삭제를 커밋한 뒤 저장소 객체를 지우고, 객체 삭제가 실패하면 로그만 남깁니다.
- 숨김 삭제한 자료의 객체·행을 실제로 지울 시점은 정하지 않았습니다(보유기간 파기는 범위 밖). 리허설 정리(infra `seed/rehearsal.mjs clean`)는 숨긴 자료 행을 지우고 저장소 객체 키를 출력합니다(11/29).

### STOMP 연결과 세션 (AUTH-04~06, SEC-08)

공통 연결·SEND·구독 규칙(연결 검사, 사용자별 연결 수, 세션이 사라지거나 분반에서 빠지면 연결 닫기)은 README 'server가 강제하는 규칙'을 따르고, 여기에는 수업 채널과 탭·세션에 관한 것만 적습니다. 지금 `SecurityConfig`는 `/ws`를 `denyAll`로 막으므로 README의 연결 규칙을 더합니다. 대표 탭 선출(Web Locks)과 보조 탭 전달(BroadcastChannel)은 web 몫입니다.

| 항목 | 규칙 |
| --- | --- |
| 수업 채널 구독 | `/topic/sections/{sectionId}/lesson`. SUBSCRIBE 때 분반 구성원인지 검사하고, 아니면 거부(ERROR 프레임). 학생도 구독하므로 교사 전용 정보는 이 대상에 싣지 않음. 11/16 구현: 현재 구성원(`left_at` 없음)만, 관리자도 거부 |
| 한 사용자의 여러 연결 | 허용(개수 한도는 README). 대표 탭이 바뀌는 순간 두 연결이 겹치고, 교사는 창을 여러 개 씀 |
| 탭 구분 | server는 탭을 구분하지 않음. 모든 탭이 같은 쿠키로 REST를 부를 수 있고, 보조 탭 편집 불가는 web과 collab 연결(→ [workspace.md](workspace.md))이 맡음 |
| 대표 탭(11/18 web) | `realtime/tabLeader`가 Web Lock `primecode-lesson-leader-{userId}`을 잡은 탭 하나만 STOMP(수업 채널 구독·활동 보고)와 collab 에 연결합니다. 받은 수업 상태는 BroadcastChannel `primecode-lesson-{userId}`로 보조 탭에 전하고, 보조 탭은 처음 한 번 현재 차시를 REST 로 받은 뒤 전달만 씁니다. 대표 탭을 닫으면 기다리던 탭이 잠금을 받아 연결하고 현재 차시를 다시 조회합니다. Web Locks 가 없는 브라우저는 모든 탭이 대표입니다. 학생 계정에는 수업 중이 아니어도 같은 규칙을 적용합니다(탭 역할이 수업 시작·종료마다 바뀌지 않게, 제안) |
| 비활동 만료 | HTTP 세션 60분(`server.servlet.session.timeout`, 제안값). REST 요청만 연장하고 STOMP 메시지는 연장하지 않음. 열어 둔 채 떠난 탭이 세션을 붙잡지 않게 하기 위해서. 만료·해제 뒤 재연결은 인증 실패 → web은 로그인 화면. 11/19 구현: server 가 세션이 사라진 STOMP 연결을 1분 안에(해제는 바로) 닫고(`StompConnections`), web 은 연결됐던 STOMP 가 끊기거나 요청이 401 `UNAUTHENTICATED`면 로그인 화면으로 보내며 이유 띠('오래 사용하지 않아 로그아웃되었어요', 일괄 해제 알림 `studentSessionsReleased`를 받았으면 '수업이 끝나 로그아웃되었어요')를 보이고 같은 브라우저의 다른 탭(AUTH-05 보조 탭 포함)에도 BroadcastChannel 로 알림 |

### 상태 저장과 복구 (LIVE-02, NFR-05)

| 상황 | 동작 |
| --- | --- |
| 평소 | Redis 해시 `lesson:{lessonId}:state`가 현재 상태(필드: 상태 필드 5개, `version`, `changedBy`, `changedAt`), `lesson_state_log`가 이력. 버전은 Redis Lua가 올림 |
| Redis 키가 없음(재시작·비움) | 진행 중인 차시면 `lesson_state_log` 마지막 행으로 다시 채움. 키가 없을 때만 쓰는 Lua라 서버 두 대가 동시에 채워도 한 번. 버전도 그 행의 값 |
| Redis 가 옛 스냅숏으로 되살아남(11/28 RDB 기본값에서 강제 종료 - 11/29 부터 AOF `appendfsync everysec`이라 잃는 것은 1초 안팎, infra `load/README.md` '결과(11/29 NFR-03 시드 문제)') | 키는 있지만 버전이 이력보다 낮음. 상태 변경은 새 버전 행이 이력에 이미 있으면 덮어쓰지 않고 409 `LESSON_STATE_CONFLICT`이고, 충돌하면 Redis 를 이력 마지막 행까지 올림(저장된 버전이 그 행 이하일 때만 쓰는 Lua). 교사 화면은 409 뒤 현재 차시를 다시 받아 이어 바꿈. 바로잡기 전까지 현재 차시 조회는 옛 상태를 돌려주고, 이미 더 높은 버전을 받은 학생은 낮은 버전을 버림 |
| 서버 재시작·순차 배포 | 서버 메모리에 상태가 없음. 끊긴 클라이언트가 다른 서버에 다시 연결해 구독하고 현재 차시를 조회 |
| 이력 기록 실패 | Redis 버전은 이미 올라갔으므로 500을 돌려주고 방송하지 않음. 다음 변경이 다음 번호로 이어지고, 이력 번호에 빈 칸이 생길 수 있음 |
| 차시 종료 | 상태 키 삭제. 종료를 잊은 차시를 위해 키 TTL 12시간(제안값, 바뀔 때마다 갱신). TTL로 지워져도 위 복구로 다시 채움 |
| 받는 쪽 순서 | 같은 `lessonId`에서 이미 받은 것보다 낮은 `version`은 버림. 같으면 덮어씀(복구 뒤 같은 번호가 다시 올 수 있음) |

### 다른 영역에 주는 lesson 서비스

엔드포인트가 아니라 server 안에서 부르는 것입니다. 다른 영역은 `lesson_session`과 Redis 상태 키를 직접 읽지 않고 이것을 부릅니다.

| 이름 | 돌려주는 것 | 쓰는 곳 |
| --- | --- | --- |
| `findActiveLessonId(sectionId)` | 진행 중인 차시 ID, 없으면 `null` | execution·learning·ai(`submission`·`code_run`·`activity_response`·`ai_conversation`의 `session_id`), dashboard(스냅샷·학생 상세의 진행 중 차시), workspace(잠금 대상 차시) |
| `findActiveLessonIds(sectionIds)` | 진행 중인 차시 ID 목록(`List<Long>`, 조회 한 번). 진행 중인 차시가 없는 분반은 빠지고 분반 ID와의 짝은 돌려주지 않음 | workspace(편집 잠금 `EditLocks`), `isControlLocked` |
| `activeLessons()` | 진행 중인 차시 전체의 `lessonId`·`sectionId` | dashboard(10초·2초 작업) |
| `latestLessonId(sectionId)` | 분반의 가장 최근 차시(진행 중이면 그 차시), 없으면 `null` | dashboard(학생 상세의 기본 차시) |
| `lessonIdsOf(sectionId)` | 분반의 차시 ID 전체(끝난 차시 포함) | dashboard(신호 목록·미검토 신호 수·학생 상세 신호의 분반 범위) |
| `lessonInfo(lessonId)` | `lesson`(`LessonSessionResponse`: `sectionId`, `endedAt`)과 진행 중일 때만 `state`(`LessonStateResponse`: `screenMode`, `changedAt` 등, Redis 키가 없으면 '상태 저장과 복구'대로 채움). 없는 차시면 `null` | workspace(차시 읽기), dashboard(`INACTIVE` 판정 DASH-06, 활동 보고·`?lessonId=`·신호 검토의 범위 검사) |
| `isControlLocked(sectionIds)`(11/23 구현) | 분반들의 진행 중 차시 중 수업 상태가 조작 잠금(`controlLocked = true`, 화면 모드 무관)인 것이 있는지. 요청마다 `currentState`로 읽음 | practice(자유 연습 수업 잠금 PRAC-06, → [practice.md](practice.md)) |
| `currentState(lessonId)`(11/19 구현) | 진행 중 차시의 현재 상태(`LessonStateResponse`, Redis 키가 없으면 '상태 저장과 복구'대로 채움). 구현은 `lessonInfo`가 상태를 싣지 않고 이것을 따로 둠 | lesson 현재 차시·상태 변경, dashboard(`INACTIVE` 판정 DASH-06) |
| `LessonStartedEvent`·`LessonEndedEvent`(`lessonId`, `sectionId`) | — | dashboard(접속·집계 시작과 정리), workspace(편집 잠금 정리). `AFTER_COMMIT`으로 받고 두 번 받아도 결과가 같게 |

### 수용 기준 확인

| 요구사항 | 수용 기준 | 확인 방법 |
| --- | --- | --- |
| LIVE-01 | 진행 중인 분반의 두 번째 차시 시작 거부 | 차시 시작을 두 번(병렬 포함) → 201 하나, 나머지 409 `LESSON_ALREADY_RUNNING` |
| LIVE-02 | 30명 접속 중 1초 안에 반영 | 봇 30명이 수업 채널 구독 → 상태 변경 응답 시각과 `LESSON_STATE_CHANGED` 수신 시각 차이 p95 1초 이내(NFR-02). 11/18 중간 점검: server 통합 테스트 `LessonStateFanoutTest`(서로 다른 학생 30명의 STOMP 연결, 모드 전환 5번)에서 요청을 보내기 직전부터 받을 때까지 최대 34ms·p95 34ms·중앙값 22ms(로컬 맥, 서버 한 대). 11/21 게이트 리허설: 교사 브라우저 수업 제어로 10번 바꾼 것을 봇 30명이 받은 300건 p50 12ms·p95 26ms·최대 27ms, 스크립트로 8번 바꾼 240건 p50 5ms·p95 8ms |
| LIVE-02 | 끊었다 다시 연결하면 최신 상태 | 연결을 끊은 동안 상태 변경 2회 → 재연결 후 현재 차시 조회의 `version`이 마지막 값. 11/21: web 테스트(학생 `StudentLessonProvider`·교사 `LessonPage`)와 브라우저(학생 탭의 STOMP 를 막은 동안 자료 모드·2쪽·잠금·편집 잠금 → 다시 연결하자 자료 2쪽 잠금과 '연결이 끊긴 동안 선생님이 자료 화면으로 바꿨어요' 알림, 코딩 모드로 바꾸자 읽기 전용 '선생님이 내 코드를 고치고 있어요', server 를 내렸다 올림, 끊긴 동안 수업 끝냄) |
| LIVE-03 | 교사의 페이지 이동이 학생 화면에 반영 | `materialPage` 변경 → 메시지의 `materialPage`, web 통합 테스트(Vitest)와 브라우저(11/20 대표·보조 탭이 교사 쪽을 따라감, 11/21·11/22 봇 30명) |
| LIVE-03 | 잠금 중 학생은 페이지 이동 불가 | 학생의 상태 변경 403 + web 통합 테스트(Vitest, `MATERIAL`·잠금에서 쪽 넘김 막힘)와 브라우저(11/20) |
| LIVE-04 | 학생 화면이 해당 과제로 이동 | `assignmentId` 변경 → 메시지 → web 통합 테스트(Vitest)와 브라우저 |
| AUTH-04 | 만료 시간이 지나면 재로그인 요구 | 테스트 설정에서 만료를 짧게 → 다음 요청 401 `UNAUTHENTICATED`, STOMP 연결 닫힘. 11/19: server `LessonApiTest`(세션 키 TTL 60분, 키가 사라지면 401·연결 닫힘), web `auth/sessionEnd.test.tsx`, 브라우저(세션 키 TTL 을 15초로 줄이자 대표·보조 탭 모두 1분 안에 로그인 화면) |
| AUTH-04 | 일괄 해제 후 다른 컴퓨터에서 로그인 가능 | `releaseStudentSessions: true`로 종료 → 다른 클라이언트에서 로그인 200, 이전 쿠키는 401. 11/19: 해제 뒤 학생 STOMP 연결 바로 닫힘·교사 연결 유지(server 테스트), 브라우저 학생 대표·보조 탭이 '수업이 끝나 로그아웃되었어요'와 함께 로그인 화면, 다른 클라이언트 로그인 200 |
| AUTH-05 | 탭 두 개에 모드 전환이 함께 반영 | 대표 탭만 server 에 연결하고(server 는 탭을 구분하지 않음) BroadcastChannel 로 보조 탭에 전달: web 통합 테스트(`StudentLessonProvider.test` AUTH-05)와 브라우저 탭 두 개(11/18·11/20) |
| AUTH-05 | 대표 탭을 닫으면 다른 탭이 이어받음 | web 통합 테스트(`tabLeader.test`, `StudentLessonProvider.test` '대표 탭을 닫으면 보조 탭이 이어받아…' - 연결·현재 차시 다시 조회·막음 풀기, 11/22)와 브라우저(11/18·11/22) |
| AUTH-05 | 보조 탭에서 편집 불가 | 보조 탭은 collab 에 연결하지 않고 편집기 읽기 전용·제출 막음, 11/22 부터 수정·제작 언어 바꾸기와 예측·조사 답 내기도 막음(web `SolvePage.test`, 브라우저 탭 두 개, → workspace.md) |
| AUTH-06 | 변경 전에는 다른 화면과 API에 접근 불가 | 임시 비밀번호 계정으로 `/ws` 연결 → 거부(수업 채널 구독·활동 보고 불가) |
| SEC-08 | 다른 분반의 수업 조회 불가 | 다른 분반 학생의 현재 차시 조회·구독·파일 요청 → 404·구독 거부 |
| SEC-08 | 학생이 수업 채널에 방송 불가 | 학생 연결로 `/topic/sections/{id}/lesson`에 `LESSON_ENDED` SEND → ERROR 프레임, 다른 구독자는 받지 않음. `/topic/sections/**` 구독 → 거부 |
| SEC-11 | PDF 형식·크기 검사 | PDF가 아닌 파일(첫 바이트가 `%PDF-` 아님), 20MB 초과 → 400. 암호 걸린·깨진 PDF 는 11/29 부터 받고 화면의 pdf.js 가 안내 |

위 표의 'web 통합 테스트'는 Vitest + Testing Library 로 앱 경로를 그리는 테스트(`renderApp`)입니다. 브라우저 E2E 도구는 두지 않고 실제 브라우저 확인으로 대신합니다.

## 실시간 메시지

| 방향 | 대상 | type | 필드 | 요구사항 |
| --- | --- | --- | --- | --- |
| server → 분반 구성원 | `/topic/sections/{sectionId}/lesson` | `LESSON_STARTED` | `lesson`(`LessonSessionResponse` 모양), `state`(`LessonStateResponse` 모양) | LIVE-01 |
| server → 분반 구성원 | `/topic/sections/{sectionId}/lesson` | `LESSON_STATE_CHANGED` | `state`(`LessonStateResponse` 모양, 상태 전체) | LIVE-02~04 |
| server → 분반 구성원 | `/topic/sections/{sectionId}/lesson` | `LESSON_ENDED` | `lessonId`, `endedAt`, `studentSessionsReleased`(boolean) | LIVE-01, AUTH-04 |

- 형식은 `../contracts/stomp/lessons.schema.json`이 기준입니다(11/16).
- 상태 전체를 실어 보내므로 받은 학생이 다시 조회하지 않습니다(NFR-02).
- 분반 단위 대상이라 학생은 차시 ID를 모르는 상태에서도 시작 알림을 받습니다. 다른 영역이 이 대상에 `type`을 더할 때도(예: organization.md `SECTION_SETTINGS_CHANGED`) 분반 구성원 모두가 볼 수 있는 내용만 싣습니다.

## 새로 만들거나 바꿀 DTO

**`ChangeLessonStateRequest`(바꿈)** 필드 추가

| 필드 | 타입 | 검증 | 뜻 |
| --- | --- | --- | --- |
| `baseVersion` | `Int` | 필수, `@Positive` | 클라이언트가 알고 있던 현재 상태 버전. 다르면 409 `LESSON_STATE_CONFLICT` |

- 나머지 필드는 그대로이고 상태 전체를 보냅니다(`null`이면 '없음'). 서비스 검사: `materialId`가 있으면 `materialPage` 필수.
- 아직 배포 전인 API라 `baseVersion`을 처음부터 필수로 둡니다. 이후에 더하는 필드는 README 규칙대로 nullable(`null`이면 유지)입니다.

**`LessonStateResponse`(바꿈)** 필드 이름 변경

| 이전 | 새 이름 | 이유 |
| --- | --- | --- |
| `sessionId` | `lessonId` | 경로·메시지의 `lessonId`와 맞추고 로그인 세션과 구분. web이 아직 쓰지 않아 지금 바꿈 |

**`CurrentLessonResponse`(새)**: 현재 차시 조회, 차시 시작 응답

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `lesson` | `LessonSessionResponse?` | 진행 중인 차시. 없으면 `null` |
| `state` | `LessonStateResponse?` | 그 차시의 현재 상태. `lesson`이 `null`이면 `null` |

**`EndLessonRequest`(새)**

| 필드 | 타입 | 검증 | 뜻 |
| --- | --- | --- | --- |
| `releaseStudentSessions` | `Boolean` | 필수 | 분반 학생의 로그인 세션 일괄 해제(AUTH-04). 화면의 확인 대화상자에서 고름 |

**`EndLessonResponse`(새)**

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `lesson` | `LessonSessionResponse` | 끝난 차시(`endedAt` 채움) |
| `releasedStudentCount` | `Int` | 실제로 세션을 해제한 학생 수. 해제를 고르지 않았으면 0 |

그대로 쓰는 DTO: `StartLessonRequest`, `LessonSessionResponse`, `CreateMaterialRequest`(multipart의 `title` 필드), `MaterialResponse`.

## 오류 코드

| 코드 | 상태 | 문구(해요체) | 언제 |
| --- | --- | --- | --- |
| `LESSON_ALREADY_RUNNING` | 409 | 이미 진행 중인 수업이 있어요. 그 수업을 먼저 끝내 주세요. | 진행 중인 차시가 있는 분반에서 차시 시작(`lesson_session_one_active`) |
| `LESSON_ALREADY_ENDED` | 409 | 이미 끝난 수업이에요. | 끝난 차시를 종료하거나 상태를 바꿀 때 |
| `LESSON_STATE_CONFLICT` | 409 | 수업 화면이 먼저 바뀌었어요. 바뀐 화면을 확인하고 다시 시도해 주세요. | `baseVersion`이 현재 버전과 다를 때(조교·다른 창이 먼저 바꿈) |
| `ASSIGNMENT_NOT_OPEN` | 409 | 아직 공개되지 않은 과제예요. 공개일을 바꾼 뒤 열어 주세요. | 공개일 전인 과제를 원격으로 열 때 |
| `MATERIAL_IN_USE` | 409 | (11/29 에 지움) | 11/28 까지 수업에서 보여 준 자료를 지울 때. 11/29 사용자 결정으로 숨김 삭제 204 가 되어 오류 코드를 없앰(server `cb8266f`) |

## 확장 지점

| 기능 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| ADM-11 학기 마감 | 마감한 분반의 차시 시작은 409 새 코드(예: `SECTION_ARCHIVED`). 마감할 때 진행 중인 차시는 종료 서비스 함수를 그대로 부름(해제 없음) | 종료가 서비스 함수 하나이고, 오류 코드 추가는 호환되는 변경 |
| ADM-10 과목 복제 | 저장소 객체를 새 키로 복사(CopyObject)하고 새 과목의 `material` 행을 만듦(숨김 삭제한 자료는 뺌) | 자료가 과목 단위이고 `storage_key`는 server가 만든 키라 복사본을 따로 둘 수 있음 |
| OPS-04 시스템 상태 | STOMP 연결 수, 방송 지연 지표(Micrometer → Prometheus) | 연결·방송이 shared STOMP 설정 한 곳을 지남 |
| 공지 | 분반 수업 채널의 새 `type` 또는 새 대상 | 받는 쪽이 모르는 `type`을 버림(README) |
| 학교 관리자 | `LESSON_OPERATE` 배정 표에 열 추가 | 권한 키로 검사 |
| 수업 상태 항목 추가(예: 타이머) | `ChangeLessonStateRequest`·`LessonStateResponse`·`lesson_state_log`에 nullable 필드(요청에서 `null`이면 유지) | README의 PUT 필드 추가 규칙, 메시지가 상태 전체라 `type`을 늘리지 않음 |
| 지난 차시 목록·수업 다시 보기 | `GET /api/sections/{sectionId}/lessons`(계속 늘어나는 목록이므로 페이지), `lesson_state_log` 재생 | 차시와 상태 이력이 이미 DB에 남음 |
| 학생 자료실·자료 형식 추가 | 자료 목록의 학생용 응답, `material.content_type` 허용 목록 | 같은 경로에서 범위별 응답(README), 전달 경로는 형식과 무관 |

## 결정과 이유

- **수업 채널을 분반 단위로:** 학생은 차시 ID를 모른 채 '수업 시작'을 받아야 하고, 학기 내내 한 대상만 구독하면 됩니다. 차시는 메시지의 `lessonId`로 구분합니다.
- **교사 조작은 REST로만:** 응답 코드, CSRF, 입력 검사, 빈도 제한을 그대로 쓰고 테스트하기 쉽습니다. STOMP는 server → 클라이언트 알림만 맡습니다.
- **상태 전체 PUT + `baseVersion`:** 기존 `ChangeLessonStateRequest`를 재사용합니다. 모드·잠금·쪽·과제를 따로 바꾸는 엔드포인트 여러 개는 PATCH를 쓰지 않는 규칙과 `null` 뜻이 부딪히고, 같은 필드의 순서 문제는 그대로 남아 얻는 것이 적습니다. 조교와 동시에 바꿔도 덮어쓰지 않고 409로 알립니다.
- **버전은 Redis Lua, 이력·복구는 DB:** 계획대로 Redis에서 원자적으로 올리고, `lesson_state_log`는 이력과 Redis 유실 때 복구에 씁니다. 기록 실패로 생기는 빈 번호는 허용합니다.
- **현재 차시가 없으면 200 + `null`:** 404는 '볼 수 없음'과 구분되지 않습니다.
- **자료는 과목 소속, 경로는 분반 아래:** 권한을 분반 소속(분반 운영)으로 검사하므로 교사가 늘 쓰는 분반 맥락에서 부릅니다. 응답의 `subjectId`로 공유 범위가 드러납니다.
- **파일은 X-Accel-Redirect:** COEP 때문에 다른 출처(저장소) 직접 다운로드를 쓰지 않고(명세서 기술 결정), 권한 검사는 server가 합니다.
- **학생은 수업에서 보여 준 자료만:** 교사가 미리 올린 자료(정답 PDF 등)가 ID만으로 새지 않게 합니다.
- **세션 연장은 REST만:** STOMP 활동 보고로 연장하면 컴퓨터실에 열어 둔 탭이 세션을 계속 붙잡아 AUTH-04가 깨집니다. 한 차시(45분)보다 만료(60분)가 깁니다.
- **종료와 일괄 해제를 한 요청으로:** 교사 화면의 확인 대화상자 하나로 끝나고, 해제 대상(그 분반 학생)이 차시에서 바로 정해집니다.
