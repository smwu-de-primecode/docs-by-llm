# 진행 표

요구사항 ID별 진행 상태입니다. 관제 세션이 하루 끝에 갱신하고, 주간 게이트에서 이 표로 판정합니다. 주차는 [4주 구현 계획](plan.md), 내용과 수용 기준은 [요구사항 명세서](requirements.md)를 봅니다.

상태: 대기 · 진행 · 리뷰 · 완료 · 미룸

| ID | 내용 | 우선순위 | 주차 | 상태 | 브랜치·커밋 | 비고 |
| --- | --- | --- | --- | --- | --- | --- |
| AUTH-01 | 로그인 ID와 비밀번호로 로그인하고, 세션은 HttpOnly… | 필수 | 1주차 | 리뷰 | server 57c87c5·fdcf54e·052e9c1·5117a3d, web 3204c15 | 세션 쿠키 HttpOnly·Secure·SameSite=Lax 테스트. 웹은 계정 정보를 React 상태에만 두고 브라우저 저장소 미사용. 없는 ID와 있는 ID의 실패 응답 시간을 맞춤(11/2 결정): 가짜 해시 비교, 로그인 기록은 응답 뒤 전용 스레드가 저장, 코드 로그인도 Redis 확인 한 번. 로컬 측정 차이 비밀번호 3.3ms → 측정 오차 수준, 코드 2.7ms → 0.2ms |
| AUTH-02 | 한 계정에 활성 세션이 둘 이상 생기면 경고합니다 | 필수 | 1주차 | 리뷰 | server a072573·e14027f·569898a·22b5cc7·45bf6be·0d27151·c50f5c0, web 46cbad6, docs-by-llm a41062f·4bb679c | 세션 ID 집합과 `otherSessionCount`, `login_history` `SUCCESS_CONCURRENT`, 학생·교사 화면 경고 띠. 세션 해제(`release-session`) 뒤 두 브라우저 모두 401·재로그인 테스트, 세션 ID 집합 만료를 인증된 요청마다 갱신(오래 이어 쓴 세션도 해제), 로그아웃·해제와 겹친 요청의 ERROR·500 제거, 로그인 마무리에서 그사이 잠금·탈퇴로 거부된 세션 ID를 집합에서 제거(남으면 다음 로그인에 거짓 경고). 11/8 게이트 시연에서 다른 브라우저의 두 번째 로그인 경고 확인, 계획의 시연 장면 4와 위험 표를 경고 방식으로 정정 |
| AUTH-03 | 같은 브라우저에서 다른 계정으로 로그인하면 기존 계정은 로그… | 필수 | 1주차 | 리뷰 | server 57c87c5·75e4b45 | 로그인 때 기존 세션 무효화 후 새 세션. 같은 브라우저 다른 계정 로그인 뒤 이전 세션 401 테스트 |
| AUTH-04 | 비활동 세션은 자동으로 만료되고, 교사는 차시를 끝낼 때 분… | 필수 | 3주차 | 진행 | server 25323f6 | 비활동 만료 60분(2절 확정 전 제안값). 차시 종료 때 일괄 해제는 3주차 |
| AUTH-05 | 수업에 참여하는 동안에는 같은 브라우저에서 탭을 여러 개 열… | 필수 | 3주차 | 대기 |  |  |
| AUTH-06 | 교사가 발급한 임시 비밀번호로 로그인하면 비밀번호 변경을 강… | 필수 | 1주차 | 리뷰 | server 5357266·c80dca3, web fcfe16c·09fa1fd, server 990719f | 변경 전 csrf·me·password·logout 외 `/api/**`는 403 `PASSWORD_CHANGE_REQUIRED`, 웹은 `/password` 외 경로 차단. 교사·관리자의 임시 비밀번호 재발급 `reset-password`(11/5), 교사·관리자 계정의 재발급 안내는 플랫폼 관리자로. 비밀번호 변경이 계정 행 잠금 뒤 상태·해시를 다시 봐 동시에 끝난 임시 비밀번호 발급·잠금·탈퇴를 덮어쓰지 않음(11/7, 11/6 감사) |
| AUTH-07 | 로그인에 5번 연속 실패하면 계정을 10분 동안 잠급니다 | 필수 | 1주차 | 리뷰 | server 96051be·190e960·e80d485, web 245150a·4e8ae71 | 로그인 ID 기준 Redis 실패 수, 429 `LOGIN_TEMPORARILY_LOCKED` + `Retry-After`, 같은 클라이언트의 다른 ID는 영향 없음 테스트. 비밀번호 변경 오류도 셈, 변경 성공 시 삭제(11/2 결정). 화면은 풀리는 시각 표시. 비교 전에 Lua 하나로 잠금 확인과 실패 수 예약(11/4 감사: 동시 요청 우회 제거). `unlock`은 실패 잠금만 걸린 계정도 풀고, 명단·관리자 화면에 잠금 풀기 늘 표시 |
| AUTH-08 | 교사가 발급한 일회용 로그인 코드로 로그인합니다 | 필수 | 1주차 | 리뷰 | server 09e472e·8f23d27·c80dca3·91320ff, web c102d09·87f6aac | `POST /api/auth/login-code`(6자리, SHA-256 저장, 10분, 5번 틀리면 무효, 1회 사용), 잠금 중 로그인과 잠금 해제, 코드 입력 화면 `/login/code`. 교사·관리자 발급 `POST /api/users/{userId}/login-code`(발급하는 사람당 1분 30번, 감사 `LOGIN_CODE_ISSUED`), 코드 확인·시도 차감·삭제를 Lua 하나로(11/4 감사: 동시 요청 우회 제거), 명단·관리자 화면에서 코드 크게 보기 |
| ADM-01 | 플랫폼 관리자가 학교를 등록합니다 | 필수 | 1주차 | 리뷰 | server c0c27cc·2a8f060·e76ed43, web fe17d47·9e7d620, server 78e91d0 | `POST·GET /api/schools`(SCHOOL_MANAGE@전체, 학교 코드 중복 409, 이름 찾기·쪽 넘김), 관리자 화면 `/admin` 학교 목록·등록, 등록한 학교에 교사 발급까지 통합 확인. 나이스 학교 검색(선택)은 하지 않음. 줄바꿈 없는 공백(NBSP 등)만 있는 학교 이름 400(11/7, 11/6 감사 후속) |
| ADM-02 | 플랫폼 관리자가 교사 계정을 개별 또는 일괄로 발급합니다 | 필수 | 1주차 | 리뷰 | server c0c947b·7f8e65d, web 27c18f2·2dadc08·180aafc, server f68b164 | 한 번에 1~50명 발급(전부 또는 전무, 임시 비밀번호는 응답에 한 번·`no-store`, 계정마다 `ACCOUNT_CREATED` 감사), 첫 로그인 변경 강제 테스트, 학교의 교사 목록. 안내문 내려받기는 SEC-11 이스케이프가 필요해 결과 창 표시로 대신. NBSP만 있거나 NBSP 뒤 수식 글자로 시작하는 실명 400(11/7) |
| ADM-03 | 계정 일괄 생성 | 필수 | 1주차 | 리뷰 | server eaee9f0·f9552a8·91d14b0·4ecb85e·a17218a·f549e6b·e23fdc0·2a17530·61f4297·982cce4·e32407c·70c261c·bf4ed2f·f608438·c017934·aa0f864, web a739dc4·220b09a·b0a6577·80bd76a·2be227c·7163783·2afdb32·25fd617·a020bb3·bb41365·ec3510e·b96c12f·73eff90, docs-by-llm f6a4dc2·b47a9f1·67cdd03·645742b, web 09e1145·1a1dc74·198bf68·b991b8f·e65423c, server a906bda·deeed6f·ef45d4d, web 898d906·b737028 | 업로드 `POST /api/schools/{schoolId}/bulk-jobs`(CSV·xlsx, 512KB·300행·`bulk-upload` 1분 10번 - 제안값, UTF-8·CP949, 행 검사·미리보기, 정리본 CSV는 SeaweedFS), 기록·상세·취소·반영·안내문 다시 만들기(볼 수 없는 작업 404), 요청자 기준 멱등 키, 반영은 PREVIEW→RUNNING 조건부 갱신 + 학교 advisory lock, 로그인 ID = 입학년도 4자리 + 무작위 5자리(jqwik), 300행 반영 7.7~7.9초(로컬). 감사 `BULK_ACCOUNTS_CREATED`·`PASSWORD_RESET`·`IDENTITY_VIEWED`(CREDENTIAL_SHEET). 웹 명단 올리기 → 미리보기(오류 행 먼저) → 안내문 인쇄(A4 두 열, 떠나기 경고), 기록·상세·다시 만들기. 11/7 검토: xlsx zip bomb 방어(압축 해제 2MB·항목 100개, SAX), 칸 100자, 만드는 중·로그아웃 떠나기 경고. 같은 학적·다른 이름 ERROR는 결정 대기(제안대로 구현). 안내문에 학교 이름 없음(교사가 받을 API 없음). 정리본 CSV(실명)는 `RealNames`를 거치지 않고 SeaweedFS에서 읽고(`BulkJobFiles`), 버킷 수명 규칙(제안 1일)이 없어 버린 미리보기 파일이 남음 - 결정 대기(11/8 점검). 11/9: 업로드 컨트롤러·안내문 응답 주석 정정, 미리보기·안내문에 수강 배정 대상(이 분반·다른 분반·배정 안 함) |
| ADM-04 | 학년도 전환 | 권장 | 다음 단계 | 미룸 |  |  |
| ADM-05 | 계정 상태 관리 | 필수 | 1주차 | 리뷰 | server c80dca3·d008249·727e976·45f5595·136b3ef, web 87f6aac·ab038a5·9da46a5·6d00c61, server 5ddd5ef·910d7dc, web 1d90a18, server 803005c | 계정 조치 6개 `POST /api/users/{userId}/reset-password·login-code·release-session·lock·unlock·withdraw`(탈퇴는 플랫폼 관리자만, 대상 행 잠금, 조치마다 감사 1행), 범위 밖 계정 404·403 테스트(12가지 × 6조치), 학생 계정 검색과 교사 학생 명단 화면. 교사 학생 명단은 11/6 분반 명단 API로 바꿈. 11/5 감사: 로그인 마무리가 동시에 끝난 잠금·탈퇴·임시 비밀번호 발급을 덮어쓰던 갱신 유실을 계정 행 잠금으로 막음, 조치 가능·볼 수 있는 계정 판정을 `Accounts` 한 곳으로. 탈퇴 정책·같은 학교 교사의 학생 검색은 결정 대기(제안대로 구현). DB 상태만 잠금·탈퇴로 바뀐 계정의 남은 세션이 요청마다 401인지 테스트(11/7) |
| ADM-06 | 과목 개설 | 필수 | 1주차 | 리뷰 | server a78946c, web 98f9b92·d2b3779·250601b, server b0be4e2, web 5b98c2f | `POST·GET /api/schools/{schoolId}/subjects`(SUBJECT_OPEN@학교, 이름 중복 409, 학년도별 과목과 분반), 교사 과목·분반 개설 화면 `/t/subjects`(올해·내년), 관리자 대행 개설 `teacherId`(결정 대기, 제안대로 구현). NBSP만 있는 과목 이름 400, 관리자 과목·분반 Skeleton 모양(11/7, 11/6 감사) |
| ADM-07 | 분반 개설 | 필수 | 1주차 | 리뷰 | server dce36b9, web ae90f5e·aaeb510·15622d5, server b0be4e2, web aaf9101 | 분반 개설, `GET /api/me/sections`, 분반 하나(학생 응답에 교사 실명·ID 없음 - 결정 대기), 분반 설정 저장(DASH 값은 저장만). 교사 분반 고르기 `/t`, 탐색 막대 분반 머리글, 분반 설정 화면. NBSP만 있는 분반 이름 400, 반복 제출 기준 문구 '번 넘게'(11/7, 11/6 감사) |
| ADM-08 | 교사 배정 | 필수 | 1주차 | 리뷰 | server 7a64687·3f6d83f·201393a·8f780fe, web ef53fe8·250601b, web 6dbca89·2ab9900(메시지에 ID 없음) | 조교 지정·해제, 담당 교사 교체(관리자, 계정 → 과목 → 분반 행 잠금, 교체 뒤 이전 교사 404), 배정 대상 계정 행 잠금으로 탈퇴 처리 중 교사 배정 틈 막음(11/5 남은 문제), 교체와 조교 해제 경합에도 담당 교사 1명 유지. 수강 배정 화면의 조교 상자, 관리자 담당 교사 교체. 창의 Tab 가두기가 라디오 묶음을 하나로 세 Shift+Tab으로 창 밖에 나가지 않음, 조교 해제 버튼 접근 이름(11/7, 11/6 감사) |
| ADM-09 | 수강 배정 | 필수 | 1주차 | 리뷰 | server a222037·3f6d83f·e8ab8b7·b1ff522·28abcd8, web 1d90a18·13d2e23·97ca948·fea8978 | 학생 개별 추가·수강 탈퇴, 학년·반 일괄 배정, 같은 과목 분반 이동(다른 분반 학생 추가는 409 + 이동 안내, 이동은 같은 과목만, 이동 학생 진행률은 새 분반에서 0부터 - 모두 결정 대기, 제안대로 구현), 분반 명단 API(실명 감사, 계정 조치 가능 여부). 수강 배정 화면 `.../students/enroll`, 교사 학생 명단을 분반 명단 API로 전환. 수용 기준의 '이동 후 두 분반 대시보드 표시'는 DASH(3주차)로 이월, 지금은 명단 기준 테스트 |
| ADM-10 | 과목 복제 | 권장 | 다음 단계 | 미룸 |  |  |
| ADM-11 | 학기 마감과 보관 | 권장 | 다음 단계 | 미룸 |  |  |
| JUDGE-01 | 교사는 마크다운 지문, 입력 방식 | 필수 | 1주차 | 진행 | server ece89a8·2ffdbcf·94016d0, server 0caab01, server 0d41782·06575a2, web fd22b3e·e3ae99f·7d0868c·77c5fbe·126c0b3·9b981e3·f601819·ef479f3·6083e71·bba153d·f17e82e | 문제 만들기·제목 수정·기본 정보 저장(마크다운 원문, 입력 방식, 함수 시그니처 - 타입은 int·long·bool·string과 1차원 배열(결정 대기), 템플릿, 허용 언어, 시간·메모리 제한)·출제 화면 묶음 API. NBSP만 있는 제목 400(11/7). 11/9: 출제 화면 `/t/problems/:problemId`(기본 정보 양식, 지문 마크다운 미리보기, 함수 시그니처, 허용 언어·템플릿, 저장 실패 띠와 칸 오류 초점)와 새 문제 `/t/problems/new`. 세 언어 채점 래퍼로 함수형 문제 저장 가능, 래퍼가 쓰는 이름(Kotlin 진입점 `main` 포함)과 같은 함수 이름은 400. 수용 기준의 '학생 화면에서 허용 언어별 템플릿으로 열기'는 학생 문제 화면(2주차)으로 이월 |
| JUDGE-02 | 공개 예제와 숨김 테스트케이스를 각각 1개 이상 등록합니다 | 필수 | 1주차 | 진행 | server 2d32c26·050d879, web fd22b3e·9b8f672·002d325·ff940bf·ef479f3·f17e82e | 테스트케이스 통째 저장(공개 예제·숨김, 함수형은 인자 JSON 타입 검사, 입출력형은 LF로, 크기 상한), 1주 공개 조건(공개 예제·숨김 각 1개 이상, 모범 답안 검증 없이 - 결정 대기), 공개 버전 수정 409. 11/9 출제 화면 테스트케이스 양식(공개 예제·숨김 추가·삭제, 통째 저장) |
| JUDGE-03 | 교사가 등록한 모범 답안이 모든 테스트케이스를 통과해야 문제… | 필수 | 2주차 | 리뷰 | server b427693·6bafa3b·5f64cb1·4a3d931·47d0b5d·70f7233, web 10acca3·52263c7·3e7a108·85f8c6f | 11/10 모범 답안 통째 저장(언어마다 하나, 허용 언어에서 뺀 언어의 답안 삭제), 채점 입력 해시로 검증 무효화, 검증 접수(202, 같은 해시 진행 중이면 그 작업, 교사당 10분 10번)·채점 대기열 처리·반영(PASSED만 verified_at, 검증 중 저장은 OUTDATED, 엔진 오류는 ERROR)·요청자 STOMP 알림, 공개 조건 `REFERENCE_SOLUTION_MISSING`·`NOT_VERIFIED`, 새 버전·복제·학교 공개 때 답안을 검증 시각째 복사. web 출제 화면 모범 답안 탭(검증 3초 다시 받기, 테스트별 결과·오류 풀이). 실제 엔진·브라우저로 실패→수정→통과→공개 가능까지 확인 |
| JUDGE-04 | 공개 후 수정하면 새 버전이 만들어지고, 기존 제출은 원래 … | 필수 | 1주차 | 진행 | server 1438e4e·5df9a1f·5b22888·0ee1098, web 64fd5de, docs-by-llm c890603·50dad5a·c8448bf, server 00206f0, web ff940bf·9eb5987·de1ca56·bba153d, server 4a3d931 | `POST /api/problems/{problemId}/versions`: 최신 공개 버전을 다음 번호 초안으로 복사(1주는 기본 정보·테스트케이스), 초안이 있으면 그 초안 200, 문제 행 잠금, 학교 문제는 관리자도 403. 새 버전 공개 뒤 이전 공개 버전 행·케이스 보존 테스트. 공개한 적 없는 문제는 409 `PROBLEM_NOT_PUBLISHED`(결정 대기). 기존 제출을 원래 버전으로 채점하는 것은 2주차. 11/9 출제 화면에서 버전 고르기·새 버전 만들기·공개(남은 공개 조건 항목별) 11/10 새 버전 초안에 모범 답안도 검증 시각째 복사(JUDGE-03). |
| JUDGE-05 | 문제의 소유 범위는 템플릿·학교·교사이며, 템플릿·학교 문제… | 필수 | 1주차 | 진행 | server 87be8f9·bda308d, web dbbc8af·77c5fbe·dce713a·06f30b5·bba153d, server 4a3d931 | 문제 목록(내 문제·학교·템플릿, 제목·태그 검색), 복제, 학교 공개(복사, docs-by-llm 9deb559 결정), 복제본을 고쳐도 원본 불변 테스트. 11/9 교사 문제 목록 `/t/problems`(내 문제·학교·템플릿, 검색, 쪽 넘김)과 복제 뒤 출제 화면 11/10 복제·학교 공개에 모범 답안도 복사. |
| JUDGE-06 | 코드 편집기는 CodeMirror 6으로, 지원 언어 모두에… | 필수 | 2주차 | 진행 | web f480cee·dc93e03·9e302a4·34fc71d·ea5238e·5ad9c4d·ca61b16·07bed81·d39c165 | 11/9 편집기 부품(`src/editor/`, 줄 번호·들여쓰기 4칸·괄호 짝, Python·Java Lezer와 Kotlin clike 문법 강조, 디자인 토큰 테마), 터치 키보드 보조 줄, 오류 상태 `errorId`, Esc 뒤 2초 안 Tab으로 나가기(초점이 있을 때 안내 문구). 개발 화면 `/dev/code-editor`. iPad Safari 입력·붙여넣기는 시뮬레이터 붙여넣기 제한으로 직접 확인 못 함. 학생 풀이 화면에 붙이는 것은 2주차 |
| JUDGE-07 | 실행 | 필수 | 2주차 | 진행 | web c902391, server 2aff50c·cf3f519·6b81ca9·b3cc089, web 85070ef·f2268eb·85f8c6f | Pyodide 314.0.7 같은 출처 `/pyodide/` 제공(S3). 실행 화면은 2주차 11/10 Python 브라우저 실행기(`src/run/`, Pyodide Worker, 표준 입력·함수형 인자·반환값, 5초 넘으면 Worker 종료)와 실행 결과 영역, 출제 화면에서 Python 모범 답안을 공개 예제로 실행(실제 브라우저 확인). server 서버 실행(Kotlin·Java, 202·학생당 1건·STOMP·GET)과 브라우저 실행 기록(code_run 만). 학생 풀이 화면에서 쓰는 것은 PRIMM-03(11/11~) |
| JUDGE-08 | JavaScript·C·C++을 브라우저 | 선택 | 다음 단계 | 미룸 |  |  |
| JUDGE-09 | 채점은 모든 언어를 서버 실행 엔진 | 필수 | 2주차 | 진행 | docs-by-llm 4236c81, judgement e77ad65, infra 3b8a234, server 1dd62fc·69e97aa·b2e7d96·70e97dd·009d9c3·7e07f1b·78949e3·d4de085, server 70f7233·26a76d1·be7d1dd, db-artifacts 297add3, server 10dc0cc·dc4fb10·7e1715c | 엔진 go-judge 결정(ADR-001). 11/9 server 실행 엔진 인터페이스와 go-judge 어댑터(컴파일 1회·캐시 실행·캐시 삭제, 결과 상태 변환, 엔진 주소·토큰은 환경 변수), 가짜 HTTP 엔진 단위 테스트, 실제 엔진 테스트 `engineTest`(기본 test·CI 제외, 통합 확인 13/13). 엔진 토큰 앞뒤 공백 제거·형식 검사, 요청 생성 실패도 엔진 오류. 대기열·채점 흐름은 2주차 11/10 케이스별 채점(`CaseJudge`: 출력 비교 - 함수형은 반환값 JSON 값, 표준 입출력은 줄 끝 공백·마지막 줄바꿈 무시, 엔진 오류 1회 재시도, 모든 케이스 실행)과 제출 채점(`SubmissionGrader`). 실제 엔진으로 세 언어 통과 확인(`CaseJudgeLiveTest`). 서버 내부 이벤트(`SubmissionJudged` 등)는 받는 곳과 함께 11/11 중간 점검 통과 - 실제 엔진으로 Python 제출 접수→채점→조회, 틀린 답 WRONG_ANSWER, Kotlin·Java 표준 입출력 채점(`SubmissionLiveTest`). 최종 판정 이벤트 `SubmissionJudged`(받는 곳: 첫 통과 시각). |
| JUDGE-10 | 4주 동안 Python·Kotlin·Java를 지원합니다 | 필수 | 1주차 | 진행 | judgement 2aff951, db-artifacts 49908d1·e78853a, server be15760·2eaf249, db-artifacts c4f459f·47687fe·e74be9b·5f62301·c51cce7, server 1608a9e·f0a9bbe·0446c4e·0a3cc25·e09c24a·0d41782·06575a2 | go-judge 엔진 이미지에 Python 3.14.2·Java 25.0.5·Kotlin 2.4.21(S1). 언어별 소스 파일·컴파일·실행 명령은 언어 행에(11/2 결정), `GET /api/languages`(`supportedTypes`), 코드 변경 없이 새 언어 행 추가 테스트. 11/9: Python·Java·Kotlin 함수형 채점 래퍼(`harness_template`, R__ 언어 데이터)와 자리 표시 검사, server 채점 래퍼 생성기(입출력형은 학생 코드 그대로). 래퍼 안 이름은 `primecode` 접두어, 래퍼가 쓰는 이름과 Kotlin 진입점 `main`은 학생 함수 이름으로 받지 않음 |
| JUDGE-11 | 실행·채점 요청은 Redis 대기열로 처리하고, 학생에게 "… | 필수 | 2주차 | 대기 | server 170bd31·47d0b5d·6b81ca9·640bebf·e7ca7b7 | 11/10 Redis 대기열 2개(INCR 순서 번호 점수, 실행 먼저, ZADD NX), 디스패처(작업자 2, `EXECUTION_WORKERS`), 학생당 대기 제출 1건(409)·서버 실행 1건(SET NX, 409), 실행 1분 30번·제출 1분 10번, 1초 순번 STOMP `QUEUE_POSITION`(서버 한 대만). 30건 동시 제출 통합 테스트·web QueueStatus는 11/13 |
| JUDGE-12 | 제한 시간을 넘긴 코드는 강제 종료합니다 | 필수 | 2주차 | 리뷰 | judgement a0e610d·90d4d2d, server b2e7d96·d4de085, server dc4fb10 | S1(go-judge): 요청별 CPU 시간·메모리·프로세스·출력 제한으로 무한 루프·포크 폭탄·무한 출력 종료 확인. 11/9 어댑터 실행 상한(CPU 3초·256MiB)과 시간·메모리·출력 초과 결과 변환 표 테스트. 문제 저장 범위(100~10,000ms·16~512MiB)가 실행 상한보다 커서 말없이 잘림 - 사용자 결정 필요. 문제별 시간 배율은 2주차 11/11 실제 엔진 제출 흐름에서 무한 루프 TIME_LIMIT_EXCEEDED·512MiB MEMORY_LIMIT_EXCEEDED·무한 출력 RUNTIME_ERROR(OutputLimitExceeded)·포크 폭탄이 케이스 2개 15초 안에 끝나고 다음 학생 제출이 통과. 저장 제한값과 실행 상한의 차이는 결정 대기 그대로. |
| JUDGE-13 | 오류 메시지 옆에 한국어 이름과 해결 힌트를 보여 줍니다 | 필수 | 2주차 | 리뷰 | server 70f7233·be7d1dd, web 43c30af·f2268eb·3e7a108, db-artifacts 297add3, server 10dc0cc, web f13a7fb | 11/10 web 언어별 사전(`src/run/errorDictionary.ts`: Python 예외 9종 이름, Kotlin `Unresolved reference`·`type mismatch`·`Expecting )`, Java `cannot find symbol`·`incompatible types`·`';' expected`·괄호 문구 패턴, 사전에 없으면 원문만)과 오류 풀이 카드. server 원래 오류 이름·학생 코드 줄(`ErrorDetails`, 세 언어 실제 엔진 확인). 제출 케이스의 `errorLine`·`errorMessage` 저장은 DB 결정 대기 11/11 제출 케이스의 오류 줄·원문 저장(V2 컬럼, 학생에게는 공개 예제 것만), 서버 실행 결과도 같은 오류 풀이 카드로. |
| JUDGE-14 | 채점 결과는 테스트케이스별 통과 여부를 보여 주고, 실제 출… | 필수 | 2주차 | 리뷰 | server b427693·70f7233·640bebf·26a76d1, web 57e9469, server 10dc0cc·dc4fb10 | 11/10 제출 상세의 케이스별 결과(seq 순, 학생에게 숨김 케이스는 testCaseId·kind·seq·status만 - 숨김 입력을 실은 출력이 응답에 없는 테스트), web TestResult 컴포넌트. 학생 결과 화면은 PRIMM-07(11/13) 11/11 실제 엔진으로 숨김 입력을 예외 문구에 실은 제출이 학생 응답에 없음(교사 응답에는 있음). 학생 결과 화면은 PRIMM-07(11/13). |
| JUDGE-15 | 같은 제출의 중복 클릭과 실행 엔진 결과의 중복 수신은 한 … | 필수 | 2주차 | 리뷰 | server 6b81ca9·640bebf·26a76d1 | 11/10 같은 멱등 키는 동시에 보내도 제출 1건(먼저 조회 → 저장 실패면 다시 조회, 200), 같은 제출을 두 번 꺼내도 엔진 한 번·결과 한 번(QUEUED→JUDGING·JUDGING→최종 낙관적 락, PENDING 행만 채움), 서버 실행 결과는 executor_ref 고유로 code_run 한 행 |
| PRIMM-01 | 문제 버전 아래에 예측·실행·조사·수정·제작 활동을 순서대로… | 필수 | 2주차 | 진행 | server d1abf74·607e190·b3977ee·4ada36e, web 041d2dd·a485232·fdf127d·ccefe98, docs-by-llm 5a64300 |  11/11 활동 통째 저장(목록 순서가 학생 화면 순서, 단계별 content 검사, 공개 조건 ACTIVITY_INVALID, 새 버전·복제 때 복사), 출제 화면 PRIMM 활동 탭, 학생 풀이 화면이 같은 순서로 활동 탭과 PRIMM 단계 표시. |
| PRIMM-02 | 예측 | 필수 | 2주차 | 진행 | db-artifacts 297add3, server 97a517c, web fdf127d·ccefe98·d3ddf7d |  11/11 예측 퀴즈 여러 답안 칸(출제 화면), 학생 응답은 과제별 시도 번호·정답 여부(정답 원문 없음, V2 assignment_id), 예측을 낸 뒤 템플릿 코드를 질문 입력으로 실행해 PredictCompare로 나란히(실제 브라우저 확인), 예측 전 실행 잠금(web). 조사 단계에서 이유 찾기는 PRIMM-04·05. 11/12 결정: 예측 전에는 조사 활동 따라가기도 잠김(web) |
| PRIMM-03 | 실행 | 필수 | 2주차 | 진행 | server 4ada36e·97a517c, web f13a7fb·ccefe98 |  11/11 학생 실행 활동 - 템플릿 코드를 읽기 전용으로, 첫 공개 예제 입력을 바꿔 실행(Python 브라우저·Kotlin·Java 서버 실행 1초 다시 받기), 실행 결과 영역(실제 브라우저 확인). |
| PRIMM-04 | 조사 | 필수 | 2주차 | 진행 | web 6f76ee4·247bb61, docs-by-llm a274bc4, web 97fe235·1429649·d8a8f98·55708fa | 스파이크 S3 통과: Pyodide Worker + `sys.monitoring` 추적, CPython과 19개 예제 일치, 단계 1만·시간 5초 상한(`web/docs/spike-s3.md`). 11/12 학생 풀이 화면 조사 활동 디버거: 템플릿을 한 번 끝까지 추적해 재생, 중단점(줄 번호 왼쪽 칸·F9), 다음 줄·다음 중단점까지·이전 단계·처음부터, 함수 안·전역 변수와 바뀐 값, 그 단계까지의 출력, 단계 상한·시간 초과 안내, 실행 기록 TRACE. 함수형은 추적기가 함수를 직접 불러 그 안까지(비교 예제 20개 일치). 실제 Chromium에서 학생 풀이 화면으로 확인(표준 입출력·함수형, 중단점 F9·다음 중단점까지, 실행 기록 TRACE). iPad 시뮬레이터 Safari는 iOS 27.0에서 동작(첫 준비 1,580 ms), iOS 18.2에서는 Pyodide 준비 실패(결정 대기). 조사 지점 질문은 PRIMM-05(11/13) |
| PRIMM-05 | 조사 지점 | 필수 | 2주차 | 진행 | web 27f5fbe, docs-by-llm a274bc4, server d1abf74·607e190·97a517c, web 041d2dd | S3에서 조사 지점(줄·회차) 찾기 확인. 편집·질문 화면은 2주차 결정 기록 ADR-003. 11/11 조사 지점 편집(줄·몇 번째 실행·설명·볼 변수·확인 질문, 템플릿 줄 번호 보기)과 저장 검사(줄 ≤ 템플릿 줄 수, live_trace 언어, 함수형 입력 필수). 학생 쪽 도달 시 질문은 11/13. |
| PRIMM-06 | Kotlin·Java·C·C++의 조사 단계는 서버에서 미리… | 제외 | 다음 단계 | 미룸 |  |  |
| PRIMM-07 | 수정·제작 | 필수 | 2주차 | 대기 | server 97a517c |  11/11 solve-view codeStart(MODIFY 있으면 템플릿, MAKE 만 있으면 빈 코드). 수정·제작 화면은 11/13. |
| PRIMM-08 | 과제 배정과 진도 | 필수 | 2주차 | 리뷰 | server 97a517c·7e1715c, server 0d3eee2·5c986fd·be291db, web ca8c8c2·238e0bf·fe30040·ffc0900·2dbc2de | 11/11 학생 과제 열기(처음 연 시각, 멱등)와 첫 ACCEPTED 판정의 통과 시각. 11/12 분반 과제 목록(연 학생·통과 학생 수)·배정·기간 변경·순서 저장·해제 API(같은 분반 같은 버전 409, 공개일 < 마감일, 공개 전 초안 409, 학생 기록 있으면 해제 409, 담당 교사만, 동시 배정 한 번)와 교사 분반 과제 화면. 수용 기준 '같은 문제를 두 분반에 다른 기간으로 배정'은 `AssignmentApiTest`, 로컬 server API 흐름, 실제 브라우저의 교사 과제 화면으로 확인. 학생 홈 목록은 11/14 |
| PRIMM-09 | 학생이 지금 어느 PRIMM 단계에 있는지 서버에 기록해 대… | 필수 | 2주차 | 대기 |  |  |
| PRIMM-10 | 맞춤 진로 | 권장 | 4주차(조건부) | 대기 |  |  |
| LIVE-01 | 교사가 차시를 시작·종료합니다 | 필수 | 3주차 | 대기 |  |  |
| LIVE-02 | 교사가 화면 모드 | 필수 | 3주차 | 대기 |  |  |
| LIVE-03 | 교사가 PDF 수업 자료를 올리고, 잠금 모드에서는 교사가 … | 필수 | 3주차 | 대기 |  |  |
| LIVE-04 | 교사가 특정 과제를 학생 화면에 원격으로 엽니다 | 필수 | 3주차 | 대기 |  |  |
| LIVE-05 | 교사가 학생 코드를 열어 편집을 잠근 뒤 고치면, 변경이 학… | 필수 | 3주차 | 진행 | collab 45f2ab7·5b50126, docs-by-llm 1a39c9d | 스파이크 S2 통과: Hocuspocus 4.7.1, 잠금 중 조작한 클라이언트 변경 5경로 거부, 연결을 끊지 않고 `readOnly` 전환(`collab/docs/spike-s2.md`). 실제 server 연동은 3주차 결정 기록 ADR-002. |
| LIVE-06 | 교사와 학생의 커서 위치를 양방향으로 동기화합니다 | 필수 | 3주차 | 진행 | collab 43c92d6, docs-by-llm 1a39c9d | S2: 커서 p95 2.3ms, 30쌍 부하 p95 31.9ms 결정 기록 ADR-002. |
| LIVE-07 | 실행 취소를 사용자별로 나눠, 학생이 교사의 수정을 되돌리지… | 권장 | 3주차 | 대기 |  |  |
| LIVE-08 | 제출 코드 중 교사가 입력한 비율을 기록합니다 | 권장 | 다음 단계 | 미룸 |  |  |
| DASH-01 | 분반 학생별로 접속 여부, 현재 PRIMM 단계, 마지막 반… | 필수 | 3주차 | 대기 |  |  |
| DASH-02 | 학생별·과제별 제출 기록과 코드, 채점 결과를 봅니다 | 필수 | 3주차 | 대기 |  |  |
| DASH-03 | 한 번에 많은 글자가 입력되면 확인 필요 신호를 띄웁니다 | 필수 | 3주차 | 진행 | server dce36b9, web 15622d5·c6e2719 | 분반 설정에 기준값 저장과 설정 화면(11/6). 신호 판정은 3주차 |
| DASH-04 | 분반 설정으로 붙여넣기를 막을 수 있습니다 | 권장 | 3주차 | 진행 | server dce36b9, web 15622d5·0656af9 | 분반 설정 `blockPaste` 저장과 설정 화면 바로 저장(11/6). 편집기 적용은 3주차 |
| DASH-05 | 짧은 시간에 반복해서 제출하면 확인 필요 신호를 띄웁니다 | 필수 | 3주차 | 진행 | server dce36b9, web 15622d5·c6e2719, web aaf9101 | 분반 설정에 기준값 저장과 설정 화면(11/6). 신호 판정은 3주차. 기준 칸 옆 조건 '번 넘게'(설정 횟수 초과, 11/7) |
| DASH-06 | 일정 시간 반응이 없는 학생을 표시합니다 | 필수 | 3주차 | 진행 | server dce36b9, web 15622d5·c6e2719 | 분반 설정에 기준값 저장과 설정 화면(11/6). 신호 판정은 3주차 |
| DASH-07 | 표절 의심 | 권장 | 다음 단계 | 미룸 |  |  |
| DASH-08 | 화면 이탈 | 권장 | 3주차 | 대기 |  |  |
| DASH-09 | 모든 신호는 '부정행위'가 아닌 '확인 필요'로 표시하고, … | 필수 | 3주차 | 대기 |  |  |
| DASH-10 | 학습에 잘 따라오지 못하는 학생을 AI로 코드 경향을 분석해… | 선택 | 다음 단계 | 미룸 |  |  |
| AI-01 | 학생은 문제 화면에서 AI에게 질문하고 힌트를 받는 대화를 … | 권장 | 4주차(조건부) | 대기 |  |  |
| AI-02 | 세이프가드 | 권장 | 4주차(조건부) | 대기 |  |  |
| AI-03 | 교사가 자연어로 힌트 공개 조건을 정하면 | 권장 | 4주차(조건부) | 대기 |  |  |
| AI-04 | 교사는 학생의 AI 대화 기록을 모두 열람할 수 있습니다 | 권장 | 4주차(조건부) | 대기 |  |  |
| AI-05 | 학생별 요청 횟수와 요청 크기를 제한합니다 | 권장 | 4주차(조건부) | 대기 |  |  |
| AI-06 | AI 응답은 정제한 마크다운으로만 표시하고, 응답 속 코드를… | 권장 | 4주차(조건부) | 대기 |  |  |
| BOARD-01 | 질문은 분반 하나에 속하고 여러 문제와 연결할 수 있으며, … | 필수 | 3주차 | 대기 |  |  |
| BOARD-02 | 작성자는 실명과 익명 중 하나를 고릅니다 | 필수 | 3주차 | 대기 |  |  |
| BOARD-03 | 질문에 공감 | 필수 | 3주차 | 대기 |  |  |
| BOARD-04 | 제출 게시판의 공개 기준을 과제별로 정합니다 | 필수 | 3주차 | 대기 |  |  |
| BOARD-05 | 교사가 우수 코드와 잦은 오답을 선정합니다 | 필수 | 3주차 | 대기 |  |  |
| BOARD-06 | 사용자는 게시물 | 필수 | 3주차 | 대기 |  |  |
| BOARD-07 | 커뮤니티 운영 | 필수 | 3주차 | 대기 |  |  |
| BOARD-08 | 플랫폼 관리자가 금칙어 목록을 관리하고, 글을 쓸 때 금칙어… | 권장 | 다음 단계 | 미룸 |  |  |
| BOARD-09 | 뱃지 | 권장 | 4주차(조건부) | 대기 |  |  |
| OPS-01 | 검수 | 권장 | 다음 단계 | 미룸 |  |  |
| OPS-02 | 품질 점검 | 권장 | 다음 단계 | 미룸 |  |  |
| OPS-03 | 언어 런타임을 바꾸기 전에 공개된 문제의 모범 답안을 새 런… | 선택 | 다음 단계 | 미룸 |  |  |
| OPS-04 | 시스템 상태 | 권장 | 다음 단계 | 미룸 |  |  |
| OPS-05 | 지원 언어 목록은 관리 화면 없이 설정과 마이그레이션으로 관… | 필수 | 1주차 | 리뷰 | db-artifacts e78853a·ba4f267, server 75f7873·2eaf249·d60f621 | 언어 목록은 Flyway 반복 마이그레이션 `R__programming_languages.sql`(11/2 결정), 빼기는 행 삭제 대신 `is_enabled = false`. `GET /api/languages`는 캐시 없이 읽어 행 추가·비활성화가 다음 요청부터 반영(테스트) |
| OPS-06 | 뱃지 관리 | 권장 | 다음 단계 | 미룸 |  |  |
| SEC-01 | XSS | 필수 | 1주차 | 진행 | web d7898e6, web 090823b·c3dbd20·6136810·24ac1d9·029550f | `dangerouslySetInnerHTML` 금지 린트. 11/9 마크다운 렌더러 한 곳(`src/markdown/`, marked + DOMPurify 허용 목록, 원문 HTML·이미지는 글자로, 링크는 http·https만, 깊은 중첩 변환 실패는 원문 글자로)과 페이로드 테스트, 지문 미리보기에 사용. API 응답 CSP는 SEC-10(server fa85979). 웹 페이지 CSP, 다른 입력 칸 XSS 페이로드 목록 테스트, ZAP 스캔은 남음 |
| SEC-02 | CSRF | 필수 | 1주차 | 진행 | server 5357266, web 24df757, server 5a38976 | `CookieCsrfTokenRepository` + `X-XSRF-TOKEN` 헤더, 로그인·로그아웃 때 토큰 재발급, 토큰 없는 POST 403 테스트. WebSocket `Origin` 검사는 남음 11/10 STOMP 핸드셰이크 `Origin` 검사(`WEB_ORIGINS`)와 CONNECT `X-XSRF-TOKEN` = 핸드셰이크 때 쿠키 값(`StompApiTest`) |
| SEC-03 | SQL 인젝션 | 필수 | 전 주차, 4주차 검증 | 진행 | server b0cba25·2a8f060·e0dcfa0, server 87be8f9·168b135·ef31701 | 검색어 LIKE 이스케이프(`%`·`_`·`\`)와 JPQL 바인딩, 학교·학생 검색 이스케이프 테스트. Redis Lua는 `KEYS`·`ARGV`로만 값을 받음. 문제 목록 검색 이스케이프. CI에 문자열 결합 SQL을 잡는 semgrep 규칙(`.semgrep/`, `src/main`, Lua 스크립트·JdbcClient·format 결합 포함, SQL을 변수에 담아 넘기는 경우는 못 잡음). 퍼징은 4주차 |
| SEC-04 | 스레드 안전성 | 필수 | 전 주차, 4주차 검증 | 진행 | server 62d25b2·8f23d27·e80d485·67262b6·91320ff·7e96596, server 7a64687·21086cd·5ddd5ef·8f780fe, server 982cce4·1438e4e·990719f | 로그인 실패 수 예약과 일회용 코드 확인·차감을 Lua 하나로(동시 틀린 로그인 20개 → 401 5개·429 15개 정확 검사), 같은 코드 동시 로그인은 한 번만 성공, 계정 조치 대상 행 잠금(동시 탈퇴 10개 → 1개만 처리), 학교 코드·교사 아이디 동시 등록은 1건만. 11/6: 배정 대상 계정 행 잠금, 구성원 변경은 과목 행 잠금 뒤 분반 권한 재판정, 교체·조교 해제 경합, 로그인 마무리·비밀번호 변경의 계정 행 잠금(동시 조치 덮어쓰기 방지, 11/5 감사), 과목·분반·구성원·문제 공개·학교 공개 동시 요청 테스트. 4주차 검증은 남음. 11/7: 일괄 반영 PREVIEW→RUNNING 조건부 갱신·학교 advisory lock·과목 행 잠금 뒤 권한 재판정, 새 버전 초안 문제 행 잠금, 비밀번호 변경 잠금 뒤 재확인 |
| SEC-05 | 임의 코드 실행·원격 코드 실행 | 필수 | 2주차 | 진행 | judgement 7d7809b·1bed35b, server f0b195e, server 69e97aa·b2e7d96·1608a9e·7e07f1b·78949e3, db-artifacts 47687fe·5f62301 | S1 go-judge 통과(맥 Docker arm64): privileged 없이, 학생 코드 seccomp, 탈출 시도 5종 + 추가 3종 차단, API 토큰. Redis 세션 값 JSON 저장(Java 직렬화 없음). OCI 실기 재확인 남음(`judgement/docs/spike-s1-go-judge.md` 10~11절). 11/9: 엔진 토큰은 환경 변수로만, 엔진 오류는 예외 원문 없이(토큰이 섞인 메시지 차단), 채점 래퍼 안 이름 접두어로 학생 코드와 겹침 방지 |
| SEC-06 | 타입 혼동 | 필수 | 2주차 | 진행 | server 797a3bf·4cb6a02, web d8141be, server 4d6d61e, server e32407c·b0be4e2·0caab01·78e91d0·f68b164, server f6edb29·6ede436·6d083ea, server d1abf74·97a517c | 요청 DTO의 알 수 없는 필드 거부와 테스트, `===` 강제 린트, 목록 `page` 상한(0~100000)으로 큰 값의 500을 400으로. 요청 문자열의 NUL 문자는 400 `INVALID_REQUEST`(JSON 본문·쿼리·경로), 문제 기본 정보·테스트케이스 형식·크기 검사. JSONB JSON Schema 검사는 기능별로. 빠진 multipart 칸 400(칸 이름), 필수 글자 칸은 공백 정리 뒤 다시 확인(`RequiredText`, NBSP만 있는 이름·제목, 11/7). 11/9: JSON 스칼라 타입 자동 변환 끔(문자열 숫자 등 400), 깨진 쿼리 문자열·매개변수 1000개 초과·와일드카드 Content-Type은 500 대신 400 `INVALID_REQUEST` 11/11 활동 content 정의하지 않은 키(__proto__ 포함)·타입·길이·개수 거부(칸 경로 400), 활동 응답의 모르는 키·빠진 칸·길이 거부. |
| SEC-07 | 퍼징 | 필수 | 전 주차, 4주차 검증 | 진행 | server 8131f3b·8580ae1, server 4d6d61e, server f549e6b, server 6ede436·6d083ea | JSON이 아닌 `Accept` 요청도 500 대신 JSON 오류 응답. NUL 문자 입력의 500을 400으로. 퍼징은 4주차. 일괄 생성 파일 읽기·행 검사·로그인 ID 속성 기반 테스트(jqwik, 11/7). 깨진 쿼리 문자열·매개변수 수 초과·와일드카드 Content-Type의 500과 ERROR 스택 로그를 400으로(11/9) |
| SEC-08 | 접근 제어 | 필수 | 1주차 | 진행 | server d12fefd·45f5595·a86f8f3, server 21086cd·a78946c·94016d0, server 61f4297·5df9a1f·803005c, server 5a38976·55b28ff·6b81ca9·640bebf, server 97a517c | 권한 키 18개와 계정 유형별 배정 표(`Permissions`), 다른 학교 404·같은 학교 권한 없음 403, 계정 조치 범위 테스트. 분반 범위 판정 `SectionAccess`(분반 교사·조교·학생·다른 학교 교사·관리자), 문제 범위(본인 문제·볼 수 있는 문제, 12가지 호출자 × 7경로 거부 테스트). 학생 간 조회 거부는 기능마다. 11/7: 일괄 작업·새 버전 초안 권한 범위 테스트, 남은 세션의 상태 401 테스트. 엔드포인트 46개 권한 표 점검에서 설계와 다른 칸 없음 11/10 STOMP 본인 대상 `/user/queue/{이름}`만 구독·보내기 거부, 실행·제출 접수는 과제 분반 학생만(밖 404·분반 운영 403·공개 전 과제 404), 남의 서버 실행·제출 조회 404(같은 반 학생·다른 학교 교사·플랫폼 관리자) 11/11 풀이 화면·열기·활동 응답은 과제 분반 학생만(분반 교사 403, 분반 밖·공개 전 과제·열리지 않은 진로 404), 학생 응답에 숨김 케이스·정답·모범 답안 없음. |
| SEC-09 | 인증·세션 | 필수 | 1주차 | 진행 | server 69590c2·57c87c5·5a75bf7·fdcf54e | Argon2id 해시(OWASP 권장 최소값: 메모리 19 MiB, 반복 2회), 로그인 전후 세션 ID가 다름 테스트, 로그인 시도 제한(AUTH-07), 해시 동시 실행 제한, 실패 응답 시간으로 계정 유무가 드러나지 않음(AUTH-01) |
| SEC-10 | 전송·보안 헤더 | 필수 | 1주차 | 진행 | web 5a9ecfd, server fa85979 | 개발 서버 COOP·COEP 헤더. 11/9 server API 응답 보안 헤더(CSP·frame-ancestors·HSTS·COOP·COEP·CORP)와 헤더 점검 테스트(`SecurityHeadersTest`). HTTPS와 웹 정적 파일 응답 헤더는 Nginx(배포) 때 |
| SEC-11 | 파일 업로드·내보내기 | 필수 | 1주차 | 진행 | server 5d52766, web 27c18f2, server 91d14b0·a17218a·bf4ed2f·70c261c·f68b164, web b0a6577·e65423c | 교사 실명 첫 글자 `=`·`+`·`-`·`@`·공백 거부(입력 단계). CSV·엑셀 형식 검사와 내보내기 이스케이프는 ADM-03 등 파일 기능에서. 11/7: 명단 CSV·xlsx 형식·크기 검사(512KB·300행), 이름 첫 글자 수식 거부, xlsx zip bomb 방어(압축 해제 2MB·항목 100개·SAX), 칸 100자. 안내문은 인쇄로 내고 CSV 내보내기는 만들지 않음 |
| SEC-12 | AI 프롬프트 인젝션 | 필수 | 4주차(조건부) | 대기 |  |  |
| SEC-13 | 서비스 거부 | 필수 | 2주차 | 진행 | server 5a75bf7·636699b·d10e8b9, server 61f4297·bf4ed2f, server 5a38976·47d0b5d·6b81ca9·640bebf, server 6227553 | 비밀번호 해시 동시 실행 제한(서버당 4개, 2초 대기 뒤 429 `RATE_LIMITED`), Redis 고정 창 빈도 제한기(`rate:{이름}:{userId}`, 로그인 코드 발급 1분 30번). 요청 크기·실행 빈도 제한은 2주차. 명단 업로드 `bulk-upload` 1분 10번(제안값), xlsx 읽기 메모리 상한(11/7) 11/10 실행 1분 30번(브라우저 기록 합산)·제출 1분 10번·검증 교사당 10분 10번, 학생당 대기 제출·서버 실행 1건, STOMP 클라이언트 메시지 16KB 11/12 요청 본문 4 MiB 상한(읽기 전에 413 `REQUEST_TOO_LARGE`, 길이 없는 chunked 본문 411 `LENGTH_REQUIRED`, 제안값). AI 요청 빈도는 4주차 AI와 함께 |
| SEC-14 | 비밀 정보·로그 | 필수 | 1주차 | 진행 | server b5abe6f·3ff2f4f·c666ec4·727e976, server c91d1a3·6d74d31 | 인증 흐름 로그에 비밀번호·코드·세션 ID가 없는지 테스트. 조치와 같은 트랜잭션의 감사 기록(`AuditService`), 실명 응답마다 `IDENTITY_VIEWED` 1행(`RealNames`), 계정 발급·조치 로그에 임시 비밀번호·코드 없음 테스트. 7개 저장소 CI에 gitleaks 전체 이력 검사(로컬 실행 결과 비밀 0건, 오탐 1건만 허용 목록) |
| NFR-01 | 동시 사용 규모 | 필수 | 4주차 검증 | 대기 |  |  |
| NFR-02 | 실시간 반영 | 필수 | 4주차 검증 | 대기 |  |  |
| NFR-03 | 채점 대기 | 필수 | 4주차 검증 | 진행 | server e7ca7b7 | 11/10 1초마다 대기 학생에게 순번 알림(`exec:tick-lock` 900ms, 서버 한 대만). 부하 측정은 4주차 |
| NFR-04 | 수평 확장 | 필수 | 4주차 검증 | 대기 |  |  |
| NFR-05 | 복구 | 필수 | 4주차 검증 | 진행 | server e7ca7b7 | 11/10 제출 복구 30초 주기(대기열에서 사라진 QUEUED는 맨 뒤 재삽입, 10분 지나면 SYSTEM_ERROR). Redis·서버 재시작 시연은 4주차 |
| NFR-06 | 개인정보 최소화 | 필수 | 전 주차 | 진행 | server c666ec4·136b3ef, server 98cef44 | 실명·이메일은 `pii` 조회 서비스 `RealNames` 한 곳에서만 읽고, 이메일은 교사 계정 관리 권한에만. 예외는 학생 검색의 실명 거르기 JPQL(실명을 돌려주지 않음)과 일괄 생성 정리본 CSV(SeaweedFS, `BulkJobFiles`가 `RealNames`를 거치지 않고 읽음). 교사 화면에서 학생 실명은 검색 거르기와 명단 표시에만. 정리본 버킷 수명 규칙(제안 1일)이 없어 버린 미리보기 파일이 남음 - 결정 대기(11/8 점검) |
| NFR-07 | 호환성 | 필수 | 전 주차 | 진행 | web ea5238e·5ad9c4d·ca61b16 | 코드 편집기 터치 키보드 보조 줄(들여쓰기·내어쓰기·자주 쓰는 기호·되돌리기, 누를 때 편집기 초점 유지, 11/9). iPad 시뮬레이터 글자 입력은 붙여넣기 허용 창 때문에 직접 확인 못 함 11/12 iPad 시뮬레이터 Safari: iOS 27.0은 Pyodide 브라우저 실행·추적 동작, iOS 18.2는 Pyodide 준비 실패(`RuntimeError`, 결정 대기 - 실기기 확인 필요) |
| NFR-08 | 관측성 | 필수 | 전 주차 | 대기 |  |  |
| NFR-09 | 테스트 | 필수 | 전 주차 | 진행 | db-artifacts 8e13725, server 11ad928, web 6a3b112, collab 7066645, server eaee9f0, server 009d9c3 | GitHub Actions: db-artifacts 스키마 검사·빈 DB 적용, server 서비스 컨테이너(PostgreSQL·Redis) 테스트(11/2 결정, Testcontainers 대신), web 린트·빌드·테스트, collab 타입 검사·테스트. 7개 저장소 push됨(11/6). GitHub Actions 실행 결과와 server secret `DB_ARTIFACTS_READ_TOKEN` 설정은 확인하지 못함(이 환경에 gh 없음, 같은 단계의 로컬 실행은 통과). server CI에 SeaweedFS 컨테이너(`docker run`, 11/7). 11/8 게이트: 같은 단계를 로컬과 빈 컨테이너로 재현해 server 315건·web 353건·db-artifacts 99건·collab 23건 통과, gitleaks 7개 저장소 0건, actionlint는 server `ci.yml` SC2034 1건. 11/9 실제 go-judge 엔진 테스트 `engineTest`는 CI에서 빼고 따로 실행(통합 확인 server test 344건, engineTest 13건 통과) |
| NFR-10 | 문서화 | 필수 | 전 주차 | 진행 | server e6e698e·3c9836f·d57e802·1428cca, web 963ec34·4936335, docs-by-llm 4236c81·1a39c9d·a274bc4, server 162d643·3286b05, docs-by-llm 7a2e1d9, server 0ee1098, web db4af17·64fd5de, docs-by-llm 760bc86·12ea55c, docs-by-llm 3f5c804·7a2ca21·90a06ca·6645546·9253f42·9cba64a·1bccac3·5257fca, docs-by-llm 311d247·eb0bb17·3430535·ac25d73·a562bdc, server 4935520, web 501803c | OpenAPI 명세(공통 오류 응답, required)에서 orval로 web 클라이언트 생성, 새 API의 operationId·응답 명세 테스트, ADR-001(실행 엔진)·002(동시 편집)·003(브라우저 디버거). API 설계 동결 표와 엔드포인트 상태를 11/4~11/6 구현에 맞춤. 11/7 일괄 생성·새 버전 초안 API 동결 표·엔드포인트 상태, 11/6 분반 구현 결정을 organization.md에 반영. 11/9 실행·채점 API 설계와 ADR-001에 엔진 어댑터·채점 래퍼, 문제·출제 API 설계에 받지 않는 함수 이름, API 공통 규칙에 JSON 스칼라 변환 거부와 400 경우 반영 11/10 STOMP 계약 파일(`contracts/`), 실행·문제 API 설계의 구현 상태·결정, 저장소 안내. |
| NFR-11 | 화면 언어 | 필수 | 전 주차 | 대기 |  |  |

## 기반 작업 기록

요구사항 ID에 딱 맞지 않는 기반 작업입니다.

| 날짜 | 저장소 | 내용 |
| --- | --- | --- |
| 11/1 | db-artifacts | V1에 데이터 모델 변경 11건 반영(요구사항 명세서 '데이터 모델 변경 사항') |
| 11/2 | server | 4주 범위 테이블 41개의 JPA 엔티티와 응답·요청 DTO(`ddl-auto=validate` 통과). 다음 단계·범위 밖 전용 5개(`pii.consent_record`, `problem_review`, `banned_word`, `code_snapshot`, `execution_trace`)는 제외. WebSocket·springdoc 3.2.0 의존성 |
| 11/2 | web | Vite + React + TypeScript 앱, 디자인 토큰·컴포넌트 스타일, 같은 출처 글꼴 4종, 컴포넌트 7종(Icon·Button·TextField·Banner·ErrorHint·Top·AppBar) |
| 11/2 | infra | SeaweedFS(S3 호환, MinIO 대체) 추가, `.env.example` |
| 11/2 | judgement | 실행 VM(OCI Ampere A1, arm64) 준비 문서 |
| 11/2 | 전체 | 모든 저장소 CLAUDE.md에 주석 작성 원칙(짧은 명사형) 추가 |
| 11/2 | judgement | go-judge 스파이크(S1과 같은 기준·탈출 코드), 두 엔진을 고르는 검사 스크립트(`ENGINE`), 기본 엔진 go-judge |
| 11/2 | docs-by-llm·db-artifacts·server | 실행 엔진 go-judge 결정(ADR-001), `server_engine` 값 `GO_JUDGE`·`PISTON` |
| 11/2 | docs-by-llm | 기능 영역별 API 설계 10개(`api/`), 공통 규칙·하위 호환 원칙(`api/README.md`), 결정 대기 목록(`api/open-questions.md`) |
| 11/2 | docs-by-llm | AUTH-02 동시 세션을 거부에서 경고로, AUTH-07 잠금 10분, AUTH-08 일회용 로그인 코드 추가(요구사항·계획·identity 설계) |
| 11/3 | server | 공통 오류 응답 `{code, message, fieldErrors?}`(`ErrorCode`·`GlobalExceptionHandler`), 해요체 검증 문구, 쿠키를 주고받는 테스트용 HTTP 클라이언트 |
| 11/3 | web | react-router 경로 골격(`/s`, `/t`, `/admin`), API 요청 모듈(`ApiError`), 학생 앱 막대·교사·관리자 탐색 막대, Vitest·Testing Library, 디자인 시스템 확인 화면은 개발용 경로로 이동 |
| 11/3 | judgement | 스파이크 S1: Piston arm64 이미지 빌드·엔진 실행·탈출 검사·지연 측정 스크립트와 결과 문서(`docs/spike-s1.md`). Kotlin p95 2.94초 |
| 11/4 | db-artifacts | `login_history.result`의 `SUCCESS_CONCURRENT`, 감사 동작 `ACCOUNT_CREATED`·`LOGIN_CODE_ISSUED`(11/2 결정) |
| 11/4 | server | `PasswordHasher`(해시 동시 실행 제한), `ActiveSessions`, `LoginLock`, `LoginCodeService`, `LoginHistoryService`, 429 `Retry-After`, OpenAPI 공통 오류 응답·required 표시 |
| 11/4 | web | 공통 컴포넌트 9종(Badge·Tabs·ListHeader·ListRow·Checkbox·Switch·Toast·Dialog·Skeleton), 불러오는 중·오류·빈 상태(`LoadingState`·`ListState`), orval 생성 함수와 `useApiData` 훅, 디버거 스파이크 병합 |
| 11/4 | collab | 스파이크 S2: Hocuspocus 동시 편집 서버, 가짜 server로 내부 API 약속 검사, y-codemirror 데모 |
| 11/5 | server | 여러 패키지가 쓰는 값(`AccountType`·`AuditAction`·`SectionRole`) shared로 이동, 목록 응답 `ListResponse`·`PageResponse`, 쿼리 매개변수 검증 400, 역할별 내 분반·분반 정보 조회(`SectionMembers`·`SectionService`) |
| 11/5 | web | 결과 알림 `useToast`, 쪽 넘김 `Pager`, 시각·날짜 문구(`dateText`, 문구 쓰기 규칙), 확인 창을 body 끝에 그림, 계정 목록 공용 부품(`src/accounts/`) |
| 11/5 | docs-by-llm | ADR-002(동시 편집)·ADR-003(브라우저 디버거), 설계서·계획에 동시 편집 잠금 강제·디버거 추적 후 재생·언어 명령 컬럼 반영 |
| 11/6 | 전체 | GitHub Actions CI(7개 저장소 gitleaks, db-artifacts·server·web·collab 검사), db-artifacts `migrate.sh`의 `DOCKER_NETWORK` |
| 11/6 | server | 조직·문제 작업을 각자 worktree 브랜치에서 만들어 main에 한 줄 이력으로 병합, `AccountStatus` shared로 이동, 요청 문자열 NUL 거부 |
| 11/6 | web | 분반 화면 묶음(`SectionArea`·`useSection`), `ChoiceList`, 조치 뒤 초점 옮기기 `useFocusLater`, `useApiData` 다시 받는 동안 지난 응답 유지, 관리자 `SchoolDetail` |
| 11/6 | docs-by-llm | API 설계 동결 표·엔드포인트 상태와 11/4~11/6 구현 정정, 결정 대기 표시(제안대로 구현), 계획 4.5 CI 방식 |
| 11/7 | server | S3 호환 파일 저장소 클래스(AWS SDK v2, SeaweedFS `primecode-bulk-jobs` 버킷)와 CI의 SeaweedFS 컨테이너, 로그인 마무리·비밀번호 변경의 불필요한 널 단언 제거(main 컴파일 경고 0, 테스트 컴파일의 `!!` 경고 2건은 남음) |
| 11/7 | web | 일괄 생성 공용 부품(`src/bulk/`), 떠나기 경고 `LeaveWarning`, 화면 제목 `titleRef`, 명단 올리기의 수강 배정 켜고 끄기를 Checkbox로 |
| 11/7 | docs-by-llm | 결정 대기 2건 추가(같은 학적·다른 이름 ERROR, 공개 전 문제의 새 버전 초안), 이 표의 11/6 server 해시 18개를 한 줄 이력 병합 뒤 main 해시로 정정 |
| 11/8 | 전체 | 1주차 게이트 시연 4개 기준 모두 통과(학생 30명 CSV 생성·배정·로그인, 다른 브라우저 두 번째 로그인 경고, 스파이크 ADR 3건, 권한 테스트 CI 단계 로컬 재현). 시연 계정·데이터는 한 트랜잭션으로 지워 시작 상태와 같음. GitHub Actions 실제 실행 결과는 확인하지 못함 |
| 11/8 | 전체 | 1주차 보안 점검(권한·세션·입력·인프라)과 11/7 작업 감사. 고칠 것은 11/9 수정 단계에서 반영, 문서 차이는 이 표와 계획에 반영 |
| 11/9 | web | 공용 부품 `TextArea`·`SelectField`, 떠나기 경고를 `components`로 이동, 고른 것 없는 라디오 묶음의 창 Tab 규칙, 체크 상자 오류 상태 |
| 11/9 | server | `engineTest` 태스크를 Gradle 10에서도 등록되게, 최신 상태 검사 없이 늘 실행, 일괄 생성 테스트 도우미 정리 |
| 11/10 | 전체 | 11/8·9 작업 점검: 7개 저장소 원격과 같음, 로컬 CI 같은 검사 통과(db-artifacts 100건, server 344건, web lint·빌드·487건). GitHub Actions 결과는 비공개 저장소라 이 환경에서 확인하지 못함 |
| 11/10 | server | STOMP 기반(`/ws`, `WebSocketConfig`·`StompRules`, 테스트 STOMP 클라이언트), 판정·케이스 종류 열거형 shared 이동, API 테스트의 가짜 실행 엔진(`ScriptedEngine`)·작업자·주기 작업 끔, 실행·제출 테스트 공통 준비(`ExecutionApiTestSupport`). 전체 테스트 377건·실제 엔진 테스트 16건 통과 |
| 11/10 | web | 디자인 시스템 TestResult 이식, API 스냅숏·생성 클라이언트 갱신(모범 답안·검증·실행·제출). 테스트 503건 통과 |
| 11/10 | docs-by-llm | STOMP 메시지 계약 파일(`contracts/stomp/`), execution.md '대기열·채점 구현', problems.md 검증 구현 정정, README STOMP 구현 범위 |
| 11/11 | 전체 | 11/10 작업 점검: 7개 저장소 원격과 같음, server 379건·db-artifacts 100건·web 503건 통과, 실제 엔진 테스트 16건 중 Kotlin 1건이 Docker 작업과 겹쳐 컴파일 시간 초과 → 다시 돌려 통과(자원 경합) |
| 11/11 | db-artifacts | V2 마이그레이션(활동 응답 과제 컬럼·과제별 시도 고유 키, 채점 케이스 오류 줄·원문), 스키마 검사가 V 파일을 순서대로 적용, 규칙을 V1 수정에서 새 V 파일로(관제 결정) |
| 11/11 | server | 실제 엔진 제출 흐름 테스트(`SubmissionLiveTest`, ScriptedEngine.delegate), 실행·제출 테스트 준비에 활동·정리 대상 추가. 전체 391건 통과 |
| 11/11 | web | 디자인 시스템 PrimmStepper·PredictCompare 이식, API 스냅숏·생성 클라이언트 갱신, 학생 코드 실행 도우미. 테스트 513건 통과 |
| 11/11 | docs-by-llm | 활동 content 계약 파일(`contracts/activity-content/`), learning·problems·execution 설계의 구현 상태·결정, 결정 대기 DB 2건 정리 |
| 11/12 | 전체 | 11/11 작업 점검: 7개 저장소 원격과 같음, db-artifacts 105건·server 391건·web 513건·린트·빌드 통과, 실제 엔진 테스트 20건(처음에 server 테스트와 겹쳐 4건 실패, 혼자 다시 돌려 통과). Docker가 꺼져 있어 켜고 Redis·S3 컨테이너를 다시 띄움. GitHub Actions는 `gh`가 없어 확인 못 함 |
| 11/12 | 전체 | 로컬 server·web으로 임시 학교·교사·학생·분반 2개를 만들어 API 흐름 확인(같은 문제를 두 분반에 다른 기간으로 배정, 같은 분반 중복 409, 학생은 자기 분반 과제만, 학생이 연 과제 해제 409, 조사 추적 기록 TRACE). 로그인 화면의 브라우저 확인은 임시 비밀번호를 대화에 읽는 것이 자동 모드에서 막혀 하지 못했고, 조사 활동 화면은 로그인 없는 개발 화면에 예시 데이터로 띄워 실제 Pyodide로 확인. 임시 데이터는 모두 지움 |
| 11/12 | server | 전체 401건 통과(요청 크기 3건, 과제 배정 7건 더함) |
| 11/12 | web | 추적기 함수형 호출·비교 예제 20, 편집기 디버거 표시, API 스냅숏·생성 클라이언트 갱신. 테스트 527건·린트·빌드 통과. 과제 화면 순서 저장 테스트가 전체 실행에서 한 번 실패해 다음 커밋에서 다시 받은 목록을 기다리게 고침 |
| 11/12 | docs-by-llm | learning 과제 배정 구현·조사 디버거, README 413·411, ADR-003 남은 결정, 결정 대기 표 함수형 래퍼 표시 |
| 11/12 | 전체 | 로그인한 화면 다시 확인(사용자 허락 뒤): 실제 브라우저에서 교사가 과제 배정 창으로 두 문제를 1반에, 같은 문제를 2반에 다른 기간(공개 전 배지)으로 배정, 위로 옮기기 바로 저장, 기간 오류 문구. 학생 조사 디버거(표준 입출력·함수형, F9 중단점, 다음 중단점까지, 실행 기록 TRACE). 표가 좁은 화면에서 넘치고 기간 오류 때 초점이 마감일 칸으로 가지 않아 web에서 고침. iPad 시뮬레이터 Safari: iOS 27.0 동작, iOS 18.2 Pyodide 준비 실패. 임시 데이터는 모두 지움 |
