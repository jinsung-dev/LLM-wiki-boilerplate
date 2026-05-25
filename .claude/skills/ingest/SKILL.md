---
name: ingest
description: LLM Wiki 볼트에서 `raw/` 폴더의 소스 파일을 읽어 `wiki/` 아래에 요약·엔티티·개념·MOC 페이지를 생성·갱신합니다. 사용자가 "ingest 해줘", "/ingest", "raw 처리해줘"라고 하거나, raw 폴더에 새 파일이 있을 때 호출하세요. 작업 후 raw 파일 프론트메터의 `ingested` 체크박스를 true로 갱신해야 합니다.
---

# Ingest Skill

이 스킬은 [[CLAUDE.md]] §5.1 "Ingest" 절차를 실행합니다. 위키 스키마와 충돌하면 **CLAUDE.md가 항상 우선**합니다.

## 0. 사전 확인

1. 현재 위치가 LLM Wiki 볼트 루트(`CLAUDE.md`, `index.md`, `log.md`, `raw/`, `wiki/`, `moc/`가 함께 있는 곳)인지 확인.
2. `raw/` 폴더의 파일 목록을 본다 (`raw/README.md`, `raw/assets/`는 제외).
3. 각 파일의 프론트메터에서 `ingested` 필드를 확인:
   - 없으면 → `ingested: false`를 추가 (raw 파일의 프론트메터 수정은 이 필드/관련 필드에 한해서만 허용).
   - `false` → ingest 대상.
   - `true` → 이미 처리됨. 사용자가 "다시 ingest" 또는 "재처리"를 명시하지 않는 한 건너뛴다.
4. 처리할 파일이 여러 개면 사용자에게 목록을 보여주고 어떤 것부터 진행할지 또는 전부 일괄 처리할지 확인.

## 1. 소스 읽기

- 파일을 끝까지 읽는다. 너무 길면 핵심 섹션을 식별해 우선 읽는다.
- 본문에 참조된 이미지가 `raw/assets/`에 있고 텍스트만으로 부족하면 별도로 본다.
- 외부 링크는 위키 안의 인용이 명확해지는 데 도움이 될 때만 WebFetch.

## 2. 사용자 확인 (선택)

- 핵심 takeaway 3-5개를 한국어로 짧게 제시하고 강조점을 묻는다.
- 자명한 소스(짧은 공식 문서 등)거나 사용자가 "그냥 처리해"라고 했으면 생략 가능.

## 3. 소스 페이지 작성

경로: `wiki/sources/YYYY-MM-DD-<slug>.md`

- `YYYY-MM-DD`는 raw 파일의 `created` 또는 발행일. 둘 다 없으면 오늘 날짜.
- `<slug>`는 영문 소문자 + 하이픈.

프론트메터:
```yaml
---
title: <원본 제목>
type: source
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [<도메인 태그>, ...]
raw: "[[../../raw/<원본 파일명 (확장자 제외)>]]"
source_url: <원본 URL이 있으면>
author: [...]
published: <발행일이 있으면>
---
```

본문 구조:
1. **요약** (1-3 문단) — 무엇에 대한 글이고 왜 중요한지.
2. **핵심 인용** — 원문에서 그대로 발췌한 인용 2-5개 (`> ` blockquote + 위치/섹션 표시).
3. **등장 엔티티** — `[[wiki/entities/...]]` 위키링크 나열.
4. **등장 개념** — `[[wiki/concepts/...]]` 위키링크 나열.
5. **관련 페이지** — 관련 topic/synthesis가 있으면 링크.

## 4. 엔티티·개념 페이지 생성/갱신

- 새 엔티티 → `wiki/entities/<slug>.md`
- 새 개념 → `wiki/concepts/<slug>.md`
- 기존 페이지가 있으면 새 정보를 통합. 기존 주장과 모순되면 `> 주장 A ([[source-1]]) vs. 주장 B ([[source-2]])` 형태로 명시.
- 모든 주장 끝에 `([[source-page]])` 인용 표기.

프론트메터(공통):
```yaml
---
title: ...
type: entity | concept
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [...]
sources: ["[[YYYY-MM-DD-source-slug]]", ...]
aliases: [...]
---
```

## 5. topic / synthesis 갱신

- 이 소스가 기존 topic에 새 정보를 추가하면 해당 topic 페이지 갱신.
- 여러 소스가 모이면서 비교·분석 가치가 생기면 `wiki/synthesis/`에 페이지 제안.

## 6. index.md 갱신

새로 생긴 페이지 모두를 카테고리별로 카탈로그에 추가. "아직 없음." 줄이 있으면 제거하고 실제 링크로 치환.

## 7. MOC 갱신

1. 이 소스가 어떤 도메인 MOC에 속하는지 판단.
2. 해당 MOC가 있으면 적절한 섹션에 한 줄 맥락과 함께 링크 추가.
3. 없으면 사용자에게 "이런 이름의 MOC를 새로 만들까요?"라고 묻고 승인받은 뒤 `moc/<domain>.md` 생성.
4. `moc/HOME.md`의 "최근 추가" / "도메인 MOC" 섹션도 갱신.

## 8. raw 파일 프론트메터 체크 갱신 (필수)

성공적으로 ingest가 끝나면 raw 파일의 프론트메터를 다음과 같이 갱신:

```yaml
---
... (기존 필드 유지)
ingested: true
ingested_at: YYYY-MM-DD
ingested_to: "[[YYYY-MM-DD-source-slug]]"
---
```

**중요한 제약**:
- 본문(frontmatter 아래)은 절대 수정하지 않는다 — raw는 불변.
- 위 세 필드 외 다른 프론트메터 필드도 수정하지 않는다.
- 이미 `ingested: true`인 파일을 재처리하면 `ingested_at`를 갱신하고 새 소스 페이지가 생겼다면 `ingested_to`도 갱신.

## 9. log.md에 기록

`log.md` 끝에 append:

```
## [YYYY-MM-DD HH:MM] ingest | <Source Title>
- raw: [[raw/<원본 파일명>]]
- 추가: [[YYYY-MM-DD-source-slug]]
- 갱신: [[page-a]], [[page-b]]
- 신규 엔티티: [[entity-x]]
- 신규 개념: [[concept-y]]
- MOC: [[moc/<domain>]]에 추가 (또는: 신규 도메인 MOC 제안)
- 모순/이슈: ... (없으면 생략)
```

시각은 시스템의 현재 시각.

## 10. 최종 보고

사용자에게:
- 만든 페이지 목록 (카테고리별)
- 갱신한 페이지 목록
- MOC 변경
- 모순/누락된 정보가 있다면 명시
- 다음 ingest 후보 (raw에 `ingested: false`가 더 있으면)

## 체크리스트

```
[ ] raw 파일 읽기 완료
[ ] (필요시) 사용자 확인
[ ] wiki/sources/ 페이지 생성
[ ] 엔티티/개념 페이지 생성·갱신
[ ] topic/synthesis 갱신 (해당 시)
[ ] index.md 갱신
[ ] MOC 갱신
[ ] raw 프론트메터 ingested 체크
[ ] log.md append
[ ] 사용자에게 보고
```

여러 raw 파일을 한꺼번에 처리할 때도 **파일 단위로** 위 절차를 반복하고 각각 log.md에 별도 항목으로 기록.
