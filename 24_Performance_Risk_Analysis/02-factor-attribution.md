---
tags: [performance, factor]
created: 2026-05-03
category: performance
status: published
---

# 팩터 Attribution

> 수익을 팩터별로 분해.

---

## 모델

```
R_portfolio = α + β_market * MKT + β_smb * SMB + β_hml * HML + ε

α: 알파 (시장 + 팩터로 설명 안 되는 부분)
β: 각 팩터 노출
```

---

## 코드 (Fama-French 5)

```python
import statsmodels.api as sm
import pandas as pd

def factor_regression(portfolio_returns, factor_returns):
    """
    portfolio_returns: pd.Series
    factor_returns: pd.DataFrame (MKT, SMB, HML, RMW, CMA)
    """
    Y = portfolio_returns
    X = sm.add_constant(factor_returns)
    
    model = sm.OLS(Y, X).fit()
    
    return {
        'alpha': model.params['const'] * 252,         # 연환산
        'alpha_t': model.tvalues['const'],
        'betas': model.params.drop('const').to_dict(),
        'r_squared': model.rsquared,
        'tracking_error': np.sqrt(model.mse_resid * 252),
    }
```

---

## 해석

```yaml
α (alpha): +5%
β_MKT: 0.85
β_SMB: 0.30 (소형주 노출)
β_HML: 0.15 (가치주 노출)
R²: 0.78

해석:
  - 시장과 78% 설명됨
  - 시장 0.85배 추종 (low-vol)
  - 소형주 + 가치주 tilt
  - α 5% (연) — 진짜 알파

α의 t-stat > 2이면 통계적 유의
```

---

## Factor Decomposition

```python
def factor_contribution(portfolio_return, factor_betas, factor_returns):
    contributions = {}
    for factor, beta in factor_betas.items():
        contributions[factor] = beta * factor_returns[factor]
    
    contributions['alpha'] = portfolio_return - sum(contributions.values())
    return contributions
```

---

## Risk Attribution

> 수익뿐 아니라 위험도 분해

```python
def risk_attribution(weights, cov_matrix):
    """각 자산의 위험 기여도"""
    portfolio_var = weights.T @ cov_matrix @ weights
    portfolio_vol = np.sqrt(portfolio_var)
    
    # Marginal contribution to risk
    marginal = (cov_matrix @ weights) / portfolio_vol
    
    # Total contribution
    contribution = weights * marginal
    
    return contribution / portfolio_vol  # 비율
```

---

## 한국 데이터

```yaml
한국 Fama-French 데이터:
  - Wisefn (유료)
  - 한국 학술 사이트
  - 직접 계산 가능

본인 portfolio 회귀:
  vs KOSPI: 단순 시장 베타
  vs KOSPI + SMB(소형주): 2-factor
  vs KOSPI + SMB + HML + Mom: 4-factor
```

---

#factor #attribution
