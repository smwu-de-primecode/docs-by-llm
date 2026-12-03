# API 설계 결정 대기

2026-11-02 작성 · 11/29 고침 · API 설계를 하면서 명세서만으로 정할 수 없어 제안값으로 둔 것 중, 사용자가 정해야 하는 항목입니다. 영역 문서에는 제안대로 적혀 있고, 다른 저장소·문서를 바꿔야 하는 곳은 문서 안에 **결정 대기** 또는 **확인 대기**로 표시했습니다. 정하면 이 표에서 지우고 해당 영역 문서와 표시를 함께 고칩니다.

시간 제한, 빈도 한도, 크기 상한 같은 수치는 각 문서에 '제안값'으로 적었고, 구현·부하 테스트 때 정합니다. 여기에는 싣지 않습니다.

**11/29 사용자 결정으로 지운 항목:** 11/29 에 이 표의 결정 대기와 11/28 에 새로 생긴 항목을 모두 물어 정했습니다. 바꾼 것(구현함) - iPadOS 18 Python(지원 iPadOS 26 이상, 문서만), 일괄 생성 정리본 보관(SeaweedFS filer TTL 1일 `s3-lifecycle.sh`), AI 제공사 키 배포(EXAONE 기본·Anthropic 선택, `AI_PROVIDER`·`AI_BASE_URL`·`AI_MODEL`·`AI_API_KEY`), REST API 퍼징 CI(server `api-fuzz.yml`), Redis 지속성(AOF `appendfsync everysec`), 서버 사이 Redis 채널 계약(`contracts/redis/` 두 파일), 이동한 학생의 진행률(분반 옮기기 창의 '같은 문제 기록 이어 받기', 기본 꺼짐), 공개 전 문제의 새 버전 초안(1번 초안 200), 숨김 케이스의 오류 정보(오류 종류·학생 코드 줄까지 보임), MAKE 활동의 시작 코드(템플릿), 활동이 없는 문제(공개 조건 '활동 1개 이상', 이미 공개한 버전은 그대로), 수업에서 보여 준 자료 삭제(`material.deleted_at` 숨김 삭제), PDF 검사(매직 바이트·크기만, 쪽 수는 화면 pdf.js), 풀다가 새 버전이 공개되면(같은 문제의 공개 버전이면 받음), 시도 수 계산 두 벌(코드 정규화 함수 하나), 진로 문제 화면의 AI(패널 없음·server 409), 진로 문제의 내 제출(`problemVersionId` 거르기), 다시 배정한 진로의 처음 연 시각(대상이 바뀌면 비움), 학생별 진로 목록 범위(지금 수강생만), 화면 Permissions-Policy·정적 파일 CORP(넣음), 인코딩한 `/`(방화벽 JSON 400), 대시보드 바뀐 학생 키 TTL(`EXPIRE`), Redis 유실 뒤 편집 잠금 표시(교사 해제면 늘 알림), server 속성 테스트의 Mockito(Gradle javaagent), NFR-03 을 잰 문제(시드 과제·Kotlin 섞어 다시 잼), 그리고 11/28 에 생긴 시연 Kotlin 과제(과제 3 제작으로)·시연 서버 봇(발표 맥에서 공개 주소로)·대기열 복구 간격(10초)·JUDGE-03 공개한 버전 안내 문구(대지에 없어 지금 문구)입니다. 지금 그대로 정한 것(확정) - 학생 화면의 교사 이름, 같은 학교 교사의 학생 검색, 탈퇴, 같은 학적·다른 이름 `ERROR`, 다른 분반 학생 추가 409, 분반 이동 범위, 관리자 대행 개설, 함수형 문제 타입 범위, 여러 언어 모범 답안, 마감 뒤 제출, 시도 판정, 출력 초과, Python 함수형 브라우저 래퍼((나) web), 예측 정답 비교, 기록 있는 과제 치우기, 심화·보충 겹침, collab 저장 끝내 실패, 차시 시작 때 화면, 조교의 차시 시작·종료, 공개 전 과제 원격 열기 409, 언어를 바꾸면, 편집 잠금 중 실행·제출, 확인 필요 신호 범위, 무반응 판정, 화면 이탈 집계만, 선정 코드 공개, 제출 게시판 항목, 채택, 공감·신고 204, 학생 보기 설정 저장(localStorage), 뱃지 표시 위치(실명 옆 - requirements BOARD-09 문구를 고침), 뱃지 조건, 뱃지 지표와 작성자 추정, 뱃지 회수·내 뱃지 자리, 전체 공개 선정 시연(시드 동의 행), 시연 학생 이름(제22대 국회의원 이름 그대로 - 시드 주석·README·대본·requirements NFR-06 을 실제에 맞춤), 도전 문제 조건(첫 시도 통과), 자유 연습 문제 범위·상태·최신순·고르기 전·수업 잠금 중·수업 중 활동·문제 통계·고르기 전 교사 열람·교사 열람 범위·코드 자동 저장·풀이 공개 설정 빈도(제한 없음), 섹션 메뉴와 수업 상태, AI 규칙이 없을 때, 힌트 단계 표시, 검사에 걸린 AI 원문, AI 열람 안내 확인, AI 거절·길이 끊김(503·저장 안 함), AI 응답 검사 범위, AI 동시 대화, AI 맥락의 연습 기록 섞임, 학생 AI 패널 모양, 처음 연 시각이 없을 때, 진로 화면 표시, 2대 구성 작업자 수, 대시보드 version 역전, 세션 해제 뒤 다른 server(30초), collab 저장 겹침·연결 3개 상한(한 대 안)·Redis 다시 붙을 때·키 접두어(`hocuspocus`)·ioredis 두 벌, 학생 코드 손실의 실제 브라우저 시험(안 함), Redis 옛 스냅숏 뒤 현재 차시 조회, collab 속성 테스트 도구(직접 생성기 - requirements SEC-07 문구를 실제에 맞춤)입니다. 다음 단계로 옮긴 것 - 아래 이미지 네 행(시연 뒤).

