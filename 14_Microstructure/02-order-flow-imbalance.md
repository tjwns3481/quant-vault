---
tags: [microstructure, ofi, order-flow]
created: 2026-05-02
category: microstructure
status: published
---

# Order Flow Imbalance (OFI)

> Cont, Stoikov, Talreja (2010): 호가 불균형과 가격 변화 거의 선형.

---

## 두 가지 정의

### 1. Static (Snapshot)
```python
def imbalance_snapshot(book, levels=5):
    bid_vol = sum(book.bids[:levels].volume)
    ask_vol = sum(book.asks[:levels].volume)
    return (bid_vol - ask_vol) / (bid_vol + ask_vol)
```

### 2. Dynamic (Cont et al.)
```python
def OFI(book_t, book_t_minus_1):
    """호가 변화 기반"""
    # bid 변화
    delta_bid = compute_bid_change(book_t, book_t_minus_1)
    # ask 변화
    delta_ask = compute_ask_change(book_t, book_t_minus_1)
    return delta_bid - delta_ask

def compute_bid_change(b1, b0):
    """동일 가격이면 vol 차이, 가격이 오르면 vol 추가"""
    if b1.bid_price > b0.bid_price:
        return b1.bid_size  # 새 가격에 신규 매수
    elif b1.bid_price == b0.bid_price:
        return b1.bid_size - b0.bid_size
    else:
        return -b0.bid_size  # 호가 취소/하향
```

---

## 가격 변화 예측

```
ΔPrice = β * OFI + ε

β = 1 / market_depth  (Kyle's Lambda 역수)
```

→ OFI 누적이 가격 방향과 거의 일치.

---

## 거래 전략

### A. 추세 전략
```python
def ofi_momentum(ofi_5min):
    cumulative = ofi_5min.cumsum()
    if cumulative > threshold_high:
        return 'buy'   # 매수 압력 강함 → 추세
    elif cumulative < -threshold_high:
        return 'sell'
```

### B. Mean Reversion
```python
def ofi_reversion(ofi_5min):
    cumulative = ofi_5min.cumsum()
    if cumulative > threshold_extreme:
        return 'sell'  # 극단 → 반전 베팅
```

→ 시간대/종목별로 어느 게 작동하는지 백테스트.

---

## 한국 적용

```yaml
KOSPI 대형주:
  분 단위 OFI 시그널:
    승률: 52~57%
    R:R: 1:1
    1회 평균 +0.1~0.3%
    
주의:
  - 거래비용 비중 큼 (짧은 보유)
  - 소형주는 노이즈 큼

1인 봇 권장:
  - OFI를 단독 X
  - 다른 시그널의 보조 (확인 도구)
```

---

## 출처

📄 Cont, Stoikov, Talreja (2010) — *A Stochastic Model for Order Book Dynamics*

---

## 관련

- [[12_Winning_Patterns/06-microstructure-edge|미시구조 우위]]
- [[14_Microstructure/03-vpin-toxicity|VPIN]]

#ofi #order-flow
