---
title: Query (쿼리)
tags: [operation, llm-wiki]
sources:
  - 2026-04-04-geeknews-llm-wiki-summary.md
updated: 2026-05-25
status: draft
---

# Query

[[wiki-layer|위키]]에 대고 자연어 질문 → 인용과 함께 답변 합성.

## 흐름

1. 인덱스(파일 트리 + 프론트매터)에서 관련 페이지 후보 선정
2. 선정된 페이지만 LLM 컨텍스트에 로드
3. 답변 합성, 인용 출처는 `sources:` 프론트매터 통해 [[raw-sources-layer|원문]]까지 역추적

## RAG와의 차이

- RAG: 원문 청크 → 매번 새로 합성
- LLM-Wiki Query: 이미 합성된 위키 페이지 → 즉시 응답

## 컨텍스트 한계 대응

위키 규모가 [[context-window-limit|컨텍스트 한계]]를 넘으면 인덱스 기반 탐색 필수. [[farzapedia|Farzapedia]] 사례 (400페이지)에서는 Claude Code가 파일 트리 탐색 → 필요 페이지만 로드하는 방식 사용.
