---
tags: [algorithms, stat-arb, pairs-trading]
created: 2026-05-02
category: algorithm
status: published
---

# B. 통계적 차익거래 (Stat Arb)

> **시간대**: 분 ~ 시간 ~ 일
> **개인 진입**: △ 가능하나 자본 + 데이터 필요
> **대표**: D.E. Shaw, Renaissance(초기), Two Sigma

---

## 1. Pairs Trading

> 두 종목이 historically 같이 움직였는데 일시적으로 벌어지면, 곧 좁혀질 것이라 베팅.

### 워크플로우
```
1. 코인테그레이션 검정 (Engle-Granger, Johansen)
   → 두 종목 가격이 stationary spread를 가지는지
2. 스프레드 계산: spread = price_A - β * price_B
3. z-score: (spread - mean) / std
4. |z| > 2.0: 반대 포지션 진입
   |z| < 0.5: 청산
```

### Python 예시
```python
from statsmodels.tsa.stattools import coint
import numpy as np

score, pvalue, _ = coint(price_A, price_B)
if pvalue < 0.05:
    # 유의한 페어
    spread = price_A - hedge_ratio * price_B
    z = (spread - spread.mean()) / spread.std()
```

---

## 2. Kalman Filter 기반 동적 헤지비율

> 페어의 헤지비율(β)이 시간에 따라 변하므로 Kalman Filter로 실시간 추정

```python
from pykalman import KalmanFilter
# state: hedge_ratio
# observation: price_A = beta * price_B + noise
```

장점: OLS보다 빠르게 변화 반영
단점: 노이즈 민감

---

## 3. OU 프로세스 평균회귀 (Avellaneda-Lee 2010)

> 산업 그룹별 잔차 수익을 OU 프로세스로 모델링

📄 Avellaneda & Lee (2010) — *Statistical Arbitrage in the U.S. Equities Market*

핵심:
1. PCA로 시장/산업 팩터 제거
2. 잔차를 OU 프로세스에 fit
3. s-score 기반 매매

---

## 4. 현대 Stat Arb의 변화

- 2000년대: 단순 페어 → 알파 0
- 2010년대: 다요인 통계 모델
- 2020년대: ML 기반 잔차 예측 (LightGBM, Transformer)
- 한국 시장: 외국인/기관 패시브 자금 증가로 페어 효과 약화

---

## 오픈소스

- [hudson-thames/mlfinlab](https://github.com/hudson-thames/mlfinlab) — Optimal Mean Reverting 포함
- [Stefan Jansen 책](https://github.com/stefan-jansen/machine-learning-for-trading) Ch. 9

---

## 관련

- [[03_Methodology/01-triple-barrier-method|Triple-Barrier]]
- [[02_Algorithms/03-alpha-factor-ml|알파 팩터 ML]]

#stat-arb #pairs-trading