**2026-11-11 사용자 결정으로 지운 항목:** 자유 연습 시작 코드 - 연습도 과제처럼 언어별 템플릿 코드로 엽니다(requirements PRAC-02 문장을 고치고 구현, 풀이 화면 응답 `starterCode`).

## 11/29 결정 중 아직 끝나지 않은 것

결정은 났지만 키·push·배포처럼 이 저장소들 밖의 일이 남은 항목입니다. 로컬 공용 Redis 의 AOF 전환(데이터를 AOF 로 옮긴 뒤 다시 만듦, 키 그대로)·정리본 버킷 1일 수명 규칙과 로컬 S3 에 남은 리허설 객체 4개 지우기는 11/29 메인 세션이 마쳐 지웠습니다. '시연 서버 11/29 반영'도 같은 날 마쳐 지웠습니다(옛 DB 를 서버 홈에 백업한 뒤 새로 만들어 V9 스키마와 11/29 시드, Redis AOF·정리본 수명 규칙·화면 Permissions-Policy·CORP·`/api` 4 MiB 반영, 보안 헤더 점검 89항목 통과 - 옛 계정 파일은 맥의 `infra/seed/out/accounts-before-1129.csv`로 옮겨 둠). AI 키는 아직 넣지 않았습니다.

| 항목 | 결정 | 남은 것 | 맡을 곳 |
| --- | --- | --- | --- |
| AI 실제 모델 확인(AI-01·02, SEC-12) | 사용자가 로컬 `infra/.env`에 `AI_API_KEY`를 넣었을 때만 `./gradlew aiLiveTest`(레드팀 `AiRedTeamLiveTest`·맥락 힌트 `AiContextLiveTest`)를 한 번 돌림 | 11/29 까지 키가 없어 돌리지 않음. EXAONE 은 가짜 HTTP 서버로만 확인. 월 비용 상한은 정하지 않음(requirements '확인이 필요한 사항') | 사용자(키), 그 뒤 server |
| REST API 퍼징 CI(SEC-07) | server CI 에 Schemathesis 4.33.1 짧은 퍼징 | `api-fuzz.yml`을 넣었지만 GitHub Actions 실제 실행은 push 뒤 확인(러너의 psql·Node 24.22.1·`--network host`, 역할마다 60초) | push 뒤 |

## 다른 저장소·문서를 바꿔야 하는 것

