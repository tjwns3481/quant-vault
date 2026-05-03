---
tags: [tools, mlfinlab, lopez-de-prado]
created: 2026-05-02
category: tool
status: published
---

# Hudson & Thames mlfinlab

> López de Prado 책 *Advances in Financial Machine Learning* 의 코드 구현체.

💻 [hudson-thames/mlfinlab (GitHub)](https://github.com/hudson-thames/mlfinlab)

---

## 무엇이 들어있나

| 모듈 | 내용 |
|---|---|
| `data_structures` | Information-driven bars (volume/dollar/imbalance) |
| `labeling` | [[03_Methodology/01-triple-barrier-method\|Triple-Barrier]], [[03_Methodology/02-meta-labeling\|Meta-Labeling]] |
| `cross_validation` | Purged K-Fold, embargo |
| `feature_importance` | MDI, MDA, SFI |
| `bet_sizing` | Optimal f, Kelly criterion |
| `portfolio_optimization` | HRP, NCO, Markowitz |
| `cluster` | Hierarchical clustering |
| `microstructural_features` | VPIN, Kyle's lambda |
| `online_portfolio_selection` | Universal Portfolios |
| `backtest_statistics` | DSR, PSR, [[03_Methodology/03-backtest-overfitting\|PBO]] |

---

## 설치

```bash
pip install mlfinlab
```

⚠️ 라이선스 주의: 일부 기능은 유료. 무료 부분만 써도 충분.
대안: `mlfinpy` (open source fork)

---

## 핵심 사용법

### 1. Triple-Barrier
```python
from mlfinlab.labeling import get_events, get_bins

events = get_events(
    close=close_prices,
    t_events=signal_dates,
    pt_sl=[2, 1],          # 익절 2σ, 손절 1σ
    target=daily_volatility,
    min_ret=0.005,
    num_threads=8,
    vertical_barrier_times=t1
)
labels = get_bins(events, close_prices)
```

### 2. Purged K-Fold CV
```python
from mlfinlab.cross_validation import PurgedKFold

cv = PurgedKFold(
    n_splits=5,
    samples_info_sets=events['t1'],
    pct_embargo=0.01
)
for train_idx, test_idx in cv.split(X):
    ...  # 데이터 누설 없는 학습
```

### 3. Feature Importance
```python
from mlfinlab.feature_importance import (
    mean_decrease_impurity,
    mean_decrease_accuracy
)

imp = mean_decrease_accuracy(
    fit, X_train, y_train,
    cv_gen=PurgedKFold(...),
    scoring=log_loss
)
```

### 4. Bet Sizing
```python
from mlfinlab.bet_sizing import bet_size_probability

sizes = bet_size_probability(
    events=events,
    prob=meta_model_proba,    # Meta 모델 확률
    num_classes=2,
    pred=primary_signal,
    step_size=0.05
)
```

---

## 책 챕터 ↔ 모듈 매핑

| 책 Ch | 모듈 |
|---|---|
| Ch 2 | `data_structures` |
| Ch 3 | `labeling` |
| Ch 4 | `sample_weights` |
| Ch 5 | `fracdiff` |
| Ch 7 | `cross_validation` |
| Ch 8 | `feature_importance` |
| Ch 10 | `bet_sizing` |
| Ch 11 | `backtest_statistics` |
| Ch 16 | `portfolio_optimization` |

---

## 추천 학습 순서

1. **Ch 3 Labeling** — Triple-Barrier (가장 실용적)
2. **Ch 7 Cross-Validation** — Purged K-Fold
3. **Ch 11 Backtest Stats** — DSR/PBO
4. **Ch 10 Bet Sizing** — Meta-Labeling
5. **Ch 16 Portfolio** — HRP

---

## 관련

- [[03_Methodology/00-methodology-map|방법론 맵]]
- [[05_Learning_Path/02-books|López de Prado 책]]

#mlfinlab #lopez-de-prado #methodology
