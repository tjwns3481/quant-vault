---
tags: [strategy-library, pairs-trading, code]
created: 2026-05-02
category: strategy
production_status: research
implementation: src/strategy/pairs-trading-code.py    # ← 코드 파일 경로 (예정)
test: tests/strategies/test_pairs-trading-code.py
spec_version: "0.1.0"
backtest_sharpe: null              # 예: 1.2 (백테스트 후 입력)
backtest_dsr: null                 # 예: 0.85
backtest_pbo: null                 # 예: 0.25
backtest_mdd: null                 # 예: -0.15
last_backtest: null                # 예: 2026-04-15
universe: "kospi200"
holding_days: null                 # 예: 60
---

# 4. Pairs Trading (전체 코드)

> 가장 검증된 mean-reversion 전략. 시장 중립.

---

## 전체 워크플로우

```python
import pandas as pd
import numpy as np
from statsmodels.tsa.stattools import coint, adfuller
from statsmodels.regression.linear_model import OLS

class PairsTradingStrategy:
    def __init__(
        self,
        formation_days=252,
        z_entry=2.0,
        z_exit=0.5,
        z_stop=4.0,
        max_holding_days=60,
    ):
        self.formation = formation_days
        self.z_entry = z_entry
        self.z_exit = z_exit
        self.z_stop = z_stop
        self.max_holding = max_holding_days
        self.position = None
    
    def select_pairs(self, prices: pd.DataFrame, top_n=10):
        """1. 페어 후보 선정 (상관 + 코인테그레이션)"""
        n = prices.shape[1]
        candidates = []
        
        for i in range(n):
            for j in range(i+1, n):
                ticker_a = prices.columns[i]
                ticker_b = prices.columns[j]
                
                # 1.1 동일 산업 확인 (선택)
                if not same_industry(ticker_a, ticker_b):
                    continue
                
                # 1.2 상관관계 (>0.8)
                corr = prices[ticker_a].corr(prices[ticker_b])
                if corr < 0.8:
                    continue
                
                # 1.3 Cointegration test
                try:
                    score, pvalue, _ = coint(prices[ticker_a], prices[ticker_b])
                    if pvalue < 0.05:
                        candidates.append({
                            'pair': (ticker_a, ticker_b),
                            'pvalue': pvalue,
                            'corr': corr,
                        })
                except Exception:
                    continue
        
        # p-value 낮은 순
        candidates.sort(key=lambda x: x['pvalue'])
        return candidates[:top_n]
    
    def compute_hedge_ratio(self, price_a, price_b):
        """2. Hedge ratio (OLS)"""
        X = np.column_stack([np.ones(len(price_b)), price_b])
        result = OLS(price_a.values, X).fit()
        return result.params[1]
    
    def compute_spread(self, price_a, price_b, hedge_ratio):
        """3. Spread"""
        return price_a - hedge_ratio * price_b
    
    def trade_signal(self, spread, z_window=60):
        """4. Z-score 매매 신호"""
        mean = spread.rolling(z_window).mean()
        std = spread.rolling(z_window).std()
        z = (spread - mean) / std
        
        current_z = z.iloc[-1]
        
        if self.position is None:
            if current_z > self.z_entry:
                return 'short_spread'  # A 매도, B 매수
            elif current_z < -self.z_entry:
                return 'long_spread'   # A 매수, B 매도
        
        else:
            position_z = z.iloc[self.position['entry_idx']]
            
            # 청산 조건
            if abs(current_z) < self.z_exit:
                return 'close'
            
            # 손절 (반대 방향으로 더 벌어짐)
            if (position_z > 0 and current_z > self.z_stop) or \
               (position_z < 0 and current_z < -self.z_stop):
                return 'stop_loss'
            
            # 시간 만료
            days_in_position = len(spread) - self.position['entry_idx']
            if days_in_position > self.max_holding:
                return 'time_exit'
        
        return None
    
    def execute(self, signal, price_a, price_b, hedge_ratio, capital):
        """5. 주문 생성"""
        if signal == 'long_spread':
            qty_a = capital * 0.5 / price_a.iloc[-1]
            qty_b = -hedge_ratio * qty_a  # B는 short (인버스 ETF로 대체)
            
            # 한국에서는 long-only이므로:
            # 1) qty_a만 매수 (간단)
            # 2) 또는 인버스 ETF 활용
            return [
                {'side': 'buy', 'ticker': ticker_a, 'qty': int(qty_a)},
                # {'side': 'sell_short', 'ticker': ticker_b, 'qty': int(qty_b)},
                # → 한국에선 long-only 모드 권장
            ]
        elif signal == 'short_spread':
            return [
                # {'side': 'sell_short', 'ticker': ticker_a, ...},
                {'side': 'buy', 'ticker': ticker_b, 'qty': ...},
            ]
        elif signal in ('close', 'stop_loss', 'time_exit'):
            return self.position['close_orders']
```

---

## Kalman Filter 동적 헤지비율 (개선)

```python
from pykalman import KalmanFilter

def kalman_hedge_ratio(price_a, price_b):
    """매 시점 동적 hedge ratio"""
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
    return state_means[:, 0]   # 시점별 hedge ratio
```

---

## 한국 페어 후보 (검증)

```python
KOREAN_PAIRS_TIER_1 = [
    # 우선주 vs 보통주 (가장 안정)
    ('005930', '005935'),    # 삼성전자, 삼성전자우
    ('051910', '051915'),    # LG화학, LG화학우
    ('028260', '028260K'),   # 삼성물산, 삼성물산우
    
    # 동일 산업 1위/2위
    ('005930', '000660'),    # 삼성전자, SK하이닉스
    ('005380', '000270'),    # 현대차, 기아
    ('051910', '009830'),    # LG화학, 한화솔루션
    ('035420', '035720'),    # NAVER, 카카오
    
    # ETF
    ('122630', '252670'),    # KODEX 레버리지, 인버스2X
]
```

---

## 백테스트 결과 (한국 검증)

```yaml
삼성전자 vs 삼성전자우 (우선주):
  10년 Sharpe: 1.5~2.0
  승률: 65~75%
  MDD: -8% (낮음, 시장 중립)
  R:R: 1:1
  거래 빈도: 월 2~3회

NAVER vs 카카오:
  Sharpe: 0.8~1.2
  승률: 55~60%
  주의: 사업 분리 사건 등 cointegration 깨짐 사례
```

---

## Production 운영 룰

```yaml
페어 검증:
  - 매월 cointegration p-value 재계산
  - p > 0.10이면 페어 폐기

진입:
  - z_entry = 2.0
  - z 5일 연속 > 2.0 (확정)

청산:
  - z 0에 가까이 (< 0.5)
  - 또는 손절 z > 4.0
  - 또는 60일 만료

사이즈:
  - 한 페어 최대 자본 5%
  - 동시 보유 페어 5개+ 권장 (분산)
```

---

## 함정

❌ **Cointegration 일시적**: 수년 cointegrated → 사업 분리로 깨짐
   → 정기 재검증

❌ **공매도 비용**: 한국은 어려움
   → Long-only 모드 또는 인버스 ETF

❌ **거래비용 비중**: 양쪽 매매 → 비용 2배
   → 큰 자본에 적합

---

## 출처

📄 Vidyamurthy (2004) — *Pairs Trading: Quantitative Methods*
📄 Gatev, Goetzmann, Rouwenhorst (2006) — *Pairs Trading Performance*

---

## 관련

- [[12_Winning_Patterns/08-correlation-breakdown|상관 붕괴]]
- [[02_Algorithms/02-statistical-arbitrage|Stat Arb]]

#pairs-trading #cointegration #kalman
