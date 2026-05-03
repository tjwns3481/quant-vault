---
tags: [risk, decomposition]
created: 2026-05-03
category: performance
status: published
---

# 위험 분해 (Risk Decomposition)

---

## Component Risk

```python
def component_risk(weights, returns):
    """각 종목의 위험 기여도"""
    cov = returns.cov()
    portfolio_vol = np.sqrt(weights.T @ cov @ weights)
    
    # Marginal contribution
    mc = (cov @ weights) / portfolio_vol
    
    # Component contribution
    cc = weights * mc
    
    # 비율
    return cc / portfolio_vol
```

---

## 사용

```yaml
Portfolio 위험 분해:
  005930 (삼성전자): 35%   ← 가장 큰 위험 원천
  000660 (SK하이닉스): 25%
  005380 (현대차): 15%
  ...

→ 한 종목 35% = 분산 부족
→ Risk Parity로 재조정
```

---

## Marginal VaR

```python
def marginal_var(weights, returns, confidence=0.95):
    """추가 1단위 weight 늘리면 VaR 변화"""
    portfolio_returns = returns @ weights
    var = np.percentile(portfolio_returns, (1 - confidence) * 100)
    
    marginal = {}
    for ticker in returns.columns:
        # 1% 증가
        w_new = weights.copy()
        w_new[ticker] += 0.01
        new_var = np.percentile(returns @ w_new, (1 - confidence) * 100)
        
        marginal[ticker] = (new_var - var) / 0.01
    
    return marginal
```

---

## 1인 봇 활용

```python
def daily_risk_check():
    risk_decomp = component_risk(portfolio.weights, recent_returns)
    
    # 한 종목이 30%+ 위험 차지 → 알림
    for ticker, contribution in risk_decomp.items():
        if contribution > 0.30:
            alert(f"종목 {ticker} 위험 비중 {contribution:.1%}", 'warn')
```

---

#risk #decomposition
