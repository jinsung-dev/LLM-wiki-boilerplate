---
name: lint
description: 위키 볼트 전체 건강검진을 수행하고 자동 수정 가능한 항목은 즉시 수정, 판단이 필요한 항목은 리포트로 정리해 사용자 결정을 받습니다. 사용자가 "lint 해줘", "/lint", "위키 점검해줘", "건강검진"이라고 할 때 호출하세요. 검사 항목 — broken link, frontmatter 누락, stale, orphan. raw/ 폴더는 어떤 경우에도 수정하지 않습니다 (스캔 대상엔 포함되지만 발견 사항은 리포트에만 기록).
---

# Lint Skill

이 스킬은 [[CLAUDE.md]] §5.3 "Lint" 절차를 실행합니다. 위키 스키마와 충돌하면 **CLAUDE.md가 항상 우선**합니다.

## 핵심 원칙 (절대 위반 금지)

1. **raw/ 폴더는 수정하지 않는다.** 본문은 물론 frontmatter도 손대지 않는다. raw에서 broken link 등이 발견되어도 리포트에만 기록한다. (단, `ingest`/`tag` 스킬이 별도로 호출됐을 때만 §3.5 규약에 따라 정해진 필드를 수정함 — lint에서는 절대 X.)
2. **삭제 자동화 금지.** 자동 수정은 "추가/연결/보완"에만 적용. 파일 삭제는 무조건 사용자 승인 필요.
3. **모든 자동 수정은 리포트의 "수정됨" 섹션에 기록.** 어떤 파일에서 어떤 필드가 어떻게 바뀌었는지 추적 가능해야 한다.

## 자동 수정 vs 사용자 결정 정책

| 카테고리 | 자동 수정 조건 | 사용자 결정 필요 |
|---|---|---|
| **broken link** | 고신뢰 매칭(파일명 정확/슬러그 변형/aliases/표시텍스트 일치) | 저신뢰 매칭(내용 유사도만), 후보 없음 |
| **frontmatter 누락** | 구조 필드(title/type/created/updated) 채움, tags 추론 가능 시 채움 | 추론 불가한 tags, 누락된 sources 보강 |
| **stale** | 자동 수정 없음 | 항상 사용자에게 삭제/유지/리팩토 결정 요청 |
| **orphan** | 자동 수정 없음 | 연결 후보를 제안만, 삭제는 절대 X |

## 0. 사전 확인

1. 볼트 루트(`CLAUDE.md`, `index.md`, `log.md`, `raw/`, `wiki/`, `moc/`)인지 확인.
2. 오늘 날짜로 리포트 파일 경로를 결정: `wiki/synthesis/lint-YYYY-MM-DD.md`. 같은 날 두 번째 실행이면 `-2`, `-3` 접미사.
3. 검사 대상 수집 (스캔용):
   - **수정 가능**: `wiki/**/*.md`, `moc/**/*.md`, 루트의 `index.md` (CLAUDE.md, log.md, README.md는 스키마/메타 파일이므로 스캔만 하고 수정하지 않음)
   - **스캔만**: `raw/**/*.md` (broken link 발견해도 리포트에만)
4. 각 .md 파일의 (a) frontmatter, (b) 모든 `[[wikilink]]`, (c) 본문 길이, (d) 인용된 sources를 메모리에 인덱싱.

## 1. broken link 검사

### 1a. 추출
모든 `[[...]]` 패턴 수집. 옵시디언 wikilink 변형:
- `[[name]]`
- `[[name|display]]`
- `[[path/to/name]]`
- `[[name#heading]]`
- `[[name#heading|display]]`

`name` 부분만 정규화해서 타겟으로 본다 (`#heading`은 떼어냄). 코드블록 안 `[[...]]`는 제외 (false positive 방지).

### 1b. 해상도
각 타겟에 대해 매칭되는 파일을 찾는다. 매칭 순서(위에서 아래로 시도):

1. **경로 정확 일치**: `wiki/concepts/memex.md` ↔ `[[wiki/concepts/memex]]`
2. **basename 정확 일치**: `[[memex]]` ↔ 어떤 폴더든 `memex.md` 하나만 있으면 매칭
3. **aliases 일치**: 어떤 페이지의 frontmatter `aliases: [...]`에 타겟이 들어있으면
4. **슬러그 변형**: 하이픈 ↔ 공백, 대소문자 무시 (`Vannevar Bush` ↔ `vannevar-bush.md`)
5. **표시 텍스트**: `[[name|display]]`에서 `display`도 슬러그/aliases와 비교

매칭 결과를 신뢰도로 분류:
- **고신뢰** (1~4 + 5의 명확한 슬러그 일치, 후보 1개): **자동 수정 대상**
- **저신뢰** (내용/제목 유사도로 추론한 단일 후보, 또는 후보 ≥ 2): **제안**
- **후보 0**: **고아 링크** → 리포트에 기록

