---
title: Lint (린트)
tags: [operation, llm-wiki, quality]
sources:
  - 2026-04-04-geeknews-llm-wiki-summary.md
updated: 2026-05-25
status: draft
---

# Lint

위키 품질 유지를 위한 정기 검사.

## 검사 항목

1. **모순(Contradictions)** — 같은 사실이 여러 페이지에서 다르게 진술됨
2. **고아 페이지(Orphan pages)** — 어느 페이지에서도 위키링크되지 않음
3. **끊긴 링크(Broken links)** — `[[X]]` 가리키는 페이지가 없음
4. **누락된 교차참조** — 관련 주제인데 서로 링크 안 됨
5. **출처 누락** — `sources:` 프론트매터에 원문 파일 미기재

## 실행 주기

- 인제스트 직후 (영향 페이지만 부분 린트)
- 주 1회 전체 린트 권장

## 결과 처리

린트 보고서 → 사람이 검토 → 수정 또는 무시 결정. 자동 수정은 [[model-collapse|모델 붕괴]] 위험 때문에 비권장.
