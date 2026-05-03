---
tags: [backtesting, execution, slippage, almgren-chriss]
created: 2026-05-02
category: backtesting
status: published
---

# 체결/슬리피지 모델 (Execution Modeling)

> 백테스트와 실거래의 가장 큰 격차 원인.
> "백테스트 +30% / 실거래 -10%"의 절반은 여기서 발생.

---

## 슬리피지의 4대 원인

| 원인 | 설명 | 예시 |
|---|---|---|
| **Bid-Ask Spread** | 매수=ask, 매도=bid → 즉시 손해 | 코스피 0.05~0.15% |
| **Market Impact** | 큰 주문이 가격을 움직임 | 거래대금 10% 주문 = ~0.5% impact |
| **Latency Slippage** | 신호→주문 지연 사이 가격 변동 | μs~s 단위 |
| **Adverse Selection** | 정보 우위자에게 체결됨 | LP 주문이 정확히 안 됨 |

---

## 단순 모델 (Backtrader 기본)

```python
slippage = trade_price * fixed_pct  # 예: 0.1%
fill_price = signal_price ± slippage
```

장점: 빠름
단점: 거래량/시장상황 무시 → 작은 주문엔 과대, 큰 주문엔 과소

---

## Almgren-Chriss 모델 (1999, 2000)

> 최적 청산 (Optimal Liquidation)의 표준
> 시장 충격 vs 시간 위험 트레이드오프

📄 [Almgren-Chriss (PDF)](https://www.smallake.kr/wp-content/uploads/2016/03/optliq.pdf)

### 핵심 가정

가격 동학:
```
S_t = S_0 + σ·B_t - γ·X_t          (영구 충격)
S~_t = S_t - η·v_t                  (일시 충격)

여기서:
  X_t = 시간 t의 보유량
  v_t = 거래 속도 = -dX_t/dt
  γ   = 영구 시장 충격 계수
  η   = 일시 시장 충격 계수
  σ   = 변동성
```

### 비용 함수

```
E[비용] = γ/2 · X²₀ + η/T · X²₀     (실행 비용)
Var[비용] = σ² · ∑X²_t · Δt          (실행 위험)
```

목적: minimize E[Cost] + λ·Var[Cost]
- λ = 위험회피계수
- λ ↑ → 빠른 청산 (위험 회피)
- λ ↓ → 천천히 청산 (비용 절감)

### 최적해

```
X_t = X_0 · sinh(κ·(T-t)) / sinh(κ·T)

κ = sqrt(λ·σ² / η)
```

---

## 단순화된 슬리피지 모델 (실용)

### 1. Square-Root 임팩트
```
impact = α · σ · sqrt(Q / V_avg)

Q     = 주문 사이즈
V_avg = 평균 거래량
σ     = 변동성
α     = 0.1~1.0 (자산별)
```

📄 Almgren et al. (2005) — *Direct Estimation of Equity Market Impact*

### 2. Linear 임팩트 (단순)
```
impact = β · (Q / V_daily)
```

### 3. Power-Law 임팩트
```
impact = β · (Q / V_daily)^δ        # δ ≈ 0.5~0.7
```

---

## 실전 백테스트 슬리피지 가정

### 한국 시장 (보수적)

```python
def korean_slippage(price, side, qty, daily_volume, volatility):
    """
    side: 'buy' or 'sell'
    """
    # 1. Spread
    spread_cost = price * 0.0005  # 0.05%
    
    # 2. Square-root impact
    participation = qty / daily_volume
    impact_pct = 0.5 * volatility * np.sqrt(participation)
    impact_cost = price * impact_pct
    
    # 3. Latency (보수적)
    latency_cost = price * 0.0001  # 0.01%
    
    total_slippage = spread_cost + impact_cost + latency_cost
    
    if side == 'buy':
        return price + total_slippage
    else:
        return price - total_slippage
```

### 코스피 vs 코스닥

```yaml
KOSPI 200 (대형주):
  spread:     0.03~0.08%
  impact:     낮음
  latency:    낮음
  total:      0.1~0.3%

KOSDAQ 소형주:
  spread:     0.2~0.5%
  impact:     높음 (얕은 호가)
  latency:    높음
  total:      0.5~2.0%

거래세 (매도):
  KOSPI:      0.18%
  KOSDAQ:     0.18%
```

---

## RL 기반 최적 실행 (최신)

📄 [arXiv 2510.22206 — Market Simulation-based RL for Execution](https://arxiv.org/html/2510.22206)

- 시장 시뮬레이터에서 RL이 직접 실행 정책 학습
- 슬리피지를 market impact + execution risk로 분해
- 반응형 시뮬레이션 (주문이 호가에 영향)

---

## 백테스트 검증 체크리스트

- [ ] 거래비용 (수수료) 명시 — 왕복 0.015~0.05%
- [ ] 거래세 (매도 시) 0.18%
- [ ] Bid-Ask 스프레드 모델
- [ ] Market Impact (거래량 기반)
- [ ] 체결 가능성 (호가 부족 시 체결 안 됨)
- [ ] 동시호가 / 시간외 별도 처리
- [ ] 단일가 매매 (10:00, 14:50 등) 처리

---

## 도구

- **vectorbt**: `fees`, `fixed_fees`, `slippage` 파라미터
- **backtrader**: `setcommission`, `setslippage_perc`
- **자체 구현**: 위 함수 사용 (가장 정확)

---

## 출처

📄 [Almgren & Chriss (2000) — Optimal Execution of Portfolio Transactions](https://www.smallake.kr/wp-content/uploads/2016/03/optliq.pdf)
📄 [Almgren et al. (2005) — Direct Estimation of Market Impact (PDF)](https://www.cis.upenn.edu/~mkearns/finread/costestim.pdf)
📄 [Gatheral — Optimal Execution (Math Finance)](http://mathfinance.sns.it/wp-content/uploads/2010/12/Gatheral_Optim_Exec.pdf)
🌐 [QuestDB — Almgren-Chriss Glossary](https://questdb.com/glossary/optimal-execution-strategies-almgren-chriss-model/)
💻 [GitHub: Optimal-Portfolio-Transactions](https://github.com/viai957/Optimal-Portfolio-Transactions)

---

## 관련

- [[03_Methodology/05-data-pitfalls|데이터 함정]]
- [[02_Algorithms/01-hft-market-making|HFT 마켓메이킹]]

#execution #slippage #almgren-chriss
