---
tags: [international, broker]
created: 2026-05-03
category: international
status: published
---

# 해외 Brokers 비교

---

## 상위 옵션

| Broker | 시장 접근 | 수수료 | API | 한국에서 |
|---|---|---|---|---|
| **Interactive Brokers** | 글로벌 (135개) | 매우 저렴 | ✅ TWS/IB Gateway | ✅ 가능 |
| Saxo Bank | 글로벌 (50+) | 중간 | ✅ OpenAPI | ✅ |
| TD Ameritrade | 미국 위주 | 무료 (미국주식) | thinkorswim | ❌ 미국 거주만 |
| Charles Schwab | 미국 위주 | 무료 | ✅ | ❌ |
| Tastytrade | 미국 옵션 | 저렴 | ✅ | ✅ |
| Binance | 크립토 | 0.04% | ✅ | ✅ |

---

## Interactive Brokers 상세

```yaml
장점:
  - 글로벌 1위
  - 가장 저렴
  - Margin 가능 (5%)
  - Futures, Options, FX
  - Python API 좋음
  - 신뢰성 높음

단점:
  - 영어
  - UI 복잡
  - 입출금 (한국에서 ACH/wire)

수수료:
  미국 주식: $0.005/share (최소 $1)
  ETF: 동일
  Forex: 0.2 bps
  Futures: $0.85/contract
  Options: $0.65/contract

한국에서 입금:
  - 외환 신고 (5만 달러+)
  - 한국 은행 wire transfer
  - $30~50 수수료
```

---

## Python API 비교

### IBKR (ib_insync)
```python
from ib_insync import *

ib = IB()
ib.connect('127.0.0.1', 7497, clientId=1)

# 종목 정보
contract = Stock('AAPL', 'SMART', 'USD')
ib.qualifyContracts(contract)

# 호가
ticker = ib.reqMktData(contract)
ib.sleep(2)
print(ticker.bid, ticker.ask)

# 주문
order = MarketOrder('BUY', 100)
trade = ib.placeOrder(contract, order)
```

### Binance (ccxt)
```python
import ccxt

binance = ccxt.binance({
    'apiKey': '...',
    'secret': '...',
})

ticker = binance.fetch_ticker('BTC/USDT')
order = binance.create_order('BTC/USDT', 'limit', 'buy', 0.1, 95000)
```

---

## 1인 봇 권장 조합

```yaml
한국 주식: KIS Open API
미국 주식: IBKR
크립토: Binance + Bybit (분산)
유럽 주식: IBKR
일본 주식: IBKR

→ 모든 시장 1개 broker로 통합 가능 (IBKR)
→ 단, 크립토는 별도
```

---

#broker #ibkr
