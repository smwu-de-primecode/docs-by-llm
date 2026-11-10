# ADR-002 동시 편집: Hocuspocus와 연결 단위 편집 잠금

- 상태: 결정 (2026-11-02). '남은 결정' 3건은 사용자 결정이 필요합니다.
- 관련 요구사항: LIVE-05, LIVE-06 (함께 지키는 것: SEC-02, SEC-06, SEC-08, SEC-13, NFR-02, NFR-04)
- 근거 자료: `collab/docs/spike-s2.md`(스파이크 S2, 검사 커밋 `5bd20af`), [api/workspace.md](../api/workspace.md)(내부 API와 잠금 강제 흐름)

## 배경

교사가 학생 코드를 열어 편집을 잠근 뒤 고치면 학생 화면에 실시간으로 반영되어야 합니다(LIVE-05). 잠금은 화면이 아니라 동시 편집 서버가 강제하고, 수용 기준은 조작한 클라이언트가 보낸 변경을 서버가 거부하는 것입니다. 교사와 학생의 커서는 서로 1초 안에 보여야 합니다(LIVE-06).

동시 편집 서버는 기술 결정 요약대로 Hocuspocus(Node.js)와 Yjs입니다. collab은 DB에 쓰지 않고, 연결 인증·문서 저장·잠금 확인을 server의 `/internal/collab/**`로 합니다. 이 내부 API는 3주차(11/16) 일이라, 스파이크 S2는 [api/workspace.md](../api/workspace.md) 약속대로 동작하는 가짜 server(`collab/test/fakeServer.ts`)를 두고 했습니다. Spring server는 고치지 않았습니다.

학생 클라이언트는 편집기를 거치지 않고도 Yjs 업데이트를 Update·SyncStep2 메시지로 직접 보낼 수 있습니다. 잠금은 이런 경로까지 막아야 합니다.

## 검토한 선택지

서버 제품(Hocuspocus·Yjs)은 기술 결정 요약을 따랐고, 이번에 다른 서버와 비교하지 않았습니다. 비교한 것은 잠금을 강제하는 방식입니다.

| 선택지 | 판단 |
| --- | --- |
| 연결 중 `connection.readOnly` 바꾸기 | Hocuspocus 4.7.1은 문서 메시지를 처리할 때마다 `connection.readOnly`를 봄. Update·SyncStep2는 막히고 awareness(커서)는 그대로 전달됨. 잠금 알림 발행부터 적용까지 p50 2.4ms, p95 4.7ms. 채택 |
| 연결을 끊고 읽기 전용으로 다시 붙이기(plan.md S2 대안) | 동작함(다시 붙은 연결의 변경 거부). 잠금까지 p50 1.03초(provider 재연결 기본 지연 1초 + 토큰 발급 + 인증), 그동안 학생 화면이 약 1초 '연결 끊김'. 같은 `readOnly`에 기대므로 `readOnly` 자체가 샐 때의 대비책도 아님. 쓰지 않음 |
| `beforeHandleMessage` 훅에서 메시지 종류(Sync 하위 종류 1·2)를 직접 읽고, 잠긴 연결이면 예외를 던짐(연결이 닫힘) | 시험하지 않음. `readOnly` 자체가 샐 때 남는 방법으로 둠 |
| 편집기(web)에서만 막기 | 조작한 클라이언트를 막지 못하고, LIVE-05는 서버 강제를 요구함. 제외 |

## 결정

collab은 **Hocuspocus 4.7.1 + Yjs 13.6.33**으로 만들고, 편집기 연결은 **y-codemirror.next 0.3.6**을 씁니다. 학생 편집 잠금은 **연결 중 `connection.readOnly` 바꾸기**로 강제합니다.

