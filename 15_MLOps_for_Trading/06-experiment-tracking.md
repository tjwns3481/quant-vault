---
tags: [mlops, experiment, mlflow, wandb]
created: 2026-05-02
category: mlops
status: published
---

# 실험 추적 (MLflow / W&B)

---

## 추적해야 할 것

```yaml
입력:
  - 데이터셋 버전
  - 피처 set
  - 하이퍼파라미터
  - random seed

처리:
  - 학습 시간
  - 컴퓨팅 자원

출력:
  - 모델 binary
  - 메트릭 (loss, accuracy, AUC, ...)
  - 트레이딩 메트릭 (Sharpe, MDD, DSR, PBO, ...)
  - 시각화 (equity curve, confusion matrix)
  - 피처 중요도

환경:
  - Python 버전
  - 패키지 버전 (requirements.txt)
  - 코드 git hash
```

---

## MLflow

```python
import mlflow
import mlflow.lightgbm

mlflow.set_tracking_uri("http://localhost:5000")
mlflow.set_experiment("pead_strategy")

with mlflow.start_run(run_name="lgb_500_d6"):
    # 파라미터
    mlflow.log_params({
        "n_estimators": 500,
        "max_depth": 6,
        "learning_rate": 0.01,
        "min_child_samples": 100,
    })
    
    # 데이터셋
    mlflow.log_param("data_version", "kospi_2018_2025_v3")
    mlflow.log_param("feature_set", "v5_50_features")
    
    # 학습
    model = lgb.LGBMClassifier(...)
    model.fit(X_train, y_train, eval_set=[(X_val, y_val)])
    
    # 메트릭
    mlflow.log_metrics({
        "train_auc": train_auc,
        "val_auc": val_auc,
        "sharpe": backtest_sharpe,
        "dsr": dsr,
        "pbo": pbo,
        "mdd": mdd,
        "win_rate": win_rate,
    })
    
    # 모델
    mlflow.lightgbm.log_model(model, "model")
    
    # 그림
    fig = plot_equity_curve(backtest_pnl)
    mlflow.log_figure(fig, "equity_curve.png")
    
    fig2 = plot_feature_importance(model)
    mlflow.log_figure(fig2, "feature_importance.png")
    
    # 환경
    mlflow.log_param("git_commit", git.head_sha)
```

---

## Weights & Biases (대안)

```python
import wandb

wandb.init(project="trading-bot", name="pead_v2")

wandb.config.update({
    "model": "lightgbm",
    "max_depth": 6,
    ...
})

# 학습 중 logging
for epoch in range(100):
    train_loss = train()
    val_loss = validate()
    wandb.log({"train_loss": train_loss, "val_loss": val_loss})

wandb.finish()
```

---

## 실험 비교

```python
# MLflow UI 또는 API로 비교
runs = mlflow.search_runs(
    experiment_ids=[exp_id],
    filter_string="metrics.sharpe > 1.0 AND tags.status = 'completed'",
    order_by=["metrics.dsr DESC"],
)

# 상위 10개
top10 = runs.head(10)
print(top10[['run_id', 'metrics.sharpe', 'metrics.dsr', 'metrics.pbo']])
```

---

## 함정

❌ **모든 실험을 시도 (1000+)**
   → 다중 검정 → DSR/PBO 정확히 측정
   → [[03_Methodology/04-deflated-sharpe-ratio]]

❌ **메트릭 충돌 (학습 vs 백테스트)**
   → 둘 다 기록하고 백테스트만 의사결정에 사용

❌ **재현성 무시**
   → seed, 코드 hash, 데이터 버전 모두 기록

---

#experiment #mlflow #tracking
