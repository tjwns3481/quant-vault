---
tags: [microstructure, kyles-lambda, market-impact]
created: 2026-05-02
category: microstructure
status: published
---

# Kyle's Lambda — 시장 충격

> Kyle (1985) *Continuous Auctions and Insider Trading*

---

## 정의

```
ΔP_t = λ × signed_volume_t + ε_t

λ = Cov(ΔP, signed_volume) / Var(signed_volume)
```

- λ 큼 → 거래량당 가격 영향 큼 (낮은 유동성)
- λ 작음 → 거래량당 가격 영향 작음 (높은 유동성)

---

## 계산

```python
import numpy as np
from scipy.stats import linregress

def kyles_lambda(price_changes, signed_volumes):
    """
    price_changes: ΔP per period
    signed_volumes: net buy - net sell per period
    """
    slope, intercept, r_value, p_value, std_err = linregress(
        signed_volumes, price_changes
    )
    return slope

# 예시: 1분 간격 데이터
def compute_lambda_intraday(trades_1min):
    """
    각 1분에서:
      ΔP = close - close_prev
      signed_volume = buy_vol - sell_vol (BVC)
    """
    df = pd.DataFrame(trades_1min)
    df['delta_p'] = df['close'].diff()
    df['signed_vol'] = df['buy_vol'] - df['sell_vol']
    
    return kyles_lambda(
        df['delta_p'].dropna(),
        df['signed_vol'].dropna()
    )
```

---

## 종목 선택 활용

```python
# 자본 큰 봇 → λ 작은 종목 선호
universe_lambdas = {
    ticker: compute_lambda(...) 
    for ticker in candidates
}

# 하위 λ 50% 선택 (충격 작음)
liquid_universe = sorted(universe_lambdas.items(), key=lambda x: x[1])[:50]
```

---

## 시간대별 변화

```yaml
한국 KOSPI 일중 λ 패턴:
  09:00~10:00: 높음 (개장 변동성)
  10:00~11:30: 낮음 ⭐ (안정)
  11:30~13:00: 점심 (얕음, λ 변동 큼)
  13:00~14:30: 낮음 ⭐
  14:30~15:30: 점진 상승 (마감 변동성)
```

→ **λ 낮은 시간대 = 큰 자본 거래에 유리**.

---

## 시장 충격 예측

```python
def predicted_impact(qty, lambda_value, price):
    """
    내가 qty를 거래하면 가격이 얼마나 움직일까?
    """
    return qty * lambda_value / price * 10000  # bps
```

---

## 사용 사례

```yaml
1. 종목 선택:
   - 큰 자본 → 낮은 λ 종목만
   - 작은 자본 → 무관

2. 시간대 선택:
   - 큰 주문은 λ 낮은 시간대에 분할

3. VWAP 알고리즘 보정:
   - 시간대별 λ로 분할 비율 조정

4. 백테스트 슬리피지 가정:
   - λ × position_size = 예상 슬리피지
```

---

## 출처

📄 Kyle (1985) — *Continuous Auctions and Insider Trading*, Econometrica

---

## 관련

- [[09_Advanced_Topics/06-order-execution-algorithms|VWAP/TWAP]]
- [[08_Backtesting_Deep/05-execution-slippage-models|슬리피지 모델]]

#kyles-lambda #market-impact
