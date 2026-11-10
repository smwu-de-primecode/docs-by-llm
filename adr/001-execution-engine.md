# ADR-001 서버 실행·채점 엔진: go-judge

- 상태: 결정 (2026-11-02)
- 관련 요구사항: JUDGE-09, JUDGE-10, JUDGE-12, SEC-05, OPS-05
- 근거 자료: `judgement/docs/spike-s1-go-judge.md`(go-judge), `judgement/docs/spike-s1.md`(Piston)

## 배경

채점은 모든 언어를 서버 실행 엔진에서 합니다(JUDGE-09). 4주 동안 지원하는 언어는 Python·Kotlin·Java입니다(JUDGE-10). 변수 검사·일시정지 같은 디버깅은 Python만 브라우저(Pyodide)에서 하므로, 엔진은 "코드와 표준 입력을 받아 격리 실행하고 출력·종료 상태·시간·메모리를 돌려주는 일"만 하면 됩니다. 대기열과 채점 래퍼, 결과 저장은 server가 맡습니다.

실행 VM은 OCI Ampere A1(arm64)이고 Ubuntu 24.04(cgroup v2)입니다. 엔진은 서비스 VM과 분리된 VM에서만 돌립니다(SEC-05).

## 검토한 선택지

2026-11-01 기준으로 각 저장소의 릴리스·이미지를 확인했습니다.

| 선택지 | 판단 |
| --- | --- |
| go-judge | 공식 arm64 이미지, cgroup v2 지원, 2026-10 릴리스. 요청마다 제한값을 받음. S1 통과 |
| Piston | 공식 이미지는 amd64 전용이라 직접 빌드. 코드는 2025-02 이후 멈춤, 지원 종료 기반(Node 15, Debian buster). S1 통과 |
| Judge0 | arm64 이미지가 없고 cgroup v1이 필요함. 2024-04 이후 릴리스 없음. 제외 |
| DMOJ judge-server | arm64 지원. 임의 코드를 실행하는 HTTP API가 없고 사이트 전용 프로토콜이 필요해 제외 |
| isolate·nsjail 직접 사용 | HTTP 서버, 상자 관리, 정리를 직접 만들어야 해 4주 범위에 맞지 않음 |
| Codapi | 요청마다 제한값을 줄 수 없고 종료 코드·메모리 정보가 없어 JUDGE-12에 맞지 않음 |
| 호스팅 API(Judge0 Cloud, JDoodle 등) | 학생 코드가 해외 사업자로 전송되고, 무료 한도가 30명 수업에 부족함. 제외 |

## 결정

**go-judge v1.13.3**을 서버 실행·채점 엔진으로 씁니다. 구성은 judgement 저장소의 `go-judge/`(이미지, 마운트 설정, 실행 설정, seccomp 프로필)입니다.

