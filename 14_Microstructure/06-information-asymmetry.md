---
tags: [microstructure, information-asymmetry, adverse-selection]
created: 2026-05-02
category: microstructure
status: published
---

# 정보 비대칭과 적대적 선택 (Adverse Selection)

> 마켓메이커가 가장 무서워하는 것.

---

## 핵심 개념

```
[정보 우위 거래자]  ←→  [정보 없는 마켓메이커]

정보 우위가 매수 → 곧 가격 상승 → MM 매도 손실
정보 우위가 매도 → 곧 가격 하락 → MM 매수 손실

→ MM은 항상 "나쁜 가격"에서 체결
→ 이 비용을 spread에 반영해야
```

---

## PIN (Probability of Informed Trading)

```
PIN = α × μ / (α × μ + 2 × ε)

α   = 정보 이벤트 발생 확률 (매일 ~0.4)
μ   = 정보 거래자 도착률
ε   = 무정보 거래자 도착률
```

→ 모델 복잡, 추정 어려움 → VPIN으로 대체.

---

## 적대적 선택 비용 측정

```python
def adverse_selection_cost(trade_price, mid_at_trade, mid_5min_after):
    """
    내가 매수했는데 5분 후 가격이 더 올랐다 = 적대적 선택 (정보 우위에 당함)
    """
    return mid_5min_after - trade_price   # 양수면 손실
```

### 평균 측정
```python
# 100건 매도 거래 (MM 입장):
costs = []
for trade in mm_sells:
    cost = mid_5min_after - trade.price   # MM이 판 가격 vs 5분 후 mid
    costs.append(cost)
    
adverse_selection_cost = np.mean(costs)
```

→ MM의 spread는 이 비용을 cover해야 손해 없음.

---

## 시그널: Toxic Flow 회피

```python
# 정보 우위 거래자가 한 종목에 집중 → 그 종목 회피
def toxic_flow_filter(ticker):
    recent_vpin = compute_vpin(ticker, last_n_buckets=50)
    if recent_vpin > 0.4:
        return 'avoid'
    return 'ok'
```

---

## 1인 봇 활용

### 시그널로 활용
```python
# VPIN 높은 종목 → 정보 거래 진행 중 → 따라가기?
# 위험: "정보 우위" 측에 서야 OK, 반대편이면 손실

# 안전한 활용:
if vpin_high(ticker) and price_rising(ticker):
    # 매수 흐름 + 정보 가능성 → 추세 추종
    take_position(ticker)
```

### MM이 아닌 경우 (1인 봇 일반):
- VPIN 낮은 종목 → 정상 거래
- VPIN 높은 종목 → 변동성 폭증 가능성 → 진입 보수적

---

## 한국 적용 사례

```yaml
공시 발표 직전:
  - VPIN 점진 상승
  - 정보 거래자가 사전 매집
  - 일반 1인 봇 → 진입 자제 시간대

공시 발표 직후:
  - VPIN 폭증 후 정상화
  - 정보 가격에 반영됨
  - PEAD 전략 진입 시점

거래정지 직전:
  - 매우 높은 VPIN
  - 거래소 점검 신호
```

---

## 출처

📄 Easley, Kiefer, O'Hara (1996) — *Cream-Skimming or Profit-Sharing?*
📄 Easley, López de Prado, O'Hara (2012) — *Flow Toxicity*

---

## 관련

- [[14_Microstructure/03-vpin-toxicity|VPIN]]
- [[12_Winning_Patterns/05-information-edge|정보 우위]]

#information-asymmetry #pin #adverse-selection
