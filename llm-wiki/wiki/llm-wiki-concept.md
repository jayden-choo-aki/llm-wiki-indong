---
title: LLM-Wiki 개념
tags: [llm, knowledge-management, core-concept]
sources:
  - 2026-04-04-karpathy-llm-wiki-gist.md
  - 2026-04-04-geeknews-llm-wiki-summary.md
updated: 2026-05-25
status: stable
---

# LLM-Wiki 개념

[[andrej-karpathy]]가 제안한 **LLM이 직접 마크다운 위키를 작성·관리하는 영속적 지식 축적 모델**.

새 소스가 들어올 때마다 위키에 통합되어 [[cross-reference|교차참조]]와 [[synthesis|합성]]이 미리 구성된다. [[rag-vs-llm-wiki|RAG와의 차이]] 참조.

## 3계층 아키텍처

1. **[[raw-sources-layer|원문]]** — 변경 불가능한 소스
2. **[[wiki-layer|위키]]** — LLM이 관리하는 마크다운
3. **[[schema-layer|스키마]]** — 작업 방식 정의

## 주요 작업

- [[ingest|Ingest]] — 새 소스 → 영향받는 10~15개 페이지 갱신
- [[query|Query]] — 위키 대상 질문 → 인용과 함께 답변
- [[lint|Lint]] — 모순·고아·끊긴 링크 검사

## 4가지 장점 (Karpathy)

1. **명시성** — 지식이 눈에 보임
2. **데이터 소유권** — 로컬 저장
3. **파일 우선** — 마크다운 등 범용 포맷
4. **AI 선택 자유** — 모델 교체 가능

## 우려 사항

- [[model-collapse|모델 붕괴]]
- [[context-window-limit|컨텍스트 한계]]
- [[cognitive-loss|인지 손실]]

## 실제 사례

- [[farzapedia]] — 일기·메모 2,500개 → 위키 400페이지
