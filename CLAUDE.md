# llm-wiki-indong

> 한 줄 설명: Karpathy의 LLM-Wiki 개념을 따라 LLM이 직접 마크다운 위키를 작성·관리하는 영속적 개인 지식 베이스 (인동 개인용).

## 빌드 / 실행 / 테스트

- 빌드: `TODO`
- 실행: `TODO` (Obsidian으로 `llm-wiki/` 열기, qmd로 검색)
- 테스트: `TODO`
- 린트: `TODO` (위키 lint: 모순·고아 페이지·누락 교차참조 검사)

## 아키텍처 / 디렉토리

3계층 아키텍처 (Karpathy LLM-Wiki):

- `llm-wiki/raw-sources/` — 변경 불가능한 원문 소스 (논문·기사·메모·스크랩)
- `llm-wiki/wiki/` — LLM이 생성·관리하는 마크다운 위키 페이지
- `llm-wiki/schema/` — LLM 작업 방식 정의 (인제스트·쿼리·린트 규칙)

주요 작업:
- **Ingest**: 새 원문 추가 → 영향받는 10~15개 위키 페이지 갱신
- **Query**: 위키 대상 질문 → 인용과 함께 답변 합성
- **Lint**: 모순·고아·누락된 교차참조 검사

## 컨벤션

- 폴더명: 케밥 케이스
- 위키 파일명: 케밥 케이스 (`my-topic.md`), 한 페이지 = 한 주제
- 원문 파일명: `YYYY-MM-DD-source-title.md` (날짜 프리픽스)
- YAML 프론트매터 필수 (Dataview 활용): `title`, `tags`, `sources`, `updated`
- 교차참조: Obsidian `[[wikilink]]` 사용
- 커밋 메시지: TODO

## 조심할 점 (gotchas)

- **모델 붕괴 위험**: LLM 결과물을 다시 학습 입력으로 쓰면 품질 누적 저하 — 원문/위키 경계를 엄격히 유지
- **컨텍스트 한계**: 위키 규모가 커지면 LLM이 전체를 한 번에 볼 수 없음 — 인덱스 기반 탐색 필수
- **인지 손실 경계**: AI가 모든 정리를 담당하면 깊이 있는 사고 능력 감소 — 핵심 요약은 직접 작성 권장

---

상위 `/Users/aki/Projects/CLAUDE.md`의 공통 규칙(폴더 구조 가이드, GitHub 동기화 가이드, planning/verification 가이드 등)이 자동 적용됨.