스키마 변경은 적용된 V 파일을 고치지 않고 다음 번호의 새 파일로 더합니다(11/11 결정 - 로컬 개발 DB를 다시 만들지 않으려고). 해당 기능을 구현하기 전에 db-artifacts를 먼저 커밋해야 합니다. 11/11에 '활동 응답을 과제별로 나눔'·'채점 오류 줄·메시지'를 제안대로 V2로 넣어 이 표에서 지웠습니다. '익명 글을 교사에게 보이는 방식(BOARD-02)'은 11/16 사용자 결정(요구사항대로 분반 교사에게 실명, 응답마다 감사)으로, '선정 코드의 원 분반'은 11/18 사용자 결정(V4 `curation.section_id`)으로, '차단된 붙여넣기 수(DASH-04)'는 결정됨(11/19) - 사용자 결정(V5 `activity_event_summary.blocked_paste_count`, 10초 구간마다 기록)으로, 'AI 대화를 과제에 묶음'은 11/22 사용자 결정(V6 `ai_conversation.assignment_id`)으로, '수업에서 보여 준 자료 삭제'는 11/29 사용자 결정(V9 `material.deleted_at`)으로 지웠습니다. 아래 네 행은 11/29 에 시연 뒤로 미뤘습니다.

| 항목 | 제안 | 바꿀 곳 | 문서 | 필요한 주 |
| --- | --- | --- | --- | --- |
| 실행 엔진 이미지 갱신(SEC-05) | 제안값 없음 - 지금은 그대로 둠. 11/26 Trivy 로 `primecode/go-judge:1.13.3`이 CRITICAL 6·HIGH 123(베이스 `python:3.14.2-slim-trixie`의 debian 13.3 패키지, `kotlin-main-kts`의 guava 33.6.0, go-judge 바이너리의 x/net v0.61.0·Go stdlib 1.27.2). 베이스 다이제스트가 2026-02 뒤로 다시 빌드되지 않아, 고치려면 Python 3.14.10-slim-trixie(학생 Python 버전이 바뀜 - R__ 언어 버전 행·Piston 대안 버전·engineTest·vm-check 다시), go-judge v1.14.0, Kotlin 새 버전으로 올려야 함. 학생 코드는 샌드박스(네트워크 없음·seccomp) 안에서 돎. **시연 뒤(11/29 사용자 결정)** - plan.md 10절 '다음 단계'. 올리면 R__ 언어 버전 행·Piston 대안 버전·engineTest·vm-check 를 다시 돌림 | judgement, db-artifacts | [execution.md](execution.md), [ADR-001](../adr/001-execution-engine.md) | 시연 뒤 |
| 시연 server 런타임 이미지(SEC-05) | 제안값 없음 - 지금은 `eclipse-temurin:23.0.2_7-jre` 그대로 둠. JDK 23 지원이 끝났고 태그가 2025-02 뒤로 다시 빌드되지 않아 Trivy HIGH 16(ubuntu 24.04 패키지, 모두 수정본 있음, JDK 자체 CVE 는 Trivy 가 보지 않음). 후보 `eclipse-temurin:25.0.5_8-jre-noble`(HIGH 2). 런타임만 25 로 할지, 빌드도 JDK 25 로 옮길지는 그때 정함. **시연 뒤(11/29 사용자 결정)** - plan.md 10절. 런타임 JRE 25 로 바꿈 | infra(`deploy/compose.yaml`), server | [ADR-004](../adr/004-demo-single-server.md) | 시연 뒤 |
| 시연 collab 이미지(SEC-05) | 제안값 없음 - 지금은 `node:25.2.1-bookworm-slim` 그대로 둠. Node 25 는 지원이 끝났고 Trivy OS CRITICAL 6·HIGH 48, 이미지 속 npm CRITICAL 1·HIGH 29(collab 은 `node src/main.ts`로 돌아 npm 은 실행 경로에 없음). ADR-002 는 Node 24 LTS 를 권함. `node:24.22.2-bookworm-slim`(OS CRITICAL 1·HIGH 34 모두 상위 미수정, 이미지 속 npm HIGH 6)으로 바꾸면 collab 검사를 Node 24 로 다시. **시연 뒤(11/29 사용자 결정)** - plan.md 10절. Node 24 이미지로 바꾸고 collab 검사도 Node 24 로 | infra(`deploy/compose.yaml`), collab | [ADR-002](../adr/002-collaborative-editing.md), [ADR-004](../adr/004-demo-single-server.md) | 시연 뒤 |
| SeaweedFS·Redis 이미지(SEC-05) | 제안값 없음 - 지금은 그대로 둠. `chrislusf/seaweedfs:4.51`은 Trivy HIGH 2(go-jose v4.1.5, x/net v0.61.0)이고 4.53 은 x/net 이 남아 다음 릴리스를 기다림(127.0.0.1 에만 열림). `redis:7.4.12-alpine`은 0건이지만 alpine 3.21 지원이 끝나 탐지가 제한되고, 바꾸려면 Redis 8.x(major). 로컬·CI·시연 세 곳을 함께 바꿈. **시연 뒤(11/29 사용자 결정)** - Redis 8 은 로컬·CI·시연을 함께 바꿈(plan.md 10절), SeaweedFS 는 고친 릴리스를 기다림 | infra, server·collab CI | [ADR-004](../adr/004-demo-single-server.md) | 시연 뒤 |

