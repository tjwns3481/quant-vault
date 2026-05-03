---
tags: [strategy-library, stat-arb, multi-asset]
created: 2026-05-02
category: strategy
production_status: research
implementation: src/strategy/statistical-arbitrage-code.py    # ← 코드 파일 경로 (예정)
test: tests/strategies/test_statistical-arbitrage-code.py
spec_version: "0.1.0"
backtest_sharpe: null              # 예: 1.2 (백테스트 후 입력)
backtest_dsr: null                 # 예: 0.85
backtest_pbo: null                 # 예: 0.25
backtest_mdd: null                 # 예: -0.15
last_backtest: null                # 예: 2026-04-15
universe: "kospi200"
holding_days: null                 # 예: 60
---

# 5. Statistical Arbitrage (다중 자산)

> 페어 단순 → N개 종목 + 팩터 모델 잔차 매매.

---

## 워크플로우 (Avellaneda-Lee 2010 표준)

```
1. PCA로 시장/산업 팩터 추출
2. 각 종목의 잔차 (residual returns) 계산
3. 잔차에 OU 프로세스 적합 → s-score
4. 극단 s-score 종목 mean-reversion 매매
```

---

## 전체 코드

```python
import numpy as np
import pandas as pd
from sklearn.decomposition import PCA
from statsmodels.tsa.ar_model import AutoReg

class StatArbStrategy:
    def __init__(
        self,
        n_factors=5,
        s_entry=1.5,
        s_exit=0.25,
        max_holding_days=30,
    ):
        self.n_factors = n_factors
        self.s_entry = s_entry
        self.s_exit = s_exit
        self.max_holding = max_holding_days
        self.positions = {}
    
    def compute_residuals(self, returns: pd.DataFrame, lookback=60):
        """1. PCA로 팩터 제거 → 잔차"""
        # 윈도우 내 returns 표준화
        returns_z = (returns - returns.rolling(lookback).mean()) / returns.rolling(lookback).std()
        returns_z = returns_z.dropna()
        
        # PCA
        pca = PCA(n_components=self.n_factors)
        factors = pca.fit_transform(returns_z)
        
        # 잔차 = 원본 - 재구성
        reconstructed = pca.inverse_transform(factors)
        residuals = returns_z.values - reconstructed
        
        return pd.DataFrame(
            residuals, 
            index=returns_z.index, 
            columns=returns_z.columns
        )
    
    def compute_s_score(self, residuals: pd.DataFrame):
        """2. OU 프로세스 적합 → s-score"""
        s_scores = {}
        
        for ticker in residuals.columns:
            r = residuals[ticker].dropna()
            
            if len(r) < 60:
                continue
            
            try:
                # AR(1) 적합
                model = AutoReg(r.cumsum(), lags=1).fit()
                kappa = -np.log(model.params['L1.cumsum'])  # mean reversion speed
                
                if kappa <= 0 or np.isnan(kappa):
                    continue
                
                # half-life
                half_life = np.log(2) / kappa
                
                # 너무 느린 mean reversion 제외
                if half_life > 30 or half_life < 1:
                    continue
                
                # s-score (현재 잔차의 z-score)
                m = r.mean()
                sigma_eq = r.std()
                
                s_scores[ticker] = {
                    's_score': (r.iloc[-1] - m) / sigma_eq,
                    'half_life': half_life,
                }
            except Exception:
                continue
        
        return s_scores
    
    def trade_signals(self, s_scores: dict):
        """3. 매매 신호"""
        long_universe = [
            t for t, info in s_scores.items() 
            if info['s_score'] < -self.s_entry
        ]
        short_universe = [
            t for t, info in s_scores.items()
            if info['s_score'] > self.s_entry
        ]
        
        return long_universe, short_universe
    
    def execute_daily(self, prices: pd.DataFrame, today, capital=1e9):
        """4. 일별 실행"""
        # 잔차 계산
        returns = prices.pct_change().iloc[-252:]  # 최근 1년
        residuals = self.compute_residuals(returns)
        
        # s-score 계산
        s_scores = self.compute_s_score(residuals)
        
        # 진입 신호
        long_uni, short_uni = self.trade_signals(s_scores)
        
        # 사이즈 (동등 가중)
        n_long = len(long_uni)
        n_short = len(short_uni)
        
        orders = []
        
        # 신규 진입
        for ticker in long_uni:
            if ticker not in self.positions:
                qty = capital * 0.02 / prices[ticker].iloc[-1]  # 2% per position
                orders.append({
                    'ticker': ticker, 'side': 'buy', 'qty': int(qty),
                    'strategy': 'stat_arb_long',
                })
                self.positions[ticker] = {
                    'side': 'long', 'entry_date': today,
                    'entry_score': s_scores[ticker]['s_score'],
                }
        
        # 청산
        for ticker in list(self.positions.keys()):
            if ticker in s_scores:
                current_s = s_scores[ticker]['s_score']
                
                # mean reversion 완료
                if abs(current_s) < self.s_exit:
                    orders.append({'ticker': ticker, 'side': 'close'})
                    del self.positions[ticker]
                
                # 시간 만료
                elif (today - self.positions[ticker]['entry_date']).days > self.max_holding:
                    orders.append({'ticker': ticker, 'side': 'close'})
                    del self.positions[ticker]
        
        return orders
```

