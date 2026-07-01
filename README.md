# llm-wiki-indong

Karpathy의 **LLM-Wiki** 개념을 따라 LLM이 직접 마크다운 위키를 작성·관리하는 영속적 개인 지식 베이스. RAG처럼 매번 원문을 재추출하는 대신, 새 소스가 들어올 때 위키에 통합하여 교차참조·합성이 미리 구성되도록 한다.

## Quick start

```bash
# 1. 원문 추가
cp ~/Downloads/some-article.md llm-wiki/raw-sources/2026-05-25-some-article.md

# 2. 인제스트 (Claude Code로 위키 갱신)
#    → 영향받는 wiki/ 페이지 10~15개 자동 업데이트

# 3. 쿼리
#    → wiki/에 질문하면 인용과 함께 답변 합성
```

## 디렉토리

- `llm-wiki/raw-sources/` — 변경 불가능한 원문
- `llm-wiki/wiki/` — LLM이 관리하는 위키 페이지
- `llm-wiki/schema/` — 인제스트·쿼리·린트 규칙

## 참고

- [Karpathy LLM-Wiki gist](https://gist.github.com/karpathy)
- [GeekNews 정리](https://news.hada.io/topic?id=28208)
