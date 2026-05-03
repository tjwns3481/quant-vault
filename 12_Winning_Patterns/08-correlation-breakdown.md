---
tags: [winning-patterns, correlation, pairs]
created: 2026-05-02
category: winning-patterns
status: published
---

# 8. 상관 붕괴 매매 (Correlation Breakdown)

> 평소 함께 움직이던 두 종목이 갑자기 따로 → 곧 다시 같이 움직임

---

## 핵심 아이디어

```
A와 B의 일반 상관: 0.85 (강함)
일시적 상관 붕괴: 0.30 (5일간)
→ 일시적 mispricing → 평균회귀 베팅
```

---

## Pairs Trading (가장 단순)

> 두 종목 페어. cointegration 확인 → spread 매매.

### 워크플로우
```python
# 1. 후보 페어 선정 (같은 산업, 시총 비슷)
candidates = [
    ('005930', '000660'),  # 삼성전자, SK하이닉스
    ('005380', '000270'),  # 현대차, 기아
    ('028260', '034730'),  # 삼성물산, SK
]

# 2. Cointegration 검정 (Engle-Granger)
from statsmodels.tsa.stattools import coint

for ticker_a, ticker_b in candidates:
    price_a = get_prices(ticker_a, '2020', '2026')
    price_b = get_prices(ticker_b, '2020', '2026')
    
    score, pvalue, _ = coint(price_a, price_b)
    if pvalue < 0.05:
        print(f"Cointegrated: {ticker_a}-{ticker_b} (p={pvalue:.3f})")

# 3. Hedge ratio (regression)
import statsmodels.api as sm
X = sm.add_constant(price_b)
model = sm.OLS(price_a, X).fit()
hedge_ratio = model.params[price_b.name]

# 4. Spread + Z-score
spread = price_a - hedge_ratio * price_b
z = (spread - spread.rolling(60).mean()) / spread.rolling(60).std()

# 5. 매매 룰
def trade_signal(z):
    if z > 2.0:
        return 'short_spread'  # A 매도, B 매수
    elif z < -2.0:
        return 'long_spread'   # A 매수, B 매도
    elif abs(z) < 0.5:
        return 'close'         # 청산
    return 'hold'
```

