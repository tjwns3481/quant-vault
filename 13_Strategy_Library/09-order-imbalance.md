---
tags: [strategy-library, order-flow, imbalance]
created: 2026-05-02
category: strategy
production_status: research
implementation: src/strategy/order-imbalance.py    # ← 코드 파일 경로 (예정)
test: tests/strategies/test_order-imbalance.py
spec_version: "0.1.0"
backtest_sharpe: null              # 예: 1.2 (백테스트 후 입력)
backtest_dsr: null                 # 예: 0.85
backtest_pbo: null                 # 예: 0.25
backtest_mdd: null                 # 예: -0.15
last_backtest: null                # 예: 2026-04-15
universe: "kospi200"
holding_days: null                 # 예: 60
---

# 9. Order Imbalance (호가 불균형)

> 호가창 매수/매도 강도 → 단기 가격 예측.

---

## 룰

```python
def order_imbalance_signal(orderbook, threshold=0.6, n_levels=5):
    """
    +1 (full buy): 매수 호가만
    -1 (full sell): 매도 호가만
    """
    bid_vol = sum(orderbook.bids[:n_levels].volume)
    ask_vol = sum(orderbook.asks[:n_levels].volume)
    imbalance = (bid_vol - ask_vol) / (bid_vol + ask_vol)
    
    if imbalance > threshold:
        return 'buy'    # 매수 압력 강함 → 추세 베팅
    elif imbalance < -threshold:
        return 'sell'
    
    # 또는 mean reversion (반대 베팅):
    # if imbalance > 0.7: return 'sell'  # 곧 가격 오르고 → 매도 압력 회복
```

---

## 두 가지 활용

### A. 추세 베팅 (Momentum)
```
imbalance > 0.7 (강한 매수 압력) → 매수
short-term (1~10분) 가격 상승 베팅
```

### B. Mean Reversion
```
imbalance > 0.9 (극단) → 매도
"너무 한 방향" → 곧 균형 회복
```

→ 검증해보고 어느 게 작동하는지 확인 (시장별 다름).

---

## 실시간 구현 (KIS)

```python
class OrderImbalanceTrader:
    def __init__(self, threshold=0.6):
        self.threshold = threshold
        self.history = deque(maxlen=300)  # 5분
    
    async def on_orderbook_update(self, ticker, book):
        imb = self.compute_imbalance(book)
        self.history.append({'ts': time.time(), 'imb': imb})
        
        # 5분 평균
        recent_imb = np.mean([h['imb'] for h in self.history])
        
        if recent_imb > self.threshold:
            await self.event_bus.publish(
                Signal('buy', ticker=ticker, strength=recent_imb)
            )
```

---

## 한국 적용 (제약)

```yaml
KOSPI 대형주:
  - 호가 깊음, 시그널 신뢰
  - 단점: HFT 경쟁
  
1인 봇 활용:
  - 분 단위 시그널만 (μs 경쟁 X)
  - 5~30분 보유
  - 백테스트 필수 (시뮬 정확도 낮음)
```

---

## 관련

- [[12_Winning_Patterns/06-microstructure-edge|미시구조 우위]]
- [[14_Microstructure/02-order-flow-imbalance|OFI 깊이]]

#order-flow #imbalance
