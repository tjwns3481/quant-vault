---
tags: [mlops, drift, monitoring]
created: 2026-05-02
category: mlops
status: published
---

# Drift 감지 (Data + Concept)

> 모델이 죽기 전에 알아채는 게 핵심.

---

## 두 가지 Drift

### 1. Data Drift (입력 분포 변화)
```
학습 시 거래량 분포: mean 1M, std 0.5M
프로덕션 거래량:    mean 5M, std 2M    ← 분포 변화

→ 모델이 한 번도 본 적 없는 입력 → 신뢰 X
```

### 2. Concept Drift (입력→출력 관계 변화)
```
학습 시: high RSI → 익절 확률 60%
2026:   high RSI → 익절 확률 40%   ← 시장 행동 변화

→ 같은 입력에 다른 결과 → 모델 재학습 필요
```

---

## Data Drift 측정

### A. PSI (Population Stability Index)
```python
def psi(expected, actual, bins=10):
    """
    expected: 학습 데이터 분포
    actual:   프로덕션 데이터 분포
    
    PSI < 0.1: 안정
    0.1 ≤ PSI < 0.25: 주의
    PSI ≥ 0.25: 큰 변화 → 재학습
    """
    expected_pct = np.histogram(expected, bins=bins)[0] / len(expected)
    actual_pct = np.histogram(actual, bins=bins)[0] / len(actual)
    
    psi_value = 0
    for e, a in zip(expected_pct, actual_pct):
        if a == 0 or e == 0:
            continue
        psi_value += (a - e) * np.log(a / e)
    return psi_value
```

### B. KL Divergence
```python
from scipy.stats import entropy

def kl_divergence(p, q):
    return entropy(p, q)
```

### C. Wasserstein Distance
```python
from scipy.stats import wasserstein_distance

def wd(expected, actual):
    return wasserstein_distance(expected, actual)
```

### D. Kolmogorov-Smirnov Test
```python
from scipy.stats import ks_2samp

stat, pvalue = ks_2samp(expected, actual)
if pvalue < 0.05:
    return "drift_detected"
```

---

## Concept Drift 측정

### A. ADWIN (Adaptive Windowing)
```python
from river.drift import ADWIN

drift_detector = ADWIN()
for x, y_true in stream:
    y_pred = model.predict(x)
    error = (y_pred != y_true).astype(int)
    drift_detector.update(error)
    
    if drift_detector.drift_detected:
        print("Concept drift! Retrain.")
```

### B. Page-Hinkley Test
```python
from river.drift import PageHinkley

ph = PageHinkley()
for x, y_true in stream:
    pred = model.predict(x)
    error = (pred - y_true) ** 2
    ph.update(error)
    
    if ph.drift_detected:
        retrain()
```

---

## Trading 특화 Drift Monitor

```python
class TradingDriftMonitor:
    def __init__(self, training_data):
        self.training_features_dist = self._compute_dist(training_data['features'])
        self.training_target_dist = self._compute_dist(training_data['returns'])
        self.history = deque(maxlen=252)  # 1년
    
    def daily_check(self, today_features, today_returns):
        # 1. 피처 drift (모든 피처)
        feature_drifts = {}
        for col in today_features.columns:
            psi_val = psi(
                self.training_features_dist[col],
                today_features[col]
            )
            feature_drifts[col] = psi_val
        
        # 2. 타겟 drift (수익률 분포)
        target_drift = psi(
            self.training_target_dist,
            today_returns
        )
        
        # 3. 종합 점수
        max_feature_drift = max(feature_drifts.values())
        
        return {
            'max_feature_drift': max_feature_drift,
            'target_drift': target_drift,
            'feature_drifts': feature_drifts,
            'status': self._classify(max_feature_drift, target_drift),
        }
    
    def _classify(self, feat_drift, target_drift):
        if feat_drift > 0.25 or target_drift > 0.25:
            return 'CRITICAL'
        elif feat_drift > 0.10 or target_drift > 0.10:
            return 'WARN'
        return 'OK'
```

---

## 도구

### Evidently AI (인기)
```python
from evidently.report import Report
from evidently.metric_preset import DataDriftPreset

report = Report(metrics=[DataDriftPreset()])
report.run(reference_data=train_df, current_data=prod_df)
report.save_html("drift_report.html")
```

### NannyML
- 라벨 없이도 성능 저하 추정
- 트레이딩에선 라벨 지연 → 매우 유용

### WhyLogs
- 시계열 통계 프로파일링
- 자동 alerting

---

## 한국 시장 Drift 사례

```yaml
2020-03 코로나:
  - 변동성 폭증 → realized_vol PSI > 0.5
  - 모든 모델 재학습 필요

2022 인플레/금리:
  - 가치주↔성장주 회전
  - factor returns 분포 변화

2024-08 엔케리 청산:
  - 단일 day 극단치
  - 일시적 drift, 회복

장기 진행 중:
  - HFT 비중 증가 → 미시구조 drift
  - 외국인 비중 변화 → flow drift
```

---

## 자동 재학습 트리거

```yaml
재학습 조건 (OR):
  - max_feature_psi > 0.25
  - target_psi > 0.20
  - rolling_30d_sharpe < 0.5 * historical_sharpe
  - 연속 30 거래일 손실
  - 새 분기 발표 (스케줄 기반)

재학습 후:
  - Shadow mode 1주 검증
  - 통과 시 점진 자본 이전
```

→ [[15_MLOps_for_Trading/04-automated-retraining|자동 재학습]]

---

#drift #monitoring
