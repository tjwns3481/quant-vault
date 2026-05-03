---
tags: [crypto, arbitrage, kimchi-premium]
created: 2026-05-02
category: crypto
status: published
---

# 거래소 간 차익 (Cross-Exchange Arbitrage)

> "한 거래소에서 싸게 사서 다른 데서 비싸게 판다."
> 한국에선 "김치 프리미엄"이 대표.

---

## 김치 프리미엄

### 패턴
```
Upbit BTC = 130,000,000 KRW
Binance BTC = 95,000 USDT × 1,300 KRW = 123,500,000 KRW

차이: +6,500,000 KRW (+5.0%) ← 김치 프리미엄
```

### Arbitrage (이론)
```
1. Binance에서 BTC 매수 ($95,000)
2. Upbit으로 전송 (블록체인)
3. Upbit에서 KRW로 매도 (130,000,000)
4. KRW를 USD로 환전, Binance로 송금
5. 다시 BTC 매수 → 반복
```

### 현실적 제약
```yaml
1. 자금 이동 시간:
   - 한국 은행 → Binance: 1~3일
   - 외환 환전: 1일
   - 블록체인 전송: 30분~2시간
   - → 가격 변동 위험

2. 외환 한도:
   - 개인 연 5만 달러 신고 면제
   - 그 이상은 신고 의무

3. KYC:
   - 두 거래소 모두 인증 필요

4. 자본:
   - 양방향 자본 보유 필요
   - 한쪽만 있으면 회전 어려움

5. 위험:
   - 가격 변동
   - 거래소 인출 정지
   - 김치 프리미엄 소멸
```

---

## 다른 차익 기회

### A. CEX vs CEX (해외)
```
Binance ETH = $3,500
OKX ETH = $3,510

→ 0.3% 차익
→ 양쪽 잔고 유지하면 즉시 거래 가능
→ 자금 이동 없이 진행 (각 거래소에 미리 자본)
```

### B. 현물 vs 선물 (Cash-and-Carry)
```
Spot BTC: $95,000
Quarterly Futures BTC: $95,500

→ 현물 매수 + 선물 매도 = 0.5% / 3개월 = 2% / 년
→ 만기 시 자동 정산
```

### C. 스테이블코인 페어
```
USDC/USDT 0.998 ↔ 1.002 변동
→ 분 단위 mean reversion
```

---

## 코드 (CEX vs CEX)

```python
import asyncio
from ccxt.async_support import binance, okx

class CrossExchangeArb:
    def __init__(self):
        self.binance = binance({'apiKey': '...', 'secret': '...'})
        self.okx = okx({'apiKey': '...', 'secret': '...'})
    
    async def monitor(self, symbol='BTC/USDT'):
        while True:
            # 양쪽 호가
            b_book = await self.binance.fetch_order_book(symbol)
            o_book = await self.okx.fetch_order_book(symbol)
            
            b_bid = b_book['bids'][0][0]
            b_ask = b_book['asks'][0][0]
            o_bid = o_book['bids'][0][0]
            o_ask = o_book['asks'][0][0]
            
            # 차익 기회
            if b_ask < o_bid * 0.998:  # Binance에서 사서 OKX에서 팔기
                profit_pct = (o_bid - b_ask) / b_ask
                if profit_pct > 0.005:  # 0.5%+
                    await self.execute_arb('binance->okx', symbol, b_ask, o_bid)
            
            elif o_ask < b_bid * 0.998:
                ...
            
            await asyncio.sleep(0.1)  # 100ms
    
    async def execute_arb(self, direction, symbol, buy_price, sell_price):
        if direction == 'binance->okx':
            qty = self.calc_quantity(buy_price)
            
            # 동시 실행
            await asyncio.gather(
                self.binance.create_order(symbol, 'market', 'buy', qty),
                self.okx.create_order(symbol, 'market', 'sell', qty),
            )
```

---

## 위험 / 함정

### 1. Latency
- 1초 차이로 사라짐
- 빠른 인터넷 + 거래소 옆 서버 필요

### 2. 양쪽 잔고 균형
- 한 방향만 자주 가면 한쪽 자본 고갈
- 정기적 rebalancing 필요

### 3. 슬리피지
- 호가창 얇으면 의도 가격에 체결 안 됨

### 4. 수수료
- maker 0.02% × 2 + taker 0.05% × 2 = 0.14%
- 차익 < 0.2% 면 수익 X

---

## 한국 1인 봇 추천

```yaml
시작:
  - 김치 프리미엄 X (자금 이동 비용 큼)
  - CEX vs CEX 추천 (Binance + OKX 또는 Bybit)
  - 자본 $5,000~$50,000

자동화:
  - ccxt 라이브러리 활용
  - WebSocket 실시간 호가
  - 100ms 미만 latency 목표
  - 일별 평균 0.1~0.3% 가능 (보수적)
```

---

## 출처

- [Bitget — Crypto Arbitrage Strategies](https://www.bitget.com/academy/12560603880578)
- [99bitcoins — Best Arbitrage Bots](https://99bitcoins.com/analysis/crypto-arbitrage-bots/)

#cross-exchange #arbitrage
