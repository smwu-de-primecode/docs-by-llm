# 계약 파일

저장소 사이의 약속 중 OpenAPI 로 나오지 않는 것을 JSON Schema 로 둡니다(api/README.md '실시간 메시지'). 구현한 뒤에는 이 파일이 기준이고, 영역 문서의 메시지 표는 이 파일을 가리킵니다.

| 파일 | 내용 | 보내는 곳 → 받는 곳 |
| --- | --- | --- |
| `stomp/executions.schema.json` | `/user/queue/executions`: `QUEUE_POSITION`, `SUBMISSION_UPDATED`, `SERVER_RUN_UPDATED` | server → 학생 web(JUDGE-07·09·11) |
| `stomp/problem-verifications.schema.json` | `/user/queue/problem-verifications`: `PROBLEM_VERIFICATION_FINISHED` | server → 교사 web(JUDGE-03) |

- STOMP 연결·구독 규칙은 server `shared/StompRules`(본인 대상 `/user/queue/{이름}`만 구독, 보내기 거부)이고 수업 채널(`/topic/...`)은 3주차에 더합니다.
- 활동 `content` 의 단계별 스키마(`activity-content/{stage}.schema.json`)는 PRIMM 활동 저장과 함께 둡니다.
