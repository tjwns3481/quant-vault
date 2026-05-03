---
tags: [advanced, risk, kelly, var]
created: 2026-05-02
category: advanced
status: published
---

# Risk Management

> "시장은 똑똑한 사람을 무너뜨리는 게 아니라, 자본 관리 못 하는 사람을 무너뜨린다."

---

## 1. Kelly Criterion (1956)

> 장기 자본 성장 최대화 베팅 사이즈

🌐 [Kelly criterion — Wikipedia](https://en.wikipedia.org/wiki/Kelly_criterion)

### 공식
```
f* = (bp - q) / b
   = p - q/b

p = 승률
q = 1 - p (패율)
b = 손익비 (win/loss)
f* = 자본 대비 베팅 비율
```

### 예시
- 승률 60%, 손익비 1:1 → f* = 0.6 - 0.4/1 = **0.2** (자본 20%)
- 승률 50%, 손익비 2:1 → f* = 0.5 - 0.5/2 = **0.25**

### 실전: Fractional Kelly ⭐
- **Half Kelly**: 최적 성장의 75% 캡쳐, MDD 50% 감소
- **Quarter Kelly**: 더 안전, 75% 성장의 절반
- **대부분 프로 트레이더는 Quarter ~ Half Kelly**

```python
def fractional_kelly(p, b, fraction=0.25):
    """
    p: 승률
    b: 손익비
    fraction: 0.25 (Quarter) ~ 0.5 (Half)
    """
    full_kelly = p - (1-p)/b
    return max(0, full_kelly * fraction)
```

### Kelly의 위험
- 승률/손익비 추정 오차에 매우 민감
- Full Kelly = 50% 확률로 자본 절반 손실
- → **추정의 불확실성을 고려해 Fractional 필수**

---

## 2. Optimal F (Ralph Vince)

> Kelly의 일반화. 가변 손익에 대응.

📄 Vince (1990) — *Portfolio Management Formulas*

```
f* = N개 과거 거래에서 TWR(Terminal Wealth Relative) 최대화

TWR(f) = ∏ [1 + f · (-trade_i / worst_loss)]

f* = argmax_f TWR(f)
```

### Kelly vs Optimal F

| | Kelly | Optimal F |
|---|---|---|
| 입력 | 승률 + 손익비 | 거래 히스토리 |
| 가정 | 이항 분포 | 임의 분포 |
| 변동성 | 매우 높음 | 매우 높음 (역시) |
| 실전 | Fractional 권장 | Fractional 권장 |

→ 둘 다 Fractional 사용

---

## 3. Fixed Fractional (보수적 표준)

```
position_size = capital * fixed_pct  # 보통 1~2%
```

### 1R Risk Rule
```
1R = 자본 1% (또는 0.5%)
losing trade max = 1R
position_size = 1R / (entry - stop_loss)
```

→ **Van Tharp의 표준**. 대부분 1인 트레이더 권장.

---

## 4. Value at Risk (VaR)

> "95% 확률로 1일 손실이 X 이하"

### 계산법

**1. Historical VaR**
```python
returns = portfolio_daily_returns
VaR_95 = np.percentile(returns, 5)  # 하위 5%
```

**2. Parametric VaR (정규 가정)**
```
VaR_95 = -1.645 · σ
VaR_99 = -2.326 · σ
```

**3. Monte Carlo VaR**
- 분포 시뮬레이션

### 한계
- **Tail 무시** — 5% 미만 사건의 크기 모름
- 정규 가정 (실제는 fat-tail)
- → CVaR로 보완

---

## 5. Conditional VaR (CVaR / Expected Shortfall)

> "95% 분위 이하 사건의 평균 손실"

```python
returns = portfolio_daily_returns
var_95 = np.percentile(returns, 5)
cvar_95 = returns[returns <= var_95].mean()
```

장점:
- Tail 정보 포함
- Coherent risk measure (수학적 성질 좋음)
- Basel 3 표준 (은행 규제)

→ **VaR보다 CVaR 권장**

---

## 6. Maximum Drawdown (MDD)

```python
def max_drawdown(returns):
    cum = (1 + returns).cumprod()
    peak = cum.expanding(min_periods=1).max()
    dd = (cum - peak) / peak
    return dd.min()  # 가장 큰 낙폭
```

### 한도 설정
```yaml
시스템 정지 룰:
  - MDD < -15% → 자본 50% 인출, 절반만 운용
  - MDD < -25% → 시스템 전면 정지, 분석
  - MDD < -35% → 시스템 폐기
```

---

## 7. Position Sizing 종합

```python
def position_size(
    capital,
    entry_price,
    stop_loss_price,
    method='fixed_1r',
    win_rate=None,
    payoff_ratio=None,
    kelly_fraction=0.25,
):
    if method == 'fixed_1r':
        risk_per_trade = capital * 0.01
        return risk_per_trade / (entry_price - stop_loss_price)
    
    elif method == 'fractional_kelly':
        f = win_rate - (1-win_rate)/payoff_ratio
        f = max(0, f * kelly_fraction)
        return capital * f / entry_price
    
    elif method == 'volatility_target':
        # 변동성 타겟팅
        target_daily_vol = 0.01  # 1%
        position_vol = atr  # 14일 ATR
        return capital * target_daily_vol / position_vol
```

---

## 추천 룰셋 (1인 퀀트)

```yaml
1포지션 한도:    자본의 5~10%
1트레이드 손실:  자본의 0.5~1% (1R)
동시 보유:       5~10 종목
일일 거래 한도:   3~5회 (과매매 방지)
주간 손실 한도:   자본 5% (도달 시 1주일 정지)
월간 손실 한도:   자본 10% (도달 시 2주 정지)
MDD 한도:        20% (도달 시 시스템 점검)
```

---

## 출처

📄 Kelly (1956) — *A New Interpretation of Information Rate*
📕 Vince (1990) — *Portfolio Management Formulas*
📕 Van Tharp — *Trade Your Way to Financial Freedom*
📄 [Application of Fractional Kelly (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5027918)
🌐 [QuantInsti — Position Sizing](https://blog.quantinsti.com/position-sizing/)
🌐 [Alpha Theory — Kelly in Practice](https://www.alphatheory.com/blog/kelly-criterion-in-practice-1)
🌐 [QuantifiedStrategies — Kelly vs Optimal F](https://www.quantifiedstrategies.com/kelly-criterion-vs-optimal-f/)

---

## 관련

- [[09_Advanced_Topics/01-portfolio-optimization|Portfolio Optimization]]
- [[08_Backtesting_Deep/06-seven-sins-of-backtesting|7대 죄악]]

#kelly #risk #position-sizing #var
