# 검사 명령과 도구

4(생성)·8(PDF)·9(잔존) 단계에서 읽는다. 도구는 `tools/docs-output/` 에 있고 사용법 원문은 그 폴더의 `README.md` 다. 여기에는 순서와 판정 기준만 적는다.

## 한 번에 돌리는 순서

```bash
cd <저장소 루트>
python3 tools/docs-output/gen_api_md.py <앱A> --check
python3 tools/docs-output/gen_api_md.py <앱B> --check
python3 tools/docs-output/gen_api_spec.py <앱A> --check
python3 tools/docs-output/gen_api_spec.py <앱B> --check
python3 tools/docs-output/gen_table_spec.py --dry-run
python3 tools/docs-output/check_erd.py
python3 tools/docs-output/check_erd_detail.py
python3 tools/docs-output/check_codes.py --allow <설정 파일의 제외 코드>
python3 tools/docs-output/gen_pdf.py            # md 를 고쳤을 때만, 마지막에
python3 tools/docs-output/check_pdf_layout.py
python3 tools/docs-output/check_residual.py     # --sync-only 는 md↔PDF 대조만
```

- 전부 종료코드 0 이어야 납품 가능 상태다. 보고에는 명령과 종료코드를 그대로 적는다.
- 종료코드 2 가 나오면 도구가 아니라 호출을 의심한다. zsh 는 변수를 단어로 나누지 않아 `python3 $cmd` 가 경로 하나로 들어간다. `eval` 이나 `${=cmd}` 를 쓴다.
- "차이 0" 은 그 도구가 보는 항목에 한정된다. 각 도구가 안 보는 항목(설명 칸, 비 VARCHAR 타입, 논리 ERD, 손 문서 서술)은 2단계 검증에서 따로 대조한다.

## 각 도구가 보는 것

| 도구 | 보는 것 | 안 보는 것 |
|---|---|---|
| `gen_api_md --check` | 엔드포인트 집합, 필드 표 구조, 설명 빈 칸 | 설명 문구의 사실성, 값 목록이 옛 그대로인지 |
| `gen_api_spec --check` | 코드 엔드포인트 = 00-index 목록 | 요약 문구 |
| `gen_table_spec --dry-run` | 테이블·컬럼·타입·길이·NULL·기본값·PK/FK | 설명 칸(COMMENT) 내용 |
| `check_erd` | 도메인 파일 컬럼 전수, VARCHAR 길이, FK 관계선, 전체 ERD 포함 여부 | 비 VARCHAR 타입, 키 표기, CHECK 값, 논리 ERD |
| `check_erd_detail` | 타입 전수, CHAR/NUMERIC 정밀도, PK/FK/UK ↔ 제약·인덱스, CHECK 값, DEFAULT, FK 없는 관계선 라벨, 논리 ERD 매핑 | 설명 문장 |
| `check_codes --allow` | 코드·메뉴 행 집합과 값 | 비고 문장 |
| `check_pdf_layout` | 표 칸 안에서 단어가 중간에 끊긴 쪽 | 그림 글자 크기 |
| `check_residual` | md·mmd·svg·xlsx·PDF 글자의 금지 표기, md 가 PDF 보다 새 파일, md 제목·식별자가 PDF 에 있는지 | 문장의 자연스러움 |

## 생성기·검사기를 고칠 때 지키는 것

- 차이가 하나라도 있으면 exit 1. 의도적 제외는 `--allow` 로 명시하고 결과 줄에 "허용 n건 제외" 를 찍는다.
- 검사기를 만들거나 고치면 **두 쪽으로 확인**한다: 맞는 판(지금 문서)에서 0, 틀린 판(고치기 전 사본)에서 알려진 오류 전부 검출. 한쪽만 보면 오탐과 미검출을 구분하지 못한다.
- 출력 형식을 바꾸면(예: 시트 제목 기호 제거) 그 출력을 다시 읽는 쪽(`load_existing`)도 함께 고친다. 옛 파일도 읽히게.
- 생성기 메타·엔진을 고친 뒤에는 모든 앱의 `--check` 를 돌린다. 공용 파일 한 줄이 다른 앱을 깨뜨린다.
- 스크래치 사본에서 변이 대조를 할 때는 변이 전 기준 실패 수부터 잰다. 저장소 상대 경로를 읽는 테스트는 사본에서 원래부터 실패한다.

## 도구가 기대는 것 (새 프로젝트에서 확인)

- PostgreSQL 읽기 전용 접속(`.env` 의 DB_*). 생성·검사는 SELECT 만 한다.
- Spring 컨트롤러·DTO 소스 경로(`api_md/extract.py`), ErrorCode enum, 보안 설정의 permitAll 목록.
- `pandoc`, Google Chrome(헤드리스 인쇄), `mmdc`(mermaid-cli), `openpyxl`, `pypdf`, poppler(`pdfinfo`·`pdftotext`).
- 셸 `NODE_OPTIONS` 가 없는 파일을 가리키면 node 계열(mmdc, npm, npx)이 시작부터 죽는다. `env -u NODE_OPTIONS` 로 돌린다.
- 다른 스택이면 추출 부분(`api_md/extract.py`, `gen_table_spec.py` 의 쿼리)만 바꾼다. 문서 형식·검사·PDF 는 그대로 쓴다.

## PDF 생성 규칙 (gen_pdf.py)

- md → pandoc HTML → Chrome 헤드리스 인쇄. 모든 PDF 가 같은 CSS 를 쓴다.
- md 안 `![](*.svg)` 는 벡터로 넣는다. 큰 그림은 그림 크기에 맞춘 전용 쪽(1 단위 0.15mm)에 실어 100% 배율에서 글자가 2mm 안팎이 되게 한다. A4 세로에 억지로 넣으면 1mm 가 된다.
- 표: 한글은 `word-break: keep-all`, 칸 최소 폭, 18자 이하 칸과 하이픈 ID 칸은 `nowrap`, 긴 영문·코드·링크만 `overflow-wrap: anywhere`. `anywhere` 를 전체에 걸면 칸 최소 폭이 1글자가 되어 열이 무너진다.
- 한글 제목 앵커는 짧은 ASCII id 로 바꾼다(PDF 이름 목적지 127바이트 초과 경고).
- 생성 뒤 `pdfinfo` stderr 가 비어 있지 않으면 그 PDF 를 지우고 실패.
- 그림을 감싼 `<p>` 가 빈 쪽을 만들 수 있다. 빈 쪽 0 을 확인한다.
