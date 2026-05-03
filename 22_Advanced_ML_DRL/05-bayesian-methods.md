---
tags: [advanced-ml, bayesian]
created: 2026-05-02
category: advanced-ml
status: published
---

# Bayesian Methods

> 불확실성을 직접 모델링.

---

## 핵심

```
Frequentist: "최적 추정값"
Bayesian:    "확률 분포 (믿음의 정도)"

→ 트레이딩에 더 적합
  (불확실성 정량화)
```

---

## 활용 1: Bayesian 회귀

```python
import pymc as pm

with pm.Model() as model:
    # Prior
    alpha = pm.Normal('alpha', mu=0, sigma=1)
    beta = pm.Normal('beta', mu=0, sigma=1, shape=n_features)
    sigma = pm.HalfNormal('sigma', sigma=1)
    
    # Likelihood
    y_obs = pm.Normal('y_obs', mu=alpha + X @ beta, sigma=sigma, observed=y)
    
    # Posterior
    trace = pm.sample(2000)
```

→ 단순 점 추정이 아닌 **확률 분포** 출력
→ 신뢰 구간 자동 제공

---

## 활용 2: Bayesian Optimization

```python
from skopt import gp_minimize

def objective(params):
    sharpe = backtest(prices, **params).sharpe_ratio()
    return -sharpe  # 최대화

result = gp_minimize(
    objective,
    dimensions=[(10, 100), (0.01, 0.1), ...],  # 하이퍼파라미터 공간
    n_calls=50,
)
```

→ 적은 evaluation으로 최적 찾기

---

## 활용 3: Online Bayesian Update

```python
# Kalman Filter (이미 [[13_Strategy_Library/04-pairs-trading-code|페어 트레이딩]]에서)
# 매 시점 hedge ratio 업데이트
```

---

#bayesian
