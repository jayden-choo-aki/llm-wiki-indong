# schema/

**LLM의 작업 방식을 정의하는 설정 문서.** [[ingest]] / [[query]] / [[lint]] 동작을 여기서 규정한다.

## 구성

- `ingest-rules.md` — 새 원문 들어왔을 때 어떻게 위키를 갱신할지
- `query-rules.md` — 위키 쿼리 시 인용·합성 정책
- `lint-rules.md` — 무엇을 모순·고아로 볼지 정의
- `taxonomy.md` — 태그·카테고리 분류 체계 (선택)

## 운영 원칙

- 스키마 변경은 위키 전체에 파급 효과 → PR/리뷰 권장
- 스키마는 사람이 작성하고 LLM은 따른다 (역할 반전 금지)
- 스키마 자체는 [[raw-sources-layer|원문]]도 [[wiki-layer|위키]]도 아님 — 별도 계층
