---
tags: [algorithms, alt-data, llm, nlp]
created: 2026-05-02
category: algorithm
status: published
---

# E. 대안 데이터 / LLM 기반 (2024~2026 핫함)

> **시간대**: 이벤트 기반
> **개인 진입**: △ 일부 가능 (뉴스/공시), 위성/결제는 자본 필요

---

## 1. 뉴스 감성 분석

### 모델
- **FinBERT** (Yang 2020) — BERT 금융 도메인 파인튜닝
- **FinGPT** (AI4Finance, 2023) — LLM 기반, 한국어 지원 부족
- **VADER** — 룰 기반, 빠름

### 워크플로우
```
1. 뉴스 수집 (네이버, Bloomberg API, RSS)
2. 종목명 매칭 (NER)
3. 감성 점수 (-1 ~ +1)
4. 종목별 일일 평균/누적 → 피처
```

### Python
```python
from transformers import pipeline
finbert = pipeline("sentiment-analysis", 
                   model="ProsusAI/finbert")
result = finbert("Apple beats earnings expectations")
# [{'label': 'positive', 'score': 0.98}]
```

---

## 2. 공시 NLP (8-K, 10-K, 한국 DART)

### 핵심 기법
- **Year-over-Year 차이**: 작년 10-K vs 올해 → 변경된 단어 = 알파
- **MD&A 섹션 감성**: Management 토론 부분이 가장 informative
- **Forward-looking statements**: "expect/anticipate" 빈도 변화

### 한국 적용
- DART API로 사업보고서 다운로드
- KoBERT/KoFinBERT로 분석
- 공시 시간(장중/장후) 따라 다르게 처리

---

## 3. 위성/대안 데이터 (자본 필요)

| 데이터 | 용도 | 회사 |
|---|---|---|
| 위성 영상 | 매장 주차장 → 매출 | Orbital Insight, RS Metrics |
| 신용카드 결제 | 분기 매출 선행 | Yipit, Earnest Analytics |
| 웹 트래픽 | DAU/MAU 추정 | SimilarWeb |
| 구인공고 | 사업 확장/축소 | LinkUp |
| 모바일 앱 사용 | 사용자 활동 | App Annie |

비용: 연 $50K ~ $1M+. 개인은 어려움.

---

## 4. LLM 에이전트 트레이더 (학술 단계)

### 대표 논문/시스템
- **FinAgent** (2024) — 멀티모달 금융 LLM 에이전트
- **TradingGPT** — GPT-4 기반 트레이딩 시뮬레이션
- **FinMem** — 장기 기억 + 매매 의사결정

⚠️ **실전 검증 부족**. 페이퍼에서만 좋게 보이는 단계.

---

## 5. 한국 1인 퀀트가 시도할 수 있는 영역

| 데이터 | 난이도 | 비용 | 알파 |
|---|---|---|---|
| 네이버 뉴스 감성 | ★★ | 0 | 약 |
| DART 공시 NLP | ★★★ | 0 | 중 |
| 종토방 게시글 분석 | ★★ | 0 | 약 |
| 유튜브 댓글 감성 | ★★★ | 0 | 약 |
| 카드사 결제 데이터 | ★★★★★ | 高 | 강 |

→ DART 공시 NLP가 ROI 가장 좋음

---

## 보안 주의

> 본인 자료를 LLM 분석에 넣을 때:
> - GPT/Claude API에 본인 PDF 내용 입력 ❌
> - 로컬 LLM (Ollama, Llama 3.3) 또는 ZDR 계약된 API만 사용 ✅
> → [[06_Personal_Strategy/00-README|보안 원칙]]

---

## 관련

- [[02_Algorithms/00-algorithms-map|알고리즘 맵]]
- [[04_Tools/00-tools-map|도구]]

#alt-data #llm #nlp #finbert
