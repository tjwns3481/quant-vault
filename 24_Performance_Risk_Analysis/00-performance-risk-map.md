---
tags: [performance, risk, moc]
created: 2026-05-03
category: performance
status: published
---

# 📊 Performance & Risk Analysis — MOC

> 결과를 정확히 측정해야 개선할 수 있다.

---

## 노트

1. [[24_Performance_Risk_Analysis/01-attribution-brinson|Brinson Attribution]]
2. [[24_Performance_Risk_Analysis/02-factor-attribution|팩터 Attribution]]
3. [[24_Performance_Risk_Analysis/03-risk-decomposition|위험 분해]]
4. [[24_Performance_Risk_Analysis/04-rolling-metrics|Rolling Metrics]]
5. [[24_Performance_Risk_Analysis/05-stress-testing|Stress Testing]]
6. [[24_Performance_Risk_Analysis/06-strategy-decay|Strategy Decay 감지]]
7. [[24_Performance_Risk_Analysis/07-multi-strategy-eval|다중 전략 평가]]

---

## 측정 우선순위

```yaml
1순위 (필수 매일):
  - 일일 PnL
  - Sharpe (rolling 30/90/252d)
  - MDD
  - Win Rate

2순위 (주간):
  - Attribution (어디서 수익?)
  - Correlation matrix
  - Drift signals

3순위 (월간):
  - Stress test
  - Strategy decay 검토
  - Capital ramp 결정
```

#performance #moc
