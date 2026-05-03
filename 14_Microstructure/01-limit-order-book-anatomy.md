---
tags: [microstructure, lob, orderbook]
created: 2026-05-02
category: microstructure
status: published
---

# Limit Order Book (LOB) 해부

> 모든 호가창 분석의 출발점.

---

## 구조

```
            매도 호가 (Asks)
   ┌────────────────────────────┐
5  │ 82,800원   1,200주        │  최외곽 매도
4  │ 82,700원   1,800주        │
3  │ 82,600원   2,500주        │
2  │ 82,550원   3,000주        │
1  │ 82,500원   1,500주        │  Best Ask (가장 낮은 매도)
   ├────────────────────────────┤
   │  ←──── Spread ────→         │   = 82,500 - 82,450 = 50원
   ├────────────────────────────┤
1  │ 82,450원   2,000주        │  Best Bid (가장 높은 매수)
2  │ 82,400원   2,800주        │
3  │ 82,350원   3,200주        │
4  │ 82,300원   2,500주        │
5  │ 82,200원   1,800주        │  최외곽 매수
   └────────────────────────────┘
            매수 호가 (Bids)

Mid Price: (82,450 + 82,500) / 2 = 82,475
Microprice: bid * ask_size + ask * bid_size  / total
```

---

## 핵심 메트릭

### Spread
```python
spread = best_ask - best_bid
spread_bps = spread / mid_price * 10000   # bps 단위
```

| 종목 | 평균 spread |
|---|---|
| KODEX 200 ETF | 0.05bp (5원/100,000) |
| 삼성전자 | 0.1~0.3bp |
| 코스닥 중형주 | 1~5bp |
| 코스닥 소형주 | 10~50bp |

### Depth (깊이)
```python
def total_depth(book, n_levels=10):
    bid_depth = sum(level.volume for level in book.bids[:n_levels])
    ask_depth = sum(level.volume for level in book.asks[:n_levels])
    return bid_depth, ask_depth
```

### Microprice (가중 평균)
```python
def microprice(book):
    """호가량 가중 평균 — Mid보다 정확한 fair price"""
    bid = book.bids[0].price
    bid_size = book.bids[0].volume
    ask = book.asks[0].price
    ask_size = book.asks[0].volume
    
    # 매수량이 많으면 → 가격 오를 가능성
    # → microprice가 mid보다 높음 (가중치)
    return (bid * ask_size + ask * bid_size) / (bid_size + ask_size)
```

### Effective Spread (체결 가격 기반)
```python
def effective_spread(trade_price, prev_mid, side):
    """실제 체결가가 mid에서 얼마나 벗어났나"""
    if side == 'buy':
        return 2 * (trade_price - prev_mid) / prev_mid
    else:
        return 2 * (prev_mid - trade_price) / prev_mid
```

---

## 호가 변화 이벤트

```python
class LOBEvents:
    NEW_ORDER = 'new'           # 신규 호가 추가
    CANCEL = 'cancel'           # 호가 취소
    EXECUTE = 'execute'         # 체결
    AMEND = 'amend'             # 정정 (한국)
```

→ 각 이벤트의 frequency가 시그널이 됨.

---

## 한국 KIS API 호가 데이터

```python
# 실시간 호가 (10단계)
async def stream_lob(ticker):
    async with KISWebSocket() as ws:
        await ws.subscribe('H0STASP0', ticker)
        async for tick in ws:
            book = OrderBook(
                bids=[(p, v) for p, v in zip(tick.bid_prices, tick.bid_volumes)],
                asks=[(p, v) for p, v in zip(tick.ask_prices, tick.ask_volumes)],
                ts=tick.timestamp,
            )
            yield book
```

---

## 관련

- [[14_Microstructure/02-order-flow-imbalance|OFI]]
- [[14_Microstructure/03-vpin-toxicity|VPIN]]

#lob #orderbook
