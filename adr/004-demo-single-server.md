# ADR-004 시연 배포: 서버 한 대에 모두 올림

- 상태: 결정 (11/16 시연용으로 구성, 11/22 사용자 결정 '시연용이므로 서버 한 대'로 확정. 11/22 동시 편집·수업 자료 전달·화면 보안 헤더를 더함)
- 관련 요구사항: SEC-05, SEC-10, LIVE-03, LIVE-05·06 (함께 지키는 것: SEC-01, SEC-13, SEC-14, NFR-04)
- 근거 자료: infra `deploy/`(README·`compose.yaml`·`nginx.conf`), judgement `vm/README.md`, [progress.md](../progress.md) 기반 작업 기록 11/16

## 배경

명세서 SEC-05는 학생 코드를 별도 VM의 실행 엔진에서만 돌리고, 엔진 VM에서는 내부망에 접근할 수 없게 합니다. judgement `vm/README.md`도 실행 VM(OCI Ampere A1) 한 대를 따로 두는 구성입니다. 4주 시연에는 OCI arm64 서버 한 대(1 OCPU·6GB)만 쓰고, 화면·API·동시 편집·채점이 한 주소에서 동작해야 합니다.

11/16 첫 배포에서 Ubuntu 26.04 AppArmor(docker-default)가 go-judge 샌드박스의 mount 를 막아 엔진이 시작되지 않았습니다.

## 검토한 선택지

| 선택지 | 판단 |
| --- | --- |
| 실행 VM 을 따로 두기(설계대로) | 서버 두 대, 두 서버 사이 내부망, 엔진 주소·토큰 전달이 더 필요해 4주 시연 일정에 맞지 않음. 실제 학교 운영 전으로 미룸 |
| 서버 한 대에 모두 올리고 엔진 컨테이너에만 `apparmor=unconfined` | 엔진은 privileged 없이 seccomp·`read_only`·`no-new-privileges`, 127.0.0.1 바인딩을 유지. 서버에서 hello 3언어·탈출 시도 13개·API 검사 통과. 채택(11/16 구성, 11/22 사용자 결정) |
| 엔진을 Piston 으로 되돌리기(ADR-001 대안) | 같은 AppArmor 제한을 받을 수 있고 ADR-001 결정을 뒤집음. 쓰지 않음 |

## 결정

- OCI arm64 서버 한 대에 nginx·server·collab·Redis·SeaweedFS·go-judge(CPU 1·2GB, 작업자 1)와 서버에 설치한 PostgreSQL 18 을 올립니다. 밖에는 SSH 와 nginx 80·443 만 열고, 나머지는 서버의 127.0.0.1 에만 엽니다.
- 채점 엔진 컨테이너에만 AppArmor 를 풉니다(`apparmor=unconfined`).
- nginx 가 모두 같은 출처로 내줍니다. 화면·`/api/`·`/ws`에 더해 11/22 에 동시 편집 `/collab`(collab 은 `COLLAB_HOST=127.0.0.1`), 수업 자료 PDF(server 가 권한을 확인한 뒤 X-Accel 로 `internal` 위치 → SeaweedFS filer), 화면 CSP·HSTS(`security-headers.conf` include, WebAssembly 예외는 실행·추적 Worker 만)를 더했습니다.
- 시연 서버는 server·collab 모두 한 대입니다. 11/27 에 서버 사이 STOMP 전달(Redis Pub/Sub `stomp:relay`)과 collab Redis 확장이 코드에 들어가 두 대로 늘려도 같게 동작하고, 두 대 구성은 로컬(nginx 라운드로빈)에서만 부하·복구를 확인했습니다(infra `load/README.md` '결과(11/27)'). 시연 서버의 배포 구성(`deploy/`)은 바꾸지 않았고, 한 대에서도 같은 중계 길을 탑니다.

## 대가와 대응

| 대가 | 대응 |
| --- | --- |
| 학생 코드가 DB·Redis·SeaweedFS 와 같은 서버에서 돎. 샌드박스를 벗어나면 내부망 대신 같은 서버의 127.0.0.1 서비스에 닿을 수 있음 | go-judge 샌드박스의 네트워크 차단, 탈출 시도 검사(`escape-test.sh`, 11/16 서버에서 13개 차단), 시연 데이터는 가상 데이터만(plan.md 2절) |
| AppArmor 프로필이 없어 컨테이너 격리 한 겹이 빠짐 | seccomp·`read_only`·`no-new-privileges`·privileged 없음은 유지 |
| SEC-05 '별도 VM·엔진 VM 내부망 접근 불가'와 다름 | 실제 학교 운영 전에 실행 VM 을 나누고 `judgement/scripts/vm-check.sh`로 확인 |

## 정한 것(11/22)

- SEC-05 의 실행 VM 확인: 시연용이므로 시연 서버 한 대 구성을 그대로 두고 위 '대가'를 받아들입니다(11/22 사용자 결정). 4주 안에는 별도 실행 VM 을 만들지 않고, 실제 학교 운영 전에 나눈 뒤 `vm-check.sh`로 확인합니다. progress.md 의 SEC-05 는 남은 의존성·이미지 스캔(11/26) 때문에 '진행'입니다.
