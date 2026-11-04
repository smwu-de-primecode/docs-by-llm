# API 설계 결정 대기

2026-11-02 작성 · API 설계를 하면서 명세서만으로 정할 수 없어 제안값으로 둔 것 중, 사용자가 정해야 하는 항목입니다. 영역 문서에는 제안대로 적혀 있고, 다른 저장소·문서를 바꿔야 하는 곳은 문서 안에 **결정 대기** 또는 **확인 대기**로 표시했습니다. 정하면 이 표에서 지우고 해당 영역 문서와 표시를 함께 고칩니다.

시간 제한, 빈도 한도, 크기 상한 같은 수치는 각 문서에 '제안값'으로 적었고, 구현·부하 테스트 때 정합니다. 여기에는 싣지 않습니다.

## 다른 저장소·문서를 바꿔야 하는 것

스키마 변경은 적용된 V 파일을 고치지 않고 다음 번호의 새 파일로 더합니다(11/11 결정 - 로컬 개발 DB를 다시 만들지 않으려고). 해당 기능을 구현하기 전에 db-artifacts를 먼저 커밋해야 합니다. 11/11에 '활동 응답을 과제별로 나눔'·'채점 오류 줄·메시지'를 제안대로 V2로 넣어 이 표에서 지웠습니다.