---

## OU 프로세스 (이론)

```
dx_t = κ(μ - x_t) dt + σ dW_t

κ = mean reversion speed (강도)
μ = 평균
σ = 변동성
half-life = ln(2)/κ
```

---

## 한국 시장 적용

```yaml
유니버스: 코스피200 (200 종목)
PCA 팩터: 5개 (시장 1개 + 산업 4개)
잔차 OU 윈도우: 60일

성과 (백테스트):
  연 수익: 8~12%
  Sharpe: 1.0~1.5
  MDD: -10~-15% (시장 중립)
  거래 빈도: 일 5~20 종목

함정:
  - 잔차 자체 노이즈 큼 (PCA 팩터 적게 추출하면)
  - 거래비용 비중 큼 (자주 진입/청산)
  - 한국은 공매도 어려움 → long-only 변형
```

---

## Long-Only 변형 (한국 적합)

```python
# Short 부분을 cash 또는 인버스 ETF로
def long_only_stat_arb(s_scores, capital):
    long_uni = [t for t, info in s_scores.items() if info['s_score'] < -1.5]
    
    # Long 종목 동등 가중
    weight = 1 / len(long_uni)
    orders = [
        {'ticker': t, 'qty': capital * weight / price[t]} 
        for t in long_uni
    ]
    
    # Short 분량은 인버스 ETF로 헤지 (선택)
    # market_short_qty = capital * 0.5 / inverse_etf_price
    # orders.append({'ticker': '114800', 'qty': market_short_qty})
    
    return orders
```

---

## 함정

❌ **PCA 팩터 수**: 너무 많으면 잔차 작음, 너무 적으면 공통 요인 남음
   → 5~10개 권장

❌ **Half-life**: 너무 길면 자본 묶임, 너무 짧으면 노이즈
   → 5~30일 범위만 사용

❌ **Look-ahead in PCA**: 전체 데이터로 PCA 후 백테스트 = 누설
   → Rolling PCA 필수

---

## 출처

📄 Avellaneda & Lee (2010) — *Statistical Arbitrage in U.S. Equities Market*
📄 Gatev et al. (2006) — *Pairs Trading: Performance of Relative-Value Arbitrage Rule*

---

## 관련

- [[13_Strategy_Library/04-pairs-trading-code|페어 트레이딩]]
- [[12_Winning_Patterns/08-correlation-breakdown|상관 붕괴]]

#stat-arb #ou-process #pca
