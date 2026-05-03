---
tags: [winning-patterns, payoff, risk-reward]
created: 2026-05-02
category: winning-patterns
status: published
---

# 4. 비대칭 손익비 (R:R 3:1+)

> "승률 30%로도 수익날 수 있다. 손익비가 3:1이면."
> "승률 70%여도 손실날 수 있다. 손익비가 1:5라면."

---

## 수학

```
기댓값 E = p·W - (1-p)·L
        = p·R·L - (1-p)·L
        = L·(p·R - (1-p))

R = W/L (손익비)
p = 승률

E > 0 조건: p > 1/(1+R)

R=1 (1:1):  p > 50%
R=2 (2:1):  p > 33.3%
R=3 (3:1):  p > 25%        ← 강력
R=5 (5:1):  p > 16.7%
```

---

## 비대칭 패턴 6가지

### 1. **Tight Stop, Wide Target** (기본)
```python
entry = 100
stop_loss = 97        # -3%
take_profit = 109     # +9%
# R:R = 3:1
```

### 2. **Trailing Stop**
```python
# 진입 후 가격이 오르면 stop도 따라 올림
def trailing_stop(entry, current, high_since_entry, atr):
    if current > entry:
        return high_since_entry - 2 * atr
    return entry - 2 * atr
```

### 3. **Multi-Target Exit**
```python
# 분할 익절: 수익이 R 도달 시 1/3, 2R 시 1/3, 3R+ 시 1/3
positions = [
    {'qty': qty/3, 'target': entry + 1*risk},  # 1R
    {'qty': qty/3, 'target': entry + 2*risk},  # 2R
    {'qty': qty/3, 'target': entry + 3*risk},  # 3R+
]
```

### 4. **Volatility-Based Sizing**
```python
def vol_based_target(entry, atr_14, target_R=3):
    return entry + target_R * atr_14 * 1.5
```

### 5. **Pyramiding (성공 시 추가)**
```python
# 1차 진입 100주
# +R 도달 시 추가 50주 (stop은 entry로 올림)
# +2R 도달 시 추가 30주 (stop은 +R로 올림)
# 총 보유: 180주, 평균 진입가는 ~+0.5R
# 위험: 작아짐 (이미 lock된 수익이 있음)
```

### 6. **Convex Payoff (옵션 매수)**
```python
# 풋 매수로 tail risk 제한
# 콜 매수로 upside 무한
# 단, 시간가치 비용 있음
```

---

## 손익비 향상 기법

### A. Stop을 좁게
```yaml
방법:
  - ATR 기반 (1~1.5 × ATR)
  - 최근 swing low
  - 매수가의 2~3% (단순)
  - Volatility breakout의 반대편

장점: 손실 작음 → R 자동 향상
단점: stop 자주 hit → 승률 ↓ (트레이드오프)
```

### B. Target을 멀리
```yaml
방법:
  - Fibonacci extension
  - Resistance level
  - 3 × stop_distance
  - ATR × 3~5

장점: 큰 수익
단점: 도달 안 할 가능성 (시간 손실)
```

### C. 진입 후 "결정 시점" 활용
```yaml
1R 도달 시:
  - Stop을 진입가로 (break-even)
  - 무위험 트레이드 됨

2R 도달 시:
  - Stop을 +1R로
  - Lock-in profit

장점: 불확실성 줄임
단점: 일찍 stop out 가능
```

---

## R 추적

```python
class TradeRecord:
    def __init__(self, entry, stop, target, qty):
        self.entry = entry
        self.stop = stop
        self.target = target
        self.qty = qty
        
        self.risk = abs(entry - stop)         # 1R 정의
        self.reward = abs(target - entry)
        self.rr_ratio = self.reward / self.risk
    
    def pnl_in_R(self, exit_price):
        """결과를 R 단위로 측정"""
        if self.qty > 0:  # long
            return (exit_price - self.entry) / self.risk
        else:  # short
            return (self.entry - exit_price) / self.risk

# 100건 거래 후 분석
trades_in_R = [t.pnl_in_R(exit) for t, exit in trade_history]

avg_R = np.mean(trades_in_R)              # > 0 이어야
median_R = np.median(trades_in_R)
sum_R = np.sum(trades_in_R)               # 누적

# 최고/최악
best = np.max(trades_in_R)
worst = np.min(trades_in_R)               # 보통 -1R (stop 작동)

# 분포
print(pd.Series(trades_in_R).describe())
```

