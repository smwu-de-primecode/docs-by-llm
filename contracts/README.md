# 계약 파일

저장소 사이의 약속 중 OpenAPI 로 나오지 않는 것을 JSON Schema 로 둡니다(api/README.md '실시간 메시지'). 구현한 뒤에는 이 파일이 기준이고, 영역 문서의 메시지 표는 이 파일을 가리킵니다.

| 파일 | 내용 | 보내는 곳 → 받는 곳 |
| --- | --- | --- |
| `stomp/executions.schema.json` | `/user/queue/executions`: `QUEUE_POSITION`, `SUBMISSION_UPDATED`, `SERVER_RUN_UPDATED` | server → 학생 web(JUDGE-07·09·11) |
| `stomp/problem-verifications.schema.json` | `/user/queue/problem-verifications`: `PROBLEM_VERIFICATION_FINISHED` | server → 교사 web(JUDGE-03) |
| `stomp/assignments.schema.json` | `/user/queue/assignments`: `TRACK_OPENED`, `TRACK_CLOSED`(11/23) | server → 학생 web(PRIMM-10) |
| `stomp/code-documents.schema.json` | `/user/queue/code-documents`: `EDIT_LOCK_CHANGED` | server → 잠긴 학생 web(LIVE-05) |
| `redis/collab-control.schema.json` | Redis Pub/Sub `collab:control`: `EDIT_LOCK_CHANGED`, `ACCESS_REVOKED` | server → collab(LIVE-05, SEC-08) |
| `redis/stomp-relay.schema.json` | Redis Pub/Sub `stomp:relay`: 서버 사이 STOMP 전달 `{destination, userId, body}`(11/29) | server → 모든 server(NFR-04) |
| `redis/stomp-left-section.schema.json` | Redis Pub/Sub `stomp:left-section`: 분반에서 빠진 사용자 ID 글자(11/29) | server → 모든 server(NFR-04, SEC-08) |
| `stomp/lessons.schema.json` | `/topic/sections/{sectionId}/lesson`: `LESSON_STARTED`, `LESSON_STATE_CHANGED`, `LESSON_ENDED`, `SECTION_SETTINGS_CHANGED`(11/19) | server → 분반 구성원 web(LIVE-01~04, AUTH-04, DASH-04) |
| `stomp/activity-reports.schema.json` | `SEND /app/lessons/{lessonId}/activity`: `ACTIVITY_REPORT` | 학생 대표 탭 web → server(PRIMM-09, DASH-01·03·04·08) |
| `stomp/dashboard.schema.json` | `/topic/sections/{sectionId}/dashboard`: `DASHBOARD_STUDENTS_CHANGED`(타일 `tracks` 학생별 경로는 11/23), `ALERT_CREATED`(11/19), `ALERT_REVIEWED`·`DASHBOARD_ROSTER_CHANGED`(11/20) | server → 분반 운영 web(DASH-01·03·05·06·09, PRIMM-09·10, ADM-09) |
| `activity-content/predict.schema.json` | PREDICT 활동 `content`(질문·입력·답안 칸) | web 출제 화면 → server(PRIMM-02) |
| `activity-content/investigate.schema.json` | INVESTIGATE 활동 `content`(언어·입력·조사 지점) | web 출제 화면 → server(PRIMM-05) |
| `activity-content/task.schema.json` | RUN·MODIFY·MAKE 활동 `content`(할 일) | web 출제 화면 → server(PRIMM-03·07) |

- STOMP 연결·구독 규칙은 server `shared/StompRules`(본인 대상 `/user/queue/{이름}`, 현재 구성원인 분반의 수업 채널 `/topic/sections/{id}/lesson`, 분반 운영인 분반의 대시보드 채널 `/topic/sections/{id}/dashboard`만 구독, 보내기는 활동 보고 `/app/lessons/{id}/activity` 하나 - 11/18)입니다.
- 활동 `content` 는 server 가 JSON Schema 라이브러리 대신 같은 규칙을 코드(`problem/service/ActivityRules`)로 검사합니다(11/11, 칸마다 요청 JSON 경로로 400). web 도 스키마에서 타입을 만들지 않고 같은 모양을 손으로 둡니다(출제 `src/problems/activityDraft.ts`, 학생 `src/learning/solveText.ts`). 규칙을 바꾸면 이 파일과 server `ActivityRules`·`ProblemActivityApiTest`, web `activityDraft.ts`·`solveText.ts` 를 함께 고칩니다.
