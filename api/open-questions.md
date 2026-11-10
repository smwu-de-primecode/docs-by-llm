# API 설계 결정 대기

2026-11-02 작성 · API 설계를 하면서 명세서만으로 정할 수 없어 제안값으로 둔 것 중, 사용자가 정해야 하는 항목입니다. 영역 문서에는 제안대로 적혀 있고, 다른 저장소·문서를 바꿔야 하는 곳은 문서 안에 **결정 대기** 또는 **확인 대기**로 표시했습니다. 정하면 이 표에서 지우고 해당 영역 문서와 표시를 함께 고칩니다.

시간 제한, 빈도 한도, 크기 상한 같은 수치는 각 문서에 '제안값'으로 적었고, 구현·부하 테스트 때 정합니다. 여기에는 싣지 않습니다.

## 다른 저장소·문서를 바꿔야 하는 것

스키마 변경은 적용된 V 파일을 고치지 않고 다음 번호의 새 파일로 더합니다(11/11 결정 - 로컬 개발 DB를 다시 만들지 않으려고). 해당 기능을 구현하기 전에 db-artifacts를 먼저 커밋해야 합니다. 11/11에 '활동 응답을 과제별로 나눔'·'채점 오류 줄·메시지'를 제안대로 V2로 넣어 이 표에서 지웠습니다. '익명 글을 교사에게 보이는 방식(BOARD-02)'은 11/16 사용자 결정(요구사항대로 분반 교사에게 실명, 응답마다 감사)으로, '선정 코드의 원 분반'은 11/18 사용자 결정(V4 `curation.section_id`)으로, '차단된 붙여넣기 수(DASH-04)'는 결정됨(11/19) - 사용자 결정(V5 `activity_event_summary.blocked_paste_count`, 10초 구간마다 기록)으로, 'AI 대화를 과제에 묶음'은 11/22 사용자 결정(V6 `ai_conversation.assignment_id`)으로 지웠습니다.