---

## Avg Win / Avg Loss (Payoff Ratio)

```python
wins = [t for t in trades if t.pnl > 0]
losses = [t for t in trades if t.pnl < 0]

avg_win = np.mean([t.pnl for t in wins])
avg_loss = abs(np.mean([t.pnl for t in losses]))
payoff_ratio = avg_win / avg_loss

win_rate = len(wins) / len(trades)
expectancy = win_rate * avg_win - (1 - win_rate) * avg_loss

print(f"Win rate: {win_rate:.1%}")
print(f"Payoff: {payoff_ratio:.2f}")
print(f"Expectancy per trade: {expectancy:.0f}원")
```

---

## 비대칭 손익을 만드는 시그널 패턴

### 패턴 1: Breakout
```yaml
조건: 거래량 + 가격 돌파
Stop: 돌파 직전 저항선 (좁음)
Target: 측정된 박스권 길이만큼 (멈)
R:R: 3:1 ~ 5:1 가능
```

### 패턴 2: Pullback in Trend
```yaml
조건: 강한 추세 중 일시 조정
Stop: 직전 swing low
Target: 추세 연장
R:R: 2:1 ~ 4:1
```

### 패턴 3: 돌파 실패 (Failure)
```yaml
조건: 박스 상단 돌파했다가 다시 박스 안으로
Stop: 박스 상단 (좁음)
Target: 박스 하단 (멀음)
R:R: 3:1
```

### 패턴 4: 이벤트 기반 (이익실현 후 반등)
```yaml
조건: 호재 발표 후 일시 매도 압력
Stop: 호재 발표 전 가격 - 1%
Target: +5%~10%
R:R: 5:1+
```

---

## 통계적 검증

```python
# 백테스트에서 R 분포 측정
trades_R = backtest_results['pnl_in_R']

# 통계
mean_R = trades_R.mean()
sigma = trades_R.std()
sharpe_per_trade = mean_R / sigma

# 통과 기준
assert mean_R > 0.3, "Insufficient edge"
assert sharpe_per_trade > 0.5, "Too noisy"

# 분포
sns.histplot(trades_R, bins=30)
# 우측 꼬리(큰 수익) 길어야 함 (왜도 > 0)
```

---

## 손익비를 깨는 함정

❌ **Stop을 너무 좁게 → whip-saw**
   - 변동성에 stop 자주 hit
   - 승률 폭락

❌ **Target을 너무 멀게**
   - 도달 빈도 낮음
   - 시간 비용

❌ **Stop을 옮기는 것 (loosen)**
   - "조금만 더..." 함정
   - 큰 손실로 이어짐
   - **절대 금지**

❌ **Target만 옮기기**
   - 익절 안 함, 욕심
   - 결국 후회

→ **사전에 정한 R:R 룰 절대 지킬 것**

---

## 한국 시장 적용

```yaml
KOSPI 대형주:
  ATR 기반 R:R:    1.5 × ATR stop, 4 × ATR target → R:R 2.7:1
  변동성:           낮음 → 시간 오래 걸림
  체결:             좋음

KOSDAQ 중소형주:
  ATR 기반 R:R:    1.0 × ATR stop, 3 × ATR target → R:R 3:1
  변동성:           높음 → 빠른 도달
  체결:             좋음
  주의:             gap 위험 (장 시작 -10%)
```

---

## 관련

- [[12_Winning_Patterns/01-meta-labeling-precision|Meta-Labeling]]
- [[09_Advanced_Topics/02-risk-management|Kelly + 사이즈]]

#payoff #risk-reward #asymmetric
