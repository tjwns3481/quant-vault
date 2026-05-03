---
tags: [advanced, execution, vwap, twap]
created: 2026-05-02
category: advanced
status: published
---

# 주문 집행 알고리즘 (VWAP / TWAP / IS)

> 큰 주문을 시장에 충격 없이 집행하는 알고리즘.
> 1인 자본에선 단순 시장가 OK. 자본 증가 시 필요.

---

## 왜 필요한가

```
주문량이 일일 거래량의 5%+:
  → 시장가 주문 = 호가 미끄러짐
  → 가격이 자기 주문에 의해 움직임
  → 평균 체결가가 의도보다 나쁨
```

해결: **시간/거래량 분산 집행**

---

## 1. TWAP (Time-Weighted Average Price)

> 시간 균등 분할

### 작동
```
총 주문: 10,000주
실행 시간: 09:30 ~ 15:30 (6시간 = 360분)
간격: 30분

결과:
  09:30: 833주
  10:00: 833주
  10:30: 833주
  ... 
  15:30: 833주 (총 12회)
```

### 장점
- 매우 단순
- 거래량 데이터 불필요
- 예측 가능

### 단점
- 거래량이 적은 시간에도 동일 주문 → 시장 충격
- 거래량 급증 시 못 따라감

### Python (단순)
```python
def twap_orders(total_qty, start_time, end_time, n_slices):
    interval = (end_time - start_time) / n_slices
    slice_qty = total_qty // n_slices
    
    orders = []
    for i in range(n_slices):
        orders.append({
            'time': start_time + i * interval,
            'qty': slice_qty,
            'type': 'limit'  # 또는 market
        })
    return orders
```

---

## 2. VWAP (Volume-Weighted Average Price) ⭐

> 시장 거래량 비율로 분할

### 작동
```
역사적 거래량 패턴 (예: 코스피 평균):
  09:00 ~ 09:30: 15% (개장 직후 폭증)
  09:30 ~ 11:00: 20%
  11:00 ~ 13:00: 15%
  13:00 ~ 15:00: 25%
  15:00 ~ 15:30: 25% (종가 폭증)

총 주문: 10,000주
배분:
  09:00 ~ 09:30: 1,500주
  09:30 ~ 11:00: 2,000주
  ...
```

### 장점
- 시장 충격 최소화
- 평균 체결가 ≈ 시장 VWAP

### 단점
- 거래량 패턴 추정 필요
- 거래량이 예상과 다르면 부족/과다 집행

### 평가 지표
```
slippage_vs_vwap = (실제_평균체결가 - 그날_VWAP) / 그날_VWAP
```

VWAP 알고리즘은 0에 가까운 슬리피지 목표.

---

## 3. POV (Percentage of Volume)

> 시장 거래량의 일정 비율 유지

```
목표: 시장 거래량의 10%
시장이 1분에 1,000주 거래 → 내 주문 100주
시장이 1분에 5,000주 거래 → 내 주문 500주
```

### 장점
- 시장 충격 일정 (10% 비율)
- 동적

### 단점
- 거래량 부족 시 미체결 위험
- 종료 시간 보장 X

---

## 4. Implementation Shortfall (IS)

> Perold (1988). **체결 비용 vs 기회 비용 트레이드오프**

