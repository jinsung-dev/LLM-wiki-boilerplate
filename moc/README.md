# moc/ — Map of Content

큐레이션된 네비게이션 허브. [[../index]]가 **모든 페이지의 기계적 카탈로그**라면, MOC는 **사람이 따라가기 좋게 큐레이션된 안내판**입니다.

## 계층
```
HOME.md                       ← 최상위 진입점 (항상 존재)
├── <domain-a>.md             ← 도메인 MOC
│   └── <sub-topic>.md        ← 하위 MOC (필요할 때만)
└── <domain-b>.md
```

## 만드는 시점
- 같은 주제의 페이지가 5개 이상 쌓이면 → 도메인 MOC 후보.
- LLM이 ingest 끝에 사용자에게 "이거 새 도메인 같은데 MOC 만들까요?" 제안.

## 작성 원칙 (요약)
1. 각 링크 옆에는 한 줄 맥락. 단순 나열 금지.
2. 의미 단위로 ## 섹션 분할 (시작점 / 엔티티 / 개념 / 종합 / 열린 질문).
3. 페이지 frontmatter `tags`에 `moc/<domain>` 추가하면 양방향 추적 가능.

전체 규약은 [[../CLAUDE#4-moc-map-of-content-규약|CLAUDE.md §4]].

## 템플릿 복사용
```markdown
---
title: <Domain> MOC
type: moc
updated: YYYY-MM-DD
tags: [moc, moc/<domain>]
---

# <Domain>

> 한 문단으로 이 도메인이 무엇이고 왜 추적하는지.

## 핵심 질문
- ...

## 시작점
- [[entry-page]] — 처음이면 여기서.

## 주요 엔티티
- [[entity-a]] — 한 줄 설명

## 핵심 개념
- [[concept-x]] — 한 줄 설명

## 종합·분석
- [[synthesis-page]] — 무엇을 분석했는지

## 열린 질문
- ...
```
