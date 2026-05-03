---
tags: [mlops, moc]
created: 2026-05-02
category: mlops
status: published
---

# 🤖 MLOps for Trading — MOC

> "한 번 학습한 모델이 영원히 작동? 거짓말."
> 모델은 시장과 함께 진화해야 한다.

---

## 핵심 문제

```
[학습 시점]: 2024-01 ~ 2025-12 데이터로 학습
                ↓
        Sharpe 1.8, 통과
                ↓
[프로덕션 배포]: 2026-01부터 실거래
                ↓
[2026-04]: Sharpe 0.3으로 악화
                ↓
   ❓ 모델 문제? 시장 변화? 데이터 문제?
```

→ MLOps가 답을 줘야 한다.

---

## 노트

1. [[15_MLOps_for_Trading/01-model-lifecycle|모델 생애주기]]
2. [[15_MLOps_for_Trading/02-feature-store|Feature Store]]
3. [[15_MLOps_for_Trading/03-drift-detection|Drift 감지]]
4. [[15_MLOps_for_Trading/04-automated-retraining|자동 재학습]]
5. [[15_MLOps_for_Trading/05-model-registry-versioning|Model Registry + Versioning]]
6. [[15_MLOps_for_Trading/06-experiment-tracking|MLflow / Weights & Biases]]
7. [[15_MLOps_for_Trading/07-shadow-mode-deployment|Shadow Mode 배포]]
8. [[15_MLOps_for_Trading/08-monitoring-quality-pnl|성능 vs PnL 모니터링]]

---

## 트레이딩 MLOps 특수성

| 일반 ML | 트레이딩 ML |
|---|---|
| 정확도 ≈ 비즈니스 가치 | **정확도 ≠ PnL** |
| 데이터 천천히 변화 | 시장 매일 변화 |
| 재학습 월/분기 | 매일 / 매주 권장 |
| 라벨 즉시 확인 | 라벨 지연 (수일~수개월) |
| 피처 안정적 | 피처도 변화 (DPS) |

→ 일반 MLOps + 금융 특화 = **Financial MLOps**.

---

## 핵심 도구

| 카테고리 | 도구 |
|---|---|
| Experiment | MLflow, W&B |
| Feature Store | Feast, Tecton |
| Model Registry | MLflow, Vertex |
| Pipeline | Airflow, Prefect, Dagster |
| Drift | Evidently AI, NannyML, WhyLogs |
| Monitoring | Prometheus + Grafana |

---

## 출처

- [MLOps Best Practices for Quant Trading Teams (Medium)](https://medium.com/@online-inference/mlops-best-practices-for-quantitative-trading-teams-59f063d3aaf8)
- [KDnuggets: Managing Model Drift](https://www.kdnuggets.com/2023/05/managing-model-drift-production-mlops.html)

#mlops #moc
