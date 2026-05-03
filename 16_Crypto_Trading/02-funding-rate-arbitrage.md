---
tags: [crypto, funding-rate, arbitrage, ⭐]
created: 2026-05-02
category: crypto
status: published
---

# Funding Rate Arbitrage ⭐⭐⭐⭐

> 크립토 1인 봇의 가장 안전한 수익원.
> Delta-neutral. 가격 위험 없이 funding fee만 수취.

📄 [Binance Funding Rate Bot](https://www.binance.com/en/blog/all/how-to-use-binance-funding-rate-arbitrage-bot-3611863022773164727)

---

## 원리

### Funding Rate란?
```
Perpetual Futures (영구 선물):
  만기 없음 → 현물 가격과 차이 발생
  → 8시간마다 Funding Fee로 보정

Funding Rate > 0 (보통 +0.01~0.1%):
  Long 포지션 → Short 포지션에게 지급
  
Funding Rate < 0:
  Short 포지션 → Long 포지션에게 지급
```

### Arbitrage 구조 (Funding > 0인 경우)

```
1. 현물 BTC 매수: $100,000
2. Perpetual Futures 동시 Short: $100,000

→ Delta = 0 (가격 무관)
→ Funding Rate +0.05% / 8h = +0.15% / day = +54.75% / year
→ 8시간마다 funding 수취

가격 +/-에 무관하게 funding fee만 수익.
```

---

## 실제 수익 계산

```yaml
Funding Rate +0.01% / 8h (낮은 편):
  연환산: 0.01 × 3 × 365 = 10.95%

Funding Rate +0.05% / 8h:
  연환산: 54.75%

Funding Rate +0.1% / 8h (강세장):
  연환산: 109.5%

비용:
  거래수수료 (양쪽): ~0.04% × 2 = 0.08%
  슬리피지: 0.05~0.1%
  총: 0.15~0.20% (1회)
  
→ 진입/청산 1회당 0.2% 비용
→ 수일 이상 holding 권장
```

---

## 자동 운영 (Binance Bot)

```python
# Binance API 직접 (또는 공식 봇 사용)
from binance import Client

class FundingArbBot:
    def __init__(self, api_key, secret):
        self.client = Client(api_key, secret)
    
    def find_opportunities(self):
        """Funding rate 높은 페어 찾기"""
        rates = self.client.futures_funding_rate()
        opportunities = []
        for r in rates:
            if r['fundingRate'] > 0.0003:  # 0.03% 이상
                annual = float(r['fundingRate']) * 3 * 365
                opportunities.append({
                    'symbol': r['symbol'],
                    'rate': r['fundingRate'],
                    'annual_pct': annual,
                })
        return sorted(opportunities, key=lambda x: -x['annual_pct'])
    
    def open_position(self, symbol, capital_usd):
        # 1. 현물 매수
        self.client.order_market_buy(
            symbol=symbol.replace('USDT', 'USDT'),
            quoteOrderQty=capital_usd,
        )
        
        # 2. Futures Short (1배)
        spot_qty = capital_usd / current_price
        self.client.futures_create_order(
            symbol=symbol,
            side='SELL',
            type='MARKET',
            quantity=spot_qty,
        )
    
    def close_position(self, symbol):
        # 양쪽 청산
        ...
    
    def monitor(self):
        """Funding rate 변화 모니터"""
        for position in self.positions:
            current_rate = self.get_current_funding(position['symbol'])
            
            if current_rate < 0.0001:
                # Funding 줄어듦 → 청산
                self.close_position(position['symbol'])
            elif current_rate < 0:
                # 음수 funding → 즉시 청산
                self.close_position(position['symbol'])
```

---

## 위험

### 1. Funding rate 음수 전환
```
Funding +0.05% → 상승장
가격 폭락 → Funding -0.10% → 본인이 지급
```

→ 일별 모니터, 음수 도달 시 즉시 청산.

### 2. 현물 vs 선물 베이시스 변화
```
이론: spot ≈ perp
실제: perp 가격이 가끔 spot에서 1~2% 벌어짐

→ Long-Short 비대칭 → 가격 위험 일부
```

### 3. 거래소 위험
```
- 파산 (FTX 사례)
- 인출 정지
- API 변경

→ 자본 분산 (여러 거래소)
→ 수시 인출 (이익만)
```

### 4. 정산 위험
```
큰 가격 움직임 → margin 부족 → 강제 청산
→ 충분한 marginleverage 1~2배 권장
```

---

## 수익 향상 변형

### A. Multi-Exchange Funding
```
Binance funding 0.05%
Bybit funding 0.08%
→ Bybit에서 short, Binance에서 long?
→ 거래소별 funding 차이 활용
```

### B. Top Funding 자동 회전
```python
# 매 8시간:
# 1. 모든 페어 funding 스캔
# 2. 상위 5개 페어로 자본 회전
# 3. 0.03% 미만 페어는 청산
```

### C. Stablecoin Funding
```
Stablecoin pair (BTC/USDC, BTC/USDT):
- 변동성 동일
- USDC funding이 가끔 USDT보다 높음
- 차익 가능
```

---

## 한국 1인 봇 시작 가이드

```yaml
1. Binance KYC + 입금
2. API key 발급 (read + spot trade + futures trade)
3. 자본 1,000~10,000 USD로 시작
4. Funding Rate 0.03%+ 페어만 진입
5. 매일 1회 모니터
6. 음수 전환 시 즉시 청산

예상 수익:
  적극: 연 30~80% (위험 큼)
  보수: 연 10~25% (안정)
```

---

## 출처

- [Binance Funding Rate Arbitrage](https://www.binance.com/en/blog/all/how-to-use-binance-funding-rate-arbitrage-bot-3611863022773164727)
- [Wundertrading — Binance Arbitrage](https://wundertrading.com/journal/en/learn/article/binance-arbitrage)
- [Crypto Funding Rates Compare](https://arbitragescanner.io/funding-rates)

---

#funding-rate #arbitrage #delta-neutral