📄 [Pairs Trading 구현 — letianzj.github.io](https://letianzj.github.io/cointegration-pairs-trading.html)
📄 [Databento — Build Pairs Trading](https://medium.databento.com/build-a-pairs-trading-strategy-in-python-a-step-by-step-guide-dcee006e1a50)

---

## Kalman Filter 동적 헤지비율

> Hedge ratio가 시간에 따라 변함. 정적 OLS는 부정확.

```python
from pykalman import KalmanFilter
import numpy as np

def kalman_hedge_ratio(price_a, price_b):
    """
    State: hedge ratio (시간에 따라 변함)
    Observation: price_a = beta_t * price_b + epsilon
    """
    delta = 1e-5  # state evolution noise
    trans_cov = delta / (1 - delta) * np.eye(2)
    
    obs_mat = np.vstack([price_b, np.ones(len(price_b))]).T[:, np.newaxis]
    
    kf = KalmanFilter(
        n_dim_obs=1,
        n_dim_state=2,
        initial_state_mean=[0, 0],
        initial_state_covariance=np.ones((2, 2)),
        transition_matrices=np.eye(2),
        observation_matrices=obs_mat,
        observation_covariance=2.0,
        transition_covariance=trans_cov,
    )
    
    state_means, _ = kf.filter(price_a.values)
    return state_means[:, 0]  # 동적 hedge ratio

dynamic_beta = kalman_hedge_ratio(price_a, price_b)
spread = price_a - dynamic_beta * price_b
```

📄 [Kalman Filter Pairs Trading](https://letianzj.github.io/kalman-filter-pairs-trading.html)
📄 [Python for Finance — Kalman Pairs](https://www.pythonforfinance.net/2018/07/04/mean-reversion-pairs-trading-with-inclusion-of-a-kalman-filter/)

---

## 한국 시장 페어 후보

```python
KOREAN_PAIRS = [
    # 동일 산업
    ('005930', '000660'),    # 삼성전자, SK하이닉스 (반도체)
    ('005380', '000270'),    # 현대차, 기아 (자동차)
    ('012330', '161890'),    # 현대모비스, 한국콜마 (자동차부품)
    ('035420', '035720'),    # NAVER, 카카오 (인터넷)
    ('051910', '009830'),    # LG화학, 한화솔루션 (석화)
    
    # ETF vs 구성종목
    ('122630', '252670'),    # KODEX 레버리지, KODEX 인버스2X
    
    # 대형 우선주 vs 보통주
    ('005930', '005935'),    # 삼성전자, 삼성전자우 (보통주 vs 우선주)
]
```

### 우선주 vs 보통주 (가장 안정)
- 같은 회사 → 매우 강한 cointegration
- 차이는 의결권 + 배당
- 일시 괴리 시 반드시 회복
- **승률 65~75%** (검증된 패턴)

---

## 다중 자산 통계적 차익 (Stat Arb)

> 페어 1개가 아닌 N개 종목 + factor model

### 워크플로우
```python
# 1. 시장/산업 팩터 추출 (PCA)
from sklearn.decomposition import PCA

returns = get_returns(universe='kospi200', period='3y')
pca = PCA(n_components=10)
factors = pca.fit_transform(returns)

# 2. 각 종목의 잔차 (residual)
residuals = returns - pca.inverse_transform(factors)

# 3. 잔차의 OU 프로세스 적합
from statsmodels.tsa.ar_model import AutoReg

s_scores = {}
for ticker in universe:
    model = AutoReg(residuals[ticker], lags=1).fit()
    half_life = -np.log(2) / np.log(model.params[1])
    
    # 현재 잔차의 z-score
    s_scores[ticker] = (
        residuals[ticker].iloc[-1] / residuals[ticker].std()
    )

# 4. 매매 룰
def stat_arb_signal(s_scores):
    long_universe = [t for t, s in s_scores.items() if s < -1.5]
    short_universe = [t for t, s in s_scores.items() if s > 1.5]
    return long_universe, short_universe
```

📄 Avellaneda & Lee (2010) — *Statistical Arbitrage in U.S. Equities Market*

---

## ETF Arbitrage

> ETF 가격 vs NAV 괴리 활용

📄 [Analyzing Alpha — ETF Arbitrage](https://analyzingalpha.com/etf-arbitrage)

```python
def etf_nav_arbitrage(etf_price, nav, threshold=0.005):
    """ETF 가격이 NAV 대비 0.5%+ 괴리 시"""
    premium = (etf_price - nav) / nav
    
    if premium > threshold:
        return 'short_etf_long_basket'  # ETF 비싸 → 매도
    elif premium < -threshold:
        return 'long_etf_short_basket'  # ETF 싸 → 매수
    return None
```

### 한국 ETF 적용
- 코스피200 ETF (KODEX 200, TIGER 200)
- 단점: 한국에서 ETF 차익은 LP가 잡아감 (개인 어려움)
- 가능한 영역: 해외 ETF (S&P500 KODEX 등) 시간대 차익

---

## 위험 관리

### 페어 트레이딩 리스크
```yaml
1. Cointegration 깨짐 (구조 변화):
   - M&A, 사업 분리
   - 한 회사 부도/감자
   - → Stop loss 명확

2. 마진 위험 (양방향 포지션):
   - 한쪽이 갑자기 큰 손실
   - 한국에서 공매도 어려움 → 인버스 ETF로 대체

3. 거래비용:
   - 두 포지션 → 비용 2배
   - 짧은 시간 → 비용 비중 ↑
```

### Stop Loss 룰
```python
# Z-score 한도 (cointegration 깨짐 신호)
if abs(z_score) > 4.0:
    close_position()  # 회복 안 될 가능성

# Cointegration 재검정
if days_in_position > 60:
    new_pvalue = coint(price_a, price_b).pvalue
    if new_pvalue > 0.10:
        close_position()  # 더 이상 cointegrated 아님
```

---

## 사업화 가능성

```yaml
페어 트레이딩 SaaS:
  - 매일 코스피 페어 후보 + 시그널
  - 월 19,900~

ETF 차익 알림:
  - 한미 ETF 시간대 차익
  - 월 9,900~

스탯 차익 봇:
  - PCA 잔차 자동매매
  - 월 49,900~
```

---

## 출처

- Avellaneda & Lee (2010) — *Statistical Arbitrage*
- Vidyamurthy (2004) — *Pairs Trading: Quantitative Methods*
- 📄 [Cointegration Pairs Trading](https://letianzj.github.io/cointegration-pairs-trading.html)
- 📄 [Pairs Trading Lecture (HKUST)](https://palomar.home.ece.ust.hk/MAFS5310_lectures/slides_pairs_trading.pdf)

---

## 관련

- [[02_Algorithms/02-statistical-arbitrage|Stat Arb 기본]]
- [[13_Strategy_Library/04-pairs-trading-code|페어 트레이딩 코드]]

#correlation #pairs-trading #stat-arb
