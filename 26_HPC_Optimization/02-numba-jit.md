---
tags: [hpc, numba]
created: 2026-05-03
category: hpc
status: published
---

# Numba JIT

> Python 함수를 JIT 컴파일 → C 수준 속도.

---

## 기본 사용

```python
from numba import njit
import numpy as np

@njit
def fast_returns(prices):
    n = len(prices)
    returns = np.empty(n - 1)
    for i in range(n - 1):
        returns[i] = (prices[i+1] - prices[i]) / prices[i]
    return returns

# 100K 데이터
# 첫 호출: 100ms (컴파일)
# 이후: 0.5ms (numpy의 2배 빠름)
```

---

## 트레이딩 사례

### Triple-Barrier (커스텀 로직)
```python
@njit
def triple_barrier_label(prices, t_events, pt, sl, T):
    """매우 빠름 — 거의 C 수준"""
    n_events = len(t_events)
    labels = np.zeros(n_events)
    
    for i in range(n_events):
        t = t_events[i]
        entry_price = prices[t]
        upper = entry_price * (1 + pt)
        lower = entry_price * (1 - sl)
        
        for j in range(t, min(t + T, len(prices))):
            if prices[j] >= upper:
                labels[i] = 1
                break
            elif prices[j] <= lower:
                labels[i] = -1
                break
    return labels
```

### VPIN 계산
```python
@njit
def compute_vpin(returns, volumes, bucket_volume, n_buckets):
    """루프 많아서 numba 효과 큼"""
    buckets = []
    bucket_buy = bucket_sell = bucket_total = 0.0
    sigma = np.std(returns)
    
    for i in range(len(returns)):
        z = returns[i] / sigma
        buy_proba = 0.5 + 0.5 * np.tanh(z * 1.5)  # 근사
        
        bucket_buy += volumes[i] * buy_proba
        bucket_sell += volumes[i] * (1 - buy_proba)
        bucket_total += volumes[i]
        
        if bucket_total >= bucket_volume:
            imbalance = abs(bucket_buy - bucket_sell) / bucket_total
            buckets.append(imbalance)
            bucket_buy = bucket_sell = bucket_total = 0.0
    
    if len(buckets) >= n_buckets:
        return np.mean(np.array(buckets[-n_buckets:]))
    return 0.0
```

---

## Parallel

```python
from numba import njit, prange

@njit(parallel=True)
def parallel_compute(arrays):
    n = len(arrays)
    results = np.empty(n)
    for i in prange(n):  # parallel range
        results[i] = expensive_computation(arrays[i])
    return results
```

---

## 함정

❌ **Numba는 일부 Python 기능 불가**
   - dict (제한적)
   - class
   - Pandas DataFrame
   - 일부 numpy 함수

→ numpy array만 사용

❌ **첫 호출 컴파일 시간**
   - 짧은 함수엔 오히려 느림
   - 100ms+ 함수에 효과적

✅ **AOT (Ahead-of-time) 컴파일**
   ```python
   @njit(cache=True)  # 컴파일 결과 캐시
   def my_func(...):
       ...
   ```

---

## 성능 비교

```yaml
1M 데이터에 대한 returns 계산:
  Python loop:    1000ms
  numpy:          5ms
  numba @njit:    2ms
  numba parallel: 0.5ms
  
→ Python의 2000배
```

---

#numba #jit