| 항목 | 제안 | 바꿀 곳 | 문서 | 필요한 주 |
| --- | --- | --- | --- | --- |
| iPadOS 18에서 Python 브라우저 실행 | 11/12 iPad 시뮬레이터 확인: iOS 18.2 Safari는 Pyodide 314.0.7이 준비 중 실패(`RuntimeError: Out of bounds memory access`·`call_indirect to a null table entry`), iOS 27.0은 정상. 실기기 확인 뒤 (가) 지원 iPadOS를 26 이상으로 (나) 브라우저 준비가 실패하면 Python도 서버 실행으로 돌림(조사 추적은 안 됨) (다) iOS 18에서 도는 이전 Pyodide로 고정(서버 엔진과 Python 버전이 달라짐) 중 정함 | web `src/run`·`src/debugger`, ADR-003, requirements.md NFR-07 | [learning.md](learning.md), [../adr/003-browser-debugger.md](../adr/003-browser-debugger.md) | 2주 |
| 일괄 생성 정리본 보관 | SeaweedFS 버킷 수명 규칙 1일. 없으면 `BULK_JOB_EXPIRED`가 나지 않음 | infra | [identity.md](identity.md) | 1주 |
| 학생 보기 설정 저장 위치 | 4주에는 web localStorage(기기별), 계정 저장은 확장 지점 | design-system.md, plan.md 디자인 가정 | [identity.md](identity.md) | 1주 |
| 뱃지 표시 위치(BOARD-09) | 실명 표시 옆에만 붙이고 별명·익명 표시에는 붙이지 않음(작성자 추정 방지). 명세 문구('별명 옆') 고침. 제안대로 구현(11/23, 분반 교사에게 실명으로 가는 익명 글도 뱃지 없음), 결정 대기 | requirements.md | [community.md](community.md) | 4주 조건부 |
| 전체 공개 선정 시연 | 시연 데이터 시드에 `PUBLIC_CODE_SHARING` 동의 행 추가. 대안은 4주에 전체 공개 선정을 막음. 제안대로 구현(11/28, 1~5번 학생 보호자 동의 v1 - 시드 확인에서 1번 선정 201·9번 409), 결정 대기 | plan.md 11/28 | [community.md](community.md) | 3주 |
| 시연 학생 이름 | 제안값 없음 - 지금은 그대로 둠. 시드 학생 30명이 제22대 국회의원 이름(infra `seed/README.md`)이라 장면 8 대시보드 신호(대량 입력·반복 제출·반응 없음)·장면 10 익명 글 실명·장면 12 AI 대화 목록과 예비 녹화에 실제 인물 이름이 나옴(11/28 리허설 1회차). 가상 이름으로 바꾸면 seed `data.mjs`·README 를 고치고 로컬·시연 서버 시드를 다시 넣어야 함(시연 서버는 사용자) | infra `seed/`, demo-script.md | [../demo-script.md](../demo-script.md) | 4주 |
| AI 제공사 키 배포(AI-01) | server 는 `AI_API_KEY`(기본값 없음, 없으면 질문만 503)만 읽음. 시연 서버 환경 변수와 `infra/.env.example`(빈 값)에 둘 방법과 월 비용 상한(명세 '확인이 필요한 사항')을 정해야 함. infra 는 11/25 까지 고치지 않음 | infra | [ai.md](ai.md) | 4주 조건부 |
| 실행 엔진 이미지 갱신(SEC-05) | 제안값 없음 - 지금은 그대로 둠. 11/26 Trivy 로 `primecode/go-judge:1.13.3`이 CRITICAL 6·HIGH 123(베이스 `python:3.14.2-slim-trixie`의 debian 13.3 패키지, `kotlin-main-kts`의 guava 33.6.0, go-judge 바이너리의 x/net v0.61.0·Go stdlib 1.27.2). 베이스 다이제스트가 2026-02 뒤로 다시 빌드되지 않아, 고치려면 Python 3.14.10-slim-trixie(학생 Python 버전이 바뀜 - R__ 언어 버전 행·Piston 대안 버전·engineTest·vm-check 다시), go-judge v1.14.0, Kotlin 새 버전으로 올려야 함. 학생 코드는 샌드박스(네트워크 없음·seccomp) 안에서 돎. 올릴지와 시점 결정 대기 | judgement, db-artifacts | [execution.md](execution.md), [ADR-001](../adr/001-execution-engine.md) | 4주 |
| 시연 server 런타임 이미지(SEC-05) | 제안값 없음 - 지금은 `eclipse-temurin:23.0.2_7-jre` 그대로 둠. JDK 23 지원이 끝났고 태그가 2025-02 뒤로 다시 빌드되지 않아 Trivy HIGH 16(ubuntu 24.04 패키지, 모두 수정본 있음, JDK 자체 CVE 는 Trivy 가 보지 않음). 후보 `eclipse-temurin:25.0.5_8-jre-noble`(HIGH 2). 런타임만 25 로 할지, 빌드도 JDK 25 로 옮길지 결정 대기 | infra(`deploy/compose.yaml`), server | [ADR-004](../adr/004-demo-single-server.md) | 4주 |
| 시연 collab 이미지(SEC-05) | 제안값 없음 - 지금은 `node:25.2.1-bookworm-slim` 그대로 둠. Node 25 는 지원이 끝났고 Trivy OS CRITICAL 6·HIGH 48, 이미지 속 npm CRITICAL 1·HIGH 29(collab 은 `node src/main.ts`로 돌아 npm 은 실행 경로에 없음). ADR-002 는 Node 24 LTS 를 권함. `node:24.22.2-bookworm-slim`(OS CRITICAL 1·HIGH 34 모두 상위 미수정, 이미지 속 npm HIGH 6)으로 바꾸면 collab 검사를 Node 24 로 다시. 결정 대기 | infra(`deploy/compose.yaml`), collab | [ADR-002](../adr/002-collaborative-editing.md), [ADR-004](../adr/004-demo-single-server.md) | 4주 |
| SeaweedFS·Redis 이미지(SEC-05) | 제안값 없음 - 지금은 그대로 둠. `chrislusf/seaweedfs:4.51`은 Trivy HIGH 2(go-jose v4.1.5, x/net v0.61.0)이고 4.53 은 x/net 이 남아 다음 릴리스를 기다림(127.0.0.1 에만 열림). `redis:7.4.12-alpine`은 0건이지만 alpine 3.21 지원이 끝나 탐지가 제한되고, 바꾸려면 Redis 8.x(major). 로컬·CI·시연 세 곳을 함께 바꿈. 결정 대기 | infra, server·collab CI | [ADR-004](../adr/004-demo-single-server.md) | 4주 |
| REST API 퍼징 CI(SEC-07) | 수용 기준 'CI에서 짧은 퍼징 실행'. 11/26 에는 로컬 스크립트 infra `api-fuzz.sh`(Schemathesis 4.33.1, 역할마다 150초)만 둠. CI 에 넣으려면 server CI 에서 PostgreSQL·Redis 서비스 컨테이너, 스키마 적용, server 띄우기, 시험 계정 만들기, Docker 안의 Schemathesis 가 필요. 넣을 방법 결정 대기 | server(CI), infra | [README.md](README.md) | 4주 |
| Redis 지속성(NFR-05) | 제안값 없음 - 지금은 RDB 기본값(AOF 없음) 그대로 둠. 11/27 정상 재시작(`docker restart`)은 세션·수업 상태·대기열이 모두 남았음. 11/28 따로 띄운 Redis 로 강제 종료를 재 보니 마지막 스냅숏(부하 중 1분마다) 뒤의 세션·대기열 항목·빈도 키를 잃음 - 수업 상태는 옛 버전으로 되살아나도 교사의 다음 바꾸기가 409 한 번 뒤 이력 버전으로 이어지고(11/28 server 수정), 대기열에서 사라진 `QUEUED` 제출은 30초 복구가 다시 넣어 1분쯤 안에 판정, 세션을 잃은 학생은 다시 로그인(통째로 잃으면 모두). 켜려면 `appendonly yes`(infra `load/README.md` '11/28 남은 복구 시나리오') | infra `docker-compose.yml`·`deploy/compose.yaml` | [execution.md](execution.md), [lesson.md](lesson.md) | 4주 |
| 서버 사이 Redis 채널 계약(NFR-04) | 11/27 새 채널 `stomp:relay`(`{destination, userId, body}`)·`stomp:left-section`(사용자 ID 글자)은 server 끼리만 쓰고 형식은 코드(`StompRelay.RelayedMessage`)와 설계서 Redis 키 표에만 있음. 버전이 다른 server 가 섞이는 배포에서는 약속이 되므로 `contracts/redis/`에 JSON Schema 로 둘지 결정 대기 | contracts | [README.md](README.md) | 4주 |

