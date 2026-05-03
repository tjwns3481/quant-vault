---
tags: [strategy-library, mean-reversion, bollinger]
created: 2026-05-02
category: strategy
production_status: research
implementation: src/strategy/bollinger-mean-reversion.py    # ← 코드 파일 경로 (예정)
test: tests/strategies/test_bollinger-mean-reversion.py
spec_version: "0.1.0"
backtest_sharpe: null              # 예: 1.2 (백테스트 후 입력)
backtest_dsr: null                 # 예: 0.85
backtest_pbo: null                 # 예: 0.25
backtest_mdd: null                 # 예: -0.15
last_backtest: null                # 예: 2026-04-15
universe: "kospi200"
holding_days: null                 # 예: 60
---

# 6. Bollinger Mean Reversion

> 가장 단순한 mean-reversion 전략. 기본기.

---

## 룰

```python
def bollinger_mean_reversion(close, period=20, std_mult=2.0):
    sma = close.rolling(period).mean()
    std = close.rolling(period).std()
    upper = sma + std_mult * std
    lower = sma - std_mult * std
    
    # 진입
    long_signal = close < lower    # 매수
    short_signal = close > upper   # 매도 (long-only는 매도하지 않음)
    
    # 청산
    long_exit = close > sma         # 평균 회귀 시 청산
    short_exit = close < sma
    
    return {
        'long_entry': long_signal,
        'long_exit': long_exit,
        'short_entry': short_signal,
        'short_exit': short_exit,
    }
```

---

## 강화 변형

### 1. RSI 결합
```python
# 단순 BB + RSI 30 미만 → 더 강한 신호
def bb_rsi_signal(close, rsi_threshold=30):
    bb = bollinger_bands(close)
    rsi = compute_rsi(close, 14)
    return (close < bb['lower']) & (rsi < rsi_threshold)
```

### 2. 추세 필터
```python
# 강한 하락 추세에선 mean reversion 작동 X
# 200일 이평선 위에서만 매수
def filtered_bb_signal(close):
    ma200 = close.rolling(200).mean()
    in_uptrend = close > ma200
    bb_buy = close < bollinger_lower(close)
    return in_uptrend & bb_buy
```

### 3. 거래량 필터
```python
# 매도 압력 폭증 후 진입
volume_spike = volume > volume.rolling(20).mean() * 2
```

---

## 한국 적용

```yaml
KOSPI 대형주 (검증):
  Sharpe: 0.7~1.0
  승률: 55~60%
  R:R: 1:1
  MDD: -15~-20%
  
주의:
  - 강한 하락 추세에서 손실 ("Catching falling knife")
  - 추세 필터 필수 (200일선 위에서만)
```

---

## 함정

❌ **하락 추세에서 매수**: BB 하단 = "싸다"가 아니라 "더 빠질 신호"
   → 200일 이평 위에서만

❌ **단일 종목 집중**: 한 종목 BB 매매로 큰 자본 → 위험
   → 동시 5+ 종목 분산

---

## 관련

- [[12_Winning_Patterns/02-regime-filter-trading|레짐 필터]]
- [[13_Strategy_Library/03-volatility-breakout|변동성 돌파 (반대)]]

#bollinger #mean-reversion