### 1c. 자동 수정 적용
고신뢰 매칭은 즉시 Edit으로 치환. 단:
- raw/ 안 파일에 있는 broken link는 **수정하지 않는다**. 리포트에만 기록.
- 치환 시 표시 텍스트(`|display`)는 보존: `[[wrong-slug|보이는 이름]]` → `[[correct-slug|보이는 이름]]`
- 같은 파일에 여러 개 broken link가 있으면 한 번에 모아 Edit으로 처리해서 라인 충돌 방지.

## 2. frontmatter 검사

각 위키/MOC 페이지에 대해 §3 의 필수 필드(`title`, `type`, `created`, `updated`, `tags`)를 검사.

### 2a. 구조 필드 자동 채움
- **title 누락**: 파일명에서 추론 (날짜 prefix 제거, 하이픈→공백, 첫 글자 대문자 유지)
- **type 누락**: 폴더 위치로 결정
  - `wiki/sources/*` → `source`
  - `wiki/entities/*` → `entity`
  - `wiki/concepts/*` → `concept`
  - `wiki/topics/*` → `topic`
  - `wiki/synthesis/*` → `synthesis`
  - `moc/*` → `moc`
- **created 누락**: 파일 시스템 mtime의 날짜 부분 (`stat -f %SB -t %F` 또는 첫 commit 추정)
- **updated 누락**: 오늘 날짜
- **tags 키 자체 누락**: 빈 리스트로 추가

### 2b. tags 추론 채움
`tags`가 빈 리스트(`[]`)이거나 키만 있는 경우, 다음 신호로 추론:
1. **인용된 sources**: 해당 소스 페이지의 tags 값 → 후보
2. **링크된 페이지**: 본문에서 자주 `[[link]]`되는 페이지들의 tags → 후보
3. **같은 폴더 이웃**: 같은 폴더 내 다른 페이지에서 자주 쓰는 tags → 후보
4. 위 세 신호에서 **2개 이상의 출처가 동의하는 태그**만 채움 (단일 출처는 보류)

추론된 태그 개수 0개면 보류, 1~5개면 채움. 신규 태그는 만들지 않음 — 이미 볼트 vocabulary에 있는 태그에서만 고름.

### 2c. 그 외 자동 수정 안 함
`sources`, `aliases`는 추측이 위험하므로 누락이어도 자동 채움 X. 리포트에 "권장 보강" 항목으로만.

## 3. stale 검사 (콘텐츠 기반)

다음 신호 중 하나라도 강하면 stale 후보:
- 본문이 < 200자이면서 의미 있는 wikilink가 0개
- 인용된 모든 sources가 (a) 파일이 없거나 (b) `*아직 없음*` 같은 자리표시자만 가짐
- 본문이 `*아직 없음.*`, `TODO`, `Coming soon` 등 자리표시자뿐
- 모든 outgoing link가 broken (1단계에서 해소 안 된 것)
- frontmatter `updated`와 `created`가 같고 본문이 placeholder

자동 수정 없음. 각 stale 후보에 대해 리포트에 사유 명시 + 사용자에게 일괄 질문:
- "삭제" / "유지" (placeholder 의도) / "리팩토 — 무엇을 채워야 하는지 메모"

사용자 응답 받은 뒤 삭제하기로 한 파일은 Bash `rm`으로 제거. 삭제도 리포트 "수정됨" 섹션에 기록.

## 4. orphan 검사

**orphan 정의**: 다른 .md 파일에서 `[[link]]`로 가리키지 않는 페이지. 단:
- `index.md`만 가리키는 것 → 여전히 orphan (카탈로그는 자동 생성이라 의미적 연결로 안 침)
- `moc/**`이 한 번이라도 가리키면 → orphan **아님**
- `wiki/**`이 가리키면 → orphan 아님

orphan 후보 각각에 대해 연결 후보를 추천:
- 같은 폴더 이웃 (가장 가까운 의미)
- 같은 tags를 공유하는 페이지
- 본문에서 등장 가능했지만 링크 안 된 엔티티/개념 페이지

**자동 수정 없음. 삭제 절대 없음.** 리포트에 "이 페이지에 들어올 수 있는 inbound link 후보" 형태로 제안만. 사용자가 승인한 inbound link 추가는 lint가 적용해도 됨(이건 "연결 추가"라 안전).

## 5. 리포트 작성

경로: `wiki/synthesis/lint-YYYY-MM-DD.md` (같은 날 N번째면 `-N` 접미사).

