# raw/

원본 소스를 두는 곳. **LLM은 본문을 읽기만 합니다.**
예외: 프론트메터의 `ingested` / `ingested_at` / `ingested_to` 세 필드만 LLM이 갱신할 수 있습니다 ([[../CLAUDE#3-5-raw-파일-프론트메터-ingest-체크박스|CLAUDE.md §3.5]] 참조).

## 무엇을 넣나
- 기사 (Obsidian Web Clipper로 저장한 .md)
- PDF (논문, 리포트)
- 직접 작성한 노트, 일지
- 팟캐스트/영상 transcript
- 이미지·스크린샷 → `raw/assets/`

## 추천 파일명
- `YYYY-MM-DD-<slug>.md` — 날짜 prefix로 시간순 정렬
- 예: `2026-05-25-as-we-may-think.md`

## 옵시디언 설정 팁
- **Settings → Files and links → Attachment folder path**: `raw/assets`
- **Settings → Hotkeys → "Download attachments for current file"**: 단축키 지정
- Web Clipper로 기사 저장 후 단축키 누르면 이미지가 `raw/assets/`로 다운로드됨.

## 프론트메터 (ingest 체크박스)

새 파일을 둘 때 다음 필드가 없으면 LLM이 ingest 직전에 자동으로 `ingested: false`를 채워줍니다. 직접 미리 둬도 됩니다.

```yaml
---
title: ...
source: ...
ingested: false        # 옵시디언 Checkbox 호환
ingested_at:           # 처리되면 LLM이 채움
ingested_to:           # 처리되면 LLM이 채움 (소스 페이지 위키링크)
---
```

옵시디언에서 미처리 소스를 보려면 Dataview:
```dataview
TABLE file.mtime AS modified
FROM "raw"
WHERE ingested = false
SORT file.mtime DESC
```

## 사용 흐름
1. 여기 파일을 떨어뜨린다.
2. LLM에게 "이거 ingest 해줘" 또는 `/ingest`라고 한다.
3. LLM이 [[../wiki/]] 아래에 요약·엔티티·개념 페이지를 만들고 [[../index]], [[../log]], 관련 [[../moc/HOME|MOC]]를 갱신한 뒤 해당 raw 파일의 `ingested`를 `true`로 체크한다.
