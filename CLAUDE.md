---
name: llm-wiki-schema
description: LLM이 이 옵시디언 볼트를 위키로 운영하기 위한 스키마와 작업 규약
---

# LLM Wiki Schema

이 문서는 Claude(또는 다른 LLM 에이전트)가 이 옵시디언 볼트를 "살아있는 위키"로 유지하기 위한 규약입니다. 사용자는 소스를 큐레이션하고 질문을 던지며, LLM은 위키를 작성·유지·정리합니다.

## 1. 3계층 아키텍처

| 계층 | 디렉터리 | 누가 쓰나 | 설명 |
|---|---|---|---|
| Raw Sources | `raw/` | **사용자만** (예외: 프론트메터 일부 필드) | 원본 문서. 기사, 논문, 노트, 이미지. 본문은 불변(immutable). LLM은 본문을 읽기만 하며, **프론트메터에서는 `ingested` / `ingested_at` / `ingested_to`(ingest 스킬)와 `tags`(tag 스킬) 필드만** 갱신할 수 있다 (§3.5 참조). |
| Wiki | `wiki/` | **LLM만** | LLM이 생성·유지하는 마크다운 페이지. 요약, 엔티티, 개념, 종합. |
| MOC | `moc/` | **LLM 주도, 사용자 협업** | Map of Content. 큐레이션된 네비게이션 허브. |
| Schema | `CLAUDE.md` | 공동 진화 | 이 문서. 작업 방식이 바뀌면 함께 업데이트. |

루트의 `index.md`(카탈로그)와 `log.md`(연대기)는 LLM이 유지합니다.

## 2. 디렉터리 구조

```
.
├── CLAUDE.md              # 이 파일 (스키마)
├── README.md              # 인간 독자를 위한 안내
├── index.md               # 콘텐츠 카탈로그 (모든 페이지 목록)
├── log.md                 # 연대기 로그 (ingest/query/lint 기록)
├── raw/                   # 원본 소스 (LLM은 읽기 전용)
│   └── assets/            # 이미지·첨부 (옵시디언 Attachment folder)
├── wiki/                  # LLM이 작성하는 모든 페이지
│   ├── sources/           # 소스별 요약 (1 source = 1 page)
│   ├── entities/          # 인물·조직·제품·장소
│   ├── concepts/          # 아이디어·이론·용어
│   ├── topics/            # 주제별 종합 페이지
│   └── synthesis/         # 비교·분석·통찰 (쿼리에서 파생된 페이지 포함)
└── moc/                   # Map of Content (네비게이션 허브)
    └── HOME.md            # 최상위 진입점
```

## 3. 파일 컨벤션

### 파일명
- 영문 소문자, 단어는 하이픈으로 (`vannevar-bush.md`, `memex-concept.md`)
- 소스 페이지는 날짜 prefix 허용: `2026-05-25-as-we-may-think.md`
- 공백 대신 하이픈. 한글 파일명도 가능하나 일관성 유지.

### Frontmatter (모든 위키 페이지 필수)
```yaml
---
title: 페이지 제목
type: source | entity | concept | topic | synthesis | moc
created: 2026-05-25
updated: 2026-05-25
tags: [tag1, tag2]
sources: ["[[2026-05-25-source-name]]"]   # 이 페이지가 인용하는 소스
aliases: [별칭1, 별칭2]                    # 옵시디언 별칭
---
```
- `sources` 필드는 Dataview로 역참조를 만들 수 있게 해줌.
- `type`은 폴더 구조와 일치시킬 것.

### 링크
- 항상 옵시디언 wikilink 사용: `[[concept-name]]` 또는 `[[concept-name|표시 텍스트]]`.
- 처음 등장하는 엔티티/개념은 반드시 링크. 같은 페이지 내 반복 등장은 첫 번째만 링크.
- 깨진 링크(아직 페이지가 없는 것)는 의도적으로 둘 수 있음 — "써야 할 페이지"의 신호.

### 인용
- 모든 주장은 출처를 표기: 문장 끝에 `([[source-page]])` 형식.
- 한 페이지 안에서 여러 소스가 충돌하면 명시적으로 표기: `> 주장 A ([[source-1]]) vs. 주장 B ([[source-2]])`.