- **버전:** `package.json`은 정확한 버전(`^` 없음)입니다. 2026-11-02에 확인한 최신 안정판 중 나온 지 2주 이상 된 것을 고르고, 간접 의존성도 같은 기준이 되게 `npm install --before=2026-10-19T00:00:00Z`로 `package-lock.json`을 만들었습니다. Hocuspocus 4.8.0(10-28)은 2주가 안 돼 뺐습니다.
- **잠금 강제 순서:** server가 Redis 잠금 집합을 먼저 바꾸고, 커밋 뒤 Pub/Sub `collab:control`에 `EDIT_LOCK_CHANGED {userId}`를 알립니다. 모든 collab은 알림을 받으면 내부 API로 현재 잠금 값을 다시 읽어 그 학생의 `OWNER` 연결 `readOnly`에 적용합니다. 알림에는 값을 싣지 않습니다. awareness는 잠금 중에도 전달합니다(LIVE-06).
- **연결 직후 잠금 다시 읽기(필수):** 학생 연결이 생기면(`connected` 훅) 잠금을 한 번 더 읽습니다. 토큰 확인 때는 잠기지 않았는데 문서를 불러오는 사이에 잠금 알림이 오면, 알림 시점에 그 연결이 아직 없어 적용할 곳이 없기 때문입니다. 이 다시 읽기를 끄면 그 학생 변경이 교사에게 전파되는 것을 확인했습니다(일회성).
- **web 규칙(필수):** 학생 web은 잠금 알림을 받으면 Y.Doc·provider·편집기를 새로 만듭니다([api/workspace.md](../api/workspace.md) 잠금 강제 흐름 4). 한 번 거부당한 Y.Doc은 해제 뒤에도 쓸 수 없기 때문입니다('대가와 대응').
- **연결 인증:** server가 발급한 불투명 1회용 토큰을 Redis `GETDEL`로 한 번만 확인합니다. 수명은 60초이고, 요청의 문서 이름이 토큰의 것과 같아야 합니다.
- **연결 보안:** `onUpgrade`에서 Origin 허용 목록을 검사하고, Origin이 없으면 거절합니다(SEC-02). `websocketOptions.maxPayload`는 256KB입니다(SEC-13). 문서 이름 형식(`^code-document:[0-9]+$`)은 server를 부르기 전에 검사합니다. server 응답과 `collab:control` 메시지는 zod로 검증하고, `__proto__`·`constructor` 키가 있는 JSON은 거부합니다(SEC-06).
- **실행 방식:** 빌드 없이 Node의 타입 제거로 `.ts`를 바로 실행하고, `tsc`는 타입 검사만 합니다. Node 24 LTS를 권장합니다(`engines >=22.22.0`). 11/29 지금 CI 는 Node 22, 시연 이미지는 Node 25.2.1 이고 Node 24 이미지로 바꾸기는 시연 뒤입니다(11/29 사용자 결정).
- 3주차(11/16) 실제 server에 붙인 통합 검사로 editLock 2·3·4와 auth 6을 Node 24 LTS에서 다시 돌리는 것이 조건입니다.

## 근거

수치는 커밋한 검사(`npm test`, 23개 모두 통과)를 세 번 돌린 것 중 마지막 실행 값이고, 괄호는 세 번의 범위입니다.

| 기준(plan.md S2) | 결과 | 판정 |
| --- | --- | --- |
| 조작한 클라이언트가 보낸 변경이 잠금 중에는 반영되지 않음 | 편집기를 거치지 않는 세 경로(`Y.Text` 직접 수정 → Update 메시지, 로컬 문서와 무관하게 만든 업데이트를 Update로 직접 보냄, 로컬 문서 전체를 SyncStep2로 직접 보냄)와 잠금 뒤 새로 붙은 연결, 연결 도중 걸린 잠금까지 모두 거부. 교사 연결, collab 메모리 문서, server에 저장된 `plainText`·`yjsState` 어디에도 없음 | 통과 |
| 커서가 1초 안에 보임 | 교사 → 학생 p95 2.3ms(0.5~2.3), 최대 8.1ms. 학생 → 교사 p95 0.5ms. 잠긴 학생 → 교사 p95 0.4ms. 30쌍(연결 60개)이 0.1초마다 입력·커서 이동할 때 p95 31.9ms(25.1~31.9), 최대 43.9ms | 통과 |

| 지연 항목 | n | p50 | p95 | 최대 |
| --- | --- | --- | --- | --- |
| 커서 교사 → 학생 | 200 | 0.4ms | 2.3ms | 8.1ms |
| 커서 학생 → 교사 | 200 | 0.3ms | 0.5ms | 2.3ms |
| 커서 잠긴 학생 → 교사 | 100 | 0.2ms | 0.4ms | 2.4ms |
| 부하 중 커서(30쌍, 양방향) | 3,000 | 17.9ms | 31.9ms | 43.9ms |
| 편집 교사 → 학생 | 200 | 0.2ms | 0.3ms | 1.8ms |
| 잠금 발행 → 학생 연결 적용 | 20 | 2.4ms | 4.7ms | 5.1ms |
| 해제 발행 → 적용 | 20 | 2.3ms | 6.2ms | 13.9ms |
| 대안: 연결 닫기 → 읽기 전용 재인증 | 5 | 1,029.5ms | 1,037.4ms | 1,037.4ms |

