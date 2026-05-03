---
tags: [hpc, parallel]
created: 2026-05-03
category: hpc
status: published
---

# 병렬 처리

---

## 4가지 방법

### 1. multiprocessing (CPU bound)
```python
from multiprocessing import Pool

def backtest_one(strategy_params):
    return run_backtest(prices, **strategy_params)

if __name__ == "__main__":
    params_list = [{'fast': 5, 'slow': 20}, ...]
    
    with Pool(processes=8) as pool:
        results = pool.map(backtest_one, params_list)
```

### 2. concurrent.futures (편함)
```python
from concurrent.futures import ProcessPoolExecutor

with ProcessPoolExecutor(max_workers=8) as executor:
    futures = [executor.submit(backtest_one, p) for p in params_list]
    results = [f.result() for f in futures]
```

### 3. asyncio (I/O bound)
```python
import asyncio
import aiohttp

async def fetch_ticker(session, ticker):
    async with session.get(f'/api/{ticker}') as resp:
        return await resp.json()

async def main():
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_ticker(session, t) for t in tickers]
        results = await asyncio.gather(*tasks)

asyncio.run(main())
```

### 4. Numba parallel
```python
from numba import njit, prange

@njit(parallel=True)
def parallel_compute(data):
    n = len(data)
    result = np.empty(n)
    for i in prange(n):
        result[i] = expensive(data[i])
    return result
```

---

## 사용 사례 (트레이딩)

### 그리드 서치 백테스트
```python
# 1000개 파라미터 조합 → 8 CPU 병렬
with Pool(8) as pool:
    results = pool.map(run_backtest, all_params)
# → 8배 빠름
```

### 다중 종목 데이터 fetch
```python
# 200 종목 호가 동시 fetch
async def fetch_all():
    tasks = [fetch_orderbook(t) for t in 200_tickers]
    return await asyncio.gather(*tasks)
# → 200배 빠름 (sequential 대비)
```

### Monte Carlo 시뮬
```python
@njit(parallel=True)
def monte_carlo(n_simulations):
    results = np.empty(n_simulations)
    for i in prange(n_simulations):
        results[i] = simulate_one_path()
    return results
```

---

## 함정

❌ **Pickle 한계**: multiprocessing은 함수 + 데이터 직렬화 필요
   - lambda 함수 X
   - 큰 데이터 복사 비용

❌ **GIL**: Python threads는 진짜 병렬 X
   - I/O bound: asyncio
   - CPU bound: multiprocessing

❌ **메모리 폭증**: 8 process × 큰 데이터 = 8배 메모리

---

#parallel #multiprocessing
