---
tags: [code, vectorbt, backtest]
created: 2026-05-02
category: code
status: published
---

# vectorbt 백테스트 (전체 예제)

```python
# src/backtest/vectorbt_runner.py
import vectorbt as vbt
import pandas as pd
import numpy as np
from pykrx import stock

def run_full_backtest(
    universe: list,
    start: str,
    end: str,
    strategy_func,
    init_cash: float = 100_000_000,
):
    # 1. 데이터 수집
    print("Loading data...")
    prices = pd.DataFrame()
    for ticker in universe:
        df = stock.get_market_ohlcv(start, end, ticker)
        prices[ticker] = df['종가']
    prices = prices.dropna()
    
    # 2. 전략 적용
    print("Generating signals...")
    entries, exits = strategy_func(prices)
    
    # 3. 백테스트
    print("Running backtest...")
    pf = vbt.Portfolio.from_signals(
        prices,
        entries=entries,
        exits=exits,
        init_cash=init_cash,
        fees=0.0015,        # 0.15% 수수료
        slippage=0.001,     # 0.1% 슬리피지
        freq='D',
        size_type='value',
        size=init_cash * 0.05,  # 5% 사이즈
    )
    
    # 4. 성과
    stats = pf.stats()
    
    # 5. 추가 지표
    returns = pf.daily_returns().dropna()
    
    sharpe = pf.sharpe_ratio()
    sortino = pf.sortino_ratio()
    calmar = pf.calmar_ratio()
    mdd = pf.max_drawdown()
    
    # DSR (Deflated Sharpe)
    dsr = compute_dsr(
        sr_observed=sharpe,
        n_trials=1,  # 단일 백테스트면 1
        t_years=len(returns) / 252,
        skewness=returns.skew(),
        kurtosis=returns.kurtosis(),
    )
    
    print(f"""
=== Backtest Results ===
Total Return: {pf.total_return():.2%}
CAGR: {(1 + pf.total_return()) ** (252/len(returns)) - 1:.2%}
Sharpe: {sharpe:.2f}
Sortino: {sortino:.2f}
Calmar: {calmar:.2f}
MDD: {mdd:.2%}
DSR: {dsr:.3f}
Win Rate: {pf.win_rate():.2%}
""")
    
    # 6. 시각화
    pf.plot().show()
    
    return pf

# 전략 예시: 이동평균 돌파
def ma_crossover_strategy(prices):
    fast_ma = vbt.MA.run(prices, 20)
    slow_ma = vbt.MA.run(prices, 60)
    entries = fast_ma.ma_crossed_above(slow_ma)
    exits = fast_ma.ma_crossed_below(slow_ma)
    return entries, exits

# 실행
if __name__ == "__main__":
    universe = stock.get_index_portfolio_deposit_file("1028")  # 코스피200
    pf = run_full_backtest(
        universe=universe[:50],  # 상위 50
        start="20180101",
        end="20260501",
        strategy_func=ma_crossover_strategy,
    )
```

---

## DSR 계산 함수

```python
from scipy.stats import norm

def compute_dsr(sr_observed, n_trials, t_years, skewness, kurtosis,
                sr_variance_across_trials=0):
    """Deflated Sharpe Ratio"""
    emc = 0.5772
    
    if n_trials == 1:
        sr_max_expected = 0
    else:
        sr_max_expected = np.sqrt(sr_variance_across_trials) * (
            (1 - emc) * norm.ppf(1 - 1/n_trials) +
            emc * norm.ppf(1 - 1/(n_trials * np.e))
        )
    
    sr_std = np.sqrt(
        (1 - skewness * sr_observed +
         (kurtosis - 1) / 4 * sr_observed ** 2) / (t_years * 252 - 1)
    )
    
    z = (sr_observed - sr_max_expected) / sr_std
    return norm.cdf(z)
```

---

## Walk-Forward Analysis

```python
def walk_forward(prices, strategy_func, train_days=252, test_days=63, step=63):
    results = []
    for start in range(0, len(prices) - train_days - test_days, step):
        train = prices.iloc[start : start + train_days]
        test = prices.iloc[start + train_days : start + train_days + test_days]
        
        # 학습 데이터로 파라미터 최적화
        best_params = optimize(strategy_func, train)
        
        # 테스트 데이터에서 평가
        entries, exits = strategy_func(test, **best_params)
        pf_test = vbt.Portfolio.from_signals(test, entries, exits)
        
        results.append({
            'period_start': test.index[0],
            'sharpe': pf_test.sharpe_ratio(),
            'return': pf_test.total_return(),
            'params': best_params,
        })
    
    return pd.DataFrame(results)
```

---

#code #vectorbt #backtest
