---
tags: [methodology, labeling, lopez-de-prado]
created: 2026-05-02
category: methodology
status: published
---

# Triple-Barrier Method (López de Prado, 2018)

> ML 시계열에서 **표준 라벨링 방법**.
> 단순 +1/-1 라벨링은 거의 모든 경우에서 부족함.

---

## 문제: 단순 라벨링의 한계

```python
# ❌ 단순 라벨링
label = 1 if price[t+1] > price[t] else 0
```

문제점:
- 보유기간 무시 (1초 vs 1주일 동일 라벨)
- 손절/익절 시점 없음
- 변동성 무시 (저변동성 ↑1% vs 고변동성 ↑1%)

---

## 해법: 세 개의 장벽

```
        ↑ 가격
  익절선 ━━━━━━━━━━ +1 라벨
        │       ╱
        │     ╱
  진입 ━╋━━━━━━━━━━━━━━━━━━━━━ 시간만료선
        │ ╲     │             0 라벨
        │   ╲   │
  손절선 ━━━━━━━━━━━━━ -1 라벨
```

3개의 장벽 중 **먼저 닿는 것**이 라벨이 됨:
- **상한선**: 익절가 도달 → +1
- **하한선**: 손절가 도달 → -1
- **수직선**: 시간 만료 → 0 (또는 마지막 수익률 부호)

---

## 동적 장벽 (변동성 기반)

```python
import numpy as np

def get_volatility(close, span=100):
    returns = close.pct_change()
    vol = returns.ewm(span=span).std()
    return vol

vol = get_volatility(close)

upper_barrier = entry_price * (1 + 2.0 * vol)  # 2σ 익절
lower_barrier = entry_price * (1 - 2.0 * vol)  # 2σ 손절
time_barrier = entry_time + pd.Timedelta(days=5)  # 5일
```

각 시점의 변동성에 맞춰 장벽이 자동 조절됨.

---

## 코드 (mlfinlab)

```python
from mlfinlab.labeling import get_events, get_bins

# 이벤트 발생
events = get_events(
    close=close,
    t_events=signal_times,    # 진입 시점들
    pt_sl=[2, 1],              # 익절 2σ, 손절 1σ
    target=daily_vol,          # 변동성
    min_ret=0,
    num_threads=4,
    vertical_barrier_times=t1, # 시간 장벽
)

# 라벨 생성
labels = get_bins(events, close)
# columns: ret (수익률), bin (-1, 0, 1)
```

---

## 효과

- 라벨이 **거래 의도와 일치** → ML 학습 효율↑
- **위험 조정된 라벨** (변동성 정규화)
- 단순 분류 모델로도 강력한 시그널 추출 가능

---

## 출처

📕 López de Prado (2018) — *Advances in Financial Machine Learning*, Ch. 3
🌐 [Hudson & Thames 해설](https://hudsonthames.org/does-meta-labeling-add-to-signal-efficacy-triple-barrier-method/)
💻 [mlfinlab GitHub](https://github.com/hudson-thames/mlfinlab)

---

## 다음

- [[03_Methodology/02-meta-labeling|Meta-Labeling]] — Triple-Barrier 결과를 사용하는 다음 단계

#triple-barrier #labeling
