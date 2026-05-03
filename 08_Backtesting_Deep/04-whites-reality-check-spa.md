---
tags: [backtesting, reality-check, spa, multiple-testing]
created: 2026-05-02
category: backtesting
status: published
---

# White's Reality Check & Hansen's SPA Test

> "1000개 전략 시도해서 최고 SR 1.8 나왔다. 우연일 확률은?"

다중 가설 검정의 표준 도구.

📄 White (2000) — *A Reality Check for Data Snooping*, Econometrica
📄 Hansen (2005) — *A Test for Superior Predictive Ability*, JBES
📄 [Hsu & Kuan — Re-Examining Technical Analysis (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=685361)

---

## 문제: Data Snooping

> 같은 데이터에 1000개 전략을 시도해서 최고를 채택하면, 단순 t-test로는 가짜 유의 결과 나옴.

```
H0: 모든 전략의 수익률 = 0 (또는 벤치마크 이하)
H1: 적어도 하나의 전략이 우월

```

t-test of best strategy → bias
→ Reality Check / SPA 사용

---

## White's Reality Check (RC, 2000)

### 절차
```
1. M개 전략의 수익률 매트릭스: f_i (i=1..M)
2. 통계량: V_RC = max_i {sqrt(T) * mean(f_i - benchmark)}
3. Bootstrap으로 V_RC의 null 분포 생성
   - Stationary bootstrap (Politis-Romano)
   - 모든 전략에 대해 동일 인덱스 사용 (joint dependence 보존)
4. p-value = (V_RC^bootstrap >= V_RC^observed) / B
```

### 한계
- "Least Favorable Configuration" 가정 → 매우 보수적
- 명백히 나쁜 전략들이 검정력을 깎아먹음

---

## Hansen's SPA (Superior Predictive Ability, 2005)

### RC 개선
- Studentized statistic 사용 (분산 정규화)
- 명백히 나쁜 전략 자동 배제
- → **검정력 더 높음** (덜 보수적)

```
V_SPA = max_i {sqrt(T) * mean(f_i - benchmark) / sigma_i}
                      ↑ 정규화
```

### 결과 해석
- p-value < 0.05 → 적어도 하나의 전략이 우월

---

## Stepwise SPA (Step-SPA)

📄 Hsu, Hsu (2010) — *A Stepwise SPA Test* (SSRN)

### 단순 SPA의 한계
"적어도 하나" 만 알려줌. **어떤 전략들**이 우월한지 X

### Step-SPA의 개선
1. SPA로 최고 전략 식별
2. 그 전략을 universe에서 제거
3. 다시 SPA로 다음 우월 전략 식별
4. p-value > 0.05 될 때까지 반복

→ **우월 전략들의 명단** 산출

---

## 실전 적용

### 적용 시기
- 수십~수천 개 룰/전략 비교할 때
- 그리드 서치 결과 평가
- 학술 발표용 "통계적 유의성" 증명

### 적용 안 해도 되는 경우
- 단일 전략 검증 → [[08_Backtesting_Deep/03-monte-carlo-permutation|MC Permutation]]
- 적은 수 (3~5개) → DSR로 충분

---

## Python 구현 (개념)

```python
import numpy as np
from scipy import stats

def whites_reality_check(returns_matrix, benchmark, n_bootstrap=1000):
    """
    returns_matrix: shape (T, M) — T시점 × M전략
    benchmark: shape (T,) — 벤치마크 수익률
    """
    M = returns_matrix.shape[1]
    T = returns_matrix.shape[0]
    
    # 각 전략의 평균 초과수익
    excess = returns_matrix - benchmark[:, None]
    f_bar = excess.mean(axis=0)
    
    # 관찰 통계량
    V_observed = np.sqrt(T) * f_bar.max()
    
    # Stationary bootstrap
    V_bootstrap = []
    for _ in range(n_bootstrap):
        # 같은 인덱스로 모든 전략 샘플링 (joint dependence)
        idx = stationary_bootstrap_indices(T, mean_block=20)
        boot_excess = excess[idx]
        boot_f_bar = boot_excess.mean(axis=0) - f_bar  # centered
        V_bootstrap.append(np.sqrt(T) * boot_f_bar.max())
    
    p_value = (np.array(V_bootstrap) >= V_observed).mean()
    return p_value
```

---

## 한국 시장 적용 사례

📄 [Re-Examining Technical Analysis with RC and SPA](https://www.researchgate.net/publication/256066609_Re-Examining_the_Profitability_of_Technical_Analysis_with_White's_Reality_Check_and_Hansen's_SPA_Test)

- 신흥 시장 ETF 도입 전후 비교
- ETF 도입 후 기술적 분석 효과 약화
- → 시장 효율성 가설과 일치

---

## DSR/PBO와의 관계

| 도구 | 무엇을 보는가 |
|---|---|
| **RC/SPA** | 통계적 유의성 (p-value) |
| **DSR** | 단일 전략의 신뢰성 (보정된 SR) |
| **PBO** | 과적합 확률 |

→ 셋 다 보는 게 좋음. **DSR + PBO는 필수, RC/SPA는 다중 비교 시**.

---

## 출처

🌐 [Stepwise SPA — Hsu & Hsu (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=885364)
📄 Hsu, Hsu, Kuan (2010) — *Testing the Predictive Ability of Technical Analysis* (ScienceDirect)

---

## 관련

- [[08_Backtesting_Deep/03-monte-carlo-permutation|Monte Carlo Permutation]]
- [[03_Methodology/03-backtest-overfitting|PBO]]
- [[03_Methodology/04-deflated-sharpe-ratio|DSR]]

#reality-check #spa #multiple-testing
