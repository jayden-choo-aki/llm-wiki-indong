# wiki/

**LLM이 생성·관리하는 위키 페이지.** 한 페이지 = 한 주제(concept) 원칙.

## 페이지 구조

각 페이지는 다음 프론트매터를 가진다:

```yaml
---
title: LLM-Wiki 개념
tags: [llm, knowledge-management]
sources:
  - 2026-04-04-karpathy-llm-wiki-gist.md
  - 2026-04-04-geeknews-llm-wiki-summary.md
updated: 2026-05-25
status: draft | stable | needs-review
---
```

본문은 `[[다른-위키-페이지]]` 형태의 위키링크로 교차참조한다.

## 명명 규칙

- 케밥 케이스: `llm-wiki-concept.md`, `rag-vs-llm-wiki.md`
- 개념 단수형: `attention-mechanism.md` (X: `attention-mechanisms.md`)

## 페이지 카테고리 예시

폴더 구조는 자유롭게. 필요해지면 분할:

```
wiki/
├── concepts/      # 핵심 개념 (llm-wiki-concept, rag-vs-llm-wiki)
├── tools/         # 도구 (obsidian, qmd, dataview)
├── people/        # 인물 (andrej-karpathy)
└── methods/       # 방법론 (ingest, query, lint)
```

## 유지 원칙

- **단일 진실 출처(SSoT)**: 같은 사실은 한 페이지에만 정의, 나머지는 위키링크
- **출처 추적성**: 모든 사실에는 `sources:` 프론트매터에 원문 파일 명시
- **린트 통과**: 모순·고아·끊긴 링크는 정기적으로 검사
