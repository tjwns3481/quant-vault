---
tags: [methodology, sharpe, dsr]
created: 2026-05-02
category: methodology
status: published
---

# Deflated Sharpe Ratio (DSR)

> Bailey & López de Prado (2014)
> **선택 편향 + 비정규 분포 + 다중 시도** 보정한 진짜 샤프지수

---

## 일반 샤프지수의 함정

```
Sharpe = mean(returns) / std(returns) * sqrt(252)
```

문제:
1. **다중 시도**: 1000개 전략 시도 → 가장 높은 게 우연히 부풀려짐
2. **비정규성**: 수익률이 fat-tail이면 std 과소평가
3. **자기상관**: 수익률에 자기상관 있으면 std 더 과소평가

→ 백테스트 Sharpe 2.0이 실제 Sharpe 0.5인 경우 흔함

---

## DSR 보정 공식 (개념)

```
DSR = ProbabilisticSharpe Ratio가 다음을 초과할 확률:
  - 다중 시도 N에서 기대되는 최대 Sharpe
  
즉:
DSR = P(SR_observed > expected_max_SR | random)
```

직관:
- 1000번 시도해서 Sharpe 1.5 → DSR 낮을 수 있음 (운빨 가능성)
- 10번 시도해서 Sharpe 1.5 → DSR 높음 (의미 있음)

---

## 입력 변수

| 변수 | 설명 |
|---|---|
| **SR** | 관찰된 샤프지수 |
| **N** | 시도한 전략 변형 수 |
| **T** | 관찰 기간 (년) |
| **skewness** | 수익률 왜도 |
| **kurtosis** | 수익률 첨도 |
| **var(SR_among_trials)** | 시도들의 SR 분산 |

---

## Python 구현

```python
from scipy.stats import norm
import numpy as np

def deflated_sharpe_ratio(
    sr_observed,
    n_trials,
    t_years,
    skewness,
    kurtosis,
    sr_variance_across_trials,
):
    # 기대 최대 Sharpe (랜덤일 때)
    emc = 0.5772  # Euler-Mascheroni constant
    sr_max_expected = np.sqrt(sr_variance_across_trials) * (
        (1 - emc) * norm.ppf(1 - 1/n_trials) +
        emc * norm.ppf(1 - 1/(n_trials * np.e))
    )
    
    # 표준오차
    sr_std = np.sqrt(
        (1 - skewness * sr_observed + 
         (kurtosis - 1)/4 * sr_observed**2) / (t_years * 252 - 1)
    )
    
    # DSR
    z = (sr_observed - sr_max_expected) / sr_std
    dsr = norm.cdf(z)
    return dsr
```

---

## 해석

| DSR | 해석 |
|---|---|
| > 0.95 | 매우 신뢰 가능 (95% 이상 진짜) |
| 0.85 ~ 0.95 | 신뢰 가능 |
| 0.5 ~ 0.85 | 의심 |
| < 0.5 | 거의 우연 |

---

## 실전 적용

```
시나리오:
- 1000개 전략 시도 (N=1000)
- 5년 데이터 (T=5)
- 최고 전략 Sharpe = 2.0
- skewness=-0.5, kurtosis=4.5

→ DSR 계산 → 0.45
→ 의심. 실거래 시작 금지.
```

---

## 출처

📄 Bailey & López de Prado (2014) —
[The Deflated Sharpe Ratio (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551)

📄 [PDF: Deflated Sharpe Ratio](https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf)

🌐 [Wikipedia: Deflated Sharpe Ratio](https://en.wikipedia.org/wiki/Deflated_Sharpe_ratio)

💻 [mlfinlab implementation](https://github.com/hudson-thames/mlfinlab)

---

## 관련

- [[03_Methodology/03-backtest-overfitting|PBO]]

#dsr #sharpe #methodology
