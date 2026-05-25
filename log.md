---
title: Log
type: log
updated: 2026-05-26
---

# Log

위키에서 일어난 모든 작업의 시간순 기록. Append-only.

포맷: `## [YYYY-MM-DD HH:MM] <op> | <title>`
- `<op>`: `ingest` | `tag` | `query` | `lint` | `schema-update` | `moc-update`

빠른 조회:
```bash
grep "^## \[" log.md | tail -10     # 최근 10개
grep "ingest" log.md                # ingest만
grep "2026-05" log.md               # 특정 월
```

---

## [2026-05-25 00:00] schema-update | 위키 초기화
- 생성: [[CLAUDE]] (스키마), [[README]], [[index]], [[log]], [[moc/HOME]]
- 디렉터리 구조 생성: `raw/assets/`, `wiki/{sources,entities,concepts,topics,synthesis}/`, `moc/`
- 초기 컨벤션 확립: frontmatter, wikilink, MOC, 3계층 아키텍처

## [2026-05-26 00:07] schema-update | ingest 체크박스 정책 + /ingest skill
- 추가: [[CLAUDE]] §3.5 "Raw 파일 프론트메터 (ingest 체크박스)"
- 갱신: [[CLAUDE]] §1 (LLM이 raw 프론트메터 ingest 필드만 갱신 가능 명시), §5.1 (대상 선별·raw 체크 갱신 단계 추가)
- 갱신: [[raw/README]] (프론트메터 가이드 + Dataview 예시 추가)
- 신규: `.claude/skills/ingest/SKILL.md` — `/ingest` 슬래시 명령
- 마이그레이션: 기존 raw 파일 `Anatomy of components • Angular.md`에 `ingested: false` 추가 (아직 ingest 전)

## [2026-05-26 07:45] schema-update | /lint 스킬 + §5.3 자동수정 정책 재정의
- 신규: `.claude/skills/lint/SKILL.md` — `/lint` 슬래시 명령. 검사 항목: broken link · frontmatter 누락 · stale · orphan. raw/ 절대 수정 안 함. 자동 수정은 고신뢰 broken link와 frontmatter 구조 필드 + 추론 가능한 tags. stale/orphan/저신뢰 broken link는 사용자 결정. 모든 변경은 리포트의 ✅ 수정됨 섹션에 기록.
- 갱신: [[CLAUDE]] §5.3 — 기존 7개 카테고리(모순/stale/orphan/누락 페이지/cross-ref/MOC 누락/데이터 갭, 사용자 승인 후 수정) → 새 4 카테고리(broken link/frontmatter/stale/orphan) + 자동 vs 결정 정책표로 교체. 리포트 위치 명시(`wiki/synthesis/lint-YYYY-MM-DD.md`).

## [2026-05-26 00:21] schema-update | /tag 스킬 + raw 프론트메터 tags 필드 허용
- 신규: `.claude/skills/tag/SKILL.md` — `/tag` 슬래시 명령. raw의 미분류 파일(tags 비어있거나 `["clippings"]`)에 일괄 태그 부여. 본문/다른 메타/파일 위치 불변, ingested* 필드도 불변.
- 갱신: [[CLAUDE]] §1 (raw 프론트메터에서 LLM이 갱신 가능한 필드에 `tags` 추가, ingest/tag 그룹으로 구분)
- 갱신: [[CLAUDE]] §3.5 (수정 가능 필드 규칙 명확화 — ingest 그룹과 tag 그룹)
- 추가: [[CLAUDE]] §5.4 "Tag (raw 분류)" 절차
- 갱신: [[log]] 헤더에 `tag` op 추가
