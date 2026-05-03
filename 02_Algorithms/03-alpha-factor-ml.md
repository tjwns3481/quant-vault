---
tags: [algorithms, alpha-factor, ml, ⭐]
created: 2026-05-02
category: algorithm
status: published
---

# C. 알파 팩터 ML ⭐

> **시간대**: 일 ~ 주
> **개인 진입**: ⭐ **가장 적합**
> **대표**: AQR, BlackRock Systematic, Two Sigma, WorldQuant

---

## 표준 워크플로우 (López de Prado)

```
1. 정보주도 샘플링 (Information-Driven Bars)
   → 시간봉 X. 거래량/달러/달러임밸런스봉 사용

2. Triple-Barrier Labeling
   → 익절/손절/시간만료 중 무엇이 먼저?

3. Meta-Labeling
   → 1차: 방향. 2차: 베팅 크기/진입 여부

4. Purged K-Fold CV
   → 일반 K-fold는 데이터 누설. purge + embargo 필수

5. Feature Importance: MDI, MDA, SFI
   → 진짜 alpha 피처 추려내기
```

→ 상세: [[03_Methodology/01-triple-barrier-method|Triple-Barrier]], [[03_Methodology/02-meta-labeling|Meta-Labeling]]

---

## 모델 선택

### 1순위: **Gradient Boosting** (LightGBM, XGBoost)
- Kaggle Jane Street·Optiver 대회 **수상자 90%가 사용**
- 알파 발굴의 실전 표준
- 해석 가능, 학습 빠름, 작은 데이터에 강함

### 2순위: **Transformer 시계열 모델**
- PatchTST, TimesNet, Informer
- arXiv 2503.22192 (VAE + Transformer + LSTM 앙상블) — 2025 SOTA
- 데이터 많을 때 유리

### 3순위: **GNN (Graph Neural Net)**
- 종목 간 관계 모델링
- Microsoft Qlib에 포함

---

## 피처 카테고리 (전형적인 100~500개 피처)

```yaml
가격/모멘텀:
  - returns_1d, 5d, 20d, 60d, 252d
  - price / MA(5,10,20,60,120,200)
  - RSI(14, 28)
  - MACD signal/histogram

거래량/미시구조:
  - volume_ratio (today / avg_20d)
  - amihud_illiquidity
  - bid_ask_spread

변동성:
  - realized_vol(5,20,60)
  - garman_klass_vol
  - parkinson_vol

가치/퀄리티:
  - PER, PBR, EV/EBITDA
  - ROE, ROIC, FCF_yield
  - earnings_surprise

비정형 (가능 시):
  - news_sentiment_score
  - 8K/공시_change_score
```

---

## 평가 지표 (Sharpe만 보지 말 것!)

| 지표 | 의미 |
|---|---|
| **Sharpe Ratio** | 단순 변동성 대비 수익 |
| **[[03_Methodology/04-deflated-sharpe-ratio\|Deflated Sharpe]]** | 다중 시도 보정 후 |
| **Sortino** | 하방 변동성만 측정 |
| **Calmar** | 연수익 / MDD |
| **Information Ratio** | 벤치마크 대비 |
| **MDD (Max Drawdown)** | 최대 낙폭 |
| **Win Rate × Payoff Ratio** | 승률 × 손익비 |

---

## 한국 데이터 적용 시 주의

- 코스피 시총 상위 100~200개부터 시작 (유동성)
- 거래대금 < 10억/일 종목 제외 (시장충격)
- 상장폐지 종목 데이터 포함 (생존편향 방지)
- 동시호가/시간외 단일가 별도 처리

→ [[04_Tools/01-data-sources|한국 데이터 소스]]

---

## 관련

- [[02_Algorithms/00-algorithms-map|알고리즘 맵]]
- [[03_Methodology/00-methodology-map|통계 방법론]]
- [[04_Tools/03-qlib|Qlib]] — 알파 팩터 ML 통합 플랫폼
- [[05_Learning_Path/01-5-week-roadmap|5주 로드맵]]

#alpha-factor #ml #lightgbm #transformer