📄 [Implementation Shortfall — Many Algorithms](https://www.cis.upenn.edu/~mkearns/finread/impshort.pdf)

### Implementation Shortfall 정의
```
IS = (가상_가격 - 실제_평균체결가) × 수량 + 미체결_기회비용

가상 가격 = 결정 시점 가격 (decision price)
실제 평균체결가 = 분할 집행 평균
```

### 두 비용
```
1. Market Impact (집행 비용):
   빨리 체결 → 시장 충격 ↑

2. Timing Risk (기회 비용):
   천천히 체결 → 가격 변동 ↑
```

→ **Almgren-Chriss 최적해**: λ에 따라 균형
([[08_Backtesting_Deep/05-execution-slippage-models]])

### IS Zero (BestEx Research, 2024)
🌐 [BestEx — IS Zero](https://www.bestexresearch.com/insights/is-zero-reinventing-vwap-algorithms-to-minimize-implementation-shortfall)

- VWAP의 장점 + IS 최소화
- 머신러닝 기반 동적 조정

---

## 알고리즘 선택 가이드

### 알파가 빠르게 사라지는 경우 → IS
"이 종목 곧 발표나면 폭등" → 빨리 진입 (높은 슬리피지 OK)

### 알파가 천천히 작용 → VWAP
"이 종목은 1주일에 걸쳐 오를 것" → 충격 없이 집행

### 단순/소액 → TWAP
"그냥 분산해서 사고 싶음" → 시간 균등

### 거래량 많을 때 능동 → POV
"시장이 시끄러우면 더 많이 사고, 조용하면 덜" → 비율 유지

---

## 한국 시장 적용

### 주의
- 한국 거래시간 6.5시간 (미국 6.5시간과 동일)
- 동시호가 (08:30, 15:20) 시간 따로 처리
- 코스닥 소형주는 VWAP 패턴 매우 들쑥날쑥

### 간단 구현 (KIS API)
```python
def execute_vwap(ticker, total_qty, side='buy'):
    # 1. 역사적 거래량 패턴
    intraday_pattern = get_volume_pattern(ticker, days=20)
    
    # 2. 시간대별 배분
    schedule = []
    for time_slot, vol_pct in intraday_pattern.items():
        slot_qty = int(total_qty * vol_pct)
        schedule.append((time_slot, slot_qty))
    
    # 3. 각 시간대마다 주문
    for time_slot, qty in schedule:
        wait_until(time_slot)
        kis_client.place_order(
            ticker=ticker,
            qty=qty,
            side=side,
            order_type='limit',
            price=get_current_bid_or_ask(ticker)
        )
```

---

## 1인 퀀트의 현실

```
자본 < 1억:
  → 코스피 대형주는 시장가 OK
  → 코스닥 소형주는 분할 집행 권장

자본 1억 ~ 10억:
  → TWAP 또는 단순 VWAP
  → 거래량 적은 종목 회피

자본 > 10억:
  → 정식 VWAP / IS 알고리즘
  → 거래대금 한도 5~10% 내
```

→ 대부분 1인 퀀트는 **단순 분할 (5~10번)** 으로 충분

---

## DL for Execution (최신)

📄 [arXiv 2502.13722 — Deep Learning for VWAP Execution in Crypto](https://arxiv.org/html/2502.13722v2)

- Volume curve를 LSTM/Transformer로 예측
- 정적 패턴 → 동적 예측
- 슬리피지 추가 감소

---

## 출처

📄 Perold (1988) — *The Implementation Shortfall: Paper Versus Reality*
📄 [BestEx — IS Zero (PDF)](https://www.bestexresearch.com/research/introducing-is-zero-reinventing-vwap-algorithms-to-minimize-implementation-shortfall)
📄 [Algorithm Trading Guide (Infront)](https://www.infrontfinance.com/media/1630/algorithm-trading-guide-q1-17-infront.pdf)
🌐 [ForexClub — VWAP/TWAP/IS](https://en.forexclub.pl/vwap-twap-and-implementation-shortfall-how-institutions-execute-orders-without-moving-the-market/)
🌐 [Blaze Portfolio — Execution Algorithms](https://blazeportfolio.com/blog/introduction-to-trade-execution-algorithms-2/)

---

## 관련

- [[08_Backtesting_Deep/05-execution-slippage-models|슬리피지 모델]]
- [[09_Advanced_Topics/03-korean-market-specifics|한국 시장]]
- [[09_Advanced_Topics/04-live-trading-architecture|자동매매 아키텍처]]

#vwap #twap #execution
