---
tags: [crisis-alpha, tail-risk, hedging]
created: 2026-05-02
category: crisis-alpha
status: published
---

# Tail Risk Hedging

> "검은 백조" 방어. 평소 비용, 위기 큰 수익.

---

## 방법 5가지

### 1. Long OTM Put (가장 직접)
```python
# 시장 -10% 보호
notional = portfolio_value
strike = 0.9 * current_index
put_premium = 0.5% / 월

연 비용: 6%
위기 수익: 시장 -30% 시 +20%+
```

### 2. VIX Long
```python
# VIX 폭증 = 위기 신호
# VIX ETF 또는 VIX 선물
ETF: VXX, VIXY
한국: 없음 (미국 시장 활용)
```

### 3. Long Volatility Strategies
```python
# Variance Swap, Volatility Swap
# 또는 straddle/strangle
# 1인 봇엔 어려움
```

### 4. Defensive Asset Allocation
```yaml
변동성 폭증 → 자동 자산 이동:
  - 주식 70% → 30%
  - 채권 30% → 50%
  - 금 0% → 20%
```

### 5. CTA / Trend Following ([[17_Crisis_Alpha/01-trend-following-cta]])

---

## 보험료 비용

```yaml
Tail Hedging은 보험:
  매년 -3~6% (보험료)
  대신 위기 -20% → -5% 보호
  
Question: 보험 가치 있나?
  Sharpe로는 안 좋음
  포트폴리오 sustained 가능 → 큰 가치
  
1인 봇 권장:
  - 자본 큰 사람: 명시적 hedge (3~5%)
  - 작은 자본: 단순 cash 비중 (안전)
```

---

## 출처

- [Trend Following + Tail Risk Combined](https://harbourfrontquant.substack.com/p/tail-risk-hedging-and-trend-following)
- [Goldman Sachs — Tail Risk Hedging Value](https://am.gs.com/en-dk/advisors/insights/article/2026/finding-true-value-tail-risk-hedging)

#tail-risk #hedging
