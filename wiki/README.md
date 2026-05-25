# wiki/

LLM이 작성·유지하는 모든 페이지. **사용자는 보통 직접 편집하지 않습니다** (읽고 질문하고, 잘못된 부분은 LLM에게 고치라고 지시).

## 하위 디렉터리

| 폴더 | 무엇을 담나 | 예시 파일명 |
|---|---|---|
| `sources/` | 원본 소스 1개당 1페이지 (요약·인용·등장 엔티티) | `2026-05-25-as-we-may-think.md` |
| `entities/` | 인물·조직·제품·장소 | `vannevar-bush.md` |
| `concepts/` | 아이디어·이론·용어 | `memex.md`, `associative-trails.md` |
| `topics/` | 주제 단위 종합 페이지 (여러 소스를 가로지름) | `personal-knowledge-management.md` |
| `synthesis/` | 비교·분석·통찰 (쿼리에서 파생 가능) | `memex-vs-modern-pkm.md` |

## 페이지 작성 규칙
- 모든 페이지에 [[../CLAUDE#3-파일-컨벤션|frontmatter]] 필수.
- 처음 등장하는 엔티티/개념은 `[[wikilink]]`로 연결.
- 주장에는 출처 표기: `... 라고 한다 ([[../wiki/sources/2026-05-25-as-we-may-think]])`.
- 모순은 숨기지 않고 명시.

자세한 규약은 [[../CLAUDE]] 참고.
