# 교사 대시보드 API

2026-11-02 작성 · 기준: [README](README.md)의 공통 규칙, [요구사항 명세서](../requirements.md), [4주 구현 계획](../plan.md) 3주차, db-artifacts의 `V1__init_schema.sql`, server `monitoring` 패키지의 엔티티·DTO

| 항목 | 내용 |
| --- | --- |
| 요구사항 | DASH-01~06·08·09, PRIMM-09 (학생별 경로 표시는 PRIMM-10, 4주 조건부, 데이터는 → [learning.md](learning.md)). 함께 지키는 것: SEC-04·06·08·13, NFR-04·05 |
| server 패키지 | `monitoring` (구독 검사는 `shared`의 STOMP 설정) |
| 관련 테이블 | 쓰기: `activity_event_summary`, `alert`, `session_participant` / 다른 영역 서비스로 읽기: `lesson_session`, `section`, `section_member`, `assignment`, `assignment_progress` |
| Redis 키 | 아래 'Redis 키' 표 |
| 주차 | 3주(11/18~11/20). PRIMM-09의 단계 계산은 2주 web 학생 화면과 함께, 전송·기록은 차시가 생기는 3주(11/18, DASH-01과 함께) |
| 계획 조정 | 11/14 결정: 제안대로 plan.md 2주차 11/14 세션 C의 PRIMM-09(서버 기록)를 3주차 11/18 세션 B로 옮김. `activity_event_summary.session_id`가 NOT NULL이라 차시(LIVE-01, 3주) 없이는 기록할 곳이 없음. web의 지금 단계는 풀이 화면에서 고른 활동의 단계(`PrimmStepper` current)이고, 보고는 11/18에 붙임 |
| 구현 상태 | 11/18(DASH-01·PRIMM-09): server 활동 보고 받기(`ActivityReports`, 검사를 통과하지 못하면 경고 로그만), Redis 키(`ActivityKeys`, Lua 반영), 10초 구간 기록·접속 끊김·차시 종료 때 남은 구간 기록과 키 삭제(`ActivityWindows`), 2초 묶음 `DASHBOARD_STUDENTS_CHANGED`와 스냅샷(`DashboardService`·`DashboardTiles`), 주기 작업 `MonitoringSchedules`(`primecode.monitoring.scheduled`, 10초 경계 cron·2초), STOMP 보내기·구독 규칙. web 학생 대표 탭의 보고(`lessons/ActivityReporter`)와 교사 대시보드 화면(`/t/sections/{id}/dashboard`, 학생 타일 격자, 타일 → 원격 편집). 형식은 `contracts/stomp/activity-reports`·`dashboard`. 11/19(DASH-03~06·08·09): 막은 붙여넣기 기록(db-artifacts V5, 사용자 결정), 신호 `LARGE_INSERT`(활동 보고)·`FREQUENT_SUBMISSION`(execution `SubmissionAccepted`)·`INACTIVE`(10초 작업 `InactiveStudents`)와 `ALERT_CREATED`, 수업 중 실행·제출의 구간 수·반응(`CodeRunRecorded`·`SubmissionAccepted`), 신호 목록, 분반 설정 변경 알림 `SECTION_SETTINGS_CHANGED`(organization). web 편집기 붙여넣기 막기와 `blockedPasteCount` 보고, 대시보드 타일 신호 칩·화면 이탈 합계·확인 필요 요약·최근 신호 목록. 11/20(DASH-02·09, ADM-09): 학생 상세 묶음(`StudentDetails`), 신호 검토 POST(조건부 UPDATE 한 문장)와 `ALERT_REVIEWED`, 학생 구성원 변경의 `DASHBOARD_ROSTER_CHANGED`, 학생 화면 비노출 확인 테스트(`StudentExposureApiTest`). web 대시보드 타일·최근 신호에서 오른쪽 학생 상세(지금 상태·원격 편집·신호 검토·활동 요약·과제별 진행과 예측·조사 응답·제출 기록과 제출 코드·케이스별 결과)와 실시간 반영. 11/21(DASH-01 남은 것, web 만): 디자인 '대시보드 상태 6종'과 봇 리허설 (아래 '11/18 구현 메모'·'11/19 구현 메모'·'11/20 구현 메모'·'11/21 구현 메모') |

차시 ID 이름은 README '데이터 형식'을 따릅니다.

## 개요

- 수업 중 학생 화면(대표 탭)은 10초마다, 그리고 PRIMM 단계가 바뀌거나 화면으로 돌아오면 바로 **활동 보고**(STOMP)를 보냅니다. server는 Redis에 모아 10초마다 `activity_event_summary`·`session_participant`에 기록합니다.
- server는 활동 보고, 제출 이벤트, 10초 작업으로 **확인 필요 신호**(`LARGE_INSERT`·`FREQUENT_SUBMISSION`·`INACTIVE`)를 만듭니다. 판정이 아니라 교사가 검토할 알림입니다.
- 교사·조교는 **스냅샷 REST**로 대시보드를 처음 그리고, 분반 운영 전용 채널로 2초마다 **바뀐 학생 타일만** 받습니다. 학생 상세 묶음, 신호 목록·검토도 이 영역입니다.
- 학생은 신호·활동 집계·임계값을 REST·STOMP 어느 경로로도 받지 않습니다.

**범위**(README 범위에 더하는 것)

| 범위 | 뜻 |
| --- | --- |
| 신호 차시의 분반 운영 | 신호 차시(`alert.session_id`)의 분반(lesson `lessonInfo(lessonId).lesson.sectionId`)에서 분반 운영 |

## 엔드포인트 요약