- 측정은 한 프로세스 안의 가짜 server·collab·클라이언트, 루프백, 맥(Apple M1 Pro), Node 25.2.1입니다. 이 값은 '서버 쪽 처리가 1초 기준에 비해 무시할 만하다'는 근거까지만이고, NFR-02는 11/20 가상 학생 봇과 11/27 부하 시험에서 다시 잽니다.
- 연결 인증: 토큰 없음·틀림·재사용·같은 토큰 동시 사용·만료·다른 문서 토큰(SEC-08)을 모두 거절했습니다. 문서 이름 형식이 다르면 server 호출 없이 거절하고, collab의 `X-Internal-Token`이 틀리면 거절합니다.
- 연결 보안: 다른 Origin·Origin 없음은 핸드셰이크 403, 256KB + 1바이트 메시지는 연결 종료 1009입니다. `ACCESS_REVOKED`를 받으면 그 사용자 연결을 닫았습니다.
- 브라우저 데모(일회성): 교사·학생 편집기를 한 화면에 두고 서로 반영, 잠금 중 '조작한 클라이언트' 버튼의 내용이 교사 편집기와 저장된 `plainText` 어디에도 없음, 해제 뒤 학생 입력 반영을 확인했습니다.
- collab에 직접 짠 코드는 약 440줄입니다. 서버가 잠금을 강제하는 데 필요한 것(연결 단위 `readOnly`, 인증 훅, 저장 훅)이 Hocuspocus에 이미 있습니다.

## 대가와 대응

| 대가 | 대응 |
| --- | --- |
| 잠금이 Hocuspocus 4.7.1 `MessageReceiver`가 메시지마다 `readOnly`를 보는 동작에 기댐 | Hocuspocus를 올릴 때마다 `npm test`(editLock·auth)로 다시 확인. 새면 `beforeHandleMessage` 방법(시험 안 함) |
| 잠금 알림 발행부터 적용까지 몇 ms(p95 4.7ms) 동안 학생 변경이 아직 받아들여짐 | 잠금 '이전' 변경으로 봄 |
| 한 번 거부당한 Y.Doc은 해제 뒤에도 쓸 수 없음. Yjs는 클라이언트별 순번(clock)이 이어져야 적용하므로, 거부된 변경 뒤의 변경은 collab에서 대기하고 교사에게 보이지 않음. 그 Y.Doc이 다시 동기화하면 잠금 중 거부된 내용까지 함께 들어옴(해제 뒤라 잠금 위반은 아님). STOMP 알림이 늦거나 끊긴 정직한 학생도 해당 | web이 잠금 알림 때 Y.Doc·provider·편집기를 새로 만듦(필수). collab이 잠금을 적용할 때 학생 연결에 stateless 메시지로 직접 알릴지 3주차에 검토(제안, 시험 안 함) |
| 위 상황에서 collab 문서의 대기 항목이 `yjsState`에 함께 저장됨(`plainText`에는 없음) | web 규칙으로 생기지 않게 함. 크기는 저장 상한 4MB가 막음 |
| 검증 대역이 한 프로세스·루프백·맥, Node 25.2.1뿐. Node 22·24, 실제 네트워크·Nginx·TLS는 확인 안 함 | 3주차 실제 server 연동 검사, 11/20 봇·11/27 부하. 11/29 지금 collab CI 는 Node 22(`ci.yml`), 시연 이미지는 `node:25.2.1-bookworm-slim`이고 Node 24 LTS 로 바꾸기는 시연 뒤(11/29 사용자 결정, plan.md 10절) |
| 권한 판정(문서의 분반 운영), DB 저장, 크기·빈도 제한은 가짜 server 수준만 확인 | 3주차 server 통합 검사. 가짜 server는 collab 단독 검사용으로 남김 |
| Redis 구독이 다시 붙을 때 `OWNER` 연결 잠금을 모두 다시 읽는 것은 스파이크에서 구현하지 않음(끊긴 동안 온 잠금 알림을 놓침) | 3주차에 구현함(collab `d2df279`) |
| 같은 사용자·문서 연결 3개 제한, 저장 실패 때 1·2·4초 3번 다시 저장은 스파이크에서 구현하지 않음 | 3주차에 구현함(저장 재시도 collab `72d00a4`, 연결 3개 `c36af10` - 한 대 안에서 셈, 결정됨(11/29)) |
| awareness는 크기 상한(256KB) 안이면 횟수 제한 없이 전달 | 11/27 부하에서 확인 |
| TypeScript 7.0.2(collab)와 6.0.3(web)이 다름 | 문제가 생기면 6.0.3으로 맞춤 |

