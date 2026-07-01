# Lint Rules

[[lint|린트]] 작업 시 검사 항목 정의.

## 1. 모순 (Contradictions)

같은 사실이 여러 위키 페이지에서 다르게 진술됨.

- 검사: 핵심 명제(숫자, 날짜, 인과관계) 추출 → 페이지 간 비교
- 출력: 모순 쌍 + 원문 출처 (사람이 판단)

## 2. 고아 페이지 (Orphans)

어느 페이지에서도 `[[X]]` 형태로 링크되지 않은 페이지.

- 검사: 전체 페이지의 위키링크 그래프 구성 → 인입 차수 0인 페이지 식별
- 예외: 의도적으로 독립된 시드 페이지는 `tags: [seed]` 부여로 제외

## 3. 끊긴 링크 (Broken Links)

`[[X]]`가 가리키는 페이지가 실재하지 않음.

- 검사: 모든 위키링크 → 파일 시스템 존재 확인

## 4. 누락된 교차참조

관련 주제인데 서로 링크 안 됨.

- 검사: 태그 공통도 + 본문 키워드 유사도 → 후보 추출
- 출력: "두 페이지가 관련 가능성 있음, 링크 추가 고려" 제안

## 5. 출처 누락

- 프론트매터 `sources:` 비어있거나 누락
- 본문에 사실 진술이 있으나 어느 원문에서 왔는지 추적 불가

## 출력 형식

```markdown
# Lint Report (2026-05-25)

## Contradictions
- [[page-a]] vs [[page-b]]: "X가 Y라고 함" vs "X가 Z라고 함"

## Orphans
- [[unused-page]]

## Broken Links
- [[page-c]] → [[missing-page]]

## Missing Cross-references (suggestions)
- [[page-d]] ↔ [[page-e]] (공통 태그: llm, retrieval)

## Missing Sources
- [[page-f]] — sources 프론트매터 비어있음
```
