---
tags: [strategy-library, market-making, avellaneda-stoikov]
created: 2026-05-02
category: strategy
production_status: research
implementation: src/strategy/market-making-as.py    # ← 코드 파일 경로 (예정)
test: tests/strategies/test_market-making-as.py
spec_version: "0.1.0"
backtest_sharpe: null              # 예: 1.2 (백테스트 후 입력)
backtest_dsr: null                 # 예: 0.85
backtest_pbo: null                 # 예: 0.25
backtest_mdd: null                 # 예: -0.15
last_backtest: null                # 예: 2026-04-15
universe: "kospi200"
holding_days: null                 # 예: 60
---

# 10. Market Making (Avellaneda-Stoikov)

> 마켓메이킹 표준 모델. 1인 봇 어렵지만 학습 가치 큼.

---

## 핵심 공식

```
reservation_price = mid_price - inventory * gamma * sigma^2 * (T - t)
spread            = gamma * sigma^2 * (T - t) + (2/gamma) * ln(1 + gamma/k)

bid = reservation_price - spread / 2
ask = reservation_price + spread / 2
```

여기서:
- `gamma`: 위험회피계수
- `sigma`: 변동성
- `T - t`: 잔여시간
- `k`: 시장 주문 도착률
- `inventory`: 현재 보유 수량

📄 [Avellaneda-Stoikov 2008 PDF](https://people.orie.cornell.edu/sfs33/LimitOrderBook.pdf)
🌐 [Hummingbot — A&S 가이드](https://hummingbot.org/blog/guide-to-the-avellaneda--stoikov-strategy/)

---

## Python 구현 (단순화)

```python
import numpy as np

class AvellanedaStoikovMM:
    def __init__(self, gamma=0.1, k=1.5, T=1.0):
        self.gamma = gamma   # 위험회피
        self.k = k           # 주문 도착 강도
        self.T = T           # 잔여시간 (장 마감까지 비율)
        self.inventory = 0
    
    def quote(self, mid_price, sigma, t):
        """현재 시점 호가 계산"""
        time_remaining = self.T - t
        
        # 1. Reservation price (재고에 따라 편향)
        reservation = mid_price - self.inventory * self.gamma * sigma**2 * time_remaining
        
        # 2. Spread
        spread = (
            self.gamma * sigma**2 * time_remaining +
            (2 / self.gamma) * np.log(1 + self.gamma / self.k)
        )
        
        bid = reservation - spread / 2
        ask = reservation + spread / 2
        
        return bid, ask
    
    def on_fill(self, side, qty, price):
        """체결 시 재고 업데이트"""
        if side == 'buy':
            self.inventory += qty
        else:
            self.inventory -= qty
```

---

## 작동 원리

### 1. Inventory Skew (재고 편향)
- 매수 체결 → inventory ↑ → 다음 quote에서 ask 낮춤 (매도 유도)
- 매도 체결 → inventory ↓ → 다음 quote에서 bid 높임 (매수 유도)
- 자연스럽게 inventory를 0 부근으로 유지

### 2. Spread 결정
- 변동성 ↑ → spread ↑ (위험 보상)
- 잔여시간 ↑ → spread ↑ (시간 위험)
- 위험회피 ↑ → spread ↑

---

## 실전 변형

### 1. Market Volatility 동적 추정
```python
def estimate_sigma(prices, window=60):
    return prices.pct_change().rolling(window).std() * np.sqrt(252 * 6.5 * 60)
```

### 2. Order Flow 반영 (k 동적)
```python
def estimate_k(trades, window=60):
    """시장 주문 도착률"""
    return len(trades) / window  # 분당 거래 수
```

### 3. Limit Order Book 깊이 활용
```python
def adjust_quote_for_depth(bid, ask, book):
    """이미 같은 가격에 다른 사람 호가 있으면 한 tick 비켜남"""
    if book.bids[0].price == bid:
        bid -= tick_size
    return bid, ask
```

---

## 한국 시장 가능성

```yaml
KOSPI200 ETF (122630 KODEX 200):
  - 호가 깊음, spread 좁음
  - 마켓메이커 LP 존재
  - 1인 경쟁 어려움

코스닥 소형 ETF / 개별주:
  - HFT 적음
  - 단, 변동성 큼 → 재고 위험
  - 가능하나 실험적

암호화폐 (Upbit, Binance):
  - 24/7 → 자본 회전
  - 한국 1인 봇으로 가능 ⭐
  - 단, KRW 페어는 spread 좁음
```

---

## 1인 봇이 시도할 수 있는 영역

```yaml
1. 크립토 마켓메이킹 (Binance Futures):
   - BTC/USDT spread 0.5bp
   - 24/7
   - Hummingbot 같은 프레임워크 활용
   
2. 한국 ETF의 inverse 페어 (KODEX 200 vs 인버스2X):
   - 매우 좁은 spread
   - 자본 큼 필요
   
3. 한국 우선주/보통주 페어:
   - 가능, 단 양쪽 모두 long-only
```

---

## 위험

❌ **재고 폭주**: 한 방향 폭락 시 inventory 누적
   → Hard limit (절대 한도)

❌ **변동성 폭증**: spread 부족 시 큰 손실
   → Realized vol 모니터링 + auto-pause

❌ **HFT 경쟁**: μs 경쟁 → 일반 PC 한계
   → ETF 같은 좁은 시장만

---

## 출처

📄 Avellaneda & Stoikov (2008)
🌐 [Hummingbot 가이드](https://hummingbot.org/blog/guide-to-the-avellaneda--stoikov-strategy/)
🌐 [Crypto Chassis — 단순화 구현](https://medium.com/open-crypto-market-data-initiative/simplified-avellaneda-stoikov-market-making-608b9d437403)
💻 [GitHub: avellaneda-stoikov](https://github.com/fedecaccia/avellaneda-stoikov)

---

## 관련

- [[02_Algorithms/01-hft-market-making|HFT 마켓메이킹 개념]]
- [[14_Microstructure/00-microstructure-map|미시구조]]

#market-making #avellaneda-stoikov
