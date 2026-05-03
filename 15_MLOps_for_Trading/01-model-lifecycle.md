---
tags: [mlops, lifecycle]
created: 2026-05-02
category: mlops
status: published
---

# 모델 생애주기 (Model Lifecycle)

---

## 7단계

```
1. 데이터 수집/정제
2. 피처 엔지니어링 ([[15_MLOps_for_Trading/02-feature-store|Feature Store]])
3. 학습 (실험 추적 [[15_MLOps_for_Trading/06-experiment-tracking|MLflow]])
4. 검증 (Walk-Forward, CPCV)
5. Shadow 모드 배포 ([[15_MLOps_for_Trading/07-shadow-mode-deployment]])
6. Live 배포 (점진 capital ramp)
7. 모니터링 + 재학습 ([[15_MLOps_for_Trading/03-drift-detection|Drift]])
                    ↑
                    └─── 6으로 ↺ (지속 루프)
```

---

## 단계별 산출물

```yaml
1. 데이터:
   - 데이터셋 버전 (DVC)
   - 데이터 카드 (lineage, schema)

2. 피처:
   - Feature definitions (Feast)
   - Feature stats (mean, std, % null)

3. 학습:
   - 모델 binary
   - Hyperparameters
   - Training metrics
   - Test set 결과
   
4. 검증:
   - Walk-forward 결과
   - PBO, DSR 측정
   - Robustness 테스트

5. Shadow:
   - 1~3개월 라이브 데이터에 대한 예측 vs 결과
   - Latency, throughput 측정

6. Live:
   - Capital ramp schedule (1% → 5% → 10% ...)
   - Daily PnL vs expected

7. 모니터링:
   - Drift 점수 (PSI, KL divergence)
   - 성능 metrics
   - 재학습 트리거 조건
```

---

## Workflow 예시 (Airflow DAG)

```python
from airflow import DAG
from airflow.operators.python import PythonOperator

with DAG('trading_model_lifecycle', schedule_interval='@weekly') as dag:
    
    fetch_data = PythonOperator(
        task_id='fetch_market_data',
        python_callable=fetch_data_pykrx,
    )
    
    update_features = PythonOperator(
        task_id='update_feature_store',
        python_callable=upsert_features,
    )
    
    detect_drift = PythonOperator(
        task_id='detect_drift',
        python_callable=check_data_drift,
    )
    
    decide_retrain = PythonOperator(
        task_id='decide_retrain',
        python_callable=should_retrain,
    )
    
    train_new = PythonOperator(
        task_id='train_new_model',
        python_callable=train_pipeline,
        trigger_rule='all_success',
    )
    
    validate = PythonOperator(
        task_id='walk_forward_validate',
        python_callable=wfa_validate,
    )
    
    shadow_deploy = PythonOperator(
        task_id='shadow_deploy',
        python_callable=deploy_to_shadow,
    )
    
    fetch_data >> update_features >> detect_drift >> decide_retrain >> train_new >> validate >> shadow_deploy
```

---

#lifecycle #mlops
