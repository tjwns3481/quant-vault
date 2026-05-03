---
tags: [crisis-alpha, trend-following, cta]
created: 2026-05-02
category: crisis-alpha
status: published
---

# Trend Following CTA

> Crisis Alpha의 대표. 평소 평범, 위기에 강함.

📄 Sepp (2018) — [Trend-following Strategies for Tail-risk Hedging](https://artursepp.com/wp-content/uploads/2018/04/Trend-following-strategies-for-tail-risk-hedging-and-alpha-generation.pdf)

---

## 작동 원리

```
시장 폭락:
  → 가격 하락 추세 (단조)
  → Trend follower가 short 진입
  → 폭락 길수록 큰 수익

시장 V자 반등:
  → trend follower 박살 (2009, 2020)
  
→ Convex profile:
  Calm: +0~5%
  Crisis: +20~50%
  V-recovery: -10~-30%
```

---

## 표준 룰

### 1. SMA Crossover
```python
def sma_trend(close, fast=50, slow=200):
    if close > sma(fast) > sma(slow):
        return 'long'
    elif close < sma(fast) < sma(slow):
        return 'short'
    return 'flat'
```

### 2. Donchian Channel Breakout
```python
def donchian_breakout(high, low, period=55):
    upper = high.rolling(period).max()
    lower = low.rolling(period).min()
    if close > upper:
        return 'long'
    elif close < lower:
        return 'short'
```

### 3. Multi-Timeframe Voting
```python
signals = [
    sma_trend(close, 20, 100),
    sma_trend(close, 50, 200),
    donchian_breakout(high, low, 20),
    donchian_breakout(high, low, 55),
]
votes = sum(s == 'long' for s in signals) - sum(s == 'short' for s in signals)
```

---

## 다중 자산 적용

```yaml
주식 인덱스: S&P 500, KOSPI, Nikkei
채권:        US Treasury, Bund
통화:        USD/JPY, EUR/USD
원자재:      Gold, Oil, Copper
크립토:      BTC, ETH

→ 모든 자산에 동일 룰
→ 위험 균등 사이즈 (vol target)
```

---

## 한국 1인 봇 적용

```yaml
직접 운영 어려움:
  - 다중 자산 인프라 필요
  - 외환/원자재 거래 비싸

대안:
  - CTA ETF에 자본 일부 (10~20%)
  - 또는 KOSPI + 인버스 ETF로 단일 자산 trend
  - 크립토 trend (BTC + ETH)

성과 (역사적):
  - SocGen CTA Index: 연 +5~7%, 위기 시 +20~50%
  - Sharpe: 0.5 (단독)
  - 주식 portfolio와 결합 시 Sharpe 개선
```

---

## 함정

❌ **V자 반등 (whipsaw)**: 2009, 2020
   → 시장 적정 시기 인식 필요
   → 다중 자산 분산이 핵심

❌ **Sideways 시장 (2015, 2018)**:
   → 신호 자주 변경 → 거래비용 누적

---

#trend-following #cta