| 메서드 | 경로 | 하는 일 | 권한 | 요구사항 | 상태 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/sections/{sectionId}/dashboard` | 대시보드 스냅샷(학생 타일 전체) | `CLASS_RECORD_VIEW` @ 분반 운영 | DASH-01·06·08, PRIMM-09·10 | 3주(11/18 구현, `tracks`는 4주 조건부 - 구현(11/23)) |
| GET | `/api/sections/{sectionId}/student-details/{userId}` | 학생 상세 묶음 | `CLASS_RECORD_VIEW` @ 분반 운영 | DASH-02·04·08·09, PRIMM-10 | 3주(11/20 구현, `tracks`는 4주 조건부 - 구현(11/23)) |
| GET | `/api/sections/{sectionId}/alerts` | 확인 필요 신호 목록(페이지) | `CLASS_RECORD_VIEW` @ 분반 운영 | DASH-03·05·06·09 | 3주(11/19 구현) |
| POST | `/api/alerts/{alertId}/review` | 신호 검토 기록 | `CLASS_RECORD_VIEW` @ 신호 차시의 분반 운영 | DASH-09 | 3주(11/20 구현) |

- STOMP 활동 보고(학생 → server)와 대시보드 채널 구독은 아래 상세와 '실시간 메시지'에 있습니다(3주).
- 분반 학생이 위 REST를 부르면 403, 분반을 볼 수 없으면 404입니다(README '오류'). 플랫폼 관리자는 분반을 볼 수 있지만 `CLASS_RECORD_VIEW`가 없으므로 403입니다(학습 기록을 일상적으로 조회하지 않음, organization.md '범위 판정').
- 학생의 '본인 기록 열람'은 진행(→ learning.md), 제출(→ [execution.md](execution.md)), AI 대화(→ [ai.md](ai.md))로 충족하고, 활동 집계와 신호는 학생에게 주지 않습니다(DASH-09).

## 엔드포인트 상세

### 활동 보고 `SEND /app/lessons/{lessonId}/activity` (PRIMM-09, DASH-01·03·04·08)

**보내는 쪽(web) 규칙**

| 항목 | 규칙 |
| --- | --- |
| 보내는 탭 | 대표 탭만(AUTH-05). 진행 중 차시가 있을 때만(lesson.md의 현재 차시 조회·`LESSON_STARTED`) |
| 주기 | 10초마다. 값이 모두 0이어도 보냅니다(접속 신호). 단계·과제가 바뀌거나 화면 이탈이 끝나면 바로 보내고 10초 타이머를 다시 시작합니다(PRIMM-09) |
| 값 | 직전 보고 이후의 수. 보낸 뒤 0으로 |
| `stage`·`assignmentId` | 지금 보고 있는 풀이 화면의 활동 단계와 과제. 풀이 화면이 아니면(홈, 자료 모드) 둘 다 `null` |
| `keystrokeCount` | 편집기와 답안 입력 칸의 키 입력 수 |
| `maxInsertChars` | CodeMirror 트랜잭션 중 `tr.isUserEvent("input")`(타이핑·붙여넣기·끌어 놓기·자동 완성)인 것 하나가 넣은 글자 수의 최댓값 |
| 제외(DASH-03) | 교사 원격 편집은 collab에서 온 원격 Yjs 갱신이라 `input` 사용자 이벤트가 아니므로 세지 않습니다. 템플릿 초기화(→ [workspace.md](workspace.md))도 원격 갱신으로 들어오고, web이 직접 바꾸는 경우에도 `input`이 아닌 트랜잭션으로 넣습니다. 실행 취소·다시 실행(`undo`·`redo`)도 세지 않습니다 |
| `pasteCount` | 편집기에 반영된 붙여넣기 수 |
| `blockedPasteCount` | 분반 설정 `blockPaste`가 켜져 막은 붙여넣기·끌어 놓기 수(DASH-04). 막은 것은 `maxInsertChars`에 넣지 않음. 설정은 분반 응답의 `settings.blockPaste`이고, 수업 채널의 `SECTION_SETTINGS_CHANGED`(`sectionId`만, 값 없는 알림)를 받으면 `GET /api/sections/{sectionId}`로 다시 받음(→ [organization.md](organization.md)) |
| `focusLostSeconds` | `visibilitychange`(hidden)와 창 `blur`로 화면을 떠나 있던 초(반올림, DASH-08) |

**server 검사**(통과하지 못하면 버리고 경고 로그만 남깁니다. 응답·ERROR 프레임을 보내지 않고 연결은 유지합니다)

| 항목 | 규칙 |
| --- | --- |
| 차시 | 진행 중(lesson `lessonInfo(lessonId)`의 `lesson.endedAt`이 `null`). 끝난 차시의 보고는 버림 |
| 보낸 사람 | 차시 분반의 현재 학생(`STUDENT`, `left_at IS NULL`). 교사·조교·다른 분반 학생의 보고는 버림(SEC-08). 보고마다 확인(학생 30명 기준 초당 3건 수준) |
| 형식 | `ActivityReportMessage`. 모르는 필드, 범위 밖 값이면 버림(SEC-06) |
| 크기 | 2KB(제안값, README의 16KB보다 작게, SEC-13) |
| 빈도 | 빈도 제한 `activity`: 학생당 30개 / 60초(제안값). 넘으면 버림(STOMP라 429를 보내지 않음) |
| `assignmentId` | 저장된 값과 다를 때만 이 분반 과제인지 확인(learning `findSectionAssignment(sectionId, assignmentId)`). 아니면 `null`로 바꿔 처리 |

**server 처리**

1. Redis Lua 하나로(`KEYS`·`ARGV`만, SEC-03) `events` 해시에 수를 더하고, `maxInsertChars`는 큰 값만 남기고, `stage`·`assignmentId`를 저장하며 이전 값을 돌려받습니다.
2. `online`에 지금 시각을 넣습니다. 새로 들어왔으면(첫 접속·재접속) 바뀐 학생입니다.
3. **반응**이면 `presence`를 지금 시각으로 바꾸고 `inactive`에서 뺍니다(빠지면 바뀐 학생). 반응 = 키 입력·붙여넣기·차단된 붙여넣기가 1 이상, 단계·과제 변경, 새로 접속. 실행·제출은 이벤트로 따로 셉니다(아래 '받는 이벤트').
4. 단계·과제가 바뀌었으면 바뀐 학생입니다(PRIMM-09).
5. `maxInsertChars`로 `LARGE_INSERT`를 판정합니다(아래 '신호 생성 규칙').

- STOMP 메시지는 HTTP 세션을 연장하지 않습니다(→ lesson.md '비활동 만료'). 보고가 세션을 붙잡지 않으므로 AUTH-04와 부딪히지 않습니다.
- 클라이언트 보고는 조작할 수 있습니다. 신호는 판정이 아닌 알림이라 보안 통제로 쓰지 않습니다(아래 '결정과 이유').

**11/18 구현 메모**

- `blockedPasteCount`는 11/18에는 Redis 에만 모으고 버렸고, 11/19 사용자 결정(db-artifacts V5 `activity_event_summary.blocked_paste_count`)으로 10초 구간마다 기록합니다.
- 10초 구간 행은 `presence`의 학생 중 **접속 중이거나 꺼낸 수가 있는 학생만** 넣습니다(설계의 '학생마다'에서 좁힘 - 수업 중 나간 학생에게 0 행이 계속 쌓이지 않게). 접속 중이면 수가 모두 0이어도 한 행(단계 기록)입니다.
- `session_participant`의 `first_joined_at`은 처음 기록한 구간의 마지막 보고 시각, `last_seen_at`은 마지막 보고 시각(`online` 점수)입니다. `SessionParticipant` 엔티티는 설계대로 `monitoring` 으로 옮겼습니다.
- 학생 보고의 키 입력은 창의 `keydown`(조합 키만 누른 것 제외)으로 셉니다. 넣은 글자·붙여넣기는 편집기의 사용자 입력 트랜잭션(`input`·`input.paste`·`input.drop`)만 세어 collab 원격 갱신(교사 편집)은 들어가지 않습니다(DASH-03).
- 대시보드 화면의 학생 번호는 분반 명단의 `studentNo`(없으면 '-'), 이름은 실명(없으면 로그인 ID)입니다. 타일을 누르면 그 학생이 지금 보고한 과제(`assignmentId`)의 원격 편집 화면으로 가고, 아직 과제를 보고하지 않았으면 누를 수 없습니다(`aria-disabled`).

**11/19 구현 메모**

- 막은 붙여넣기: web 편집기(`CodeEditor`의 `blockPaste`)가 분반 설정이 켜져 있으면 `paste`·`drop` 이벤트의 기본 동작을 막고 수를 셉니다. 학생 화면은 '이 수업에서는 붙여넣기를 쓸 수 없어요.' 한 줄을 보입니다(디자인 분반 설정 대지 문구). 설정은 학생 골격이 내 분반 목록으로 처음 받고, 대표 탭이 수업 채널 `SECTION_SETTINGS_CHANGED`·다시 연결 때 `GET /api/sections/{id}`로 다시 받아 보조 탭에 전합니다. 막은 것도 반응으로 봅니다(설계 '반응' 그대로).
- 실행·제출 이벤트는 execution 이 저장 커밋 뒤 트랜잭션 밖에서 내므로 monitoring 은 `@TransactionalEventListener(AFTER_COMMIT, fallbackExecution = true)`로 받습니다. 이벤트 필드는 받는 곳이 쓰는 것만 넣었습니다(`SubmissionAccepted`: `submissionId`·`userId`·`sectionId`·`assignmentId`·`lessonId`·`submittedAt`, `CodeRunRecorded`: `codeRunId`·`userId`·`lessonId`·`executedAt`). execution.md 표의 나머지 필드(`problemVersionId`·`codeChanged`·`stage` 등)는 받는 곳(시도 수 등)과 함께 더합니다.
- 반복 제출은 수업 중(진행 중 차시가 있는) 제출만 `submit:rate:{userId}`에 넣습니다. 수업 밖 제출이 3분 창에 섞이지 않게 하려는 것으로, 설계의 '신호는 차시 안에서만'과 같은 범위입니다.
- 무반응: 자료 모드에서는 판정하지 않을 뿐 아니라 이미 있는 무반응 표시(`inactive`)도 지웁니다(신호 행은 남김). 자료를 보는 학생 타일에 '반응 없음'이 계속 늘어나지 않게 하려는 것입니다. 판정은 Lua 하나(마지막 반응 읽기 + `ZADD NX`)라 활동 보고의 반응 반영과 섞이지 않습니다. 접속 끊김은 10초 작업의 구간 기록 뒤에 판정하므로 끊긴 학생은 판정하지 않습니다.
- 신호 `detail`의 `since`는 ISO 시각 문자열입니다. `AlertResponse.lessonId`(설계 '바꾸는 것')로 바꿨고, 대시보드 채널 `ALERT_CREATED`는 커밋된 신호 행 그대로입니다.
- web 대시보드는 진행 중 차시의 검토 전 신호를 `GET /api/sections/{id}/alerts?lessonId=&reviewed=false&size=100`으로 받고 `ALERT_CREATED`를 앞에 더합니다. 타일 칩은 `openAlerts` 종류마다 하나(값은 그 종류의 최근 신호 `detail` - 대량 입력 '+n자', 반복 제출 'n회/3분', 반응 없음은 `inactiveSince`부터 분)이고, 화면 이탈 합계는 신호가 아닌 집계라 회색 칩(`info`)으로 둡니다(DASH-08). 신호 목록은 타일 격자 아래 최근 10건만 보이는 최소 목록이고 검토(DASH-09 POST)는 11/20 학생 상세와 함께입니다.
- 화면 이탈 시간 보고는 11/18에 이미 들어가 있었습니다(`useActivityReporter`가 창 `blur`·`visibilitychange`로 셈).

**11/20 구현 메모**

- 학생 상세는 server `monitoring/service/StudentDetails`이고, 과제별 진행은 assignment `StudentAssignments.studentProgress`, 기본 차시는 lesson `ActiveLessons.latestLessonId`입니다. `StudentAssignmentProgressResponse`에 `problemId`(과제 문제)를 더했습니다(설계 표에 없음). web 이 활동 제목·정답과 케이스 입력을 출제 화면 묶음 `GET /api/problems/{problemId}/editor?versionId=`('분반 과제 문제' 범위)로 잇는데, 그 경로에 문제 ID 가 필요하기 때문입니다. 응답 필드 추가라 호환됩니다.
- 이동·탈퇴한 학생도 이 분반 기록을 보고(`wasStudent`), `live`는 지금 수강 중이고 진행 중 차시가 있을 때만입니다. `activity`는 `session_participant`가 없으면 `null`입니다.
- 신호 검토는 `AlertService.review`가 새 트랜잭션에서 조건부 UPDATE 와 다시 읽기를 하고, 커밋 뒤 그 학생을 `dirty`에 넣고 `ALERT_REVIEWED`를 보냅니다. 차시 없는 신호(`session_id` null)는 범위를 정할 수 없어 404입니다.
- `DASHBOARD_ROSTER_CHANGED`는 학생 역할의 `SectionMembershipChanged`마다 한 번입니다(일괄 배정이면 학생 수만큼). web 이 1초 모아 스냅샷·명단을 한 번 다시 받습니다.
- web 은 디자인 '학생 상세 · 신호 검토'대로 타일을 누르면 오른쪽 면(`?student=`)에 상세를 열고, 원격 편집은 상세의 '원격 편집하기'로 옮겼습니다(11/18 에는 타일을 누르면 바로 원격 편집). 최근 신호 목록의 이름도 상세를 엽니다.
- 디자인의 검토 결과 세그먼트(문제 없음·이야기함·다시 볼게요)는 `ReviewAlertRequest`에 결과 칸이 없어(확장 지점 '검토 결과 분류') 메모(선택, 500자)와 '검토 기록하기' 버튼으로 만들었습니다. 디자인 상세 면의 실시간 코드 미리보기와 'AI 대화 n건'은 4주 범위 밖이라 넣지 않았습니다.
- 학생 화면 비노출은 server `StudentExposureApiTest`(학생의 이 영역 REST·제출 목록·응답 열람 403, 학생이 받는 응답에 신호·집계 필드와 임계값 없음, 신호가 수업 채널에 오지 않음)와 web `pages/student/noMonitoring.test.ts`(학생 화면 소스에 신호·집계 API 와 신호 칩이 없음)로 확인합니다.

**11/21 구현 메모**

- 상태 6종은 web 화면만 바꿨습니다(server 그대로). 01 수업 전: 빈 상태 '아직 수업을 시작하지 않았어요'와 '수업 시작하기'(담당 교사·조교, lesson 차시 시작 뒤 스냅샷 다시 받기, 409 도 다시 받기) 아래 진행률 타일. 위 '차시가 없을 때'의 안내 띠를 이 빈 상태로 바꿨고, '미검토 신호 링크'는 신호 목록 화면이 없어 넣지 않았습니다. 02 시작했지만 아무도 접속하지 않음: 전체 보기에서 접속 0명이면 격자 대신 '아직 아무도 들어오지 않았어요'(오프라인 거르기로 타일을 볼 수 있음). 03 거른 결과 없음: 거르기 세그먼트(전체·확인 필요·오프라인 - 상태 대지의 세 개, 본 대지의 '반응 없음·이탈'과 정렬은 넣지 않음)와 빈 상태·'전체 학생 보기'. 디자인 문구의 '왼쪽 메뉴에 숫자로'는 탐색 막대에 숫자가 없어 '위의 확인 필요 숫자로'로 바꿨습니다. 04 분반을 옮긴 학생: 명단을 `includeLeft=true`로 받아(남은 신호의 이름도 보이게) 수업 시작 뒤 분반에서 빠진 학생을 '분반에서 빠짐 · 기록 유지' 타일과 안내 한 줄로 보이고 인원 수에서는 뺍니다. 옮긴 분반 이름은 명단 응답에 없어 쓰지 않았습니다. 05 불러오는 중: 타일 모양 뼈대. 06 교사 쪽 연결이 끊김: '연결이 끊겼어요 · 학생 상태는 시:분 기준이에요' 띠, 다시 연결되면 위 '부르는 때'대로 스냅샷·신호를 다시 받고 알립니다. 대지의 ClassControl(반영 인원·버전)은 대시보드 위에 두지 않았고(수업 화면에 있음), 학생별 반영 확인 API 가 없어 `synced`·`total`도 그리지 않았습니다.
- 봇 리허설(로컬 맥, 서버 한 대): 2초 작업은 바뀐 학생이 있을 때만 보내므로, 평소에는 10초 구간 기록이 모든 보고 학생을 바뀐 학생으로 넣어 10초마다 32명 묶음이 오고(키 입력만 한 반응은 바뀐 학생이 아님 - 위 활동 보고 Lua), 화면 모드를 바꾸면 학생들의 즉시 보고로 다음 2초 묶음에 30명이 옵니다. 묶음을 받은 지연은 p50 2~4ms·최대 9ms였습니다.

**11/23 구현 메모(PRIMM-10 학생별 경로)**

- 학생별 경로(기본·심화·보충)는 타일 `tracks`(취소 안 된 진로 행, 빈 목록이면 기본)와 학생 상세 `assignments[].tracks`(취소 포함)입니다. 위 표의 learning `progressOf(sectionId)`는 따로 만들지 않고 기존 assignment `StudentAssignments.passedCounts`(진행률)에 `tracks`(학생 ID → 그 분반 과제의 열린 진로 행, 공개 전 과제 포함)를 더해 스냅샷·2초 묶음이 같은 함수(`DashboardTiles.tiles`)로 씁니다. 학생 상세는 기존 `studentProgress`가 진로 행을 이미 담고 있었습니다.
- monitoring `ProgressActivity`가 learning `AssignmentProgressChanged`(통과·시도 수가 바뀜)·`StudentTrackChanged`(진로 열림·취소)를 커밋 뒤 받아, 그 분반에 진행 중 차시가 있으면 학생을 `dirty`에 넣습니다(다음 2초 묶음). 두 이벤트에 `sectionId`를 실었습니다(learning.md '맞춤 진로 구현'). 차시가 없으면 넣지 않고 스냅샷을 다시 받을 때 보입니다.
- 형식은 [contracts/stomp/dashboard.schema.json](../contracts/stomp/dashboard.schema.json)의 타일 `tracks`(`AssignmentProgressResponse` 모양)입니다. 학생에게는 대시보드 채널을 주지 않으므로 교사 전용 이름(`ENRICH`·`REMEDIAL`)을 그대로 씁니다.
- 확인은 server `TrackDashboardApiTest`(자동 보충·교사 배정 심화·다른 학생의 통과가 묶음에 오고, 스냅샷 경로, 취소 뒤 타일에서 빠지고 학생 상세에는 취소 포함으로 남음)입니다.
- web(11/23): 타일 아래 '경로' 줄에 갈래 아이콘 배지(열린 진로가 없으면 테두리만 '기본', 있으면 '심화'·'보충')를 그립니다. 확인 필요 신호는 주의 색 칩·타일 테두리라 모양이 다릅니다. 학생 상세는 과제별 진행 줄 아래 진로마다 '심화 · 통과'·'보충 · 취소됨' 배지입니다(web `DashboardPage.test`·`StudentDetailPanel.test`).

### Redis 키

모두 `monitoring`이 씁니다. 차시 키는 TTL 12시간(lesson.md와 같음, 쓸 때마다 갱신)이고 차시가 끝나면 지웁니다.

| 키 | 자료형 | 내용 |
| --- | --- | --- |
| `lesson:{lessonId}:online` | 정렬 집합 | 학생 ID → 마지막 보고 시각(ms). 접속 여부 |
| `lesson:{lessonId}:presence` | 정렬 집합 | 학생 ID → 마지막 반응 시각(ms, 설계서 키). 이 차시에 보고한 적이 있는 학생 목록도 됨 |
| `lesson:{lessonId}:inactive` | 정렬 집합 | 무반응 표시 중인 학생 ID → 무반응 시작 시각. 무반응 한 번에 신호 하나 |
| `lesson:{lessonId}:events:{userId}` | 해시 | 현재 10초 구간의 수(`keystrokes`, `maxInsertChars`, `pastes`, `blockedPastes`, `focusLostSeconds`, `runs`, `submits`, `reacted`)와 현재 위치(`stage`, `assignmentId`). 위치는 구간을 기록해도 지우지 않음(설계서 키) |
| `lesson:{lessonId}:dirty` | 집합 | 다음 2초 묶음에 보낼 바뀐 학생 ID. 구간 기록(`ActivityWindows.record`)·무반응 표시 지우기(`InactiveStudents.clear`) 끝에서도 `EXPIRE` 12시간(`ActivityKeys.TTL`)을 걸어, 차시 종료로 키를 지운 뒤 늦게 돈 기록이 끝난 차시의 키를 TTL 없이 남기지 않습니다(11/29 사용자 결정, server `b37057d`) |
| `lesson:{lessonId}:dashboard-version` | 문자열(`INCR`) | 묶음 메시지 버전 |
| `submit:rate:{userId}` | 정렬 집합 | 제출 ID → 접수 시각, 최근 180초만(설계서 키). `FREQUENT_SUBMISSION` 판정 |
| `alert:cooldown:{lessonId}:{userId}:{alertType}` | 문자열(`SET NX EX`) | 같은 신호가 짧은 시간에 여러 번 생기지 않게 |

### server 작업 (ShedLock 없이, 서버 2대가 같이 돌아도 결과가 한 번)

**10초 작업**(10초 경계마다, 진행 중 차시는 lesson 서비스 `activeLessons()`로 읽음. 2초 작업도 같음)

| 단계 | 동작 | 한 번만 되는 이유 |
| --- | --- | --- |
| 구간 기록 | `presence`에 있는 학생마다 `events` 해시의 수 필드를 Lua로 꺼내며 지우고, `activity_event_summary` 한 행을 넣음(`window_start` = 경계 − 10초, `current_stage` = 해시의 `stage`). 같은 키가 이미 있으면 `ON CONFLICT DO UPDATE`로 수는 더하고 `max_insert_chars`는 `GREATEST`. smallint 칸은 32767에서 멈춤 | 꺼내기가 원자적이라 값은 한 서버만 가짐 |
| 참여 기록 | `session_participant` upsert: `first_joined_at`은 처음 한 번, `last_seen_at` = 마지막 보고, 구간에 반응이 있었으면 `active_seconds += 10` | 위와 같음 |
| 접속 끊김 | `online`에서 25초(제안값) 넘게 보고가 없는 학생을 빼고 `inactive`에서도 뺌 | `ZREM`이 1을 돌려준 서버만 바뀐 학생으로 표시 |
| 무반응 | 아래 `INACTIVE` 규칙 | `ZADD NX`가 1을 돌려준 서버만 신호를 만듦 |
| 바뀐 학생 | 구간을 기록한 학생(참여 시간·이탈 시간이 바뀜) | — |

**2초 작업**(DASH-01)

- 진행 중 차시마다 `SPOP lesson:{lessonId}:dirty 100`으로 바뀐 학생을 꺼내고, 스냅샷과 같은 함수로 그 학생들의 타일을 만들어 `INCR dashboard-version`과 함께 `DASHBOARD_STUDENTS_CHANGED`를 보냅니다. 꺼낸 학생이 없으면 보내지 않습니다.
- `SPOP`이 원자적이라 학생마다 한 서버만 보냅니다. 같은 2초에 서버 두 대가 메시지를 하나씩 보낼 수 있고, 받는 쪽이 `version`으로 정리합니다.

**차시 시작·종료**

- `LessonStartedEvent`: 할 일 없음(키는 첫 보고 때 생김).
- `LessonEndedEvent`: 그 차시의 남은 구간을 바로 기록하고 차시 키를 모두 지웁니다. 이후 보고는 '차시' 검사에서 버립니다. 교사 화면은 수업 채널의 `LESSON_ENDED`를 받아 스냅샷을 다시 받습니다.

**복구(NFR-05)**

| 상황 | 동작 |
| --- | --- |
| Redis 비움·재시작 | 다음 보고(10초 안)에 접속·위치가 다시 채워짐. 기록 전 구간 최대 10초 분량을 잃음. `inactive`·쿨다운 키가 사라져 같은 신호가 한 번 더 생길 수 있음 |
| server 재시작·순차 배포 | 메모리에 상태가 없음. 다른 서버의 작업이 이어 가고, 끊긴 클라이언트는 다시 연결해 보고를 이어 감 |

### 신호 생성 규칙 (DASH-03·05·06·09)

| 종류 | 언제 판정 | 조건(임계값 기본값은 organization.md) | 반복 막기 | `detail` 키 |
| --- | --- | --- | --- | --- |
| `LARGE_INSERT` | 활동 보고를 받을 때 | `maxInsertChars ≥ largeInsertChars`(기본 200) | 같은 차시·학생 60초 쿨다운 | `insertedChars`, `threshold`, `assignmentId`, `stage` |
| `FREQUENT_SUBMISSION` | execution의 `SubmissionAccepted`(`lessonId`가 있는 제출만) | `submit:rate:{userId}`에 제출 ID를 넣고 최근 180초 제출 수 `> frequentSubmitCount`(기본 5, DASH-05 '설정 횟수를 넘으면') | 180초 쿨다운 | `submitCount`, `windowSeconds`(180), `threshold`, `assignmentId` |
| `INACTIVE` | 10초 작업 | 접속 중(`online`), 수업 상태가 `CODING`, `now − max(마지막 반응, 수업 상태가 마지막으로 바뀐 시각) ≥ inactiveSeconds`(기본 300) | `inactive`에 `ZADD NX`가 1일 때만. 반응하거나 접속이 끊기면 빠지고, 다음 무반응에 다시 만듦 | `inactiveSeconds`, `since` |

- **신호는 진행 중 차시 안에서만** 만들고 `alert.session_id`를 항상 채웁니다. `alert`에 분반 컬럼이 없어 분반 범위를 차시로 정하기 때문입니다. 수업 밖 제출은 세지 않습니다(확장 지점).
- 제출 수는 접수된 제출만 셉니다(채점 결과와 무관, 멱등 재전송·409·429로 거부된 요청 제외). 제출 ID를 멤버로 넣어 같은 이벤트를 두 번 받아도 한 번입니다.
- 임계값은 organization의 `settings(sectionId)`(기본값 채움)에서 읽습니다. 설정을 바꾸면 다음 판정부터 적용하고, 이미 만든 신호와 무반응 표시는 그대로 둡니다.
- 수업 상태는 lesson `lessonInfo(lessonId)`의 `state.screenMode`·`state.changedAt`에서 읽습니다. 자료 모드(`MATERIAL`)에서는 학생이 화면을 보기만 하므로 무반응을 판정하지 않고, 교사가 화면을 바꾸면 무반응 시간을 다시 잽니다.
- 만든 뒤(커밋 후) `ALERT_CREATED`를 보내고 그 학생을 바뀐 학생으로 표시합니다.
- 응답·메시지·문구에 '부정행위'를 쓰지 않습니다. web은 종류와 상관없이 '확인 필요'로 표시합니다. `detail`에는 코드·붙여넣은 내용을 넣지 않습니다(받지도 않음).
- `FOCUS_LOST`·`SIMILAR_CODE`·`STRUGGLING`은 4주에 만들지 않습니다(DASH-08은 이탈 시간 집계 표시로 충족, 나머지는 확장 지점).

### 받는 이벤트(server 안, 모두 `AFTER_COMMIT`)

| 이벤트(보내는 영역) | 하는 일 |
| --- | --- |
| `LessonEndedEvent`(lesson) | 남은 구간 기록, 차시 키 삭제 |
| `SubmissionAccepted`(execution) | `lessonId`가 있으면 `events.submits` +1, 반응, `FREQUENT_SUBMISSION` 판정 |
| `CodeRunRecorded`(execution) | `lessonId`가 있으면(브라우저·서버 실행) `events.runs` +1, 반응 |
| `AssignmentProgressChanged`(learning) | 그 학생을 바뀐 학생으로(진행률). 진행률은 이것으로만 받고 `SubmissionJudged`는 받지 않음(learning이 반영한 뒤라야 값이 맞음). 구현(11/23, PRIMM-10 과 함께 - monitoring `ProgressActivity`) |
| `StudentTrackChanged`(learning, 4주 조건부) | 그 학생을 바뀐 학생으로(경로). 구현(11/23, `ProgressActivity`) |
| `SectionMembershipChanged`(organization), 학생 역할 | `DASHBOARD_ROSTER_CHANGED` 전송(ADM-09) |

### 대시보드 스냅샷 `GET /api/sections/{sectionId}/dashboard`

- **응답:** 200 `DashboardResponse`. 상태를 바꾸지 않습니다(`version`은 읽기만).
- `students`는 지금 수강 학생 전체(organization `currentStudentIds(sectionId)`, 30명 기준)이고 `userId` 순입니다. 이름·번호는 분반 명단 `GET /api/sections/{sectionId}/members`(기본, 현재 구성원. 실명 규칙은 [identity.md](identity.md))를 화면을 열 때 한 번 받아 `userId`로 잇습니다.
- **부르는 때:** 화면을 열 때, STOMP 재연결 직후(대시보드 채널과 수업 채널을 먼저 구독), `LESSON_STARTED`·`LESSON_ENDED`·`DASHBOARD_ROSTER_CHANGED`를 받은 뒤.
- **차시가 없을 때:** `lesson`·`version`은 `null`, 학생마다 실시간 값은 기본값(`online` false, 시각·위치 `null`, `activeSeconds`·`focusLostSeconds` 0, `openAlerts` 빈 목록)이고 진행률·경로·`unreviewedAlertCount`는 채웁니다. web은 진행률 목록과 '수업을 시작하면 접속·단계·활동이 실시간으로 보여요' 안내, 미검토 신호 링크를 보여 줍니다. 404를 쓰지 않습니다('볼 수 없음'과 구분되지 않음).

| 타일 필드 | 출처 |
| --- | --- |
| `online` | Redis `online` |
| `lastSeenAt`, `activeSeconds` | 이 차시의 `session_participant`(10초 늦을 수 있음) |
| `lastReactionAt` | Redis `presence` |
| `inactiveSince` | Redis `inactive`(DASH-06) |
| `stage`, `assignmentId` | Redis `events` 해시(PRIMM-09) |
| `focusLostSeconds` | 이 차시 `activity_event_summary`의 합(DASH-08) |
| `passedAssignmentCount`, 위의 `assignmentCount` | learning `progressOf(sectionId)`. 공개된 과제 중 MAIN 통과 수(학생 홈 진행률과 같은 기준) |
| `openAlerts` | 이 차시 미검토 신호의 종류(중복 없이). `FREQUENT_SUBMISSION`이 있으면 '반복 제출'(DASH-01) |
| `tracks` | learning `progressOf(sectionId)`의 열린·취소 안 된 진로(4주 조건부, 구현(11/23) - 아래 '11/23 구현 메모') |

### 학생 상세 `GET /api/sections/{sectionId}/student-details/{userId}`

- **요청:** `?lessonId=`(선택). 없으면 lesson `latestLessonId(sectionId)`(진행 중이면 그 차시, 아니면 가장 최근 차시)입니다. `lessonInfo(lessonId).lesson.sectionId`가 이 분반이 아니면 404.
- **응답:** 200 `StudentDetailResponse`.
- `userId`는 organization `wasStudent(sectionId, userId)`이면 이동·탈퇴 뒤에도 됩니다(ADM-09 기록 유지). 아니면 404. 이동한 학생도 이 분반 과제의 진행과 이 분반 차시의 활동·신호만 보여 주고 다른 분반 기록은 섞지 않습니다.

| 묶는 것 | 출처 |
| --- | --- |
| 지금 상태(`live`) | 스냅샷의 타일. 진행 중 차시가 있고 지금 수강 학생일 때만 |
| 차시 활동 요약(`activity`) | 고른 차시의 `session_participant`와 `activity_event_summary` 합계(차단된 붙여넣기 DASH-04, 이탈 시간 DASH-08 포함) |
| 과제별 진행(`assignments`) | learning `studentProgress(sectionId, userId)`. 분반 과제 전체(공개 전 포함, `seq` 순), MAIN·진로 행 |
| 최근 신호(`recentAlerts`) | 이 분반 차시의 이 학생 신호, 최신 10건(검토 포함). 전체는 신호 목록 `?userId=` |

따로 부르는 것(영역이 다르거나 계속 늘어나는 목록):

- 제출 기록·코드·케이스별 결과(DASH-02) → [execution.md](execution.md)의 분반 운영용 학생·과제별 제출 목록과 제출 상세.
- 예측·조사 응답 → learning.md `GET /api/assignments/{assignmentId}/activity-answers?userId=`.
- 이름 → 분반 명단 `GET /api/sections/{sectionId}/members?includeLeft=true`(떠난 학생 포함).

### 신호 목록 `GET /api/sections/{sectionId}/alerts`

- **요청:** `?lessonId=&userId=&reviewed=&page=0&size=20`. 모두 선택입니다. `lessonId`는 이 분반의 차시(아니면 404), `reviewed`는 `true`·`false`(없으면 전체).
- **응답:** 200 `PageResponse<AlertResponse>`, `createdAt`·`id` 내림차순. 정렬 파라미터는 받지 않습니다.
- **범위:** 이 분반 차시의 신호(lesson `lessonIdsOf(sectionId)`에 든 `alert.session_id`). 이동·탈퇴한 학생의 신호도 남고, 이름은 `includeLeft=true` 명단으로 잇습니다.
- 교사 화면의 드문 조회라 빈도 제한은 두지 않습니다(`size` 최대 100, README).

### 신호 검토 `POST /api/alerts/{alertId}/review`

- **요청·응답:** `ReviewAlertRequest`(그대로) → 200 `AlertResponse`.
- **범위:** 신호 차시의 분반 운영(위 '범위'). 볼 수 없으면 404.
- **오류:** 409 `ALERT_ALREADY_REVIEWED`.
- **규칙**
  - `UPDATE alert SET reviewed_by, reviewed_at = now(), review_note WHERE id = ? AND reviewed_at IS NULL` 한 문장입니다. 바뀐 행이 없으면 409이므로 교사와 조교가 동시에 눌러도 처음 기록 하나만 남습니다(SEC-04).
  - `reviewNote`는 앞뒤 공백을 지우고 빈 문자열은 `null`로 저장합니다. 메모 없이 '확인함'만 기록할 수 있습니다.
  - 커밋 뒤 `ALERT_REVIEWED`를 보내고 그 학생을 바뀐 학생으로 표시합니다(타일의 `openAlerts`에서 빠짐). 검토 기록은 `alert`에 남으므로 감사 로그 대상이 아닙니다.

### 대시보드 채널 구독 `/topic/sections/{sectionId}/dashboard`

| 항목 | 규칙 |
| --- | --- |
| 구독 검사 | SUBSCRIBE 때 `CLASS_RECORD_VIEW` @ 분반 운영인지 검사하고, 아니면 거부(ERROR 프레임). 학생은 항상 거부(DASH-09) |
| 권한이 사라진 구독 | 조교 해제·담당 교사 교체는 README 'server가 강제하는 규칙'의 '분반에서 빠짐'대로 처리 |
| 다른 대상 | 수업 채널 `/topic/sections/{sectionId}/lesson`과 `/user/queue/**`에는 이 영역의 값(신호, 활동 집계, 임계값)을 싣지 않음 |

### 수용 기준 대응

| 요구사항 | 수용 기준 | 만족하는 곳 |
| --- | --- | --- |
| DASH-01 | 30명 기준 2초 간격 갱신 | 2초 작업 + `DASHBOARD_STUDENTS_CHANGED`. 봇 30명이 보고하는 동안 교사 구독자가 2초 간격으로 바뀐 타일만 받음 |
| DASH-01 | 학생 활동과 표시 내용 일치 | 봇이 보낸 `stage`·`assignmentId` = 타일 값, 통과 제출 뒤 `passedAssignmentCount` 증가, 보고를 멈추면 25초+10초 안에 `online` false |
| DASH-02 | 학생의 이전 제출 코드와 결과 조회 | execution.md 제출 목록·상세(학생 상세 화면에서 엶) |
| DASH-03 | 임계값 이상 붙여넣기 시 신호 | `maxInsertChars ≥ largeInsertChars` 보고 → `LARGE_INSERT` + `ALERT_CREATED` |
| DASH-03 | 교사 편집으로는 신호 없음 | web E2E: 교사 원격 편집·템플릿 초기화 500자 → 학생 보고의 `maxInsertChars` 0. server: 임계값 미만 보고 → 신호 없음 |
| DASH-04 | 붙여넣기 시도 차단과 기록 | web이 `blockPaste`로 막고 `blockedPasteCount` 보고 → `activity_event_summary.blocked_paste_count`(결정됨(11/19): db-artifacts V5) → 학생 상세 `activity.blockedPasteCount`(11/20 구현, `StudentDetailApiTest`) |
| DASH-05 | 설정 횟수를 넘으면 신호 | 180초 안 제출 수가 `frequentSubmitCount`를 넘는 제출에서 `FREQUENT_SUBMISSION`, 타일 `openAlerts` |
| DASH-06 | 설정 시간 무반응 학생 표시 | 테스트 설정 `inactiveSeconds` 30 → 반응 없는 봇에 `inactiveSince`와 `INACTIVE` 신호 하나, 반응하면 `inactiveSince` null |
| DASH-08 | 이탈 시간이 집계되어 표시 | `focusLostSeconds` 보고 → 타일·학생 상세의 합계 |
| DASH-09 | 학생 화면에 신호가 노출되지 않음 | 학생 세션으로 이 영역 REST 4개 → 403, 대시보드 채널 구독 거부, 학생이 받는 모든 응답·메시지에 신호 필드 없음(learning·lesson·organization도 신호를 싣지 않음) |
| DASH-09 | 검토 결과 저장 | 검토 POST → 목록의 `reviewedBy`·`reviewedAt`·`reviewNote` |
| PRIMM-09 | 학생의 단계 이동이 대시보드에 반영 | 단계 변경 즉시 보고 → 바뀐 학생 → 2초 안 타일의 `stage` |
| PRIMM-10 | 대시보드에 학생별 경로 표시(4주 조건부) | 타일 `tracks`, 학생 상세 `assignments[].tracks` |
| ADM-09 | 이동 후 두 분반 대시보드에 각각 올바르게 | 스냅샷은 현재 학생만, `DASHBOARD_ROSTER_CHANGED`로 다시 받음, 옛 분반 차시로 보낸 보고는 버림 |
| SEC-08 | 다른 분반 대시보드 접근 불가 | 다른 분반 교사의 스냅샷·상세·목록·검토 → 404, 구독 거부 |
| SEC-13 | 크기·빈도 상한 | 2KB 넘는 보고, 분당 31번째 보고 → 버림(기록되지 않음) |

## 실시간 메시지

| 방향 | 대상 | type | 필드 | 요구사항 |
| --- | --- | --- | --- | --- |
| 학생 → server | `/app/lessons/{lessonId}/activity` | `ACTIVITY_REPORT` | `stage`, `assignmentId`, `keystrokeCount`, `maxInsertChars`, `pasteCount`, `blockedPasteCount`, `focusLostSeconds` (`ActivityReportMessage`) | PRIMM-09, DASH-01·03·04·08 |
| server → 분반 운영 | `/topic/sections/{sectionId}/dashboard` | `DASHBOARD_STUDENTS_CHANGED` | `lessonId`, `version`, `sentAt`, `students`(`DashboardStudentResponse` 모양, 바뀐 학생만) | DASH-01·06·08, PRIMM-09·10 |
| server → 분반 운영 | `/topic/sections/{sectionId}/dashboard` | `ALERT_CREATED` | `alert`(`AlertResponse` 모양) | DASH-03·05·06·09 |
| server → 분반 운영 | `/topic/sections/{sectionId}/dashboard` | `ALERT_REVIEWED` | `alert`(`AlertResponse` 모양) | DASH-09 |
| server → 분반 운영 | `/topic/sections/{sectionId}/dashboard` | `DASHBOARD_ROSTER_CHANGED` | `sectionId` | ADM-09 |

- 받는 쪽은 같은 `lessonId`에서 학생마다 이미 적용한 것보다 낮은 `version`의 타일을 버리고, 같으면 덮어씁니다. 스냅샷의 `version`도 같은 수입니다. 다른 `lessonId`의 메시지는 버립니다.
- 기준은 REST입니다. 재연결하면 스냅샷을 다시 받습니다(README 'STOMP').
- `ACTIVITY_REPORT`에 필드를 더할 때도 server를 먼저 배포합니다. 이전 server는 모르는 필드가 든 보고를 버리므로, web이 먼저 나가면 학생이 모두 미접속으로 보입니다.

## 새로 만들거나 바꿀 DTO

그대로 쓰는 것: `ReviewAlertRequest`(`reviewNote` 500자, `null` 가능), `AssignmentProgressResponse`(교사 전용), `AssignmentResponse`, `LessonSessionResponse`, `PageResponse<T>`.

**`ActivityReportMessage`(새, STOMP로 받는 본문)**

| 필드 | 타입 | 검증 | 뜻 |
| --- | --- | --- | --- |
| `type` | String | `"ACTIVITY_REPORT"` | |
| `stage` | `PrimmStage?` | | 지금 활동 단계, 풀이 화면이 아니면 `null` |
| `assignmentId` | Long? | `@Positive` | 지금 과제 |
| `keystrokeCount` | Int | 0~5000 | 직전 보고 이후 키 입력 수 |
| `maxInsertChars` | Int | 0~100000 | 한 번에 넣은 최대 글자 수(교사 편집·템플릿 초기화 제외) |
| `pasteCount` | Int | 0~100 | 반영된 붙여넣기 수 |
| `blockedPasteCount` | Int | 0~100 | 막은 붙여넣기 수 |
| `focusLostSeconds` | Int | 0~3600 | 화면을 떠나 있던 초 |

**`DashboardResponse`(새)**

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `sectionId` | Long | |
| `lesson` | `LessonSessionResponse?` | 진행 중 차시, 없으면 `null` |
| `version` | Long? | 타일 버전. 차시가 없으면 `null` |
| `serverTime` | Instant | 'n초 전' 계산용 서버 시각 |
| `assignmentCount` | Int | 공개된 과제 수(진행률 분모) |
| `unreviewedAlertCount` | Int | 이 분반 모든 차시의 미검토 신호 수 |
| `students` | `List<DashboardStudentResponse>` | 지금 수강 학생 전체 |

**`DashboardStudentResponse`(새, 학생 타일)**

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `userId` | Long | |
| `online` | Boolean | 접속 여부(마지막 보고 25초 이내) |
| `lastSeenAt` | Instant? | 이 차시 마지막 보고 |
| `lastReactionAt` | Instant? | 마지막 반응 |
| `inactiveSince` | Instant? | `null`이 아니면 무반응 표시(DASH-06) |
| `stage` | `PrimmStage?` | 현재 단계(PRIMM-09) |
| `assignmentId` | Long? | 현재 과제 |
| `passedAssignmentCount` | Int | 공개 과제 중 통과 수 |
| `activeSeconds` | Int | 이 차시 참여 시간(반응이 있던 10초 구간 수 × 10) |
| `focusLostSeconds` | Int | 이 차시 화면 이탈 합계(DASH-08) |
| `openAlerts` | `List<AlertType>` | 이 차시 미검토 신호 종류 |
| `tracks` | `List<AssignmentProgressResponse>` | 열린·취소 안 된 `ENRICH`·`REMEDIAL` 행(4주 조건부, 구현(11/23)) |

**`StudentDetailResponse`(새)**

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `userId` | Long | |
| `enrolled` | Boolean | 지금 수강 중인지(이동·탈퇴면 false) |
| `lessonId` | Long? | `activity`의 기준 차시. 분반에 차시가 없으면 `null` |
| `live` | `DashboardStudentResponse?` | 진행 중 차시가 있고 수강 중일 때만 |
| `activity` | `StudentLessonActivityResponse?` | 그 차시에 접속한 적이 없으면 `null` |
| `assignments` | `List<StudentAssignmentProgressResponse>` | `seq` 순 |
| `recentAlerts` | `List<AlertResponse>` | 최신 10건 |

**`StudentLessonActivityResponse`(새)**

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `lessonId` | Long | |
| `firstJoinedAt` | Instant | 이 차시 처음 접속 |
| `lastSeenAt` | Instant | 이 차시 마지막 보고 |
| `activeSeconds` | Int | 참여 시간 |
| `keystrokeCount`, `pasteCount`, `runCount`, `submitCount` | Int | 이 차시 합계 |
| `blockedPasteCount` | Int | 이 차시 차단된 붙여넣기 합계(DASH-04, db-artifacts V5 `blocked_paste_count`) |
| `focusLostSeconds` | Int | 이 차시 화면 이탈 합계(DASH-08) |
| `maxInsertChars` | Int | 이 차시 한 번에 넣은 최대 글자 수 |

**`StudentAssignmentProgressResponse`(새)**

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `assignment` | `AssignmentResponse` | 배정 그대로(순서·기간) |
| `problemId` | Long | 과제 문제(11/20 더함 - 출제 화면 묶음으로 활동 질문·정답을 이을 때) |
| `problemTitle` | String | 과제 문제 버전의 제목(problems `problemSummaries(problemVersionIds)`) |
| `status` | `ProgressStatus` | MAIN 기준, learning 홈 상태와 같은 규칙 |
| `main` | `AssignmentProgressResponse?` | MAIN 행(처음 연 시각·통과 시각·시도 수). 연 적 없으면 `null` |
| `tracks` | `List<AssignmentProgressResponse>` | `ENRICH`·`REMEDIAL` 행(취소 포함, 4주 조건부, 구현(11/23)) |

**바꾸는 것**

| 대상 | 바뀌는 점 |
| --- | --- |
| `AlertResponse` | `sessionId` → `lessonId`(lesson.md와 맞춤, web이 아직 쓰지 않음). `detail` 키는 '신호 생성 규칙' 표대로 |
| `ActivityEventSummary`(엔티티) | `blockedPasteCount: Short` 추가. 결정됨(11/19, 사용자 결정): db-artifacts `V5__activity_blocked_paste.sql`로 `activity_event_summary.blocked_paste_count smallint NOT NULL DEFAULT 0 CHECK (>= 0)`를 더했습니다(파티션 부모에 더해 모든 파티션에 생김, 검사 스크립트로 확인) |
| `SessionParticipant`(엔티티) | `lesson` 패키지 → `monitoring` 패키지로 옮김(이 영역만 씀, lesson.md가 이 테이블을 넘김) |

쓰지 않는 기존 DTO: `ActivityEventSummaryResponse`(확장 지점 '구간 타임라인'에서 `lessonId`·`blockedPasteCount`로 맞춰 씀), `SessionParticipantResponse`(`StudentLessonActivityResponse`가 대신함).

## 오류 코드

| 코드 | 상태 | 문구(해요체) | 언제 |
| --- | --- | --- | --- |
| `ALERT_ALREADY_REVIEWED` | 409 | 이미 검토한 신호예요. 목록을 새로 고쳐 확인해 주세요. | 검토된 신호를 다시 검토할 때(동시에 두 명이 누른 경우 포함) |

활동 보고는 응답이 없으므로 오류 코드를 두지 않습니다.

## 확장 지점

| 기능 | 들어올 자리 | 지금 설계가 막지 않는 이유 |
| --- | --- | --- |
| DASH-07 표절 유사도 | 분석 워커가 `SIMILAR_CODE` 신호를 넣음(`detail`에 비교 제출 ID·유사도·대량 입력 여부). 목록·검토·`ALERT_CREATED` 그대로 | `AlertType`·DB CHECK에 값이 이미 있고, web은 모르는 종류도 '확인 필요'로 기본 처리(README) |
| DASH-10 AI 부진 분석 | `STRUGGLING` 신호, 또는 `GET /api/sections/{sectionId}/struggling-students` | `assignment_progress`·`activity_event_summary`·제출에 근거 데이터가 이미 쌓임 |
| 화면 이탈 신호 | 분반 설정 키 `focusLostAlertSeconds`(organization, 학생에게 `null`) + `FOCUS_LOST` 규칙 한 줄 | 이탈 초를 이미 받아 기록. 설정 키 추가는 기존 분반 데이터를 고치지 않음 |
| 수업 밖 신호 | `alert.section_id` 추가(db-artifacts), 목록 범위를 그 컬럼으로 | `alert.session_id`가 이미 nullable이고 목록은 처음부터 페이지 |
| 반복 제출 창 설정 | 분반 설정 키 `frequentSubmitWindowSeconds`(기본 180) | 180초를 `detail.windowSeconds`로 이미 기록 |
| 구간 타임라인 | `GET /api/lessons/{lessonId}/activity-windows?userId=` → `{items: ActivityEventSummaryResponse[]}`(차시·학생당 270행 안팎) | 10초 구간 행이 이미 남음 |
| LIVE-08 교사 입력 비율 | 학생 상세 `assignments[]`에 `teacherEditRatio` 필드 추가 | 응답 필드 추가는 호환, 값은 `submission.teacher_edit_ratio` |
| ADM-11 학기 마감 | 마감 분반의 검토 POST에 409 `SECTION_ARCHIVED`(organization.md), 보고는 차시가 자동 종료되어 버려짐 | 쓰기가 범위 검사 한 곳을 지남. 읽기는 그대로 |
| 검토 결과 분류·일괄 검토 | `ReviewAlertRequest`에 nullable `result` 추가(DB 컬럼 추가), `POST /api/sections/{sectionId}/alerts/review` | README의 nullable 요청 필드 추가 규칙 |
| 학교 관리자 | `CLASS_RECORD_VIEW` 배정 표에 열 추가 | 권한 키로 검사 |
| OPS-04 시스템 상태 | 보고 처리량, 2초 묶음 지연, 버린 보고 수(Micrometer → Prometheus) | 보고·묶음이 각각 한 곳을 지남 |
| 개인정보 보유기간 파기 | `activity_event_summary` 월 파티션 단위 삭제 | 이미 월 파티션 |

## 결정과 이유

| 결정 | 이유 |
| --- | --- |
| 활동 보고는 STOMP, 교사 조회·검토는 REST | 학생 30명이 10초마다 보내는 작은 메시지라 이미 열린 연결로 받음. 세션을 연장하지 않아 AUTH-04와 부딪히지 않음. 교사 동작은 응답 코드·CSRF를 쓰는 REST(lesson.md와 같음) |
| Redis에 모아 10초마다 한 행 | 즉시 보고(단계 변경·이탈 끝)와 server 쪽 실행·제출 수를 한 구간 한 행으로 합침. 설계서 키를 그대로 씀 |
| 바뀐 학생 집합 + 2초 묶음 | 30명 보고를 그대로 중계하지 않고 바뀐 타일만 보냄. `SPOP`·`ZADD NX`·Lua 꺼내기로 서버 2대에서도 ShedLock 없이 한 번(NFR-04, learning.md와 같은 방식) |
| 접속 끊김·무반응은 server가 판정해 보냄 | web과 server에 규칙이 둘로 나뉘지 않게. 타일은 판정 결과(`online`, `inactiveSince`)만 가짐 |
| 이름은 분반 명단에서 | 실명 표시와 `IDENTITY_VIEWED` 기록을 identity 규칙 한 곳에 둠. 재연결마다 받는 스냅샷이 실명 조회를 반복하지 않음 |
| 신호는 차시 안에서만 | `alert`에 분반 컬럼이 없어 분반 범위를 차시로 정함. 대시보드는 수업 중 도구이고, 수업 밖은 컬럼 추가로 확장 |
| 클라이언트가 교사 편집을 구분 | 원격 Yjs 갱신과 템플릿 초기화는 `input` 사용자 이벤트가 아니라 편집기에서 바로 구분됨. server는 글자 단위 입력을 받지 않음 |
| 보고를 조작할 수 있음을 받아들임 | 신호는 판정이 아닌 알림(DASH-09)이라 보안 통제로 쓰지 않음. server가 보장하는 것은 학생이 신호·임계값을 볼 수 없다는 것과 남의 차시에 보고할 수 없다는 것 |
| 무반응은 코딩 모드에서만, 화면 전환 때 다시 잼 | 자료 모드에서 설명을 듣는 학생에게 신호가 쏟아지지 않게 |
| 화면 이탈은 집계만, 신호는 만들지 않음 | DASH-08 수용 기준이 '집계 표시'이고 임계값 설정이 없음 |
| 검토는 한 번, 두 번째는 409 | 처음 검토 기록을 지키고 조교와 교사가 동시에 눌러도 하나만 남음 |
| 제출 기록은 execution.md에 맡김 | 계속 늘어나는 목록이고 코드·케이스별 결과의 숨김 규칙이 execution 한 곳에 있어야 함 |
| 차시가 없으면 200 + 기본값 | 수업 전후에도 진행률과 미검토 신호를 한 화면에서 봄. 404는 '볼 수 없음'과 구분되지 않음 |