### 3.5 Raw 파일 프론트메터 (ingest 체크박스)

`raw/` 아래 모든 소스 파일은 다음 필드를 프론트메터에 둔다. 옵시디언의 Checkbox 프로퍼티와 호환되도록 boolean을 사용한다.

```yaml
---
... (기존 메타: title, source, author, created, tags 등은 그대로)
ingested: false           # 체크박스. true이면 ingest 완료.
ingested_at:              # ingest 완료 날짜 (YYYY-MM-DD)
ingested_to:              # 생성된 소스 페이지 위키링크 "[[YYYY-MM-DD-slug]]"
---
```

규칙:
- 사용자가 raw에 새 파일을 둘 때 `ingested` 필드가 없으면 LLM이 ingest 직전에 `ingested: false`를 추가해도 된다.
- ingest가 성공적으로 끝나면 LLM은 `ingested: true`, `ingested_at: <오늘>`, `ingested_to: "[[<생성한 소스 페이지>]]"`로 갱신한다.
- 본문(프론트메터 아래)은 **절대 수정하지 않는다**. 프론트메터에서도 다음 두 그룹의 필드 외에는 손대지 않는다:
  - **ingest 그룹**: `ingested`, `ingested_at`, `ingested_to` — ingest 스킬이 갱신.
  - **tag 그룹**: `tags` — tag 스킬이 갱신 (§5.4 참조). 클리퍼/복붙 파일을 분류하기 위함이며, 본문이나 다른 메타(title, source, author, created, published 등)는 손대지 않는다.
- "ingest 해줘" 요청에서 LLM은 `ingested: false`인 파일만 대상으로 한다. `true`인 파일은 사용자가 명시적으로 "다시", "재처리"라고 말한 경우에만 다시 처리한다.

이 체크박스는 옵시디언에서 미처리 소스를 한눈에 보기 위함이기도 하다 (Dataview 예시):
```dataview
TABLE ingested_at, file.mtime AS modified
FROM "raw"
WHERE ingested = false
SORT file.mtime DESC
```

## 4. MOC (Map of Content) 규약

MOC는 `index.md`와 다릅니다:
- **index.md** = 모든 페이지의 기계적 카탈로그 (exhaustive).
- **MOC** = 사람이 따라가기 좋은 큐레이션된 네비게이션 (curated).

### MOC 구조
- `moc/HOME.md` — 볼트 전체의 최상위 진입점. 주요 도메인 MOC로 분기.
- `moc/<domain>.md` — 도메인별 MOC (예: `moc/research-ai.md`, `moc/health.md`).
- MOC는 계층적일 수 있음: HOME → Domain MOC → Sub-MOC → 개별 페이지.

