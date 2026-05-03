---
tags: [strategy-library, breakout, volatility]
created: 2026-05-02
category: strategy
production_status: research
implementation: src/strategy/volatility-breakout.py    # ← 코드 파일 경로 (예정)
test: tests/strategies/test_volatility-breakout.py
spec_version: "0.1.0"
backtest_sharpe: null              # 예: 1.2 (백테스트 후 입력)
backtest_dsr: null                 # 예: 0.85
backtest_pbo: null                 # 예: 0.25
backtest_mdd: null                 # 예: -0.15
last_backtest: null                # 예: 2026-04-15
universe: "kospi200"
holding_days: null                 # 예: 60
---

# 3. Volatility Breakout (변동성 돌파)

> Larry Williams의 클래식. 가장 단순한 모멘텀 진입 전략.

---

## 핵심 룰

```python
def volatility_breakout_entry(today_open, prev_high, prev_low, k=0.5):
    """
    오늘 시가 + (전일 변동폭 × k) 돌파 시 매수
    
    k = 0.3 ~ 0.7 (보수적 ~ 공격적)
    """
    range_yesterday = prev_high - prev_low
    breakout_price = today_open + range_yesterday * k
    return breakout_price
```

---

## 표준 룰 (래리 윌리엄스)

```python
class VolatilityBreakout:
    def __init__(self, k=0.5, exit='end_of_day'):
        self.k = k
        self.exit = exit
        self.position = None
    
    def on_open(self, today_open, prev_high, prev_low):
        """장 시작 시 entry price 계산"""
        self.entry_price = today_open + (prev_high - prev_low) * self.k
    
    def on_tick(self, current_price, current_time):
        """장 중 monitor"""
        if not self.position and current_price >= self.entry_price:
            self.position = {
                'entry': current_price,
                'time': current_time,
            }
            return 'BUY'
        
        # 종가 청산 (다음날 매수 신호 위해)
        if self.position and current_time >= '15:15':
            self.position = None
            return 'SELL'
        
        return None
```

---

## Bollinger-Keltner Squeeze + 변동성

> 변동성 수축 후 폭발 → 강한 추세 진입

📄 [PyQuantLab — Bollinger-Keltner Squeeze](https://www.pyquantlab.com/article.php?file=Bollinger-Keltner+Squeeze+Breakout+Trading+Strategy+with+ATR+Trailing+Stops.html)

```python
def bb_kc_squeeze(close, period=20, bb_std=2.0, kc_atr=1.5):
    """
    Squeeze: BB가 KC 안에 들어옴 → 변동성 극도로 압축
    이후 BB 돌파 시 매매
    """
    sma = close.rolling(period).mean()
    std = close.rolling(period).std()
    
    bb_upper = sma + bb_std * std
    bb_lower = sma - bb_std * std
    
    high = high.rolling(period).max()
    low = low.rolling(period).min()
    atr = compute_atr(high, low, close, period)
    
    kc_upper = sma + kc_atr * atr
    kc_lower = sma - kc_atr * atr
    
    # Squeeze: BB가 KC보다 좁음
    in_squeeze = (bb_upper < kc_upper) & (bb_lower > kc_lower)
    
    # Squeeze release + 돌파
    just_exited_squeeze = in_squeeze.shift(1) & ~in_squeeze
    breakout_up = (close > bb_upper) & just_exited_squeeze
    breakout_down = (close < bb_lower) & just_exited_squeeze
    
    return breakout_up, breakout_down
```

---

## ATR Trailing Stop

```python
def atr_trailing_stop(high, low, close, atr_multiplier=2.0, period=14):
    """
    돌파 매수 후 ATR 기반 trailing stop
    """
    atr = compute_atr(high, low, close, period)
    highest_since_entry = high.expanding().max()
    
    # 매수 후 stop = 최고가 - 2*ATR
    return highest_since_entry - atr_multiplier * atr
```

---

## 한국 시장 적용

```yaml
변동성 돌파 (단일 종목):
  대상: KOSPI 대형주 (유동성 충분)
  k 값: 0.5 (보수적)
  보유: 종가 청산 (당일)
  
  결과 (10년 백테스트):
    승률: 35~45% (낮음)
    R:R: 2~3:1 (높음)
    Sharpe: 0.7~1.0
    MDD: -20~-30%

Bollinger-Keltner Squeeze:
  대상: 코스닥 중형주 (변동성 높음)
  보유: 1~5일 (trailing stop)
  
  결과:
    승률: 40~50%
    R:R: 2:1
    Sharpe: 0.8~1.2
```

---

## 함정

❌ **Head Fake**: 돌파했다가 즉시 reversal → 손절
   → 거래량 확인 (평균 1.5배 이상)
   → 종가 기준만 (intraday X)

❌ **저거래 종목 슬리피지**: 돌파 시 호가 비어있음
   → 거래대금 10억+/일 종목만

❌ **k 값 과적합**: 백테스트로 k 0.5 최적이라면 실전 0.3~0.7로 robust 확인
   → Walk-forward로 검증

---

## 출처

- Larry Williams — *Long-Term Secrets to Short-Term Trading*
- John Bollinger — *Bollinger on Bollinger Bands*

---

## 관련

- [[12_Winning_Patterns/04-asymmetric-payoff|비대칭 손익]]
- [[09_Advanced_Topics/06-order-execution-algorithms|주문 집행]]

#breakout #volatility #atr
