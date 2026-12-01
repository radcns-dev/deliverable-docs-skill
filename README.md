# deliverable-docs-skill — 납품 산출물 만들고 검증하는 스킬

고객에게 넘기는 기술 산출물 묶음(ERD, 테이블 정의서, API 정의서, 코드 정의서, 배치·서버리스 함수 목록, 추출 사양, 시스템 구성도와 PDF)을 처음 만들거나 코드·DB 가 바뀐 뒤 갱신하고, 납품 전에 검증·검수하는 절차다. 문서는 코드·DB 의 지금 상태를 적고, 생성할 수 있는 문서는 생성기로 만들고, 사람이 쓴 문체로 다듬고, 독립 검수를 승인까지 돌린다.

같은 마켓플레이스의 `writing-style-skill` 플러그인에 든 두 스킬, `writing-style`(문체 규칙)과 `deliver`(납품 저장소 이관)와 짝으로 쓴다. 이 스킬이 산출물을 만들고, `deliver` 가 납품 저장소로 옮긴다.

## 설치

RADCNS 플러그인을 세트로 설치하려면 `radcns-dev` 목록을 추가한다. 짝으로 쓰는 `writing-style-skill` 도 같은 목록에서 받는다.

```bash
claude plugin marketplace add radcns-dev/marketplace   # 이미 추가돼 있으면 생략
claude plugin install deliverable-docs-skill@radcns-dev --scope project
```

이 저장소만 받아 시험할 때는 받은 폴더를 마켓플레이스로 추가한다. 이 저장소의 목록 이름은 플러그인 이름과 같은 `deliverable-docs-skill` 이라 `radcns-dev` 목록과 겹치지 않는다.

```bash
claude plugin marketplace add /path/to/deliverable-docs-skill
claude plugin install deliverable-docs-skill@deliverable-docs-skill --scope project
```

### 이름이 바뀌었다 (1.1.0)

플러그인 이름이 `deliverable-docs` 에서 `deliverable-docs-skill` 로 바뀌었다. 스킬 폴더 이름(`skills/deliverable-docs`)은 그대로라서, 스킬의 전체 이름은 `deliverable-docs:deliverable-docs` 에서 `deliverable-docs-skill:deliverable-docs` 로 바뀐다. 산출물 작업 때 자동으로 잡히는 스킬이라 손으로 치는 이름은 없다.

예전 이름으로 설치해 둔 곳은 `claude plugin uninstall deliverable-docs@radcns-dev` 로 지우고 새 이름으로 설치한다.

## 구성

```
skills/deliverable-docs/
├── SKILL.md                      원칙·절차·설정 파일 규칙 (매번 읽음)
└── references/
    ├── structure.md              폴더 구조, 폴더별 근거와 생성 방식   — 1단계 전
    ├── checks.md                 검사 명령 순서, 도구 의존, 생성기·PDF 규칙 — 생성·PDF·잔존 단계
    ├── pitfalls.md               실제로 겪은 함정                      — 검사가 통과했는데 이상할 때, 새 프로젝트 적용 때
    └── review-template.md        검증 보고·결정 기록·검수 지시서 골격 — 검증·검수 단계
```

생성·검사 도구(`tools/docs-output/`)는 프로젝트 저장소에 둔다. 이 스킬은 도구의 사용 순서와 판정 기준을 담고, 도구 자체는 프로젝트마다 복사해 추출 부분(컨트롤러 파싱, DB 쿼리)만 바꾼다. 처음 적용하는 프로젝트는 `references/structure.md` 의 "바꿀 것" 열을 `tools/docs-output/config.md` 로 옮긴다.

## 전제

- 문체 규칙은 `writing-style` 스킬을 따른다(해라체, 엠대시·이모지·개조식 금지).
- 검사 도구는 PostgreSQL 읽기 전용 접속, pandoc, Google Chrome(헤드리스), mermaid-cli, poppler, openpyxl·pypdf 를 쓴다.

## 라이선스

RADCNS 내부용. 외부 공개 시 별도 표기.
