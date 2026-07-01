---
title: Ingest (인제스트)
tags: [operation, llm-wiki]
sources:
  - 2026-04-04-geeknews-llm-wiki-summary.md
updated: 2026-05-25
status: draft
---

# Ingest

새 원문 1개를 [[raw-sources-layer]]에 추가했을 때, 영향받는 [[wiki-layer|위키 페이지]] 10~15개를 자동 갱신하는 작업.

## 흐름

1. `raw-sources/` 에 새 파일 추가 (`YYYY-MM-DD-title.md`)
2. Claude Code에게 인제스트 요청
3. LLM이 [[schema-layer|스키마]]를 참조해:
   - 관련 위키 페이지 탐색
   - 새 정보 통합 (단순 append 아님 — 모순 해결, 교차참조 갱신)
   - 새 주제면 신규 페이지 생성
4. 변경된 페이지의 `sources:` 프론트매터에 원문 파일명 추가
5. 변경된 페이지의 `updated:` 갱신

## 비용

LLM 호출 ≈ 영향받는 페이지 수 × 1~2 (탐색 + 수정). 단일 원문 인제스트가 비싼 작업이라 [[query|쿼리]] 비용을 절감하는 트레이드오프.

## 주의

- 원문 자체는 절대 수정 금지 — 추적성 깨짐
- 같은 사실이 여러 페이지에 중복되면 [[lint]]에서 검출됨
