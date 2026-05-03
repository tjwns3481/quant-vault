---
tags: [microstructure, classification, tick-rule, bvc]
created: 2026-05-02
category: microstructure
status: published
---

# Trade Classification (Buy vs Sell)

> 거래소가 "매수/매도" 표시 안 해줌. 가격 + 호가로 추정.

---

## 1. Tick Rule (가장 단순)

```python
def tick_rule(price_now, price_prev):
    if price_now > price_prev:
        return 'buy'
    elif price_now < price_prev:
        return 'sell'
    else:
        return 'unknown'  # 또는 이전 분류 유지
```

정확도: 70~80%

---

## 2. Quote Rule (호가 기반)

```python
def quote_rule(trade_price, bid, ask):
    """체결가가 ask 가까우면 매수, bid 가까우면 매도"""
    midpoint = (bid + ask) / 2
    if trade_price > midpoint:
        return 'buy'    # ask 쪽에서 체결
    elif trade_price < midpoint:
        return 'sell'   # bid 쪽에서 체결
    else:
        return 'unknown'
```

정확도: 80~85% (단, 호가 데이터 필요)

---

## 3. Lee-Ready (1991) — 산업 표준

```python
def lee_ready(trade_price, bid, ask, prev_trade_price):
    """Quote Rule 우선, 모르면 Tick Rule"""
    midpoint = (bid + ask) / 2
    
    if trade_price > midpoint:
        return 'buy'
    elif trade_price < midpoint:
        return 'sell'
    else:
        # midpoint에서 체결 → tick rule 사용
        if trade_price > prev_trade_price:
            return 'buy'
        elif trade_price < prev_trade_price:
            return 'sell'
        return 'unknown'
```

정확도: 85~90%

---

## 4. BVC (Bulk Volume Classification, 2012)

> Easley, López de Prado, O'Hara
> 개별 trade가 아닌 **bucket 단위** 확률적 분류

```python
from scipy.stats import norm

def bvc(returns, sigma=None):
    """
    returns: 가격 변화 (log return)
    sigma:  변동성 (일별 또는 윈도우)
    
    return: 매수 확률 (0~1)
    """
    if sigma is None:
        sigma = returns.std()
    
    z = returns / sigma
    return norm.cdf(z)   # buy_proba

# 거래량 분배
def bvc_split_volume(trade_volume, return_pct, sigma):
    buy_proba = bvc(return_pct, sigma)
    buy_vol = trade_volume * buy_proba
    sell_vol = trade_volume * (1 - buy_proba)
    return buy_vol, sell_vol
```

장점:
- 호가 데이터 불필요 (가격만)
- 확률적 (단정적 X)
- HFT 시대에 더 정확

---

## 한국 적용

```yaml
KIS API 데이터:
  - 체결가, 거래량, 시가, 고가, 저가 (5분봉 가능)
  - 실시간 호가 (10단계)
  - 직접 매수/매도 표시: 일부 데이터에 있음

권장:
  - 단순 분석: BVC (호가 데이터 없이 가능)
  - 정밀 분석: Lee-Ready (호가 데이터 있을 때)
```

---

## 활용

```python
# OFI 계산
trades_classified = [(price, vol, classify(price, prev_price, bid, ask))
                     for ...]
buy_vol = sum(v for p, v, side in trades_classified if side == 'buy')
sell_vol = sum(v for p, v, side in trades_classified if side == 'sell')
ofi = buy_vol - sell_vol

# VPIN
buy_proba = bvc(returns, sigma)
imbalance = abs(2 * buy_proba - 1)  # 0~1
```

---

## 출처

📄 Lee & Ready (1991) — *Inferring Trade Direction from Intraday Data*
📄 Easley, López de Prado, O'Hara (2012) — *BVC*

---

## 관련

- [[14_Microstructure/02-order-flow-imbalance|OFI]]
- [[14_Microstructure/03-vpin-toxicity|VPIN]]

#tick-rule #bvc #classification
