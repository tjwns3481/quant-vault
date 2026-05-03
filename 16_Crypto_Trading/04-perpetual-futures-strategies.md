---
tags: [crypto, perpetual, futures]
created: 2026-05-02
category: crypto
status: published
---

# Perpetual Futures 전략

> 영구 선물. 만기 없는 레버리지 거래.

---

## Perpetual Futures 핵심

```
일반 Futures:    만기 있음, basis 정산
Perpetual:       만기 없음, Funding으로 spot과 동기화

장점:
  - 무한 보유 가능
  - 100배 레버리지
  - 양방향 자유 (long/short)
  - 거래량 큼 (BTC perp = spot의 5배+)
  
단점:
  - Funding 비용 (방향에 따라)
  - 강제 청산 위험
  - 변동성 증폭
```

---

## 5가지 전략

### 1. Funding Arbitrage (이미 [[16_Crypto_Trading/02-funding-rate-arbitrage]])

### 2. 추세 추종 (Trend Following)
```python
def trend_following_perp(price, ma_fast=50, ma_slow=200):
    if price > ma_fast > ma_slow:
        return 'long', leverage=2
    elif price < ma_fast < ma_slow:
        return 'short', leverage=2
    return 'flat'
```

### 3. Mean Reversion
```python
def mean_reversion_perp(price, mean, std):
    z = (price - mean) / std
    if z > 2.5:
        return 'short', leverage=1
    elif z < -2.5:
        return 'long', leverage=1
```

### 4. Volatility Breakout
```python
def volatility_breakout_perp(today_open, prev_high, prev_low, k=0.5):
    breakout = today_open + (prev_high - prev_low) * k
    if current > breakout:
        return 'long', leverage=2
```

### 5. Carry Trade (Funding Rate)
```python
# Funding rate 높은 자산을 spot 매수 + perp short
# 또는 funding 낮은 자산을 spot 보유 (저비용)
```

---

## Risk Management

### Leverage 룰
```yaml
1배 (no leverage):  안전, 시작점
2~3배:             공격적, 익숙해진 후
5배+:              하루 -10%로 청산
10배+:             하루 -2%로 청산
50배+:             분 단위로 청산 가능

→ 1인 봇 권장: 1~2배
```

### Stop Loss 필수
```python
# Liquidation 전에 stop
liquidation_price = entry * (1 - 1/leverage)
stop_loss = entry * (1 - 0.5/leverage)  # 50% margin 보존
```

---

## 한국 1인 봇 가능성

```yaml
사용 거래소:
  Binance Futures (가장 큼)
  Bybit (UI 친절)
  OKX
  → 모두 KYC 필요

전략 추천:
  - Funding Arbitrage (안전)
  - Trend Following (변동성 활용)
  - Mean Reversion on Alts (강한 변동성)

자본:
  - 최소 $5,000
  - 적정 $50,000~$500,000

레버리지:
  - 1~3배 권장
  - 5배+ 위험
```

---

## 함정

❌ **High Leverage**: 5배+ → 하루 청산 가능
❌ **Funding 누적**: 며칠 보유 → funding 비용 큼
❌ **거래소 정전**: API 다운 → 청산 위험
❌ **세금**: 한국 22% (2027~), 미실현 이익 추적

---

#perpetual #futures #leverage