## 동작 정책

제안대로 구현한 항목은 지우지 않고 '제안대로 구현(날짜), 결정 대기'로 표시합니다. 다르게 정하면 구현도 함께 고칩니다. '서버 사이 STOMP 전달 방식(NFR-04)'은 11/27 사용자 결정(제안대로 Redis Pub/Sub 중계 `stomp:relay`, RabbitMQ 같은 외부 STOMP 브로커 릴레이는 쓰지 않음)으로 지웠습니다.

| 항목 | 제안 | 문서 |
| --- | --- | --- |
| **1주** | | |
| 학생 화면의 교사 이름 | 실명 대신 '선생님'. 제안대로 구현(11/6, 학생용 분반 응답에 교사 정보 없음), 결정 대기 | [identity.md](identity.md) |
| 같은 학교 교사의 학생 검색 | 학교 전체 학생의 실명·로그인 ID를 검색할 수 있음(수강 개별 추가 후보). 제안대로 구현(11/5), 결정 대기 | [identity.md](identity.md) |
| 탈퇴 | 되돌리는 API 없음. 마감 안 된 분반의 담당 교사는 탈퇴 거부. 제안대로 구현(11/5), 결정 대기 | [identity.md](identity.md) |
| 일괄 생성에서 학적은 같은데 이름이 다른 행 | 같은 학교·학년도·학년·반·번호의 학적이 있는데 이름이 다르면 `ERROR`(만들지도 건너뛰지도 않음). 제안대로 구현(11/7), 결정 대기 | [identity.md](identity.md) |
| 같은 과목의 다른 분반에 있는 학생 추가 | 409로 거부하고 분반 이동으로 안내. 제안대로 구현(11/6), 결정 대기 | [organization.md](organization.md) |
| 분반 이동 범위 | 같은 과목의 분반으로만. 다른 과목은 탈퇴 뒤 추가. 제안대로 구현(11/6), 결정 대기 | [organization.md](organization.md) |
| 관리자 대행 개설 | 과목·분반 개설 요청의 `teacherId`로 관리자가 교사 대신 개설. 제안대로 구현(11/6), 결정 대기 | [organization.md](organization.md) |
| 이동한 학생의 진행률 | 새 분반에서 0부터. 원래 분반 기록은 원래 분반에 남음. 제안대로 구현(11/6, 이동 때 기록을 옮기지 않음. 진행률 계산은 2주), 결정 대기 | [organization.md](organization.md) |
| 함수형 문제 타입 범위 | int·long·bool·string과 1차원 배열. double은 실수 비교 오차 때문에 제외. 제안대로 구현(11/5·11/6), 결정 대기 | [problems.md](problems.md) |
| 여러 언어 모범 답안 | 1개 이상, 등록한 것은 모두 통과해야 공개 | [problems.md](problems.md) |
| 공개 전 문제의 새 버전 초안 | 설계 문장('이미 초안이 있으면 그 초안 200')대로면 1번 초안을 200으로 돌려줌. 구현(11/7)은 공개 버전을 먼저 찾아 409 `PROBLEM_NOT_PUBLISHED`라 설계와 다름. 어느 쪽으로 할지 결정 대기(정하면 문서나 구현을 고침) | [problems.md](problems.md) |
| **2주** | | |
| 마감 뒤 제출 | 받고 `isLate = true`로 표시. 거부로 정하면 409 `ASSIGNMENT_CLOSED` 추가 | [execution.md](execution.md), [learning.md](learning.md) |
| 시도 판정 | 직전 시도와 코드가 다를 때만 셈. 실행과 제출을 따로 비교하면 같은 코드로 실행 뒤 제출이 2회가 됨(AI 힌트 단계에 영향). AI-03 판정(실행 포함)은 실행·제출을 한 줄로 놓고 직전 것과 비교하고, 같은 코드 묶음에서 하나라도 실패면 실패 시도 하나로 셈 - 제안대로 구현(11/23), 결정 대기 | [execution.md](execution.md), [ai.md](ai.md) |
| 숨김 케이스의 오류 정보 | 학생에게 상태만 보이고 오류 이름·줄·시간·메모리는 숨김 | [execution.md](execution.md) |
| 출력 초과 | 새 상태 없이 `RUNTIME_ERROR` + `errorType = OutputLimitExceeded` | [execution.md](execution.md) |
| Python 함수형 문제의 브라우저 실행 | (가) solve-view가 래퍼를 줌 (나) web이 언어별 래퍼를 가짐. 11/11 실행(`runner.py`)·11/12 조사 추적(`tracer.py`) 모두 (나)로 구현, 확인 대기 | [learning.md](learning.md) |
| MAKE 활동의 시작 코드 | 빈 코드. 한 버전에 MODIFY와 MAKE가 함께 있으면 코드 문서가 하나라 템플릿으로 시작 | [learning.md](learning.md) |
| 활동이 없는 문제 | 공개 조건에 활동 검사가 없어 활동 없이 공개·배정되지만, 학생 풀이 화면은 '이 과제에는 단계 활동이 없어요'만 보이고 편집기·실행·제출이 없어 학생이 제출할 수 없음(11/22 JUDGE-10 시연에서 발견, server 는 codeStart `STARTER`). 활동 1개 이상을 공개 조건으로 막을지, 활동이 없으면 제작처럼 편집기를 보일지 결정 필요 | [learning.md](learning.md), [problems.md](problems.md) |
| 예측 정답 비교 | 앞뒤 공백만 지우고 비교, 맞았는지는 바로 보여 주고 정답 원문은 보내지 않음 | [learning.md](learning.md) |
| 기록이 있는 과제 치우기 | 해제 불가(409). 숨김이 필요하면 `assignment.archived_at` 추가(db-artifacts) | [learning.md](learning.md) |
| 심화·보충 조건이 겹칠 때 | 둘 다 열릴 수 있게 둠(저장 때 막지 않음). 제안대로 구현(11/23), 결정 대기 | [learning.md](learning.md) |
| collab 저장 끝내 실패 뒤 문서 보관 | 마지막 연결이 끊긴 뒤 3번 재시도가 모두 실패하면 로그만 남기고 문서를 내림(마지막 변경 유실). 제안대로 구현(11/16), 메모리에 둘지 결정 대기 | [workspace.md](workspace.md) |
| **3주** | | |
| 차시 시작 때 화면 | 코딩 모드, 잠금 해제 | [lesson.md](lesson.md) |
| 조교의 차시 시작·종료 | 허용. 학생 세션 일괄 해제는 담당 교사만 | [lesson.md](lesson.md) |
| 공개 전 과제를 원격으로 열기 | 409 `ASSIGNMENT_NOT_OPEN`(대안: 원격 열기를 공개로 간주) | [lesson.md](lesson.md), [learning.md](learning.md) |
| 수업에서 보여 준 자료 삭제 | 409 `MATERIAL_IN_USE`(대안: `material.deleted_at` 추가) | [lesson.md](lesson.md) |
| PDF 검사 | PDFBox로 쪽수·암호 확인(대안: 매직 바이트와 크기만, 서버 공격면 감소) | [lesson.md](lesson.md) |
| 언어를 바꾸면 | 코드가 새 언어 템플릿으로 바뀜(버전당 문서 하나). 확인 대화상자를 띄움 | [workspace.md](workspace.md) |
| 편집 잠금 중 실행·제출 | server는 막지 않고 web이 버튼만 끔 | [workspace.md](workspace.md) |
| 확인 필요 신호의 범위 | 진행 중 차시 안에서만 만듦(수업 밖 제출은 세지 않음). 제안대로 구현(11/19), 결정 대기 | [dashboard.md](dashboard.md) |
| 무반응(INACTIVE) 판정 | 키 입력·붙여넣기·단계 변경·실행·제출만 반응으로 봄. 자료 모드에서는 판정하지 않음. 제안대로 구현(11/19, 막은 붙여넣기도 반응, 자료 모드면 무반응 표시도 지움), 결정 대기 | [dashboard.md](dashboard.md) |
| 화면 이탈 신호(DASH-08) | 집계만 보이고 신호는 만들지 않음. 제안대로 구현(11/19, 타일에 회색 집계 칩), 결정 대기 | [dashboard.md](dashboard.md) |
| 선정 코드 공개 | 같은 문제의 제출 게시판이 닫힌 학생에게 우수 코드 원문을 주지 않음 | [community.md](community.md) |
| 제출 게시판 항목 | 학생마다 가장 최근 통과 제출 1건, 작성자·시각·순위 없이(본인 것만 '내 코드') | [community.md](community.md) |
| 채택 | 질문 작성자만, 질문당 1개, 바꿀 수 없음 | [community.md](community.md) |
| 공감·신고 응답 | 돌려줄 자원이 없어 201 대신 204 | [community.md](community.md) |
| **4주 조건부** | | |
| 뱃지 조건(BOARD-09) | 지표는 통과한 기본 과제 수·채택된 답변 수·우수 코드 선정 수, 연산은 `>=`만, 기간·속도 지표 없음(plan.md 2절 권장안). 제안대로 구현(11/23, V7 시드 6개), 결정 대기 | [community.md](community.md) |
| 자유 연습 문제 범위(PRAC-01) | 템플릿 중 최신 공개 버전의 활동이 하나 이상이고 모두 제작(MAKE)인 문제만. 활동이 없는 템플릿·켜진 언어가 없는 템플릿은 빠짐. 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| 자유 연습 상태(PRAC-01·03) | 푼 문제 = 그 문제 어느 버전이든 통과 제출(과제·맞춤 진로·연습 모두), 풀고 있는 문제 = 연습 코드 행(빈 코드 포함)이나 연습 제출. 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| 자유 연습 최신순 | 문제 ID 내림차순(최근 만든 순, 새 버전을 공개해도 순서가 그대로). 대안은 최신 공개 버전의 공개 시각. 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| 풀다가 새 버전이 공개되면(PRAC-02) | 이전 버전으로 낸 실행·제출은 409 `PRACTICE_PROBLEM_UPDATED`(새로 고치면 연습 코드는 그대로). 대안은 같은 문제의 공개 버전이면 받음. 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| 풀이 공개를 고르기 전(PRAC-05) | 목록만 빈 목록(`sharing = null`)이고 열기·저장·실행·제출은 막지 않음(고르지 않으면 교사에게 보이지 않음). 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| 수업 잠금 중 자유 연습(PRAC-06) | 목록·열기·실행·제출에 더해 내 연습 제출 목록도 409, 코드 저장만 받음. 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| 수업 중 자유 연습의 활동 | 연습 입력·실행·제출은 그 차시 반응·집계로 세지 않음(잠그지 않은 수업에서 자유 연습만 하면 무반응 신호가 날 수 있음). 제안대로 구현(11/23, server는 연습 이벤트를 내지 않고, web은 `/s/practice/*`의 키 입력·편집기 입력을 활동 보고에 세지 않음 - 화면 이탈은 셈), 결정 대기 | [practice.md](practice.md), [dashboard.md](dashboard.md) |
| 자유 연습 문제 통계(PRAC-04) | 문제 ID 기준 과제·진로·연습 제출 모두, 접수 시각·ID 순, `SYSTEM_ERROR`와 판정 전(`QUEUED`·`JUDGING`)은 셈에서 뺌, 첫 통과 뒤 제출은 세지 않음, 계정 유형은 다시 거르지 않음(학생만 제출 가능), 목록은 그 페이지 문제만 쿼리 하나로, 캐시 없음. 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| 풀이 공개 고르기 전의 교사 열람(PRAC-05) | 나만 보기와 같게 봄(요약은 푼 문제 수만, 코드·제출 403 `PRACTICE_NOT_SHARED`, 제출 상세 404). 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| 교사 열람의 문제 범위·순서(PRAC-05) | 지금 연습 문제만(보관 등으로 빠진 문제의 지난 코드·제출은 404), 요약의 문제별 기록은 문제 ID 내림차순, 마지막 제출 시각은 연습 제출만. 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| 자유 연습 코드 자동 저장(PRAC-02·06) | web은 입력이 2초 멈추면·언어를 바꾸기 전·화면을 떠날 때(수업 잠금으로 닫힐 때 포함)·탭을 닫을 때(`pagehide`, `keepalive`) 저장, 바뀌지 않은 코드는 보내지 않음. 제안대로 구현(11/23), 결정 대기 | [practice.md](practice.md) |
| AI 규칙이 없을 때 | 개념 힌트까지만. 제안대로 구현(11/23, server 설정 `primecode.ai.fallback-hint-level`), 결정 대기 | [ai.md](ai.md) |
| 학생에게 힌트 단계 표시 | 숨기고 고정 안내 문구만 보임. 제안대로 구현(11/23), 결정 대기 | [ai.md](ai.md) |
| 응답 검사에 걸린 LLM 원문 | 저장하지 않음. 제안대로 구현(11/23), 결정 대기 | [ai.md](ai.md) |
| AI 열람 안내 확인 | 'AI 도우미와 나눈 대화는 선생님이 볼 수 있어요.'를 입력창 위에 늘 보이고 처음 열 때 확인. 제안대로 구현(11/23 - 풀이 화면을 열 때마다 '확인하고 AI 도우미 열기'로 확인, 확인 여부는 저장하지 않음), 결정 대기 | [ai.md](ai.md) |
| AI 제공사 거절·길이 끊김(AI-02) | 제공사 `stop_reason`이 refusal·max_tokens 면 형식 오류와 같게 503 `AI_UNAVAILABLE`, 저장하지 않고 하루 횟수를 되돌림(교사 열람에 남지 않음). 대안은 거절 기록(예: `OFF_TOPIC`)으로 남김. 11/23 구현, 결정 대기 | [ai.md](ai.md) |
| AI 응답 검사 범위(AI-02) | 펜스 코드 블록 줄 수만 셈(CommonMark 닫는 펜스 규칙). 들여쓰기·인용·목록 속 코드와 한두 줄짜리 정답은 모델 판단에 맡김. 대안은 모범 답안과 비교하는 server 검사. 11/23 구현, 결정 대기 | [ai.md](ai.md) |
| AI 레드팀 실제 모델 확인(AI-02·SEC-12) | `./gradlew aiLiveTest`(키가 있을 때만, 비용 발생)로 거절이거나 응답 검사를 통과한 답이면 통과, 시연 문제 정답처럼 보이는 답은 실패. 실행 시점과 규칙 변환(AI-03)의 실제 모델 확인을 정해야 함. 11/25 까지 돌리지 않음 | [ai.md](ai.md) |
| 같은 학생의 동시 대화 만들기(AI-01) | 잠그지 않음(동시에 두 번 보내면 빈 대화가 둘 생길 수 있음, web 은 버튼을 잠금). 막으려면 잠금이나 고유 제약. 11/23 구현, 결정 대기 | [ai.md](ai.md) |
| 시도 수 계산 두 벌(AI-03·PRIMM-10) | AI-03 `CodeAttempts.count`(실행·제출 한 줄, 문제 버전 기준)와 맞춤 진로 `SubmissionAttempts.count`(제출만, 과제·버전 기준)가 코드 정규화 함수를 따로 가짐. 11/25 통합 때 그대로 둠, 하나로 합칠지 결정 대기 | [execution.md](execution.md), [ai.md](ai.md), [learning.md](learning.md) |
| AI 맥락·시도 수의 자유 연습 기록(AI-01·03, PRAC-02) | AI 최근 결과와 AI-03 시도 수는 학생·문제 버전으로만 읽어, 교사가 템플릿 버전을 그대로 과제로 내면 같은 버전의 자유 연습 실행·제출이 섞임(`code_run`에 과제 칸이 없어 실행은 가를 수 없음). 11/25 통합 때 확인, 결정 대기 | [ai.md](ai.md), [practice.md](practice.md) |
| 진로 문제 화면의 AI 도우미(AI-01·PRIMM-10) | 도전·연습 문제 풀이 화면에도 AI 패널을 둠(진로 대상 버전은 `canSolve`로 질문 범위). 진로 화면에서 AI 를 허용할지 결정 대기 | [ai.md](ai.md), [learning.md](learning.md) |
| 학생 AI 패널(AI-01·05) | 풀이 화면 맨 아래 카드, 대화가 가득 차 새 대화를 시작하면 학생 화면에서 이전 대화가 사라짐(교사는 봄), 1,000자 초과도 보내 server 가 거절 기록, 교사 규칙 끄기는 확인 창 없음, 코드 블록 문법 강조·복사 없음. 화면 대지와 대조 필요, 결정 대기 | [ai.md](ai.md) |
| 처음 연 시각이 없을 때(PRIMM-10) | 과제를 열지 않고 제출만 한 학생은 시간 조건을 '만족하지 않음'으로 봄(시간 조건이 있는 심화는 열리지 않음). 11/23 구현, 결정 대기 | [learning.md](learning.md) |
| 진로 문제의 내 제출(PRIMM-10) | 지금은 진로 문제 풀이 화면 '내 제출'에 기본 과제 제출이 섞이고 'n번째 제출'도 과제 기준. 고치려면 `GET /api/me/submissions`에 문제 버전 거르기를 더함(API 추가). 결정 대기 | [execution.md](execution.md), [learning.md](learning.md) |
| 다시 배정한 진로의 처음 연 시각(PRIMM-10) | 대상 문제를 바꾼 뒤 다시 배정하면 시도 수·통과는 지금 대상 기준으로 다시 세지만 `firstOpenedAt`은 이전 문제 값이 남음(새 문제가 '푸는 중'으로 보일 수 있음). 지울 시점 결정 대기 | [learning.md](learning.md) |
| 학생별 진로 목록 범위(PRIMM-10) | 분반을 떠난 학생의 진행 행도 줌(ADM-09 기록 유지). 지금 수강생만 줄지 결정 대기 | [learning.md](learning.md) |
| 학생·교사 진로 화면 표시(PRIMM-10) | 학생 홈 탭 위 '더 풀어 볼 문제'에 열린 도전·연습 문제(통과한 것도), 보충 통과 뒤 자동 이동 대신 '원래 과제로 돌아가기' 안내, 교사 배정 취소만 확인 창, 대시보드 타일에 '경로 기본' 배지를 늘 보임. 화면 대지와 대조 필요, 결정 대기 | [learning.md](learning.md), [dashboard.md](dashboard.md) |
| 뱃지 지표와 작성자 추정(BOARD-09) | 채택 답변 수·우수 코드 선정 수가 익명 답변 채택과 학생에게 별명으로 보인 선정도 세어, 실명 글 옆 뱃지가 별명과 사람을 잇는 단서가 될 수 있음(11/23 검토 지적). 익명 답변·별명 표시 선정을 셈에서 뺄지 결정 대기 | [community.md](community.md) |
| 뱃지 회수·내 뱃지 자리(BOARD-09) | 숨김으로 지표가 줄어도 회수하지 않고 숨김 복구는 다시 판정하지 않음. 내 뱃지는 프로필 화면 대신 학생 내 메뉴, 이름 옆 칩은 둘까지와 '외 n개'. 11/23 구현, 결정 대기 | [community.md](community.md) |
| 섹션 메뉴와 수업 상태(PRAC-06) | 자료 모드와 잠긴 과제 화면에서는 학생 섹션 메뉴 전체를 숨기고, 잠금만이면 자유 연습에 자물쇠. 앱 막대 제목('홈')과 메뉴 이름('내 과제')이 다름. 11/23 구현, 결정 대기 | [practice.md](practice.md) |
| 풀이 공개 설정 빈도(PRAC-05) | `PUT /api/me/practice-sharing`에 빈도 제한 없음(칸 하나 UPDATE). SEC-13 관점에서 제한이 필요한지 결정 대기 | [practice.md](practice.md) |
| **4주 보안 검증** | | |
| 화면 Permissions-Policy(SEC-10) | 넣지 않음(명세 SEC-10 목록에 없음). 11/26 ZAP 기본 스캔의 Low 경고. 넣으면 카메라·마이크·위치 등을 끄는 값을 시연 nginx `security-headers.conf`·web vite preview·`check-headers.sh`에 함께 넣음. 결정 대기 | [ADR-004](../adr/004-demo-single-server.md) |
| 화면 정적 파일 CORP(SEC-10) | 넣지 않음(같은 출처 공개 정적 파일이고 페이지에 COEP `require-corp`가 있음, API 응답에는 `same-origin`이 있음). 11/26 ZAP 기본 스캔의 Low 경고. 넣으면 nginx·vite preview·`check-headers.sh`를 함께 고침. 결정 대기 | [ADR-004](../adr/004-demo-single-server.md) |
| 인코딩한 `/`(`%2F`) 경로(SEC-07·10) | Tomcat 이 Spring 앞에서 보안 헤더 없는 HTML 400 으로 막음(고정 문구, 요청 글자를 되돌려 주지 않음). 그대로 둠. 대안은 Tomcat 설정을 바꿔 Spring 방화벽 처리(보안 헤더와 `{code, message}`, 11/26 server 에 넣음)로 넘김. 11/26 확인, 결정 대기 | [README.md](README.md) |
| AI 맥락 힌트 실제 모델 확인(AI-01) | `./gradlew aiLiveTest`의 `AiContextLiveTest`(11/26 추가): 두 수를 한 줄로 받는 문제에 두 줄로 읽은 코드(1번 줄 ValueError)를 위치 힌트 단계로 물어, 답이 ANSWER 이고 server 답 검사를 통과하며 `ValueError`·`int(input())`·'1번 줄' 같은 맥락 단서가 있고 정답 코드가 없으면 통과. 키가 없어 돌리지 않음. 판정 기준과 실행 시점(레드팀과 함께) 결정 대기 | [ai.md](ai.md) |
| **4주 부하·복구** | | |
| 2대 구성의 대기열 작업자 수(NFR-03·04) | server 마다 `EXECUTION_WORKERS=1`(합 = 로컬 go-judge 동시 실행 2). 한 대는 기본 2 그대로. 제안대로 측정(11/27), 결정 대기 | [execution.md](execution.md) |
| 대시보드 묶음 version 역전(DASH-01·NFR-04) | 받아들임 - 두 server 가 같은 학생을 몇 ms 사이에 꺼내면 오래된 타일이 더 높은 `version`을 받을 수 있지만 다음 10초 구간 기록으로 바로잡힘. 대안은 `exec:tick-lock` 같은 묶음 잠금. 11/27 확인, 결정 대기 | [dashboard.md](dashboard.md) |
| 대시보드 바뀐 학생 키 TTL(DASH-01) | `ActivityWindows.record`·`InactiveStudents.clear`가 `lesson:{lessonId}:dirty`에 SADD 만 해, 차시 종료의 키 삭제 뒤에 구간 기록이 돌면 끝난 차시의 작은 집합 키가 TTL 없이 남을 수 있음(기능 영향 없음, 2대에서 더 잘 생김, 재현 테스트가 어려워 고치지 않음). 고친다면 기록 끝에 `EXPIRE` 한 줄. 11/27 확인, 결정 대기 | [dashboard.md](dashboard.md) |
| 세션 해제 뒤 다른 server 의 STOMP 연결(AUTH-04·NFR-04) | 요청을 처리한 server 만 바로 닫고 다른 server 는 30초 확인으로 닫음(README '세션이 사라짐' 1분 안). 대안은 Pub/Sub 로 바로 확인. 11/27 확인, 결정 대기 | [README.md](README.md) |
| collab 저장이 겹칠 때(NFR-04·05) | Hocuspocus Redis 확장 동작 그대로 - 잠금을 못 잡은 collab 은 저장을 건너뛰고 다시 시도하지 않음(건너뛴 변경은 다음 저장에 들어가지만, 즉시 저장이 겹친 뒤 아무도 고치지 않으면 마지막 변경이 남지 않을 수 있음). 대안은 건너뛴 collab 이 잠시 뒤 다시 저장(직접 코드). 11/27 2대 부하·복구에서 코드 비교 다름 0, 결정 대기 | [workspace.md](workspace.md) |
| collab 연결 3개 상한의 범위(SEC-13) | collab 한 대 안에서만 셈(2대면 같은 사용자·문서 최대 6개). 대안은 Redis 로 세어 전체 3개. 11/27 확인, 결정 대기 | [workspace.md](workspace.md) |
| collab Redis 가 다시 붙을 때 열린 문서(NFR-05) | 끊긴 동안의 변경은 다음 변경 때 Yjs 상태 벡터 교환으로 맞춰지는 지금 동작 유지. 대안은 다시 붙을 때 열린 문서마다 SyncStep1 을 다시 보냄(직접 코드). 11/27 확인, 결정 대기 | [workspace.md](workspace.md) |
| collab 동기화 키 접두어(NFR-04) | 라이브러리 기본 `hocuspocus`(`COLLAB_REDIS_PREFIX`). 프로젝트 키 관례(`collab:*`)에 맞춰 `collab:sync` 등으로 바꿀지 - 바꾸면 함께 도는 collab 모두 같은 값. 11/27, 결정 대기 | [workspace.md](workspace.md) |
| collab 의 ioredis 두 벌(NFR-04) | Hocuspocus Redis 확장 4.7.1 이 함께 설치하는 `ioredis ~5.6.1`은 두고, 확장의 연결은 `createClient`로 우리 6.0.0 을 넘겨 만듦. 대안은 우리 `ioredis`를 5.6.1 로 내려 한 벌로. 11/27, 결정 대기 | [ADR-002](../adr/002-collaborative-editing.md) |
| NFR-03 을 잰 문제(NFR-03) | 문제 하나(Python 두 수의 합, 케이스 2개)로 재 제출 결과 p95 0.3~0.5초이고, 순번 1초 갱신은 일부러 느린 코드(케이스마다 0.4초)로 따로 확인. 케이스가 많거나 Java·Kotlin 인 실제 수업 문제로 다시 잴지 결정 대기 | [execution.md](execution.md) |
| 학생 코드 손실 판정(NFR-05) | 봇(화면 살아 있음) 기준으로 잃은 글자 0, 화면과 collab 이 함께 꺼지는 경우는 11/28 봇과 collab 을 함께 `kill -9`해 글자로 잼(1초마다 치는 30명, 문서마다 최대 44자·6.3초 - 계속 치면 10초마다 저장). 실제 브라우저로 따로 시험할지 결정 대기 | [workspace.md](workspace.md) |
| Redis 옛 스냅숏 뒤 현재 차시 조회(NFR-05) | Redis 가 강제 종료 뒤 옛 스냅숏으로 되살아나면 교사가 다시 바꾸기(409 한 번)까지 현재 차시 조회는 옛 상태를 돌려줌(이미 높은 버전을 받은 학생은 그대로, 새로 들어온 학생만 옛 화면). 대안은 조회마다 이력 마지막 버전과 견줌(DB 조회 하나 더). 11/28 확인, 결정 대기 | [lesson.md](lesson.md) |
| Redis 유실 뒤 학생 화면의 편집 잠금 표시(LIVE-05·NFR-05) | 잠금 집합을 잃으면 collab 은 다시 읽어 쓰기 가능이 되지만 STOMP 가 끊기지 않은 학생 화면은 해제 알림을 받지 못해 읽기 전용 표시가 남고, 교사의 해제는 집합에 없어 알림 없이 끝남(다시 잠갔다 풀면 맞춰짐). 대안은 해제 요청이면 집합에 없어도 알림을 보냄, 또는 확장 지점의 잠금 복구. 11/28 확인, 결정 대기 | [workspace.md](workspace.md) |
| collab 속성 기반 테스트 도구(SEC-07) | fast-check 없이 `node:test`와 씨앗 고정 생성기(collab `test/fuzz.ts`)로 직접 만듦(새 의존성 없음, 명세 SEC-07 은 'jqwik, fast-check'). fast-check 를 들이면 반례 축소를 얻지만 정확한 버전·잠금 파일 갱신이 필요. 11/27, 결정 대기 | [requirements.md](../requirements.md) |
| server 속성 테스트의 Mockito(SEC-07) | `ActivityRulesPropertyTest`·`StompRulesPropertyTest`가 `LanguageService`·`SectionMembers`만 Mockito 가짜로 씀(다른 server 테스트는 실제 DB·Redis). Mockito 5 가 JDK 에이전트를 스스로 붙인다는 경고가 남음(앞으로의 JDK 에서 막힘 예고). (가) 그대로 (나) Gradle test 작업에 Mockito javaagent (다) jqwik-spring 으로 실제 빈. 11/27, 결정 대기 | [requirements.md](../requirements.md) |
