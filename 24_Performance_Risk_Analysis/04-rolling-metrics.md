---
tags: [performance, rolling]
created: 2026-05-03
category: performance
status: published
---

# Rolling Metrics

> 시간에 따른 성과 변화 추적.

---

## 핵심 메트릭

```python
def rolling_sharpe(returns, window=252):
    return returns.rolling(window).apply(
        lambda x: x.mean() / x.std() * np.sqrt(252)
    )

def rolling_max_drawdown(returns, window=252):
    cum = (1 + returns).cumprod()
    rolling_peak = cum.rolling(window).max()
    drawdown = (cum - rolling_peak) / rolling_peak
    return drawdown

def rolling_win_rate(returns, window=60):
    return (returns > 0).rolling(window).mean()

def rolling_skewness(returns, window=120):
    return returns.rolling(window).skew()
```

---

## 활용

### Strategy Decay 감지
```python
sharpe_30d = rolling_sharpe(returns, 30)
sharpe_252d = rolling_sharpe(returns, 252)

if sharpe_30d.iloc[-1] < sharpe_252d.iloc[-1] * 0.5:
    alert("Strategy Sharpe 30d < 50% of long-term", 'warn')
```

### Regime 변화 감지
```python
recent_skew = rolling_skewness(returns, 60).iloc[-1]
historical_skew = rolling_skewness(returns, 252).mean()

if abs(recent_skew - historical_skew) > 1.0:
    alert("Distribution skew changed significantly", 'warn')
```

---

## 시각화

```python
import matplotlib.pyplot as plt

fig, axes = plt.subplots(4, 1, figsize=(12, 16))

returns.cumsum().plot(ax=axes[0], title='Cumulative Return')
rolling_sharpe(returns, 60).plot(ax=axes[1], title='Rolling Sharpe (60d)')
rolling_max_drawdown(returns).plot(ax=axes[2], title='Drawdown')
rolling_win_rate(returns).plot(ax=axes[3], title='Win Rate')

plt.tight_layout()
plt.savefig('rolling_metrics.png')
```

---

#rolling #metrics