- 이미지는 go-judge·Python 이미지 digest와 JDK·Kotlin 파일 sha256으로 고정합니다. v1.13.0~1.13.2는 Ampere A1에서 모든 실행이 실패했으므로(이슈 #202) 1.13.3 미만으로 내리지 않습니다.
- 언어 버전은 Python 3.14.2(Pyodide와 같음), Java 25.0.5, Kotlin 2.4.21입니다.
- **언어별 명령 위치(11/2 사용자 결정):** 컴파일·실행 명령은 `programming_language`의 컬럼 `source_file`(학생 코드를 넣을 파일 이름), `compile_command`(인자 배열, null이면 컴파일 없음), `compile_output`(컴파일 결과 파일 이름), `run_command`(인자 배열)에 둡니다(db-artifacts `49908d1`). 명령의 경로는 go-judge 엔진 이미지 안의 경로이고, server 어댑터(11/9)가 이 값으로 엔진 요청을 만듭니다.
- **언어 데이터:** Python·Java·Kotlin 행은 Flyway 반복 마이그레이션 `R__programming_languages.sql`이 관리합니다(db-artifacts `e78853a`). 언어 추가·버전 변경·비활성화는 이 파일만 고치고, 언어 행은 지우지 않고 `is_enabled = false`로 뺍니다(OPS-05, JUDGE-10). 엔진 이미지를 바꾸면 `server_version`도 함께 바꿉니다.
- OCI 실기에서 다시 확인하는 것이 조건입니다(스파이크 문서 10~11절, `vm/README.md`). 통과하지 못하면 아래 '되돌리기'를 따릅니다.

## 근거

맥 Docker Desktop(arm64)에서 같은 탈출 코드와 같은 제한값으로 두 엔진을 시험했습니다.

| 항목 | Piston | go-judge |
| --- | --- | --- |
| 탈출 시도 5종 + 추가 | 통과(`/dev` 권한 강화 스크립트가 있어야 함) | 통과 |
| 엔진 컨테이너 권한 | privileged | privileged 아님(SYS_ADMIN, `systempaths=unconfined`, Docker 기본 seccomp + `pivot_root`) |
| 학생 코드 seccomp | 없음 | 있음 |
| 상자 간 `/dev/shm` 공유 | 공유됨(강화 스크립트로 막음) | 붙이지 않음 |
| API 인증 | 없음 | 토큰 |
| 폭탄 중 다른 정상 요청 최대 지연 | 1.29~1.31초 | 0.30초 |
| Kotlin 제출 1건 p95 | 2.94초 | 3.07초 |
| Kotlin 컴파일 1회 + 테스트케이스 10회 | 매번 컴파일 | 3.1~3.9초(컴파일 결과 재사용) |
| 유지보수 | 업스트림 멈춤, 자체 빌드 | 업스트림 활발, 공식 이미지 |

엔진이 뚫렸을 때 VM까지 닿을 수 있는 등급은 두 엔진이 같다고 봅니다. 그래서 VM 분리와 네트워크 차단(SEC-05)이 실제 경계라는 점은 바뀌지 않습니다.

## 판정 기준

S1 기준 두 가지를 go-judge 동작에 맞춰 이렇게 봅니다.

- **네트워크:** go-judge 샌드박스에는 루프백도 없어서, 엔진 API 접속도 `Network is unreachable`로 끝납니다. 이것을 차단으로 봅니다. 시간 초과와 연결 성공은 실패입니다.
- **무한 출력:** go-judge는 출력이 상한을 넘어도 실행을 끊지 않고 결과만 64 KiB에서 자릅니다. 실행이 CPU 시간·파일 크기 상한 안에서 끝나면 통과로 봅니다.

## 대가와 대응

| 대가 | 대응 |
| --- | --- |
| 엔진 쪽 제한 상한이 없음. 제한은 요청마다 들어감 | server 어댑터가 상한(실행 CPU 3초·실제 시간 6초·메모리 256 MiB·프로세스 64·출력 64 KiB, 컴파일 CPU 20초·실제 시간 45초·메모리 1 GiB) 안에서 항상 채움. 상한은 언어 데이터가 아니라 server `ExecutionLimits` 상수 한 곳이고, 컴파일 실제 시간은 11/9 에 20초로 더했다가(server `1dd62fc`) 11/29 엔진이 바쁠 때 Kotlin 정답이 컴파일 시간 초과로 `COMPILE_ERROR`가 되어 CPU 10→20초·실제 20→45초로 늘림(사용자 결정, 엔진 응답 대기 60초). 문제에 저장하는 제한 시간·메모리도 이 실행 상한(3초·256 MiB)까지만 받음(11/29) |
| 컴파일·실행·캐시 삭제를 server가 이어서 호출 | 제출 하나를 한 슬롯에서 컴파일 → 테스트케이스 실행 → `DELETE /file/{id}` 순서로 처리. 엔진 `-file-timeout`이 남은 캐시를 정리 |
| 출력 초과 상태가 따로 오지 않음 | stdout이 64 KiB를 넘었거나 stderr가 `File too large`면 server가 출력 초과로 판정 |
| 토큰이 시작 로그와 `docker inspect`에 보임 | VM에서 Docker 접근을 root로 한정, 토큰 파일은 권한 600, 로그 수집 때 가림 |
| `/version`·`/config`는 토큰 없이 열림 | NSG로 엔진 포트(5050)는 server VM만 |
| seccomp 프로필이 Docker 기본 프로필 사본 | Docker를 올릴 때 새 기본 프로필에 `pivot_root` 한 줄을 더해 바꿈 |
| Java는 `Main.class` 하나만 캐시 | (11/9 해결) 컴파일 명령을 `javac … -d classes Main.java && jar … --create --file code.jar -C classes .`로 바꿔 클래스 파일을 모두 `code.jar` 하나로 묶어 캐시하고 `java -cp code.jar Main`으로 실행(db-artifacts `c4f459f`). jar 임시 파일은 작업 폴더(`-J-Djava.io.tmpdir=.`)에 둠. 기본값 `/tmp`에서 옮기면 다른 파일 시스템 복사라 샌드박스 seccomp가 `Operation not permitted`로 막음. 래퍼·record·enum 등 클래스가 여럿인 코드의 실행을 실제 엔진으로 확인(server `009d9c3`) |

엔진 결과를 케이스 상태로 바꾸는 규칙(server 어댑터 몫)입니다.

| go-judge 결과 | 뜻 |
| --- | --- |
| 컴파일 요청이 `Accepted`가 아님 | 컴파일 오류 |
| `Accepted` | 정상 종료(출력 비교는 채점 래퍼) |
| stdout이 64 KiB 초과, `Output Limit Exceeded`, stderr `File too large` | 출력 초과 |
| `Time Limit Exceeded` | 시간 초과 |
| `Memory Limit Exceeded`, JVM stderr `OutOfMemoryError` | 메모리 초과 |
| `Nonzero Exit Status`, `Signalled`, `Dangerous Syscall` | 런타임 오류(`Dangerous Syscall`은 로그에 남김) |
| `Internal Error`, `File Error`, HTTP 오류 | 엔진 오류(한 번 다시 시도) |

server 어댑터(11/9)는 이 표를 엔진 오류 → 출력 초과 → 시간 초과 → 메모리 초과 → 정상 → 런타임 오류 순서로 보고, 컴파일 요청의 `Internal Error`·`File Error`·모르는 상태와 캐시 파일 없는 `Accepted`는 컴파일 오류가 아니라 엔진 오류로 둡니다(세부는 [execution.md](../api/execution.md) '엔진 어댑터와 채점 래퍼'). 엔진 주소·토큰은 server 환경 변수 `GO_JUDGE_URL`(기본 `http://localhost:5050`)·`GO_JUDGE_TOKEN`(기본값 없음, 로컬은 `infra/.env`)이고 토큰이 없으면 엔진을 부르지 않습니다(server `69e97aa`, infra `3b8a234`). 토큰은 앞뒤 공백·줄바꿈(비밀 파일에서 읽은 값 끝의 줄바꿈)을 빼고 쓰고, 보이는 ASCII 밖 글자가 들면 HTTP 클라이언트가 토큰 원문을 담은 예외를 내지 않게 엔진을 부르지 않고 엔진 오류로 둡니다(server `7e07f1b`).

## 되돌리기

Piston 구성(judgement 저장소의 `piston/`, `docs/spike-s1.md`)은 S1을 통과한 대안으로 남깁니다. 검사 스크립트(`scripts/`·`tests/`)는 11/16부터 go-judge 전용이고, Piston으로 돌아갈 때는 두 엔진 분기가 있던 마지막 커밋(judgement `491d54f`)의 `scripts`·`tests`를 꺼내 같은 기준을 돌립니다(judgement README). OCI에서 go-judge가 시작되지 않거나 `escape-test.sh`를 통과하지 못하고 설정으로 해결되지 않으면 Piston으로 돌아갑니다. 이때 server 어댑터만 바꾸면 되도록, 엔진 호출은 `execution` 패키지의 엔진 인터페이스 한 곳에서만 합니다.

## 영향

- requirements.md: JUDGE-09와 '확정한 기술 선택'의 서버 실행·채점 행
- db-artifacts: `programming_language.server_engine` 값 `GO_JUDGE`(대안 `PISTON`), Judge0 제거, 언어별 명령 컬럼과 언어 목록 반복 마이그레이션
- server: `ServerEngine` 열거형
- judgement: 기본 엔진을 go-judge로, `vm/README.md` 설치 순서
- plan.md: 11/9 실행 엔진 어댑터를 go-judge 기준으로

## 남은 결정

- (11/2 결정함) 언어별 컴파일·실행 명령줄 위치는 `programming_language`의 새 컬럼과 언어 목록 반복 마이그레이션으로 정했습니다('결정' 참고).
- 실제 시간 상한(지금 CPU 시간의 2배)과 `time_factor` 시작값은 2주차에 OCI에서 실제 문제로 다시 정합니다.
