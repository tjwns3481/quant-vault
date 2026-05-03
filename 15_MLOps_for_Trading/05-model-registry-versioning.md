---
tags: [mlops, registry, versioning]
created: 2026-05-02
category: mlops
status: published
---

# Model Registry + Versioning

> 모든 모델의 메타데이터 + 바이너리를 한 곳에 관리.

---

## 왜 필요한가

```
"이 모델 어디서 왔지?"
"이 결과는 어떤 모델?"
"롤백하려면?"
"왜 이 모델 채택했지?"

→ 답하지 못하면 운영 못 함
```

---

## MLflow 표준

```python
import mlflow

# 학습 + 등록
with mlflow.start_run() as run:
    mlflow.log_param("model_type", "lightgbm")
    mlflow.log_param("max_depth", 6)
    
    model.fit(X_train, y_train)
    
    mlflow.log_metric("sharpe", sharpe_value)
    mlflow.log_metric("dsr", dsr_value)
    mlflow.log_metric("pbo", pbo_value)
    
    # 모델 저장 + 등록
    mlflow.lightgbm.log_model(
        model,
        "model",
        registered_model_name="pead_strategy_v1"
    )

# 버전 관리
client = mlflow.MlflowClient()
client.transition_model_version_stage(
    name="pead_strategy_v1",
    version=3,
    stage="Production"   # Staging, Production, Archived
)
```

---

## 버전 정책

```yaml
Major (v1 → v2):
  - 알고리즘 변경 (LightGBM → Transformer)
  - 피처 set 큰 변경
  - 라벨 정의 변경

Minor (v1.1 → v1.2):
  - 같은 알고리즘 + 새 데이터로 재학습
  - 하이퍼파라미터 튜닝
  - 피처 추가

Patch (v1.1.0 → v1.1.1):
  - 버그 수정
  - 성능 미세 조정
```

---

## 메타데이터 (필수)

```yaml
model_v1.2.3:
  algorithm: LightGBM
  hyperparams:
    n_estimators: 500
    max_depth: 6
    learning_rate: 0.01
  
  features: [returns_5d, ma20, rsi_14, ...]      # 50개
  feature_set_version: "v3"
  
  training_data:
    start: 2018-01-01
    end: 2025-12-31
    n_samples: 250000
    universe: kospi200
  
  labeling:
    method: triple_barrier
    target_pct: 0.05
    stop_pct: 0.03
    holding_days: 21
  
  validation:
    method: combinatorial_purged_cv
    n_splits: 10
    sharpe: 1.45
    dsr: 0.92
    pbo: 0.18
    mdd: -0.18
  
  deployment:
    deployed_at: 2026-01-15
    stage: Production
    capital_pct: 20
    expected_daily_pnl_pct: 0.15
  
  predecessor: model_v1.1.5
```

---

## 롤백

```python
def rollback_to_previous():
    current = get_current_production()
    previous = get_predecessor(current)
    
    # 점진 롤백 (즉시 X — 갑작스런 행동 변경 방지)
    schedule_capital_ramp(previous, ramp='1d_to_full')
    
    # 알림
    alert_critical(f"Rolling back to {previous.version}")
```

---

## A/B 테스트 (Champion/Challenger)

```python
# 자본 90% Champion, 10% Challenger
def predict_with_ab(features):
    if random.random() < 0.10:
        return challenger_model.predict(features), 'challenger'
    return champion_model.predict(features), 'champion'

# 매일 비교
def daily_ab_eval():
    champ_pnl = pnl_by_label('champion')
    chall_pnl = pnl_by_label('challenger')
    
    if chall_pnl.sharpe > champ_pnl.sharpe * 1.1:
        propose_promotion(challenger)
```

---

## 1인 봇 경량 (MLflow 없이)

```python
# 단순 폴더 구조
~/quant/models/
  pead_v1.0.0/
    model.pkl
    metadata.json
    feature_definitions.yaml
    backtest_results.json
  pead_v1.1.0/
    ...
  current → pead_v1.1.0/    # symlink
```

```python
# 간단 manager
class SimpleModelRegistry:
    def __init__(self, base_path):
        self.base = Path(base_path)
    
    def save(self, model, version, metadata):
        path = self.base / f"pead_v{version}"
        path.mkdir(exist_ok=True)
        joblib.dump(model, path / "model.pkl")
        with open(path / "metadata.json", 'w') as f:
            json.dump(metadata, f, indent=2, default=str)
    
    def load(self, version):
        path = self.base / f"pead_v{version}"
        model = joblib.load(path / "model.pkl")
        with open(path / "metadata.json") as f:
            metadata = json.load(f)
        return model, metadata
    
    def promote(self, version):
        link = self.base / "current"
        if link.exists():
            link.unlink()
        link.symlink_to(self.base / f"pead_v{version}")
```

---

#registry #versioning #mlflow
