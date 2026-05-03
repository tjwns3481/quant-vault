---
tags: [mlops, retraining, automation]
created: 2026-05-02
category: mlops
status: published
---

# 자동 재학습 (Automated Retraining)

---

## 트리거 종류

### 1. Schedule-based
```python
# 매주 일요일 새벽 재학습
@cron("0 3 * * 0")
def weekly_retrain():
    train_pipeline()
```

### 2. Performance-based
```python
def check_performance_trigger():
    rolling_sharpe = compute_rolling_sharpe(30)
    if rolling_sharpe < threshold:
        return True
```

### 3. Drift-based
```python
def check_drift_trigger():
    drift = drift_monitor.daily_check()
    return drift['status'] in ['WARN', 'CRITICAL']
```

### 4. Event-based
```python
# 큰 이벤트 후 강제 재학습
EVENTS = ['earnings_season', 'fed_meeting', 'major_correction']
```

---

## Champion / Challenger 패턴

```
[Champion]    실거래 운영 모델 (1주 ~ 1개월)
    │
    │ 매일 비교
    ↓
[Challenger]  새 학습 모델 (Shadow 모드)
    │
    │ 1~2주 평가
    ↓
    Challenger > Champion (10%+) → 교체
```

```python
def champion_challenger_eval():
    champion_metrics = compute_metrics(champion_predictions, actual_returns)
    challenger_metrics = compute_metrics(challenger_predictions, actual_returns)
    
    # 통계적 유의성 검정
    if challenger_metrics['sharpe'] > champion_metrics['sharpe'] * 1.1:
        if statistical_significance(champion_metrics, challenger_metrics):
            promote_to_champion(challenger)
            archive(champion)
```

---

## 재학습 안전장치

### 1. 새 모델 검증 의무
```yaml
새 모델 통과 기준:
  - Walk-forward Sharpe > 1.0
  - PBO < 0.3
  - DSR > 0.85
  - MDD < -25%
  - Out-of-sample 한 달 성과 > 70% of in-sample
```

### 2. Shadow Mode 1주
```yaml
- 새 모델 신호 받지만 실거래 X
- 일별 비교: 새 모델 vs 현재 모델
- 격차 ±20% 이내 → 통과
```

### 3. Capital Ramp
```yaml
1주: 자본 1%
2주: 자본 5%
1개월: 자본 20%
3개월: 자본 50% (또는 100%)

각 단계 통과 기준 명시
```

---

## 전체 자동화 (Airflow)

```python
with DAG('weekly_retrain', schedule_interval='0 3 * * 0') as dag:
    
    fetch = PythonOperator(task_id='fetch_data', ...)
    
    drift_check = PythonOperator(
        task_id='check_drift',
        python_callable=should_retrain,
    )
    
    train = PythonOperator(
        task_id='train_new_model',
        python_callable=train_pipeline,
        trigger_rule='all_success',
    )
    
    validate = PythonOperator(
        task_id='validate_new_model',
        python_callable=walk_forward_validate,
    )
    
    shadow_deploy = PythonOperator(
        task_id='deploy_shadow',
        python_callable=lambda: deploy(mode='shadow'),
    )
    
    branch = BranchPythonOperator(
        task_id='check_validation',
        python_callable=lambda: 'shadow_deploy' if passed else 'archive',
    )
    
    fetch >> drift_check >> train >> validate >> branch
    branch >> [shadow_deploy, archive]
```

---

## 한국 시장 권장 일정

```yaml
일중 모델 (분/시간 단위):
  재학습: 매주 일요일

일별 모델 (PEAD, factor):
  재학습: 매월 첫 일요일

분기별 모델 (장기):
  재학습: 매 분기 (3, 6, 9, 12월)

이벤트:
  - 큰 시장 이동 (>5% 1일) → 24시간 내 강제 검증
  - 분기 발표 시즌 종료 직후 → 자동 재학습
```

---

#retraining #automation
