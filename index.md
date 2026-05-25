---
title: Index
type: index
updated: 2026-05-25
---

# Index

위키의 모든 페이지를 카테고리별로 나열한 카탈로그. LLM이 ingest마다 갱신합니다.
큐레이션된 네비게이션은 [[moc/HOME|HOME MOC]]을 참고하세요.

## Sources (`wiki/sources/`)
> 원본 소스별 요약 페이지. 한 소스당 한 페이지.

*아직 없음.*

## Entities (`wiki/entities/`)
> 인물·조직·제품·장소.

*아직 없음.*

## Concepts (`wiki/concepts/`)
> 아이디어·이론·용어.

*아직 없음.*

## Topics (`wiki/topics/`)
> 주제 단위 종합 페이지.

*아직 없음.*

## Synthesis (`wiki/synthesis/`)
> 비교·분석·통찰. 쿼리에서 파생된 페이지 포함.

*아직 없음.*

## MOC (`moc/`)
> 큐레이션된 네비게이션 허브.

- [[moc/HOME]] — 최상위 진입점

---

## Dataview 대안 (옵션)

Dataview 플러그인이 설치되어 있다면 위 목록을 다음과 같이 자동화할 수 있습니다:

````markdown
```dataview
TABLE updated, length(file.inlinks) AS "Inlinks"
FROM "wiki/concepts"
SORT updated DESC
```
````
