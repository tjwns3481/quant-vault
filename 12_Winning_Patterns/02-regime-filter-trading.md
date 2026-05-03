---
tags: [winning-patterns, regime, filter]
created: 2026-05-02
category: winning-patterns
status: published
---

# 2. 레짐 필터로 함정 회피

> "한 레짐의 강한 전략이 다른 레짐에선 박살."
> 레짐 식별 후 맞는 전략만 가동.

---

## 핵심 통찰

| 전략 타입 | 강한 레짐 | 약한 레짐 |
|---|---|---|
| **모멘텀** | 추세 강한 시장 | 횡보, V자 반등 |
| **평균회귀** | 횡보, 저변동성 | 강한 추세 |
| **변동성 매수** | 변동성 폭증 시작 | 저변동성 횡보 |
| **공매도** | 약세장 | 강세장 (한국 거의 불가) |
| **캐리** | 저변동성 + 안정 | 위기 |

→ **만능 전략 없음**. 레짐별로 다른 전략 또는 일부 전략 정지.

---

## 4단계 레짐 분류 (실용)

```python
def classify_regime(returns, volatility, trend):
    if trend > 0.05 and volatility < 0.02:
        return "trending_calm"      # ⭐ 모멘텀 강함
    elif trend > 0.05 and volatility >= 0.02:
        return "trending_volatile"   # 모멘텀, 사이즈 작게
    elif abs(trend) <= 0.05 and volatility < 0.02:
        return "ranging_calm"        # ⭐ 평균회귀 강함
    elif abs(trend) <= 0.05 and volatility >= 0.02:
        return "choppy"              # 위험, 거래 자제
    elif trend < -0.05:
        return "downtrend"           # 한국에선 인버스 ETF or cash
```

---

## 레짐 식별 방법 5가지

### 1. 단순 (실전 추천)
```python
def simple_regime(close, window=120):
    # 1. 추세
    trend = (close[-1] - close[-window]) / close[-window]
    
    # 2. 변동성
    returns = close.pct_change()
    vol = returns.rolling(60).std() * np.sqrt(252)
    
    return classify_regime(returns, vol.iloc[-1], trend)
```

### 2. HMM (Hidden Markov Model)
```python
from hmmlearn.hmm import GaussianHMM

# 4개 상태 자동 학습
model = GaussianHMM(n_components=4, covariance_type="full", n_iter=200)
model.fit(features.values)

regimes = model.predict(features.values)
# 각 regime의 특성 분석:
for r in range(4):
    mask = (regimes == r)
    print(f"Regime {r}: vol={returns[mask].std():.4f}, trend={returns[mask].mean():.4f}")
```

### 3. 구조 변화 감지 (Change Point Detection)
```python
import ruptures as rpt

algo = rpt.Pelt(model="rbf").fit(returns.values)
change_points = algo.predict(pen=10)
# 각 change point 사이가 한 레짐
```

### 4. GARCH 변동성 레짐
```python
from arch import arch_model

am = arch_model(returns, vol='GARCH', p=1, q=1)
res = am.fit(disp='off')

current_vol = res.conditional_volatility[-1]
historical_vol = res.conditional_volatility.median()

if current_vol > historical_vol * 1.5:
    regime = "high_vol"
elif current_vol < historical_vol * 0.7:
    regime = "low_vol"
else:
    regime = "normal"
```

### 5. ML 기반 (가장 정확)
```python
# 다양한 피처로 supervised 분류
features = [
    realized_vol, garch_vol, vix_proxy,
    trend_60d, trend_252d,
    mean_reversion_score,
    correlation_breakdown_score,
    macro_indicator_changes,
]
clf = RandomForestClassifier()
clf.fit(features, labeled_regimes)
```

---

## 레짐 → 전략 매핑

```python
STRATEGY_BY_REGIME = {
    "trending_calm": {
        "active": ["momentum_long", "breakout"],
        "size_multiplier": 1.2,                # 강한 레짐엔 더 큰 사이즈
    },
    "trending_volatile": {
        "active": ["momentum_long"],
        "size_multiplier": 0.7,
    },
    "ranging_calm": {
        "active": ["mean_reversion", "pairs_trading"],
        "size_multiplier": 1.0,
    },
    "choppy": {
        "active": [],                          # 모든 전략 정지
        "size_multiplier": 0,
    },
    "downtrend": {
        "active": ["short_inverse_etf"],
        "size_multiplier": 0.5,
    },
}

def get_active_strategies():
    regime = current_regime()
    config = STRATEGY_BY_REGIME[regime]
    return config["active"], config["size_multiplier"]
```

---

## 레짐 전환 시 주의

> 전환은 **즉시**가 아니라 **확정 후**.

```python
# ❌ 1일 데이터로 즉시 전환 → 노이즈
# ✅ 5일 연속 새 레짐 확인 후 전환

class RegimeStabilizer:
    def __init__(self, confirmation_days=5):
        self.history = []
        self.current_regime = None
        self.confirmation = confirmation_days
    
    def update(self, raw_regime):
        self.history.append(raw_regime)
        if len(self.history) > self.confirmation:
            self.history.pop(0)
        
        # 모든 confirmation_days가 같은 regime이어야 전환
        if len(set(self.history)) == 1 and len(self.history) == self.confirmation:
            new_regime = self.history[0]
            if new_regime != self.current_regime:
                self.current_regime = new_regime
                # 알림
                send_alert(f"Regime changed to {new_regime}")
        
        return self.current_regime
```

---

## 한국 시장 주요 레짐 변동

```yaml
1997-12: IMF (downtrend, high_vol)
2000-04: 닷컴 버블 → bear (high_vol)
2008-09: 글로벌 위기 (high_vol → trending_calm 회복)
2011-08: 미 신용등급 (choppy)
2015-12: 미 금리 인상 (low_vol → high_vol)
2018-10: 미중 무역 (downtrend)
2020-03: 코로나 (extreme volatility, V자 반등)
2022-01: 인플레/금리 (downtrend, high_vol)
2024-08: 엔케리 청산 (single-day high_vol)
2025+: AI 반도체 (trending_calm)
```

→ 백테스트는 위 시점들 모두 포함해야

---

## 레짐 필터로 승률 향상 사례

```yaml
Without Regime Filter:
  - 모멘텀 전략 단일 운영
  - 10년 평균: Sharpe 0.8, MDD -35%
  - 2020년 -40% 손실

With Regime Filter:
  - "trending_calm"에서만 모멘텀
  - "choppy"에서 cash
  - "downtrend"에서 인버스 ETF
  
  결과:
  - Sharpe 1.5
  - MDD -18%
  - 2020년 -8%로 제한
  - 승률 45% → 58%
```

---

## 출처

- Hamilton (1989) — *A New Approach to the Economic Analysis of Nonstationary Time Series*
- Ang & Bekaert (2002) — *International Asset Allocation with Regime Shifts*

---

## 관련

- [[08_Backtesting_Deep/07-regime-aware-backtesting|레짐 인지 백테스팅]]
- [[12_Winning_Patterns/04-asymmetric-payoff|비대칭 손익비]]

#regime #filter #robustness
