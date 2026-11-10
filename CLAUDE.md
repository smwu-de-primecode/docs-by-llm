# smwu-de-primecode/docs-by-llm

PrimeCode의 기준 문서 저장소.

응답은 한국어로 한다.

## 문서

- `README.md`: 프로젝트 첫 화면(11/29) - 소개, 구성도, 저장소 표, 로컬 실행 방법, 부하·복구 결과와 보안 검증 요약, ADR·문서 목록. 수치·명령은 다른 문서·저장소에서 옮긴 것이라 바뀌면 함께 고친다.
- `requirements.md`: 요구사항 명세서. 다른 문서와 다르면 이 문서를 따른다.
- `design.md`: 시스템 설계서(구성도, ERD, 실행 엔진, DDL 설계 결정). 데이터 모델은 db-artifacts `migrations/`의 V 파일(`V1__init_schema.sql`과 그 뒤 변경 `V2__…`부터)이 기준이다.
- `plan.md`: 4주 구현 계획(2026-11-02 ~ 11-29), 세션 운영, 다음 단계로 미루는 항목.
- `progress.md`: 요구사항 ID별 진행 표.
- `demo-script.md`: 최종 게이트 시연 대본(`plan.md` 7절 12장면) - 장면별 화면 문구·말할 것·요구사항·막히면 대처, 시연 전 준비와 현장 장애 대비. 시연 자료와 로컬 리허설 명령은 infra `demo/`.
- `design-system.md`: 디자인 시스템과 기능별 화면 Artifact 링크, 디자인 결정.
- `api/`: 기능 영역별 API 설계(REST·STOMP·collab 내부 API)와 하위 호환 규칙(`api/README.md`). 구현한 뒤에는 server의 OpenAPI 명세와 `contracts/`의 JSON Schema가 기준이고, 달라지면 함께 고친다.
- `archive/`: 원본 .docx(Claude Docs에서 내보낸 것). 고치지 않는다.

## 규칙

- 요구사항이 바뀌면 `requirements.md`를 먼저 고치고, 영향을 받는 `plan.md`·`progress.md`를 함께 고친다.
- 요구사항 ID는 바꾸거나 다시 쓰지 않는다. 새 요구사항은 영역 접두어 뒤 번호를 이어 붙인다.
- 문서는 합니다체로 쓴다.
- 커밋 이름은 `Add:`·`Mod:`·`Remove:` + 명사형(예: `Mod: 4주 일정 반영`).
