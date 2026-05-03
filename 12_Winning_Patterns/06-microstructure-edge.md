---
tags: [winning-patterns, microstructure, order-flow]
created: 2026-05-02
category: winning-patterns
status: published
---

# 6. 호가 미시구조 우위

> 호가창의 정보를 읽으면 짧은 시간(분~시간) 알파.
> 한국 1인 봇으로도 일부 가능.

---

## 핵심 시그널 5가지

### 1. **Order Imbalance (호가 불균형)**

```python
def order_imbalance(book, n_levels=5):
    """매수 vs 매도 호가 강도"""
    bid_volume = sum(book.bids[:n_levels].volume)
    ask_volume = sum(book.asks[:n_levels].volume)
    return (bid_volume - ask_volume) / (bid_volume + ask_volume)

# +1: 매수 압력 강함
# -1: 매도 압력 강함
# 단기(분~10분) 가격 변화 예측력 ↑
```

📄 Cont, Stoikov, Talreja (2010) — 거의 선형 상관관계 발견

---

### 2. **VPIN (Volume-Synchronized PIN)**

> Easley, López de Prado, O'Hara (2012)
> 시장 toxicity 측정. 마켓메이커가 "쫓겨나는" 정도.

📄 [VPIN PDF](https://www.quantresearch.org/VPIN.pdf)

```python
def compute_vpin(trades, bucket_volume=10000, n_buckets=50):
    """
    1. 거래를 같은 거래량 버킷으로 분할
    2. 각 버킷에서 매수/매도 분류 (Tick rule 또는 BVC)
    3. VPIN = mean(|buy_vol - sell_vol| / total_vol) of recent N buckets
    """
    buckets = []
    current_volume = 0
    buy_in_bucket = 0
    sell_in_bucket = 0
    
    for trade in trades:
        side = classify_trade(trade)  # tick rule
        if side == 'buy':
            buy_in_bucket += trade.volume
        else:
            sell_in_bucket += trade.volume
        current_volume += trade.volume
        
        if current_volume >= bucket_volume:
            imbalance = abs(buy_in_bucket - sell_in_bucket) / current_volume
            buckets.append(imbalance)
            current_volume = buy_in_bucket = sell_in_bucket = 0
    
    return np.mean(buckets[-n_buckets:])
```

#### VPIN 활용
- 높은 VPIN → 정보 거래자 많음 → 변동성 폭증 예고
- VPIN 99% 백분위 도달 → 마켓 메이킹 정지 또는 Hedge

---

### 3. **Kyle's Lambda**

> Kyle (1985). 거래량당 가격 영향.

```python
def kyles_lambda(returns, signed_volume):
    """
    return = lambda * signed_volume + epsilon
    
    lambda 클수록: 시장 충격 큼, 유동성 낮음
    lambda 작을수록: 시장 충격 작음, 유동성 높음
    """
    from scipy.stats import linregress
    slope, _, _, _, _ = linregress(signed_volume, returns)
    return slope
```

#### 활용
- 종목 선택 (Lambda 작은 종목 = 큰 자본 가능)
- 시장 충격 예측
- 시간대별 유동성 비교

---

### 4. **Trade Classification (Tick Rule)**

```python
def classify_trade_tick_rule(price_now, price_prev):
    """단순 tick rule"""
    if price_now > price_prev:
        return 'buy'
    elif price_now < price_prev:
        return 'sell'
    else:
        return 'unknown'

def classify_trade_BVC(returns, sigma):
    """Bulk Volume Classification (Easley et al. 2012)"""
    from scipy.stats import norm
    z = returns / sigma
    buy_proba = norm.cdf(z)
    return buy_proba  # 0~1, 0.5+ = buy
```

---

### 5. **Quote Intensity**

```python
def quote_intensity(quotes, window_seconds=60):
    """단위 시간당 호가 변경 횟수"""
    return len(quotes) / window_seconds

# 높은 intensity → 정보 흐름 활발
# 낮은 intensity → 횡보, 관망
```

---

## 미시구조 시그널 결합 (Production)

```python
class MicrostructureSignals:
    def __init__(self, lob_stream, trade_stream):
        self.lob = lob_stream
        self.trades = trade_stream
        self.history = deque(maxlen=10000)
    
    async def compute_features(self, ticker):
        return {
            'order_imbalance_5':  await self.order_imbalance(5),
            'order_imbalance_10': await self.order_imbalance(10),
            'vpin_50':            await self.vpin(50),
            'kyles_lambda_60':    await self.kyles_lambda(60),
            'tick_intensity':     await self.quote_intensity(),
            'effective_spread':   await self.effective_spread(),
            'bid_ask_imbalance':  self.lob.bid_size - self.lob.ask_size,
            'depth_imbalance':    self.depth_imbalance(),
        }
```

---

## 한국 시장 적용 가능성

```yaml
KOSPI 대형주 (예: 005930 삼성전자):
  - 호가창 깊음 (10단계 거래 활발)
  - 미시구조 시그널 신뢰도 ↑
  - HFT 경쟁 심함 (느림 디스어드밴티지)
  
KOSDAQ 소형주:
  - 호가창 얕음
  - 시그널 노이즈 큼
  - 작전성 종목 주의

결론:
  - 1인 봇은 분 단위 시그널 가능
  - 초/밀리초 단위는 HFT 회사에 밀림
  - 5~30분 이상 보유 전략에 적합
```

---

## KIS API로 호가 데이터

```python
# WebSocket 실시간 호가
async def stream_orderbook(ticker):
    async with KISWebSocket() as ws:
        await ws.subscribe('H0STASP0', ticker)  # 호가
        async for tick in ws:
            book = parse_orderbook(tick)
            await process(book)

# 분 단위 미시구조 피처 계산
imbalance_5min = order_imbalance(book_5min_history)
vpin = compute_vpin(trades_last_50_buckets)
```

---

## 활용 전략 3가지

### 전략 A: Imbalance Mean-Reversion
```
조건: imbalance 극단 (|x| > 0.7) 5분 지속
액션: 반대 방향 진입 (mean-reversion 베팅)
보유: 15~30분
손절: 1 ATR
익절: 0.5 ATR
```

### 전략 B: VPIN Spike → 변동성 매도
```
조건: VPIN 99% 백분위 도달
액션: 짧은 변동성 매도 (옵션) 또는 포지션 축소
이유: 마켓 toxicity 상승 → 큰 가격 움직임 예고
```

### 전략 C: Effective Spread Tracking
```
조건: 평소 spread 0.05% → 갑자기 0.5%
의미: 유동성 위기 / 정보 거래자 등장
액션: 진입 회피 또는 사이즈 축소
```

---

## 함정

❌ **Latency 손해**: HFT가 같은 시그널을 ms 빠르게 본다
   → 분 이상 단위 시그널만 사용

❌ **시뮬레이션 정확도**: 백테스트의 호가 재현 어려움
   → Live paper trading 필수

❌ **거래비용 비중**: 짧은 보유 → 비용 비중 ↑
   → R:R 정확히 계산

---

## 출처

📄 Kyle (1985) — *Continuous Auctions and Insider Trading*
📄 Cont, Stoikov, Talreja (2010) — *A Stochastic Model for Order Book*
📄 Easley, López de Prado, O'Hara (2012) — *Flow Toxicity and Liquidity*
🌐 [VisualHFT — VPIN](https://www.visualhft.com/blog/vpin-real-time-order-toxicity-what-your-execution-stack-cannot-see)
🌐 [Algoindex — Microstructure Intelligence](https://algoindex.org/)

---

## 관련

- [[14_Microstructure/00-microstructure-map|미시구조 폴더]]
- [[02_Algorithms/01-hft-market-making|HFT/마켓메이킹]]

#microstructure #order-flow #vpin