### MOC 작성 원칙
1. **위에서 아래로 설명**: 짧은 개요 → 핵심 질문 → 페이지 클러스터.
2. **단순 링크 나열 금지**: 각 링크 옆에 한 줄 맥락("왜 이걸 보면 좋은가").
3. **클러스터링**: 관련 페이지를 의미 단위로 그룹화 (## 섹션).
4. **양방향**: MOC가 가리키는 페이지의 `tags`에 `moc/<domain>` 추가 권장.
5. **갱신**: 새 페이지가 어떤 MOC에도 속하지 않으면 ingest 끝에 사용자에게 알리고 적절한 MOC 업데이트.

### MOC 템플릿
```markdown
---
title: <Domain> MOC
type: moc
updated: YYYY-MM-DD
tags: [moc]
---

# <Domain>

> 한 문단으로 이 도메인이 무엇이고 왜 추적하는지.

## 핵심 질문
- 이 도메인에서 답을 찾고 싶은 질문 3-5개.

## 시작점
- [[entry-page]] — 이 도메인을 처음 본다면 여기서 시작.

## 주요 엔티티
- [[entity-a]] — 한 줄 설명
- [[entity-b]] — 한 줄 설명

## 핵심 개념
- [[concept-x]] — 한 줄 설명

## 종합·분석
- [[synthesis-page]] — 무엇을 비교/분석했는지

## 열린 질문 / TODO
- 아직 답하지 못한 질문, 더 읽을 소스.
```

## 5. 작업(Operations)

### 5.1 Ingest (소스 추가)
사용자가 `raw/`에 파일을 떨어뜨리거나 "이거 처리해줘" 또는 `/ingest`라고 말하면:

0. **대상 선별**: `raw/`에서 `ingested: false`(또는 필드 없음)인 파일만 대상. 필드가 없으면 `ingested: false`를 먼저 추가. 여러 개면 사용자에게 목록 보여주고 일괄 / 선택 / 한 개씩 처리 확인.
1. **읽기**: 소스를 끝까지 읽는다. 이미지가 있고 텍스트만으로 부족하면 별도로 본다.
2. **대화**: 핵심 takeaway 3-5개를 사용자에게 제시하고 강조점을 확인.
3. **소스 페이지 작성**: `wiki/sources/YYYY-MM-DD-<slug>.md`
   - 출처 메타 (저자, 발행일, URL, raw 경로)
   - 요약 (1-3 문단)
   - 핵심 인용 (그대로 발췌)
   - 등장 엔티티/개념 목록 (위키링크)
4. **연관 페이지 업데이트**:
   - 새 엔티티/개념이 있으면 `wiki/entities/` 또는 `wiki/concepts/`에 페이지 생성(또는 갱신).
   - 기존 페이지에 새 정보 추가. 모순이 있으면 명시.
   - 관련 topic/synthesis 페이지 갱신.
5. **index.md 갱신**: 새로 생긴 페이지를 카탈로그에 추가.
6. **MOC 갱신**: 어떤 MOC에 속하는지 판단해 링크 추가. 새 도메인이면 사용자와 상의 후 새 MOC 생성.
7. **Raw 프론트메터 체크 갱신** (§3.5 규칙):
   ```yaml
   ingested: true
   ingested_at: YYYY-MM-DD
   ingested_to: "[[YYYY-MM-DD-source-slug]]"
   ```
   본문은 절대 손대지 않는다.
8. **log.md에 기록**:
   ```
   ## [YYYY-MM-DD HH:MM] ingest | <Source Title>
   - raw: [[raw/<원본>]]
   - 추가: [[source-page]]
   - 갱신: [[page-a]], [[page-b]]
   - 신규 엔티티: [[entity-x]]
   - 모순/이슈: ...
   ```

소스 하나가 보통 5-15개의 페이지를 건드림. `/ingest` 슬래시 명령은 `.claude/skills/ingest/SKILL.md`에 절차가 들어 있으며, 이 문서(§3.5, §5.1)가 항상 우선한다.

### 5.2 Query (질문)
사용자가 위키에 질문하면:

1. **index.md를 먼저 읽고** 관련 페이지를 찾는다 (수백 페이지 규모까지 충분).
2. 관련 MOC도 확인 — 큐레이션된 진입점이 있을 수 있음.
3. 페이지를 읽고 종합. 항상 `[[wikilink]]`로 인용.
4. 답이 재사용 가치가 있으면 `wiki/synthesis/`에 페이지로 저장하고 사용자에게 알림.
   - 비교표, 분석, 발견한 연결, 차트 등.
5. log.md에 기록:
   ```
   ## [YYYY-MM-DD HH:MM] query | <질문 한 줄 요약>
   - 참조: [[page-a]], [[page-b]]
   - 산출: [[synthesis-page]] (있으면)
   ```

### 5.3 Lint (건강 검진)
사용자가 "lint 해줘" / `/lint` / "위키 점검해줘"라고 하면 볼트 건강검진을 수행한다. **raw/ 폴더는 어떤 경우에도 수정하지 않는다** — 발견 사항은 리포트에만 기록.

**검사 항목과 자동 수정 정책**:

| 카테고리 | 정의 | 자동 수정 | 사용자 결정 |
|---|---|---|---|
| **broken link** | `[[wikilink]]`가 어떤 파일과도 매칭 안 됨 | 고신뢰 매칭(파일명 정확/슬러그 변형/aliases/표시텍스트 일치)은 자동으로 재연결 | 저신뢰(내용 유사도) 후보·후보 없음은 제안 |
| **frontmatter 누락** | `title/type/created/updated/tags` 중 빠진 것 | 구조 필드(title/type/created/updated)는 파일명·폴더·mtime으로 자동 채움. `tags`도 인용 소스/링크된 페이지/이웃 합의가 있으면 자동 채움 (기존 vocabulary에서만) | 추론 불가한 `tags`, `sources` 보강은 제안만 |
| **stale** | 콘텐츠 기반: placeholder 본문, 모든 인용 소스 부재, 모든 outgoing link broken | **자동 수정 없음** | 항상 사용자에게 삭제/유지/리팩토 결정 요청 |
| **orphan** | 어떤 wiki/moc 파일도 가리키지 않는 페이지 (index.md 카탈로그 링크는 제외, MOC가 가리키면 orphan 아님) | **자동 수정 없음, 삭제 절대 X** | 연결 후보를 제안만 |

**리포트**: `wiki/synthesis/lint-YYYY-MM-DD.md` 에 ✅ 수정됨 / ⚠️ 결정 필요 / raw 발견 사항 섹션으로 작성. 자동 수정과 사용자 승인 후 적용된 수정 **모두 ✅ 섹션에 기록**해 추적 가능하게 한다. log.md엔 한 줄 요약.

`/lint` 슬래시 명령은 `.claude/skills/lint/SKILL.md`에 절차가 들어 있으며, 이 문서(§5.3)가 항상 우선한다.

### 5.4 Tag (raw 분류)
사용자가 "tag 해줘" / `/tag` / "raw 태그 정리해줘"라고 하면 raw 파일의 frontmatter `tags`만 빠르게 채워 분류한다. 위키 승격은 하지 않는다 (그건 §5.1 ingest의 일).

1. **대상 선별**: `raw/` 아래 `.md` 파일 중
   - `ingested: true` → 제외 (이미 처리됨)
   - `tags`가 없거나, 빈 리스트이거나, `["clippings"]`만 있는 파일 → 대상
   - 그 외는 이미 분류된 것으로 간주
2. **기존 태그 풀 수집**: `wiki/`, `moc/`, `raw/`의 `tags` 값을 모아 빈도순. `clippings`, `moc/*`는 후보에서 제외.
3. **태그 추론**: 파일별로 제목/첫 문단/헤더 기준으로 기존 태그 풀에서 2-5개 매칭. 부족하면 신규 태그 후보(영문 소문자+하이픈, 짧게) 제안.
4. **제안표 → 사용자 승인**: 파일×제안 태그×신규여부 표로 보여주고 일괄 승인 받는다.
5. **적용**: raw 파일 frontmatter의 `tags` 필드만 갱신 (YAML 리스트 형식). 본문/다른 메타/파일 위치는 불변.
6. **log.md 기록**:
   ```
   ## [YYYY-MM-DD HH:MM] tag | N개 파일 태그 부여
   - 처리: [[raw/...]], ...
   - 신규 태그: angular, frontend, ...
   - 보류: ... (있으면)
   ```

`/tag` 슬래시 명령은 `.claude/skills/tag/SKILL.md`에 절차가 들어 있으며, 이 문서(§1, §3.5, §5.4)가 항상 우선한다.

## 6. log.md 포맷

append-only. 항상 `## [YYYY-MM-DD HH:MM] <op> | <title>` 형식 시작.
```bash
grep "^## \[" log.md | tail -10    # 최근 10개 작업
grep "ingest" log.md               # 모든 ingest
```

## 7. 사용자가 LLM에게 기대하는 것
- 사용자는 소스 큐레이션, 탐색, 좋은 질문을 던지는 데 집중.
- LLM은 요약, 교차참조, 파일링, 부기(bookkeeping) — 사람이 지루해하는 모든 것.
- 한 번의 ingest에서 10개 이상의 파일을 건드리는 것이 정상. 두려워 말 것.
- 모순·불확실성을 숨기지 말고 명시적으로 기록.

## 8. 진화
이 스키마는 고정이 아닙니다. 도메인이 명확해지고 패턴이 보이면 사용자와 함께 이 문서를 수정합니다. 변경 시 log.md에 `schema-update` 항목 추가.
