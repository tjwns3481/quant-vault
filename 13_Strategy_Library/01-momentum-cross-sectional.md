---
tags: [strategy-library, momentum, cross-sectional]
created: 2026-05-02
category: strategy
production_status: research
implementation: src/strategy/momentum-cross-sectional.py    # ← 코드 파일 경로 (예정)
test: tests/strategies/test_momentum-cross-sectional.py
spec_version: "0.1.0"
backtest_sharpe: null              # 예: 1.2 (백테스트 후 입력)
backtest_dsr: null                 # 예: 0.85
backtest_pbo: null                 # 예: 0.25
backtest_mdd: null                 # 예: -0.15
last_backtest: null                # 예: 2026-04-15
universe: "kospi200"
holding_days: null                 # 예: 60
---

# 1. Cross-Sectional Momentum

> 가장 견고한 알파 중 하나. Carhart (1997) + 이후 수십 편 논문 검증.

---

## 핵심 아이디어

```
12개월 수익률 상위 → 다음 1개월에도 강함 (모멘텀 지속)
12개월 수익률 하위 → 다음 1개월에도 약함

매수: 상위 10분위
매도: 하위 10분위 (한국에선 인버스 ETF 또는 cash)
```

📄 Carhart (1997) — *On Persistence in Mutual Fund Performance*

---

## 표준 룰: 12-1 모멘텀

```python
def momentum_12_1(prices, today):
    """
    12-1 모멘텀:
      - 12개월 (252영업일) 수익률
      - 단, 직전 1개월 (21영업일) 제외 (단기 reversal 회피)
    """
    end = today - timedelta(days=21)
    start = today - timedelta(days=252)
    return prices.loc[end] / prices.loc[start] - 1
```

---

## 백테스트 코드

```python
import pandas as pd
import numpy as np

def momentum_strategy(prices, top_pct=0.1, hold_period=21, rebalance=21):
    """
    매월 (21영업일) 리밸런싱
    상위 10분위 동등 가중 매수
    """
    universe = prices.columns
    dates = prices.index
    
    portfolio = pd.DataFrame(0, index=dates, columns=universe)
    
    rebalance_dates = dates[::rebalance]
    
    for rebal_date in rebalance_dates:
        # 1. 12-1 모멘텀 계산
        idx = dates.get_loc(rebal_date)
        if idx < 252:
            continue
        
        mom = (
            prices.iloc[idx-21] / prices.iloc[idx-252] - 1
        )
        
        # 2. 상위 10% 선택
        top_universe = mom.dropna().nlargest(int(len(universe) * top_pct))
        
        # 3. 동등 가중
        weights = pd.Series(1/len(top_universe), index=top_universe.index)
        
        # 4. 다음 리밸런스까지 보유
        next_rebal_idx = min(idx + rebalance, len(dates) - 1)
        portfolio.iloc[idx:next_rebal_idx][top_universe.index] = weights.values
    
    # 일별 수익률
    daily_returns = (portfolio.shift(1) * prices.pct_change()).sum(axis=1)
    return daily_returns
```

---

## 한국 시장 결과 (역사적)

```yaml
1990~2024 (코스피 200):
  연평균 수익: 12~15%
  Sharpe: 0.8~1.0
  MDD: -25~-35%
  
약점:
  - V자 반등 (2009, 2020)에 박살: -40~-50%
  - 횡보장 (2015~2019)에 약함
  
강점:
  - 강세장 / 약세장 모두에서 작동 (long-short)
  - 한국에선 long-only도 작동
```

---

## 개선 변형 5가지

### 1. Risk Parity Momentum
```python
# 변동성 역수 가중 (분산 효과)
weights = (1 / vol[top_universe.index])
weights /= weights.sum()
```

### 2. Idiosyncratic Momentum (잔차 모멘텀)
```python
# 시장/산업 팩터 제거 후 잔차 모멘텀
residual_returns = returns - market_factor.dot(loadings)
mom = residual_returns.rolling(252).sum()
```

### 3. Time-Series Momentum (절대 모멘텀)
```python
# 해당 종목의 시간 모멘텀 + cross-sectional
ts_mom = (prices / prices.shift(252) > 1)  # 절대 12개월 양수
cs_mom = mom_rank > 0.9                     # 상위 10%
buy = ts_mom & cs_mom
```

### 4. Quality Filter (Quality Momentum)
```python
# 모멘텀 + 퀄리티 결합
quality_score = (roe.rank() + fcf_yield.rank()) / 2
combined = mom_rank * 0.7 + quality_score * 0.3
```

### 5. Momentum Crash Protection
```python
# Daniel & Moskowitz (2016): 시장 변동성 높을 때 sizing 축소
realized_vol = returns.rolling(60).std() * np.sqrt(252)
target_vol = 0.15  # 15%
size_multiplier = min(target_vol / realized_vol, 1.5)
```

---

## 한국 인버스 ETF 활용

> 한국 일반 종목 공매도 어려움 → 약세 신호엔 인버스 ETF

```python
def korean_momentum_signal(today):
    momentum_strength = compute_market_momentum()  # KOSPI 12개월
    
    if momentum_strength > 0.10:
        # 강세장 → 모멘텀 long
        return long_top_decile()
    elif momentum_strength < -0.10:
        # 약세장 → 인버스 ETF
        return long_inverse_etf('114800')  # KODEX 200 인버스
    else:
        return cash_position()
```

---

## Production 운영

```yaml
리밸런싱 주기: 월 1회 (21 영업일)
유니버스: 코스피200 또는 시총 상위 300
한 종목 최대: 자본 5%
손절: 종목 -15% (개별)
포트폴리오 손절: -20%

실행:
  - 매월 첫 거래일 09:30 ~ 11:00 분할 매매 (VWAP)
  - 청산도 같은 시간대 분할
  - 거래비용 0.4% 가정 (매수+매도)
```

---

## 함정

❌ **단기 거래 (1~5일)**: 단기 momentum은 reversal로 작동 → 12-1 권장
❌ **소형주 집중**: 유동성 부족 → 시총 상위 200만
❌ **세금 무시**: 빈번한 리밸런싱 → 세금 폭증 (한국은 다행히 양도세 일반인 면제)

---

## 출처

- Jegadeesh & Titman (1993) — *Returns to Buying Winners and Selling Losers*
- Carhart (1997) — *On Persistence in Mutual Fund Performance*
- Daniel & Moskowitz (2016) — *Momentum Crashes*

---

## 관련

- [[09_Advanced_Topics/05-factor-investing-deep|팩터 투자]]
- [[12_Winning_Patterns/02-regime-filter-trading|레짐 필터]]

#momentum #cross-sectional