## 영향

- requirements.md: 기술 결정 요약의 동시 편집 행
- design.md: 시스템 구성도 설명, Redis 키(`lesson:{sessionId}:edit-lock`, `collab:token:{token}`, `collab:control`)
- api/workspace.md: 잠금 강제 흐름 4(학생 web이 Y.Doc과 연결을 새로 만듦)는 필수. 연결 중 `readOnly` 바꾸기가 동작하므로 plan.md S2 대안은 쓰지 않음
- server(3주차): `/internal/collab/**` 4개와 전용 `SecurityFilterChain`(세션 없음, CSRF 끔, `X-Internal-Token`을 `MessageDigest.isEqual`로 비교). 잠금 API는 Redis 집합을 먼저 바꾸고 커밋 뒤 `collab:control`에 알림. 응답 모양은 workspace.md DTO와 같고, 가짜 server가 같은 동작의 참고 구현
- collab(3주차): 설정만 바꿔 실제 server에 붙음(`COLLAB_SERVER_URL`, `COLLAB_INTERNAL_TOKEN`, `COLLAB_CONTROL_CHANNEL`, `COLLAB_REDIS_URL`, `COLLAB_ALLOWED_ORIGINS`). Redis 재구독 때 잠금 다시 읽기, 저장 재시도, 연결 3개 제한, Hocuspocus Redis 확장과 2대 검사, 아래 남은 결정 반영
- web(3주차): 잠금 알림 때 Y.Doc·provider·편집기를 새로 만듦. provider `token`에 토큰 발급 REST를 부르는 함수를 넘김
- `contracts/`: `collab:control` 메시지 JSON Schema, collab이 같은 파일로 검증

## 남은 결정

아래 세 가지는 스파이크가 정하지 않고 넘긴 것으로, **사용자 결정이 필요합니다.**

1. **잠금 다시 읽기가 실패할 때 동작.** 지금은 server가 응답하지 않으면 로그만 남기고 이전 상태를 유지합니다. 잠금 알림이었다면 학생이 계속 쓸 수 있습니다. 선택지: (가) 지금처럼 이전 상태 유지, (나) 실패하면 그 학생 연결을 읽기 전용으로 둠(닫힌 쪽).
2. **awareness 이름표 위조.** 학생이 awareness `user.name`을 '선생님'으로 바꿀 수 있고, collab은 awareness 내용을 검사하지 않습니다. 선택지: (가) collab이 `beforeHandleAwareness`에서 연결의 역할로 표시를 덮어씀, (나) web이 이름표를 역할로만 정함. [api/workspace.md](../api/workspace.md)에는 지금 "커서 이름표는 web이 역할로 정합니다"로 적혀 있습니다.
3. **collab 2대 구성 확인 시기(NFR-04).** Hocuspocus Redis 확장을 붙이지 않아, 두 대 사이 문서·awareness 전달과 두 대 모두의 잠금 적용은 확인하지 않았습니다. 확장 4.7.1은 `ioredis ~5.6.1`을 써서 우리 `ioredis` 6.0.0과 두 벌이 됩니다. 스파이크는 3주차로 적었고, 11/27 부하 시험 전 어느 날에 확인할지와 `ioredis` 버전을 하나로 맞출지를 정해야 합니다. 11/27: 확장(4.7.1)을 붙였습니다(collab `e2015bc`, 한 대에서도 늘 켜짐). 2대 사이 문서·awareness 전달과 잠긴 학생 변경을 학생 쪽 collab 이 거부해 다른 collab 의 교사·저장본에 가지 않는 것을 collab `test/scale.test.ts`와 로컬 2대 부하(infra `load/README.md` '결과(11/27)')로 확인했습니다. 확장의 Redis 연결은 `createClient`로 우리 `ioredis` 6.0.0 을 넘겨 만들고 확장이 함께 설치하는 5.6.1 은 그대로 두었으며, 두 벌을 그대로 두기로 했습니다(결정됨(11/29)). 위 '대가와 대응' 표의 Redis 재구독 때 잠금 다시 읽기·저장 재시도(collab `d2df279`·`72d00a4`)와 연결 3개 제한(`c36af10`)도 이미 구현되어 있습니다.