## 11/29 구현에서 생긴 확인

11/29 결정을 구현하면서 결정만으로 정할 수 없던 세부입니다. 이 가운데 '숨김 케이스 오류 종류의 정보량'(표준 예외 이름만 보냄)·'Kotlin 컴파일 제한'(CPU 20초·실제 45초, 엔진 응답 대기 60초)과 표 밖의 '문제 저장 제한값과 실행 상한'(저장 범위를 3초·256 MiB 로)·'시연 서버 `/api` 요청 크기'(4 MiB)는 같은 날 사용자 결정으로 고쳐 지웠습니다. 모두 기존 코드 관례와 가장 보수적인 쪽으로 정해 **이미 구현했고**, 그대로 둘지만 확인하면 됩니다. 다르게 정하면 구현도 함께 고칩니다. 명세 단계(requirements 고침)가 남긴 확인 거리 7개는 원문이 이 정리 단계에 오지 않아 여기에 싣지 못했습니다.

| 항목 | 지금(11/29 구현) | 다르게 하면 | 문서 |
| --- | --- | --- | --- |
| 학생 앱 막대 펼침 메뉴(design-system.md) | 디자인 대지와 다른 곳: '진행 중인 수업'은 선생님이 연 과제가 있으면 그 풀이 화면으로 가는 링크, 마감 임박 카드에 단계 진행 문구 없음(목록 응답에 없음), 게시판은 질문 게시판·우수 코드·제출 게시판(과제 화면에서 연다는 안내)만, 단원·언어는 묶음당 6개까지, 선생님 추천·자유 게시판·내 활동·새 답·전체 메뉴 '내 메뉴'는 없음(11/29 사용자 지적으로 구현) | 디자인대로 더 넣으면 내 활동·새 답 알림은 server API 부터 | [../design-system.md](../design-system.md), [practice.md](practice.md) |
| **AI(AI-01)** | | | |
| 진로 문제 AI 거부 코드 | 새 409 `AI_NOT_ALLOWED_FOR_TRACK`(풀 수 있는 버전이라 404 대신 상태 충돌) | 404 로 숨김 | [ai.md](ai.md) |
| 11/29 전 진로 문제 AI 대화 | 학생·교사 조회는 그대로, 새 질문만 409 | 지우거나 숨김 | [ai.md](ai.md) |
| EXAONE 응답 대기·길이 | 응답 60초(12/3 사용자 결정 - 40초에서 늘림), `max_tokens` 4096(추론 포함), `reasoning_effort` low | 키를 넣은 뒤 `aiLiveTest`로 길이 끊김(503)·시간 초과를 보고 정함 | [ai.md](ai.md) |
| EXAONE 답의 코드 펜스 | 글 전체를 감싼 펜스 하나와 앞뒤 공백을 벗기고 안은 엄격하게 검사 | 벗기지 않음(형식 오류 503 이 늘 수 있음) | [ai.md](ai.md) |
| EXAONE 토큰 수 | `usage.completion_tokens`를 `ai_message.output_tokens`에 그대로(추론 토큰 포함 여부는 문서에 없음) | 키를 넣은 뒤 `reasoning_tokens`와 견줘 정함 | [ai.md](ai.md) |
| `AI_PROVIDER` 빈 값·오타 | server 가 뜨지 않음(빠른 실패). 로컬 `.env.example`은 `exaone`으로 채워 두고, 시연 compose 는 빈 값이면 `exaone` | 모르는 값이면 기본 제공사 | [ai.md](ai.md) |
| **맞춤 진로(PRIMM-10)** | | | |
| 기본 과제 화면의 '내 제출' | 과제 전체(그 과제에서 푼 도전·연습 문제 제출 포함), 'n번째'도 과제 기준. 진로 화면만 문제 버전으로 거름 | 기본 화면도 과제 버전으로 거름(web 한 줄) | [learning.md](learning.md) |
| 대상이 바뀐 진로의 처음 연 시각 | 규칙 저장 때 대상이 바뀌거나 지워진 진로의 (모두 취소된) 행을 비움 - 취소 중에도 null, A → B → A 도 비움 | 다시 배정할 때만 비움(db-artifacts 에 대상 버전 칸 필요) | [learning.md](learning.md) |
| 떠난 학생의 진로 기록 | 학생별 진로 목록에서 빠짐(DB 에는 남음). 교사는 분반 제출 목록·학생 상세에 의존 | 떠난 학생 진로를 따로 보는 곳 | [learning.md](learning.md) |
| **채점·문제(JUDGE-03·04·14, PRIMM-07)** | | | |
| 오류 없이 실패한 숨김 테스트 | 따로 나열하지 않고 통과 수만(틀린 답·시간·메모리 초과) | 상태별로 나열 | [execution.md](execution.md) |
| 활동 없이 이미 공개한 버전의 학교 공개 | 막지 않음('이미 공개한 버전은 그대로') | 학교 공개도 `ACTIVITY_MISSING`으로 막음 | [problems.md](problems.md) |
| 새 버전 요청이 기존 초안 200 일 때 web 알림 | 201 과 같이 'vN 초안을 만들었어요'(공개 전 문제에는 버튼이 없어 거의 안 보임) | '초안을 열었어요'로 나눔 | [problems.md](problems.md) |
| 공개한 버전의 모범 답안 탭 문구(JUDGE-03) | 디자인 대지에 없어 지금 문구('모든 모범 답안이 모든 테스트를 통과해 공개한 버전이에요.') | 사용자가 문구를 정함 | [problems.md](problems.md) |
| **수업 자료·분반 이동(LIVE-03, ADM-09)** | | | |
| 기록 이어 받기 범위 | MAIN 진행 행(처음 연 시각·통과 시각·시도 수)만. 예측·조사 응답, 코드 문서, 제출 목록, 진로 행은 옮기지 않음 | 범위를 넓힘 | [organization.md](organization.md) |
| 이어 받은 값과 진로 판정 | 30초 주기 작업이 이어 받은 MAIN 값으로 새 분반 규칙을 판정 - 오래전에 열고 못 푼 기록이면 옮기자마자 보충 진로가 열리고 `TRACK_OPENED`가 갈 수 있음 | 이어 받은 행은 판정에서 뺌 | [organization.md](organization.md) |
| 이어 받기와 뱃지 | `SOLVED_PROBLEMS`(MAIN 통과 행 수)가 같은 문제를 한 번 더 셀 수 있음 | 문제 버전 기준으로 중복 없이 셈 | [community.md](community.md) |
| PDF 올리기 전 검사 | server 는 해석하지 않아 암호 걸린·깨진 PDF 도 올라가고 미리 보기·학생 화면에서 안내 | web 이 올리기 전에 pdf.js 로 한 번 열어 막음 | [lesson.md](lesson.md) |
| 열지 못한 자료의 쪽 넘기기 | 미리 보기 pdf.js 가 쪽 수를 알기 전이나 열지 못하면 다음 쪽을 막음 | 쪽 번호만 넘기게 함 | [lesson.md](lesson.md) |
| 숨긴 자료의 실제 삭제 | 행·저장소 객체가 계속 남음(정리는 리허설 `clean`만) | 지울 시점·방법을 정함(ADM-10 과목 복제도 숨긴 자료를 빼야 함) | [lesson.md](lesson.md) |
| 리허설 정리의 숨긴 자료(통합 단계) | `seed/rehearsal.mjs clean`이 숨김 삭제한 자료 행을 지우고 저장소 객체 키를 출력(보이는 자료가 있으면 전처럼 멈춤) | 숨긴 자료도 멈춤 | [lesson.md](lesson.md) |
| **자유 연습·편집 잠금(PRAC-02, LIVE-05)** | | | |
| 다른 문제·초안 버전으로 낸 연습 | 404 `RESOURCE_NOT_FOUND`(과제의 '다른 버전 ID 404' 관례, 전에는 409) | 409 유지 | [practice.md](practice.md) |
| 새 버전 공개 알림 | 장치 없음 - 다시 열거나 통과해 묶음을 받을 때까지 이전 지문·케이스로 채점 | 새 버전 알림 띠 | [practice.md](practice.md) |
| 이전 공개 버전의 연습 자격 | 자격은 최신 공개 버전으로만 보고 이전 공개 버전이면 받음(단계는 `MAKE`) | 이전 버전 활동도 봄 | [practice.md](practice.md) |
| 끝난 차시·집합에 없을 때의 해제 | 끝난 차시는 알림 없이 204, 집합에 없을 때의 해제는 감사 `CODE_UNLOCKED`를 남기지 않음 | 알림·감사를 남김 | [workspace.md](workspace.md) |
| **보안 헤더·퍼징(SEC-07·10)** | | | |
| 인코딩한 `\`(`%5C`) 경로 | Tomcat HTML 400 그대로(11/29 결정은 `%2F`만) | `%2F`처럼 넘겨 방화벽 JSON 400(퍼징 CI 에서 걸릴 수 있음) | [README.md](README.md) |
| `Permissions-Policy`로 끄는 기능 | 8개(camera·microphone·geolocation·payment·usb·serial·hid·display-capture), 클립보드 쓰기는 켬 | 결정의 예 5개만, 또는 더 끔 | [ADR-004](../adr/004-demo-single-server.md) |
| web 개발 서버의 CORP | 개발 서버에도 `same-origin`(preview 와 같은 vite 설정, 개발 서버는 브라우저로 보지 않음) | 개발 서버에서는 뺌 | [ADR-004](../adr/004-demo-single-server.md) |
| 수업 자료 PDF 응답 헤더 | X-Accel 응답에 nosniff·CORP 만 | `Permissions-Policy`·CSP 도 붙임 | [lesson.md](lesson.md) |
| 퍼징 CI 운영 | 별도 workflow 로 main push·PR 마다 역할마다 60초(작업 약 10분) | 매일 한 번, 시간 바꿈, PR 필수 검사(GitHub 설정) | [README.md](README.md) |
| **운영·시연(NFR-03·05, ADM-03)** | | | |
| 시연 서버 Redis 를 AOF 로 처음 바꿀 때 | 11/29 에 DB 를 새로 만들므로 기존 키를 비우는 쪽을 권함(infra `deploy/README.md`는 '빈 Redis 로 시작해도 된다') | 배포 전 `config set appendonly yes`로 키를 지킴 | [ADR-004](../adr/004-demo-single-server.md) |
| 정리본 수명 1일 방식 | S3 수명 규칙 API 대신 SeaweedFS filer TTL(4.51 은 S3 규칙을 지우려면 `weed admin`·`weed worker`가 더 필요). 건 뒤 새로 쓰는 정리본에만 적용 | S3 수명 규칙 API | [identity.md](identity.md) |
| 늦게 온 일괄 반영(통합 단계) | 같은 작업의 다른 반영·취소가 먼저 끝나 정리본이 없으면 409 `BULK_JOB_STATUS_CONFLICT`(아직 `PREVIEW`면 `BULK_JOB_EXPIRED`) | 테스트가 `BULK_JOB_EXPIRED`도 받게 하고 코드는 전처럼 | [identity.md](identity.md) |
| 대본 장면 12·7 | 장면 12 AI 질문을 과제 1 풀이 화면에서(진로 화면에 AI 없음), 장면 7 은 3:00·합계 21:00(실제 화면 리허설은 아직) | 다시 리허설해 정함 | [../demo-script.md](../demo-script.md) |
| 엔진 실패 상태 남기기(측정 단계) | 컴파일 실패 때 엔진 상태(어느 제한인지)를 저장하지 않음 | 엔진 상태를 로그나 결과에 남김 | [execution.md](execution.md) |

## 표 밖에 남은 결정 대기

11/29 정리에서 이 표에 없던 것을 찾았습니다. 이 표에 없어 11/29 에 묻지 않았습니다.

| 항목 | 지금 | 문서 |
| --- | --- | --- |
| 잠금 다시 읽기가 실패할 때(LIVE-05) | collab 은 server 가 응답하지 않으면 로그만 남기고 이전 상태 유지(잠금 알림이었다면 학생이 계속 씀) | [ADR-002](../adr/002-collaborative-editing.md) '남은 결정' 1 |
| collab 2대일 때 awareness clientID 기록 틈(LIVE-06·NFR-04) | 11/11 collab 이 커서 이름표를 연결 역할의 값만 받고 연결마다 자기 clientID 하나만 올리게 했지만(전의 '이름표 위조' 항목은 이걸로 막음), clientID 주인 기록이 collab 한 대 안이라 2대일 때 다른 collab 에만 붙은 사람의 clientID 로 새 연결이 처음 올리는 것은 막지 못함(시연 서버는 한 대). 한 대에서도 교사·학생 연결이 모두 끊겨 문서가 collab 메모리에서 내려가면(collab 재시작 뒤도 같음) 기록이 사라져, 학생이 교사가 쓰던 clientID 로 먼저 붙으면 받아들여지고 교사가 다시 붙을 때 교사 연결이 닫힘(학생 연결이 끊기면 20초 안에 저절로 회복, 데이터 손실 없음, 11/11 E2E 재현) | [workspace.md](workspace.md), [ADR-002](../adr/002-collaborative-editing.md) '남은 결정' 2 |
| 숨김 케이스의 오류 줄 번호로 숨김 입력 복원(JUDGE-14) | 오류 종류와 학생 코드 기준 줄 번호를 보여 주므로, 줄 번호가 달라지는 제출을 여러 번 내면 숨김 입력을 복원할 수 있음(11/11 침해 테스트에서 제출 5번으로 복원 확인) | [execution.md](execution.md) |
| 비밀번호 뿌리기와 길이만 보는 비밀번호 규칙(AUTH-07·SEC-09) | 비밀번호 하나를 여러 계정에 시도하는 '뿌리기'가 막히지 않고, 비밀번호 규칙은 길이만 봄(11/11 침해 테스트) | [identity.md](identity.md) |
| 수업 자료 PDF 는 크기와 첫 5바이트만 검사(SEC-11·LIVE-03) | 20MB 이하와 첫 5바이트 `%PDF-` 만 보고 PDF 를 해석하지 않으므로 깨진·암호 걸린 PDF 도 201(11/29 결정). 검사를 강화할지는 정해야 함 | [lesson.md](lesson.md) |
| 채택된 답변을 숨긴 뒤 다른 답변 채택 409(BOARD-03) | 채택된 답변을 숨긴 뒤 다른 답변을 채택하려 하면 409(11/11 시험) | [community.md](community.md) |
| 교사 조치로 세션이 풀렸을 때의 안내(AUTH-04·ADM-05) | 교사 조치로 세션이 풀렸는데도 '오래 사용하지 않아' 안내가 나옴(11/11 시험) | [identity.md](identity.md) |
| 원격으로 연 과제를 공개 전으로 되돌린 뒤 잠금 풀기 409(LIVE-04) | 원격으로 연 과제를 공개 전으로 되돌린 뒤 잠금을 풀려 하면 409(11/11 시험) | [lesson.md](lesson.md) |
| 활동 신호가 클라이언트 보고에만 의존(DASH-03·06·08) | 활동 신호가 클라이언트가 보고하는 값에만 기대고 있음(11/11 침해 테스트) | [dashboard.md](dashboard.md) |
| requirements '확인이 필요한 사항' | 지원 언어 확정(Python·Kotlin·Java 가정), AI 월 비용 상한, 시연 방식(가상 데이터만인지 시범 운영인지), 학교 단위 업무 대행 방식, 비기능 수치·세션 비활동 만료 확정이 체크되지 않음 | [requirements.md](../requirements.md) |
