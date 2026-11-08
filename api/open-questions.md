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
| 전체 공개 선정 시연 | 시연 데이터 시드에 `PUBLIC_CODE_SHARING` 동의 행 추가. 대안은 4주에 전체 공개 선정을 막음 | plan.md 11/28 | [community.md](community.md) | 3주 |

## 동작 정책

제안대로 구현한 항목은 지우지 않고 '제안대로 구현(날짜), 결정 대기'로 표시합니다. 다르게 정하면 구현도 함께 고칩니다.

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
