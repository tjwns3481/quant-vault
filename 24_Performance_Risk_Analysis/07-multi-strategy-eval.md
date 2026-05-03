---
tags: [performance, multi-strategy]
created: 2026-05-03
category: performance
status: published
---

# 다중 전략 평가

---

## 전략별 비교

```python
def evaluate_strategies(strategies):
    results = []
    for name, returns in strategies.items():
        results.append({
            'strategy': name,
            'cagr': cagr(returns),
            'sharpe': sharpe(returns),
            'mdd': max_drawdown(returns),
            'calmar': calmar(returns),
            'win_rate': win_rate(returns),
        })
    return pd.DataFrame(results).sort_values('sharpe', ascending=False)
```

---

## 상관 분석

```python
def correlation_matrix(strategies_returns):
    return pd.DataFrame(strategies_returns).corr()

# 상관 0.7+ = 직교성 부족 → 분산 효과 작음
# 상관 0.3 미만 = 좋은 직교
```

---

## 자본 배분 (Risk Parity)

```python
def risk_parity_weights(strategies_returns):
    cov = strategies_returns.cov()
    vol = np.sqrt(np.diag(cov))
    weights = (1 / vol) / (1 / vol).sum()
    return weights
```

---

## 실시간 모니터

```python
class MultiStrategyMonitor:
    def __init__(self, strategies):
        self.strategies = strategies
    
    def daily_check(self):
        for name, strat in self.strategies.items():
            recent_pnl = strat.pnl_30d()
            recent_sharpe = sharpe(strat.returns_30d())
            
            if recent_sharpe < 0:
                self.alert(f"{name} negative sharpe 30d", 'warn')
            
            if strat.drawdown_current() < -0.20:
                self.alert(f"{name} MDD -20%", 'critical')
                strat.pause()  # 자동 정지
```

---

## 포트폴리오 vs 개별

```python
def evaluate_combined(strategies):
    individual_sharpe = [sharpe(r) for r in strategies.values()]
    
    weights = risk_parity_weights(strategies)
    combined_returns = sum(w * r for w, r in zip(weights, strategies.values()))
    combined_sharpe = sharpe(combined_returns)
    
    print(f"Individual avg Sharpe: {np.mean(individual_sharpe):.2f}")
    print(f"Combined Sharpe: {combined_sharpe:.2f}")
    print(f"Diversification benefit: {combined_sharpe / np.mean(individual_sharpe):.2f}x")

# 0.5 (좋은 전략들 결합) → Sharpe 0.5 → 결합 1.0+ 가능 (직교 시)
```

---

#multi-strategy
