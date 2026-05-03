---
tags: [backtesting, monte-carlo, permutation]
created: 2026-05-02
category: backtesting
status: published
---

# Monte Carlo Permutation Tests

> "이 전략의 수익은 우연일 확률이 얼마인가?"

📕 Timothy Masters — *Permutation and Randomization Tests for Trading System Development*
📄 [Monte-Carlo Evaluation of Trading Systems (PDF)](https://evidencebasedta.com/montedoc12.15.06.pdf)

---

## 핵심 아이디어

```
1. 실제 데이터에서 전략 백테스트 → 수익 R_real
2. 데이터를 무작위로 셔플 (예: 봉 순서 랜덤)
3. 셔플된 데이터에서 같은 전략 백테스트 → R_perm[i]
4. N번 반복 (N=1,000~10,000)
5. p-value = (R_perm >= R_real 빈도) / N
```

p-value < 0.05 → 통계적 유의 (수익이 우연일 확률 5% 미만)

---

## 두 가지 변형

### 1. **Bar Permutation (단순)**
- 시계열 봉을 그대로 무작위 셔플
- 장점: 간단
- 단점: 자기상관 깨짐 → p-value 너무 낮게 나옴 (false positive)

### 2. **Block Bootstrap**
- N개 봉씩 묶어서 블록 단위 셔플
- 자기상관 보존
- **권장 방식**

```python
def block_bootstrap(returns, block_size=20, n_simulations=1000):
    n = len(returns)
    results = []
    for _ in range(n_simulations):
        # 블록 단위로 무작위 추출
        n_blocks = n // block_size
        blocks = []
        for _ in range(n_blocks):
            start = np.random.randint(0, n - block_size)
            blocks.append(returns[start:start+block_size])
        synthetic = np.concatenate(blocks)
        results.append(synthetic)
    return results
```

---

## 적용 사례

### 사례 1: 수익률 자체의 유의성
- 귀무가설 H0: 수익률은 0
- 검정: t-test of returns
- 함정: 자기상관 무시 → 가짜 유의

→ Block Bootstrap으로 보정

### 사례 2: 전략 vs 무작위 매매
- 같은 빈도로 무작위 매수/매도
- 실전 전략의 SR vs 무작위 SR 분포 비교

### 사례 3: Stationary Bootstrap
- Politis & Romano (1994)
- 블록 길이도 무작위 (geometric distribution)
- 자기상관 더 잘 보존

---

## Python (scipy + numpy)

```python
import numpy as np
from scipy import stats

def permutation_test_returns(strategy_returns, n=10000):
    """전략 수익률이 0보다 큰가 (랜덤 대비)"""
    real_mean = strategy_returns.mean()
    
    # null distribution: returns의 부호를 무작위 뒤집음
    null_means = []
    for _ in range(n):
        signs = np.random.choice([-1, 1], len(strategy_returns))
        null_returns = strategy_returns * signs
        null_means.append(null_returns.mean())
    
    p_value = (np.array(null_means) >= real_mean).mean()
    return p_value
```

---

## Buy & Hold Permutation Test

> 전략 vs 단순 보유 비교

```python
def vs_buy_hold(strategy_returns, market_returns, n=10000):
    real_excess = (strategy_returns - market_returns).mean()
    
    # 시그널을 무작위 셔플
    null_excess = []
    for _ in range(n):
        shuffled_signal = np.random.permutation(strategy_signal)
        null_strat = market_returns * shuffled_signal
        null_excess.append((null_strat - market_returns).mean())
    
    p_value = (np.array(null_excess) >= real_excess).mean()
    return p_value
```

→ "전략이 단순보유보다 우월한가?" 통계적 검증

---

## 강점 vs 약점

### ✅ 강점
- 분포 가정 없음 (non-parametric)
- 직관적 (p-value 해석 쉬움)
- 자기상관도 처리 가능 (block bootstrap)

### ❌ 약점
- 다중 전략 시도 시 보정 X → [[08_Backtesting_Deep/04-whites-reality-check-spa|Reality Check]] 필요
- 계산 비용 큼 (10,000회 백테스트)
- 미래 분포 변화 가정 못 함

---

## 다른 검정과 함께

```
1단계: Block Bootstrap → 단일 전략 유의성
2단계: Reality Check / SPA → 다중 전략 중 최고 유의성
3단계: PBO / DSR → 과적합 정량
```

---

## 출처

📕 Timothy Masters — *Testing and Tuning Market Trading Systems* (2018)
🌐 [Build Alpha — Monte Carlo Simulation](https://www.buildalpha.com/monte-carlo-simulation/)
🌐 [MQL5 — MC Permutation Tests](https://www.mql5.com/en/articles/13162)
🌐 [Alex Mountain — Permutation Tests for Trading (Medium)](https://medium.com/@alex.mountain.pa/how-i-develop-trading-strategies-permutation-tests-and-trading-strategy-development-with-python-5e8c50d0b256)

---

## 관련

- [[08_Backtesting_Deep/04-whites-reality-check-spa|Reality Check]]
- [[03_Methodology/04-deflated-sharpe-ratio|DSR]]

#monte-carlo #permutation #bootstrap
