---
tags: [hpc, asyncio]
created: 2026-05-03
category: hpc
status: published
---

# Async I/O

> 트레이딩봇의 주력 패턴. 동시 다종목 fetch.

---

## asyncio 기본

```python
import asyncio

async def fetch_one(ticker):
    await asyncio.sleep(0.1)  # 시뮬 (실제론 API 호출)
    return f"data for {ticker}"

async def main():
    tickers = ['005930', '000660', ...]
    tasks = [fetch_one(t) for t in tickers]
    results = await asyncio.gather(*tasks)
    return results

asyncio.run(main())
```

---

## WebSocket 멀티 구독

```python
import websockets
import json

async def subscribe_orderbook(ticker, on_update):
    async with websockets.connect("wss://api.kis.com/ws") as ws:
        await ws.send(json.dumps({'subscribe': ticker}))
        async for msg in ws:
            data = json.loads(msg)
            await on_update(ticker, data)

async def main():
    tasks = [subscribe_orderbook(t, handler) for t in active_tickers]
    await asyncio.gather(*tasks)
```

---

## Rate Limiting

```python
class RateLimiter:
    def __init__(self, calls_per_second):
        self.delay = 1.0 / calls_per_second
        self.last_call = 0
        self.lock = asyncio.Lock()
    
    async def __aenter__(self):
        async with self.lock:
            now = time.time()
            wait = self.delay - (now - self.last_call)
            if wait > 0:
                await asyncio.sleep(wait)
            self.last_call = time.time()
    
    async def __aexit__(self, *args):
        pass

# 사용
limiter = RateLimiter(20)  # 초당 20

async def safe_request(url):
    async with limiter:
        return await aiohttp.get(url)
```

---

## 동시성 제한

```python
async def fetch_with_limit(urls, max_concurrent=10):
    semaphore = asyncio.Semaphore(max_concurrent)
    
    async def fetch(url):
        async with semaphore:
            return await aiohttp.get(url)
    
    return await asyncio.gather(*[fetch(u) for u in urls])
```

---

## Event-Driven 봇 (재참조)

```python
class TradingBot:
    def __init__(self):
        self.event_queue = asyncio.Queue()
    
    async def run(self):
        await asyncio.gather(
            self.market_data_loop(),
            self.event_processor(),
            self.health_check_loop(),
        )
```

→ [[10_Trading_Bot/01-architecture-patterns]]

---

#asyncio
