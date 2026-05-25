# LLM Wiki (Obsidian Vault)

LLM이 유지·관리하는 개인 위키. 사용자는 소스를 큐레이션하고 질문을 던지며, LLM은 모든 부기(bookkeeping)를 담당합니다.

[참고 : LLM-WIKI - 
karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

## 빠른 시작

1. **소스 추가**: `raw/`에 기사·논문·노트를 넣는다.
2. **분류**: "tag 해줘" → raw 파일에 태그가 자동으로 붙는다 (선택).
3. **승격**: "ingest 해줘" → 위키 페이지들이 자동 생성·갱신된다.
4. **탐색**: [[moc/HOME]]에서 시작하거나 [[index]]에서 모든 페이지 보기.
5. **질문**: LLM에게 위키에 대해 묻기. 좋은 답변은 `wiki/synthesis/`에 저장됨.
6. **점검**: 주기적으로 "lint 해줘" → 모순·고아·누락 페이지 보고.

## 디렉터리

- [CLAUDE.md](CLAUDE.md) — LLM 작업 규약 (스키마). 충돌 시 항상 최우선.
- [index.md](index.md) — 모든 위키 페이지의 기계적 카탈로그
- [log.md](log.md) — 시간순 작업 기록 (ingest / query / lint / tag)
- [raw/](raw/) — 원본 소스 (불변). LLM은 본문을 읽기만 함.
- [wiki/](wiki/) — LLM이 작성한 페이지 (`sources/`, `entities/`, `concepts/`, `topics/`, `synthesis/`)
- [moc/](moc/) — Map of Content 네비게이션 허브
- [.claude/skills/](.claude/skills/) — 이 볼트 전용 Claude 스킬 정의

## Claude 스킬

이 볼트에는 슬래시 명령으로 호출 가능한 3개의 전용 스킬이 정의되어 있습니다. 각 스킬은 `CLAUDE.md`의 해당 절차(§5.x)를 실행하며, 스키마와 충돌 시 `CLAUDE.md`가 우선합니다.

| 스킬 | 트리거 | 무엇을 하나 | 절차 정의 |
|---|---|---|---|
| **/ingest** | "ingest 해줘", "raw 처리해줘" | `raw/`의 미처리 소스를 읽어 `wiki/` 아래에 소스·엔티티·개념·MOC 페이지를 생성·갱신. 작업 후 raw 프론트메터의 `ingested` 체크박스를 true로 갱신. | [.claude/skills/ingest/SKILL.md](.claude/skills/ingest/SKILL.md) · [CLAUDE.md §5.1](CLAUDE.md) |
| **/tag** | "tag 해줘", "raw 태그 정리해줘" | `raw/`의 미분류 파일(태그 비어있거나 `clippings`만)에 기존 태그 풀을 우선 활용해 태그 부여. 본문/위치/다른 메타는 불변. | [.claude/skills/tag/SKILL.md](.claude/skills/tag/SKILL.md) · [CLAUDE.md §5.4](CLAUDE.md) |
| **/lint** | "lint 해줘", "위키 점검해줘", "건강검진" | broken link / frontmatter 누락 / stale / orphan 검사. 고신뢰 항목은 자동 수정, 판단이 필요한 항목은 리포트(`wiki/synthesis/lint-YYYY-MM-DD.md`)로 정리. raw/는 수정하지 않음. | [.claude/skills/lint/SKILL.md](.claude/skills/lint/SKILL.md) · [CLAUDE.md §5.3](CLAUDE.md) |

## 추천 옵시디언 설정

- **Files and links** → Attachment folder path: `raw/assets`
- **Hotkeys** → "Download attachments for current file" 단축키 지정 (예: `Ctrl+Shift+D`)
- **Plugins**:
  - Dataview (frontmatter 기반 동적 쿼리 — 미처리 raw 목록 등)
  - Marp (마크다운 슬라이드)
  - Obsidian Web Clipper 브라우저 확장 (raw에 직접 저장)

자세한 작업 규약은 [CLAUDE.md](CLAUDE.md) 참고.