| 항목 | 제안 | 바꿀 곳 | 문서 | 필요한 주 |
| --- | --- | --- | --- | --- |
| iPadOS 18에서 Python 브라우저 실행 | 11/12 iPad 시뮬레이터 확인: iOS 18.2 Safari는 Pyodide 314.0.7이 준비 중 실패(`RuntimeError: Out of bounds memory access`·`call_indirect to a null table entry`), iOS 27.0은 정상. 실기기 확인 뒤 (가) 지원 iPadOS를 26 이상으로 (나) 브라우저 준비가 실패하면 Python도 서버 실행으로 돌림(조사 추적은 안 됨) (다) iOS 18에서 도는 이전 Pyodide로 고정(서버 엔진과 Python 버전이 달라짐) 중 정함 | web `src/run`·`src/debugger`, ADR-003, requirements.md NFR-07 | [learning.md](learning.md), [../adr/003-browser-debugger.md](../adr/003-browser-debugger.md) | 2주 |
| 일괄 생성 정리본 보관 | SeaweedFS 버킷 수명 규칙 1일. 없으면 `BULK_JOB_EXPIRED`가 나지 않음 | infra | [identity.md](identity.md) | 1주 |
| 학생 보기 설정 저장 위치 | 4주에는 web localStorage(기기별), 계정 저장은 확장 지점 | design-system.md, plan.md 디자인 가정 | [identity.md](identity.md) | 1주 |
| 차단된 붙여넣기 수(DASH-04) | `activity_event_summary.blocked_paste_count` 추가 | db-artifacts | [dashboard.md](dashboard.md) | 3주 |
| 선정 코드의 원 분반 | `curation.section_id` 추가 | db-artifacts | [community.md](community.md) | 3주 |
| 익명 글을 교사에게 보이는 방식(BOARD-02) | 교사에게도 익명으로 보이고, '작성자 확인'(POST)을 누를 때만 실명을 보이며 확인마다 감사. 명세 문구('교사에게 실명으로 보이며')와 `question.is_anonymous` 주석을 함께 고침 | requirements.md, db-artifacts | [community.md](community.md) | 3주 |
| 뱃지 표시 위치(BOARD-09) | 실명 표시 옆에만 붙이고 별명·익명 표시에는 붙이지 않음(작성자 추정 방지). 명세 문구('별명 옆') 고침 | requirements.md | [community.md](community.md) | 4주 조건부 |
| 전체 공개 선정 시연 | 시연 데이터 시드에 `PUBLIC_CODE_SHARING` 동의 행 추가. 대안은 4주에 전체 공개 선정을 막음 | plan.md 11/28 | [community.md](community.md) | 3주 |
| AI 대화를 과제에 묶음 | `ai_conversation.assignment_id` 추가 | db-artifacts | [ai.md](ai.md) | 4주 조건부 |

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
| 1주 공개 조건 | 1주에는 모범 답안 검증 없이 공개, 2주에 검증 조건을 켬. 제안대로 구현(11/6), 결정 대기 | [problems.md](problems.md) |
| 공개 전 문제의 새 버전 초안 | 설계 문장('이미 초안이 있으면 그 초안 200')대로면 1번 초안을 200으로 돌려줌. 구현(11/7)은 공개 버전을 먼저 찾아 409 `PROBLEM_NOT_PUBLISHED`라 설계와 다름. 어느 쪽으로 할지 결정 대기(정하면 문서나 구현을 고침) | [problems.md](problems.md) |
| **2주** | | |
| 마감 뒤 제출 | 받고 `isLate = true`로 표시. 거부로 정하면 409 `ASSIGNMENT_CLOSED` 추가 | [execution.md](execution.md), [learning.md](learning.md) |
| 시도 판정 | 직전 시도와 코드가 다를 때만 셈. 실행과 제출을 따로 비교하면 같은 코드로 실행 뒤 제출이 2회가 됨(AI 힌트 단계에 영향) | [execution.md](execution.md), [ai.md](ai.md) |
| 숨김 케이스의 오류 정보 | 학생에게 상태만 보이고 오류 이름·줄·시간·메모리는 숨김 | [execution.md](execution.md) |
| 출력 초과 | 새 상태 없이 `RUNTIME_ERROR` + `errorType = OutputLimitExceeded` | [execution.md](execution.md) |
| Python 함수형 문제의 브라우저 실행 | (가) solve-view가 래퍼를 줌 (나) web이 언어별 래퍼를 가짐. 11/11 실행(`runner.py`)·11/12 조사 추적(`tracer.py`) 모두 (나)로 구현, 확인 대기 | [learning.md](learning.md) |
| MAKE 활동의 시작 코드 | 빈 코드. 한 버전에 MODIFY와 MAKE가 함께 있으면 코드 문서가 하나라 템플릿으로 시작 | [learning.md](learning.md) |
| 예측 정답 비교 | 앞뒤 공백만 지우고 비교, 맞았는지는 바로 보여 주고 정답 원문은 보내지 않음 | [learning.md](learning.md) |
| 기록이 있는 과제 치우기 | 해제 불가(409). 숨김이 필요하면 `assignment.archived_at` 추가(db-artifacts) | [learning.md](learning.md) |
| 심화·보충 조건이 겹칠 때 | 둘 다 열릴 수 있게 둠(저장 때 막지 않음) | [learning.md](learning.md) |
| 풀이 화면 PRIMM 단계 표시의 '끝냄'(PRIMM-01) | 탭 위치 표시: 지금 고른 활동보다 앞 활동의 단계를 모두 '끝냄'으로, 예측 전 잠긴 실행·조사도 잠김 표시 없이(web `SolvePage`가 `PrimmStepper`에 `done`만 넘기고 `locked`는 안 넘김 - 디자인 시스템에서 옮긴 부품의 기본값도 '지금 단계 앞은 모두 끝냄'). 대안은 응답 기준: 끝낸 것을 알 수 있는 단계(응답이 있는 예측·조사)만 '끝냄', 예측 전 실행·조사는 `locked`. 디자인 시스템 Artifact의 '끝냄' 의미를 확인해 정함. 지금 구현대로 둠(11/15 코드 검토), 결정 대기 | [learning.md](learning.md), [../design-system.md](../design-system.md) |
| **3주** | | |
| 차시 시작 때 화면 | 코딩 모드, 잠금 해제 | [lesson.md](lesson.md) |
| 조교의 차시 시작·종료 | 허용. 학생 세션 일괄 해제는 담당 교사만 | [lesson.md](lesson.md) |
| 공개 전 과제를 원격으로 열기 | 409 `ASSIGNMENT_NOT_OPEN`(대안: 원격 열기를 공개로 간주) | [lesson.md](lesson.md), [learning.md](learning.md) |
| 수업에서 보여 준 자료 삭제 | 409 `MATERIAL_IN_USE`(대안: `material.deleted_at` 추가) | [lesson.md](lesson.md) |
| PDF 검사 | PDFBox로 쪽수·암호 확인(대안: 매직 바이트와 크기만, 서버 공격면 감소) | [lesson.md](lesson.md) |
| 언어를 바꾸면 | 코드가 새 언어 템플릿으로 바뀜(버전당 문서 하나). 확인 대화상자를 띄움 | [workspace.md](workspace.md) |
| 편집 잠금 중 실행·제출 | server는 막지 않고 web이 버튼만 끔 | [workspace.md](workspace.md) |
| 확인 필요 신호의 범위 | 진행 중 차시 안에서만 만듦(수업 밖 제출은 세지 않음) | [dashboard.md](dashboard.md) |
| 무반응(INACTIVE) 판정 | 키 입력·붙여넣기·단계 변경·실행·제출만 반응으로 봄. 자료 모드에서는 판정하지 않음 | [dashboard.md](dashboard.md) |
| 화면 이탈 신호(DASH-08) | 집계만 보이고 신호는 만들지 않음 | [dashboard.md](dashboard.md) |
| 선정 코드 공개 | 같은 문제의 제출 게시판이 닫힌 학생에게 우수 코드 원문을 주지 않음 | [community.md](community.md) |
| 제출 게시판 항목 | 학생마다 가장 최근 통과 제출 1건, 별명으로, 시각·순위 없이 | [community.md](community.md) |
| 채택 | 질문 작성자만, 질문당 1개, 바꿀 수 없음 | [community.md](community.md) |
| 공감·신고 응답 | 돌려줄 자원이 없어 201 대신 204 | [community.md](community.md) |
| **4주 조건부** | | |
| AI 규칙이 없을 때 | 개념 힌트까지만 | [ai.md](ai.md) |
| 학생에게 힌트 단계 표시 | 숨기고 고정 안내 문구만 보임 | [ai.md](ai.md) |
| 응답 검사에 걸린 LLM 원문 | 저장하지 않음 | [ai.md](ai.md) |
