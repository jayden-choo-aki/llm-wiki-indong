# raw-sources/

**변경 불가능한 원문 저장소.** 이곳의 파일/폴더는 절대 수정하지 않는다 (append only).

## 두 가지 저장 형태

### 1. 단일 파일 (기본)

`YYYY-MM-DD-source-title.md`

예시:
- `2026-04-04-karpathy-llm-wiki-gist.md`
- `2026-05-25-paper-attention-is-all-you-need.md`
- `2026-05-25-meeting-notes-product-review.md`

### 2. 폴더 형태 (멀티파일 소스)

PDF + 추출 텍스트 + 이미지처럼 한 소스가 여러 파일이면 폴더로 묶는다. **반드시 `index.md` 진입점**을 둔다.

```
2026-05-25-attention-paper/
├── index.md           ← 프론트매터 + 메타 요약 (필수)
├── original.pdf
├── extracted.md       ← PDF에서 뽑은 본문
└── figures/
    ├── fig1.png
    └── fig2.png
```

**시리즈** (주간 회의록·일기·뉴스레터 등)도 폴더로:

```
team-weekly/
├── README.md          ← 시리즈 자체 설명·프론트매터
├── 2026-05-18.md
└── 2026-05-25.md
```

폴더명도 `YYYY-MM-DD-title` 또는 시리즈명(케밥 케이스).

## 프론트매터 권장

단일 파일 또는 폴더의 `index.md` / `README.md`에:

```yaml
---
source_type: gist | paper | article | meeting | journal | scrap | series
source_url: https://...
captured_at: 2026-05-25
author: Andrej Karpathy
tags: [llm, knowledge-management]
# 폴더형 소스인 경우 (선택)
files:
  - original.pdf
  - extracted.md
---
```

## 위키에서 참조하는 법

`wiki/` 페이지의 `sources:` 프론트매터:

```yaml
sources:
  - 2026-04-04-karpathy-llm-wiki-gist.md           # 단일 파일
  - 2026-05-25-attention-paper/index.md            # 폴더 + index 진입점
  - team-weekly/2026-05-25.md                      # 시리즈 내 특정 회차
```

## 인제스트 흐름

1. 새 파일 또는 폴더를 이곳에 추가
2. Claude Code에게 "이 원문 인제스트해줘" 요청
3. `wiki/` 페이지 중 영향받는 10~15개가 자동 갱신
4. 원문 자체는 절대 변경하지 않음 — 추적성 확보

## 하지 말 것

- 이미 추가한 원문 수정·삭제 (위키와의 연결이 깨짐)
- 폴더 내부 파일도 수정 금지 (append-only 원칙 동일)
- 폴더만 만들고 `index.md` 누락 — 진입점 없으면 인제스트가 무엇을 읽어야 할지 모름
- LLM이 만든 요약을 이곳에 저장 (그건 `wiki/`로)
