---
tags: [mlops, monitoring, pnl]
created: 2026-05-02
category: mlops
status: published
---

# 성능 vs PnL 모니터링

> 트레이딩 ML의 결정적 차이점: 정확도 ≠ PnL.

---

## 두 가지 메트릭 추적

### A. 모델 메트릭 (즉시 측정 가능)
- AUC, Precision, Recall
- F1 score
- Calibration (예측 확률의 정확성)

### B. 비즈니스 메트릭 (지연 측정)
- Daily / Weekly PnL
- Sharpe, Calmar
- MDD
- Win rate, Avg R

→ **둘 다 측정**, 그러나 **PnL이 우선**.

---

## 정확도 vs PnL 불일치 사례

```python
# 모델 A: 정확도 65%, 평균 win 1%, 평균 loss 3%
expectancy_A = 0.65 * 1 - 0.35 * 3 = -0.40   ❌ 손실

# 모델 B: 정확도 45%, 평균 win 5%, 평균 loss 2%
expectancy_B = 0.45 * 5 - 0.55 * 2 = +1.15   ✅ 수익

→ 모델 B가 더 좋은 모델 (정확도 낮아도)
```

---

## 통합 모니터링 패널 (Grafana)

### 1. Model Quality
```
- Daily AUC (rolling 30d)
- Calibration plot (예측 vs 실제 확률)
- Feature importance trend (어떤 피처가 의미 잃나)
- Confusion matrix (daily)
```

### 2. Business Performance
```
- Daily PnL chart
- Equity curve
- Rolling Sharpe (30d, 90d)
- MDD evolution
- Win rate trend
```

### 3. Operational
```
- Predictions/hour
- Prediction latency p50/p99
- Error rate
- Data staleness
```

### 4. Drift
```
- Feature PSI (per feature)
- Target drift score
- Concept drift indicator
```

---

## Calibration 측정

> 모델이 "60% 확률"이라고 했을 때 실제로 60%인가?

```python
from sklearn.calibration import calibration_curve

prob_true, prob_pred = calibration_curve(
    y_true, y_pred_proba,
    n_bins=10
)

# 이상적: prob_true == prob_pred (대각선)
# 모델이 자신감 과잉: prob_pred > prob_true
# 모델이 자신감 부족: prob_pred < prob_true

# Brier Score
brier = np.mean((y_pred_proba - y_true) ** 2)
```

---

## PnL Attribution

> "오늘 수익 +50만원이 어디서 왔나?"

```python
def attribute_pnl(trades):
    by_strategy = trades.groupby('strategy_id')['pnl'].sum()
    by_ticker = trades.groupby('ticker')['pnl'].sum()
    by_signal_type = trades.groupby('signal_type')['pnl'].sum()
    by_holding_period = trades.groupby(
        pd.cut(trades['holding_days'], bins=[0, 1, 7, 30, 999])
    )['pnl'].sum()
    
    return {
        'by_strategy': by_strategy,
        'by_ticker': by_ticker,
        'by_signal': by_signal_type,
        'by_holding': by_holding_period,
    }
```

---

## 알림 규칙

```yaml
Critical:
  - Daily PnL < -2% capital
  - 7d Sharpe < -0.5
  - Model AUC < 0.5 (랜덤 수준)
  - Drift PSI > 0.4

Warning:
  - Daily PnL < -1%
  - Calibration error > 0.15
  - Feature drift > 0.20

Info:
  - 일일 리포트
  - 주간 리포트
```

---

## 1인 봇 단순 버전

```python
class SimpleMonitor:
    def __init__(self, db):
        self.db = db
    
    async def daily_report(self):
        today = datetime.today().date()
        
        # PnL
        pnl = await self.db.compute_daily_pnl(today)
        equity = await self.db.compute_equity_curve()
        
        # Model
        predictions = await self.db.fetch_predictions(today)
        actuals = await self.db.fetch_actuals(today)
        accuracy = (predictions == actuals).mean()
        
        # Drift
        drift = await self.compute_drift_today()
        
        # 텔레그램으로 요약
        msg = f"""
📊 일일 리포트 ({today})

PnL: {pnl:,.0f}원 ({pnl/capital*100:.2f}%)
Equity: {equity:,.0f}원
30d Sharpe: {compute_sharpe(equity[-30:]):.2f}

Model:
  Today accuracy: {accuracy:.1%}
  AUC: {compute_auc(predictions, actuals):.3f}

Drift: {drift['status']}
"""
        await send_telegram(msg)
```

---

## 관련

- [[15_MLOps_for_Trading/03-drift-detection|Drift]]
- [[10_Trading_Bot/07-observability|Observability]]

#monitoring #pnl-attribution
