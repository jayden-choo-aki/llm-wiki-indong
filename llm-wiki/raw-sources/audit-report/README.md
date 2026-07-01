---
source_type: series
series_name: audit-report
entity: 주식회사 인동어패럴 / 주식회사 인동에프엔
period: FY2005 ~ FY2025
captured_at: 2026-05-25
imported_from: /Users/aki/Projects/ceo-report/docs/audit-report/version-md
tags: [audit-report, financial-statement, indong, indong-fn, indong-apparel]
naming_convention: "audit-report-fy<YYYY>.md (개별) / audit-report-consolidated-fy<YYYY>.md (연결)"
---

# audit-report (감사보고서 시리즈)

주식회사 **인동어패럴**(이후 **주식회사 인동에프엔**으로 상호 변경)의 외부감사보고서 마크다운 변환본 모음.

## 회차 목록 (23개)

### 개별재무제표 (21개)

FY2005 ~ FY2025 전 회기.

| 회차 | 파일 |
|------|------|
| FY2005 | `audit-report-fy2005.md` |
| FY2006 | `audit-report-fy2006.md` |
| FY2007 | `audit-report-fy2007.md` |
| FY2008 | `audit-report-fy2008.md` |
| FY2009 | `audit-report-fy2009.md` |
| FY2010 | `audit-report-fy2010.md` |
| FY2011 | `audit-report-fy2011.md` |
| FY2012 | `audit-report-fy2012.md` |
| FY2013 | `audit-report-fy2013.md` |
| FY2014 | `audit-report-fy2014.md` |
| FY2015 | `audit-report-fy2015.md` |
| FY2016 | `audit-report-fy2016.md` |
| FY2017 | `audit-report-fy2017.md` |
| FY2018 | `audit-report-fy2018.md` |
| FY2019 | `audit-report-fy2019.md` |
| FY2020 | `audit-report-fy2020.md` *(PDF 추출본 — 인제스트 시 정제 필요)* |
| FY2021 | `audit-report-fy2021.md` |
| FY2022 | `audit-report-fy2022.md` |
| FY2023 | `audit-report-fy2023.md` |
| FY2024 | `audit-report-fy2024.md` |
| FY2025 | `audit-report-fy2025.md` |

### 연결재무제표 (3개)

| 회차 | 파일 |
|------|------|
| FY2016 | `audit-report-consolidated-fy2016.md` |
| FY2017 | `audit-report-consolidated-fy2017.md` |
| FY2025 | `audit-report-consolidated-fy2025.md` |

## 상호 변경 이력

- ~ 초기: **주식회사 인동어패럴**
- 이후: **주식회사 인동에프엔** (회차별 표지에서 확인)

## 위키에서 참조하는 법

특정 회차 인용:

```yaml
sources:
  - audit-report/audit-report-fy2015.md
  - audit-report/audit-report-consolidated-fy2017.md
```

시리즈 전체 메타 인용:

```yaml
sources:
  - audit-report/README.md
```

## 주의

- 원본은 `/Users/aki/Projects/ceo-report/docs/audit-report/version-md/`에 있음. 이곳 사본은 append-only.
- 원본 위치에서 수정·재변환이 있어도 이 시리즈는 자동 동기화되지 않음. 재인제스트 필요.
- **FY2020 (`audit-report-fy2020.md`)** 만 PDF에서 자동 추출한 원시 텍스트 기반(`pdftotext -layout`). 표·들여쓰기는 고정폭 정렬로 보존되어 있으나 마크다운 헤더·표 변환은 안 됨. 인제스트 시 다른 회기와 동일 수준으로 정제 권장.
- FY2020 PDF 원본: `/Users/aki/Projects/ceo-report/docs/audit-report/version-pdf/[인동에프엔]감사보고서(2021.03.31).pdf` (46p, 감사보고서일 2021.03.23, 감사인 삼정회계법인).
