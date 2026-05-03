<%*
const strategy = await tp.system.prompt("전략 이름");
const date = tp.date.now("YYYY-MM-DD");
-%>
---
tags: [backtest, result]
strategy: <% strategy %>
backtest_date: <% date %>
status: pending_review     # pending_review | passed | failed
---

# 백테스트: <% strategy %> (<% date %>)

## 🎯 가설
> 

## ⚙️ 설정
```yaml
universe: kospi200
period: 2018-01-01 ~ 2026-04-30
initial_capital: 100,000,000 KRW
fees: 0.0015
slippage: 0.001
holding_days: 21
n_trials_so_far: ___      # 다중시도 보정용
```

## 📊 결과

### 핵심 지표
| 지표 | 값 | 통과 |
|---|---|---|
| Total Return | ___% | - |
| CAGR | ___% | - |
| **Sharpe** | ___ | > 1.0 ✅/❌ |
| **DSR** | ___ | > 0.85 ✅/❌ |
| **PBO** | ___ | < 0.30 ✅/❌ |
| Sortino | ___ | - |
| Calmar | ___ | > 0.5 |
| MDD | ___% | > -25% |
| Win Rate | ___% | - |
| Avg R | ___ | > 0.3 |

### 분포
- Skewness: ___
- Kurtosis: ___

### 레짐별
| Regime | Sharpe | MDD | N trades |
|---|---|---|---|
| Bull | ___ | ___ | ___ |
| Bear | ___ | ___ | ___ |
| Sideways | ___ | ___ | ___ |
| Crisis | ___ | ___ | ___ |

## 🧪 Robustness
- [ ] Walk-Forward Efficiency > 0.5
- [ ] CPCV path 분포 안정
- [ ] 파라미터 ±10% 변경 견딤
- [ ] Universe 5% 무작위 제외 견딤

## ⚠️ 발견된 함정
- 

## 🎯 결정
- [ ] 페이퍼 트레이딩 진행
- [ ] 추가 검증 필요 (이유: )
- [ ] 폐기 (이유: )

## 🔗
- 전략 스펙: [[]]
- 코드: `src/strategy/...`
