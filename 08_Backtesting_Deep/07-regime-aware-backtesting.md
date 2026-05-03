---
tags: [backtesting, regime, robustness]
created: 2026-05-02
category: backtesting
status: published
---

# 레짐 인지 백테스팅 (Regime-Aware Backtesting)

> 시장은 단일 분포가 아니다.
> "한 레짐 학습 → 다른 레짐 박살" 방지.

---

## 레짐이란

> 시장의 통계적 특성 (변동성/평균/상관)이 일관된 기간

### 대표 레짐 분류

| 레짐 | 특징 | 사례 |
|---|---|---|
| **상승 저변동** | 트렌드, 낮은 변동성 | 2017, 2024 |
| **상승 고변동** | 트렌드, 높은 변동성 | 2020 (코로나 후) |
| **하락 고변동** | 폭락, 변동성 폭증 | 2008, 2020 3월, 2022 |
| **횡보 저변동** | 박스권 | 2018, 2023 일부 |
| **횡보 고변동** | 큰 변동, 방향 X | 1998 IMF |

---

## 왜 중요한가

### 사례: 2010~2019 학습 → 2020 박살

```
학습 기간: 2010~2019 (저금리, 점진 상승)
  → 모멘텀 전략 강력하게 작동
백테스트 SR: 1.8

2020 코로나 충격:
  → 가격 급락 후 V자 반등
  → 모멘텀 전략 매도 시점에 매수, 매수 시점에 매도
실거래 SR: -0.5
```

→ **학습 데이터의 레짐 다양성**이 핵심

---

## 레짐 식별 방법

### 1. 변동성 기반 (단순)

```python
def classify_volatility_regime(returns, window=60):
    rolling_vol = returns.rolling(window).std() * np.sqrt(252)
    return pd.cut(rolling_vol, 
                  bins=[0, 0.15, 0.30, 1.0],
                  labels=['low', 'medium', 'high'])
```

### 2. 추세 기반

```python
def classify_trend_regime(close, window=120):
    ma = close.rolling(window).mean()
    return np.where(close > ma * 1.05, 'bull',
                    np.where(close < ma * 0.95, 'bear', 'sideways'))
```

### 3. Hidden Markov Model (HMM)

```python
from hmmlearn.hmm import GaussianHMM

# 2~4개 상태로 자동 분류
model = GaussianHMM(n_components=3, covariance_type="full")
model.fit(returns.values.reshape(-1, 1))
regimes = model.predict(returns.values.reshape(-1, 1))
```

### 4. Volatility Clustering (GARCH)

```python
from arch import arch_model

am = arch_model(returns, vol='GARCH', p=1, q=1)
res = am.fit()
conditional_vol = res.conditional_volatility
```

---

## 레짐별 분리 평가

### 검증 단계

```python
def regime_stratified_evaluation(returns, regimes):
    results = {}
    for regime in regimes.unique():
        mask = (regimes == regime)
        regime_returns = returns[mask]
        
        results[regime] = {
            'n_days': mask.sum(),
            'sharpe': sharpe(regime_returns),
            'max_dd': max_drawdown(regime_returns),
            'win_rate': (regime_returns > 0).mean(),
        }
    return pd.DataFrame(results).T
```

### 통과 기준
- 모든 레짐에서 SR > 0.5
- MDD가 어느 레짐에서도 -30% 미만
- 가장 약한 레짐도 손실 작음

---

## Regime-Conditional Strategy (조건부 전략)

> 레짐 식별 후 레짐별 다른 전략 적용

```python
def regime_conditional_signal(features, regime):
    if regime == 'bull_low_vol':
        return momentum_signal(features)
    elif regime == 'bear_high_vol':
        return mean_reversion_signal(features)
    elif regime == 'sideways':
        return pairs_signal(features)
    else:
        return zero_position()  # 모르면 안 들어감
```

---

## Regime-Switching Backtest (논문 표준)

### Hamilton (1989) 모델
- Markov-switching 회귀
- 두 상태 사이 전이 확률
- 각 상태에서 다른 수익률 분포

### 실용 가능 도구
- `statsmodels.tsa.regime_switching.MarkovRegression`
- `arch` 라이브러리

---

## 한국 시장의 주요 레짐 변동 시점

```yaml
1997-12: IMF 외환위기
2000-04: 닷컴 버블 정점
2008-09: 글로벌 금융위기
2011-08: 미국 신용등급 강등
2015-12: 미국 금리 인상 시작
2020-03: 코로나 패닉
2022-01: 인플레/금리 발작
2024-08: 엔케리 청산 충격
```

→ 백테스트 데이터가 위 시점들을 포함하는지 확인

---

## 실전 검증 프로토콜

```
1. 데이터를 5~7개 레짐으로 분류
2. 각 레짐별 SR/MDD 계산
3. 가장 약한 레짐에서도 통과 기준 충족 확인
4. 레짐 식별 모델 자체의 OOS 검증 (look-ahead 방지)
5. 결과 보고: "이 전략은 X 레짐에서 강하고, Y 레짐에서 약함"
```

---

## 출처

- Hamilton (1989) — *A New Approach to the Economic Analysis of Nonstationary Time Series*
- Ang & Bekaert (2002) — *International Asset Allocation with Regime Shifts*
- 도구: hmmlearn, arch, statsmodels

---

## 관련

- [[03_Methodology/05-data-pitfalls|데이터 함정 #5 레짐]]
- [[08_Backtesting_Deep/06-seven-sins-of-backtesting|7대 죄악 #8]]

#regime #robustness #backtesting