```markdown
---
title: Lint Report YYYY-MM-DD
type: synthesis
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [lint, report]
---

# Lint Report — YYYY-MM-DD HH:MM

> 자동 수정된 항목은 ✅, 사용자 결정이 필요한 항목은 ⚠️.

## 요약
- 스캔: <wiki M개> / <moc K개> / <raw R개>
- 자동 수정: broken link X건, frontmatter Y건
- 사용자 결정 필요: stale N개, 저신뢰 broken link P개, orphan Q개

## ✅ 수정됨 (자동)

### broken link (X건)
- [[file-a]]: `[[wrong]]` → `[[right]]` (매칭: basename 정확 일치)
- ...

### frontmatter (Y건)
- [[file-b]]: `type` 추가 (concept, 폴더 기반), `updated` 추가 (오늘)
- [[file-c]]: `tags` 추가 [angular, frontend] (소스 [[2026-05-26-...]] 및 이웃 페이지에서 합의)
- ...

## ⚠️ 결정 필요

### 저신뢰 broken link (P건)
| 위치 | 깨진 링크 | 후보 | 신뢰도 |
|---|---|---|---|
| [[file-x]] | `[[memex]]` | [[wiki/concepts/memex-concept]] (내용 유사도 0.72) | 저 |

### 후보 없는 broken link (Z건) — 작성 필요
- [[file-y]]: `[[vannevar-bush]]` — 어떤 파일도 일치하지 않음. 새 엔티티 페이지 작성 필요?

### stale (N개)
- [[file-z]]: 본문 placeholder만, 모든 인용 소스 부재. → **삭제 / 유지 / 리팩토** 중 선택
- ...

### orphan (Q개)
- [[file-w]]: 어떤 페이지도 가리키지 않음. 연결 후보:
  - [[neighbor-a]] (같은 폴더)
  - [[neighbor-b]] (공통 태그)

## raw/ 발견 사항 (수정하지 않음)
- [[raw/...]]: broken link `[[...]]` — raw는 불변이라 그대로 둠. 참고만.
```

## 6. 사용자 결정 호출

리포트를 보여준 뒤 **⚠️ 섹션을 항목별로** 사용자에게 묻는다:

1. **저신뢰 broken link**: 각 항목에 대해 "이 후보로 연결할까요?" — 일괄 yes/개별 수정/skip.
2. **후보 없는 broken link**: "새 페이지를 만들까요, 링크를 평문으로 바꿀까요, 무시할까요?"
3. **stale**: 각 항목에 대해 삭제/유지/리팩토 — 묶어서 한 번에 결정 받기.
4. **orphan**: 어느 연결 후보를 추가할지. (없으면 그대로 두기도 OK.)

응답 수렴이 되면 다음 단계로.

## 7. 사용자 결정 반영

사용자가 승인한 변경을 적용:
- broken link 치환 (저신뢰 → 사용자 확인됨 → 적용)
- stale 삭제 (Bash `rm` — raw/ 아닌지 한 번 더 확인)
- orphan inbound link 추가 (지정된 페이지에 한 줄 추가)

각각 리포트의 **✅ 수정됨** 섹션에 추가로 append (한 번 더 Edit으로 갱신). "사용자 승인 후 적용"이라고 명시.

## 8. log.md에 한 줄 요약

```
## [YYYY-MM-DD HH:MM] lint | 자동 X건 수정, Y건 사용자 결정
- 리포트: [[wiki/synthesis/lint-YYYY-MM-DD]]
- 자동: broken link A건, frontmatter B건
- 사용자 결정: stale 삭제 C건, orphan 연결 D건, 저신뢰 broken link E건
- raw 발견: F건 (수정 안 함)
```

## 9. 최종 보고

사용자에게:
- 리포트 위치 ([[wiki/synthesis/lint-YYYY-MM-DD]])
- 자동 수정 총 건수
- 사용자 결정으로 추가 수정된 건수
- 남은 보류 항목 (있으면)

## 체크리스트

```
[ ] 볼트 루트 확인
[ ] 검사 대상 인덱싱 (frontmatter, wikilinks, 본문 길이, sources)
[ ] broken link 추출·해상도·고신뢰 자동 수정
[ ] frontmatter 누락 자동 보완 (구조 필드 + tags 추론)
[ ] stale 후보 식별 (콘텐츠 기반)
[ ] orphan 후보 식별 + 연결 제안
[ ] 리포트 파일 작성 (wiki/synthesis/lint-YYYY-MM-DD.md)
[ ] 사용자에게 ⚠️ 섹션 결정 요청
[ ] 사용자 결정 반영 + 리포트 "수정됨" 갱신
[ ] log.md append (한 줄 요약)
[ ] 사용자에게 최종 보고
[ ] raw/ 파일은 한 번도 수정하지 않았는지 자체 점검
```

## 자주 만나는 케이스

- **볼트가 거의 비어있을 때**: orphan/stale 거의 없음, broken link도 적음. "건강함" 보고 후 빠르게 종료.
- **리포트 파일 자체가 다음 lint에서 orphan**: lint 리포트는 의도된 단발 산출물이므로 orphan 판정에서 제외 (tag `lint` 또는 파일명 `lint-YYYY-MM-DD` 패턴 매칭).
- **CLAUDE.md/README.md/log.md**: 스키마·메타 파일은 frontmatter 검사 대상에서 제외 (별도 규약).
- **MOC가 가진 광범위 링크 풀**: MOC는 의도적으로 많이 링크하므로 orphan 평가 시 inbound 카운트에 100% 인정.
