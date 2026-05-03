---
tags: [code, pairs-trading]
created: 2026-05-02
category: code
status: published
---

# Pairs Trading 구현

```python
# src/strategy/pairs.py
import numpy as np
import pandas as pd
from statsmodels.tsa.stattools import coint
from statsmodels.regression.linear_model import OLS
from pykalman import KalmanFilter

class PairsTradingStrategy:
    def __init__(
        self,
        z_entry=2.0,
        z_exit=0.5,
        z_stop=4.0,
        max_holding_days=60,
        formation_days=252,
    ):
        self.z_entry = z_entry
        self.z_exit = z_exit
        self.z_stop = z_stop
        self.max_holding = max_holding_days
        self.formation = formation_days
        self.pairs = []
        self.positions = {}
    
    def select_pairs(self, prices: pd.DataFrame, top_n: int = 10):
        """Cointegrated 페어 선정"""
        candidates = []
        n = prices.shape[1]
        for i in range(n):
            for j in range(i+1, n):
                a, b = prices.columns[i], prices.columns[j]
                if not self._same_industry(a, b):
                    continue
                
                pa, pb = prices[a].dropna(), prices[b].dropna()
                if len(pa) < self.formation:
                    continue
                
                try:
                    score, pvalue, _ = coint(pa, pb)
                    if pvalue < 0.05:
                        corr = pa.corr(pb)
                        candidates.append({
                            'pair': (a, b),
                            'pvalue': pvalue,
                            'corr': corr,
                        })
                except Exception:
                    continue
        
        candidates.sort(key=lambda x: x['pvalue'])
        self.pairs = candidates[:top_n]
        return self.pairs
    
    def kalman_hedge_ratio(self, price_a: pd.Series, price_b: pd.Series):
        """동적 hedge ratio (Kalman Filter)"""
        delta = 1e-5
        trans_cov = delta / (1 - delta) * np.eye(2)
        obs_mat = np.vstack([price_b, np.ones(len(price_b))]).T[:, np.newaxis]
        
        kf = KalmanFilter(
            n_dim_obs=1, n_dim_state=2,
            initial_state_mean=[0, 0],
            initial_state_covariance=np.ones((2, 2)),
            transition_matrices=np.eye(2),
            observation_matrices=obs_mat,
            observation_covariance=2.0,
            transition_covariance=trans_cov,
        )
        state_means, _ = kf.filter(price_a.values)
        return state_means[:, 0]
    
    def compute_z_score(self, spread: pd.Series, window: int = 60):
        mean = spread.rolling(window).mean()
        std = spread.rolling(window).std()
        return (spread - mean) / std
    
    def trade_signal(self, pair: tuple, prices: pd.DataFrame):
        a, b = pair
        price_a = prices[a].dropna()
        price_b = prices[b].dropna()
        
        # Kalman hedge ratio
        beta = self.kalman_hedge_ratio(price_a, price_b)[-1]
        spread = price_a - beta * price_b
        z_scores = self.compute_z_score(spread)
        z = z_scores.iloc[-1]
        
        position_key = f"{a}_{b}"
        position = self.positions.get(position_key)
        
        if position is None:
            if z > self.z_entry:
                return {'action': 'short_spread', 'pair': pair, 'beta': beta, 'z': z}
            elif z < -self.z_entry:
                return {'action': 'long_spread', 'pair': pair, 'beta': beta, 'z': z}
        else:
            # 청산
            if abs(z) < self.z_exit:
                return {'action': 'close', 'pair': pair, 'reason': 'mean_reversion'}
            
            if abs(z) > self.z_stop:
                return {'action': 'close', 'pair': pair, 'reason': 'stop_loss'}
            
            days_held = (datetime.now() - position['entry_date']).days
            if days_held > self.max_holding:
                return {'action': 'close', 'pair': pair, 'reason': 'time_exit'}
        
        return None
```

---

## Long-Only 변형 (한국 적합)

```python
def execute_long_only(signal, capital, prices):
    a, b = signal['pair']
    if signal['action'] == 'long_spread':
        # 한국은 공매도 어려움 → A만 매수
        qty = capital * 0.5 / prices[a]
        return [{'ticker': a, 'side': 'buy', 'qty': int(qty)}]
    
    elif signal['action'] == 'short_spread':
        qty = capital * 0.5 / prices[b]
        return [{'ticker': b, 'side': 'buy', 'qty': int(qty)}]
    
    elif signal['action'] == 'close':
        # 보유 포지션 청산
        return get_close_orders(signal['pair'])
```

---

#code #pairs-trading
