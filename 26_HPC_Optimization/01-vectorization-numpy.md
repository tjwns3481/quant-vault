---
tags: [hpc, numpy, vectorization]
created: 2026-05-03
category: hpc
status: published
---

# Vectorization (numpy)

> Python의 첫 번째 성능 lever.

---

## 핵심: 루프 → numpy

### Bad (Python 루프)
```python
def compute_returns_loop(prices):
    returns = []
    for i in range(1, len(prices)):
        returns.append((prices[i] - prices[i-1]) / prices[i-1])
    return returns

# 100,000 elements: 100ms
```

### Good (numpy)
```python
import numpy as np

def compute_returns_vectorized(prices):
    return np.diff(prices) / prices[:-1]

# 100,000 elements: 1ms (100배 빠름)
```

---

## 트레이딩 예시

### 이동평균선 (Bad)
```python
def sma_bad(prices, window):
    sma = []
    for i in range(window, len(prices)):
        sma.append(sum(prices[i-window:i]) / window)
    return sma
```

### 이동평균선 (Good)
```python
def sma_good(prices, window):
    return np.convolve(prices, np.ones(window)/window, mode='valid')

# 또는 pandas
import pandas as pd
sma = pd.Series(prices).rolling(window).mean()
```

---

## 시그널 계산 벡터화

### Bad
```python
def signals_bad(prices, ma):
    signals = []
    for i in range(len(prices)):
        if prices[i] > ma[i]:
            signals.append(1)
        else:
            signals.append(0)
    return signals
```

### Good
```python
def signals_good(prices, ma):
    return (prices > ma).astype(int)
```

---

## 행렬 연산

```python
# 1000 종목, 252일 데이터
returns = np.random.randn(252, 1000)

# Covariance (고급 numpy)
cov = np.cov(returns.T)  # (1000, 1000)

# Portfolio variance
weights = np.array([1/1000] * 1000)
portfolio_var = weights @ cov @ weights.T  # 0.001s
```

---

## 함정

❌ **List comprehension은 numpy보다 느림**
   ```python
   # 느림
   [x*2 for x in array]
   # 빠름
   array * 2
   ```

❌ **iterrows()는 매우 느림**
   ```python
   # 느림 (1만행 5초+)
   for idx, row in df.iterrows():
       df.loc[idx, 'new'] = row['a'] + row['b']
   
   # 빠름 (10ms)
   df['new'] = df['a'] + df['b']
   ```

---

## 측정

```python
import time

start = time.perf_counter()
result = your_function(data)
elapsed = time.perf_counter() - start
print(f"Took {elapsed*1000:.2f}ms")

# 또는 Jupyter
%timeit your_function(data)
```

---

#numpy #vectorization
