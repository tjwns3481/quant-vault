---
tags: [risk, stress-test]
created: 2026-05-03
category: performance
status: published
---

# Stress Testing

> "이 시나리오에서 portfolio 어떻게 되나?"

---

## 시나리오 5가지

### 1. Historical Replay
```python
SCENARIOS = {
    '2008_GFC':       ('2008-09-15', '2009-03-09'),
    'COVID_2020':     ('2020-02-19', '2020-03-23'),
    '2022_inflation': ('2022-01-04', '2022-10-13'),
    'Lehman':         ('2008-09-15', '2008-10-31'),
    '2024_yen_carry': ('2024-08-01', '2024-08-15'),
}

def historical_stress(portfolio, scenario):
    start, end = SCENARIOS[scenario]
    period_returns = get_returns(portfolio.tickers, start, end)
    portfolio_return = (portfolio.weights * period_returns.mean()).sum()
    return portfolio_return
```

### 2. Hypothetical (가상)
```yaml
시장 -30% / 1주:
  → portfolio 어떻게?
  
변동성 5배:
  → Sharpe / MDD 어떻게?

상관 모두 +0.9:
  → 분산 효과 사라짐
  → 손실?
```

### 3. Single Factor Shock
```python
shocks = {
    'KOSPI': -0.15,  # KOSPI -15%
    'USD/KRW': +0.10,  # 환율 +10%
    'Oil': -0.30,  # 유가 -30%
}

for factor, shock in shocks.items():
    impact = beta[factor] * shock
    print(f"{factor} {shock:+.1%}: portfolio {impact:+.2%}")
```

### 4. Liquidity Shock
```python
def liquidity_stress():
    # 모든 거래량 50% 감소 시
    # 시장 충격 비례 증가
    new_slippage = current_slippage * 2
    
    # 청산 시간 증가
    liquidation_days = original_days * 2
    
    # Portfolio 영향 계산
```

### 5. Counterparty Failure
```yaml
거래소 다운 / 파산:
  - Upbit 다운 → 크립토 청산 불가
  - KIS 점검 → 매매 중단
  - 글로벌 broker 문제

→ 자본 분산 (여러 거래소)
```

---

## 도구

```python
# riskfolio-Lib
import riskfolio as rp

port = rp.Portfolio(returns=returns)
port.assets_stats(method_mu='hist', method_cov='hist')

# 손실 시나리오
loss = port.cvar_hist(weights, alpha=0.05)  # 5% CVaR
```

---

## 1인 봇 권장

```yaml
매월 1회:
  - Historical replay 5개 시나리오
  - 모든 시나리오에서 손실 < 자본 30%이면 OK
  - 1개라도 -50%+ → 포트폴리오 재구성

매분기:
  - Hypothetical shock 분석
  - Tail hedge 비중 결정
```

---

#stress-test #risk
