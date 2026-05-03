---
tags: [mlops, shadow-mode, deployment]
created: 2026-05-02
category: mlops
status: published
---

# Shadow Mode 배포

> 새 모델을 실거래 옆에서 "그림자처럼" 돌려본다. 실제 결과와 비교.

---

## 패턴

```
[Live Production] ──→ Real Orders ─→ Exchange
       │
       │ 같은 입력
       ↓
[Shadow Model]   ──→ Predictions only (실주문 X)
       │
       └─→ DB에 기록 → 사후 비교
```

---

## 구현

```python
class ShadowDeployment:
    def __init__(self, champion_model, challenger_model, db):
        self.champion = champion_model
        self.challenger = challenger_model
        self.db = db
    
    async def predict_and_log(self, features, market_event):
        # 두 모델 모두 예측
        champ_pred = self.champion.predict(features)
        chall_pred = self.challenger.predict(features)
        
        # 챔피언만 실제 거래
        if champ_pred['action'] != 'hold':
            await execute_trade(champ_pred)
        
        # 둘 다 DB에 기록
        await self.db.shadow_predictions.insert({
            'timestamp': market_event.ts,
            'ticker': market_event.ticker,
            'features': features,
            'champion_pred': champ_pred,
            'challenger_pred': chall_pred,
            'market_event_id': market_event.id,
        })
```

---

## 사후 평가 (Daily Job)

```python
async def daily_shadow_evaluation():
    """매일 장 마감 후 챔피언 vs 챌린저 비교"""
    today = datetime.today().date()
    
    # 오늘 모든 예측
    predictions = await db.shadow_predictions.fetch_for_date(today)
    
    # 실제 결과 (다음날까지의 수익률)
    actual_returns = await fetch_actual_returns(predictions)
    
    # 챔피언 가상 PnL
    champ_pnl = simulate_pnl(
        predictions['champion_pred'],
        actual_returns,
    )
    
    # 챌린저 가상 PnL
    chall_pnl = simulate_pnl(
        predictions['challenger_pred'],
        actual_returns,
    )
    
    await db.daily_eval.insert({
        'date': today,
        'champion_pnl': champ_pnl,
        'challenger_pnl': chall_pnl,
        'diff': chall_pnl - champ_pnl,
    })
```

---

## Promotion 결정

```python
def evaluate_promotion(min_days=14, min_sharpe_uplift=0.10):
    """챌린저 → 챔피언 승격"""
    evals = db.daily_eval.fetch_last_n_days(min_days)
    
    if len(evals) < min_days:
        return False, "insufficient_data"
    
    champ_returns = evals['champion_pnl']
    chall_returns = evals['challenger_pnl']
    
    champ_sharpe = sharpe(champ_returns)
    chall_sharpe = sharpe(chall_returns)
    
    # 통계적 유의성
    t_stat, p_value = ttest_rel(chall_returns, champ_returns)
    
    if (chall_sharpe > champ_sharpe + min_sharpe_uplift and
        p_value < 0.05):
        return True, "promote"
    
    return False, f"no_significant_improvement (p={p_value:.3f})"
```

---

## 점진 자본 이전 (Promotion 후)

```yaml
승격 결정 → 즉시 100% 교체 X
점진 이전:
  Day 1:  Champion 90% / Challenger 10% (실거래)
  Day 3:  Champion 70% / Challenger 30%
  Day 7:  Champion 50% / Challenger 50%
  Day 14: Champion 20% / Challenger 80%
  Day 21: Champion 0%  / Challenger 100% ← 새 챔피언
```

---

## 함정

❌ **Shadow 결과만 보고 promote**
   → 실제 거래엔 슬리피지/체결 실패 등 다름
   → Micro-live (실자본 1%)도 통과 후 promote

❌ **Self-fulfilling**: 챔피언이 매수해서 가격 오름 → 챌린저도 본 가격
   → 챌린저 가상 거래는 챔피언 영향 보정 필요 (큰 자본 시)

---

## 1인 봇 적용

```yaml
간단 버전:
  - 챔피언: 실거래 (자본 80%)
  - 챌린저: 페이퍼 트레이딩
  - 1주~2주 비교
  - 통과 시 점진 promote

자본 적은 경우:
  - 챔피언/챌린저 둘 다 페이퍼만
  - 6개월 비교
  - 통과 시 챔피언만 실거래로
```

---

#shadow-mode #deployment
