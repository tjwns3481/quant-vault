---
tags: [backtesting, cpcv, lopez-de-prado]
created: 2026-05-02
category: backtesting
status: published
---

# Combinatorial Purged Cross-Validation (CPCV)

> López de Prado (2018) — 백테스팅 검증의 **현 표준**.
> Walk-Forward의 한계(단일 path)를 다중 path로 극복.

🌐 [Wikipedia: Purged cross-validation](https://en.wikipedia.org/wiki/Purged_cross-validation)
🌐 [QuantInsti — Purging, Embargoing, Combinatorial CV](https://blog.quantinsti.com/cross-validation-embargo-purging-combinatorial/)

---

## 왜 일반 K-Fold는 시계열에 못 쓰는가

```
[1] [2] [3] [4] [5] [6] [7] [8] [9] [10]   ← 시계열 데이터
                ↓ K-Fold (k=5)
학습: [1][2][3][4][5][6][7][8]   검증: [9][10]
학습: [1][2][3][4][5][6][9][10]  검증: [7][8]   ← ❌ 미래 → 과거 학습
학습: [1][2][3][4][7][8][9][10]  검증: [5][6]   ← ❌ 누설
```

문제:
1. **미래 데이터로 과거 예측** = 데이터 누설
2. 라벨이 여러 시점에 걸쳐있으면 학습/검증 간 정보 공유

---

## Purging (제거)

> 학습 라벨의 정보가 검증 기간과 겹치면 → 그 학습 샘플 제거

```
학습 라벨이 t=100~110 동안 결정됨
검증 기간이 t=105~120
→ 학습 라벨 (t=100~110) 사용 시 검증과 정보 겹침
→ 이 학습 샘플 purge
```

## Embargo (격리)

> 검증 기간 후 일정 시간 동안 학습에 사용 금지 (자기상관 누설 방지)

```
검증 종료 시점 t=120
embargo = 5 days
→ t=120 ~ 125 데이터는 다음 학습에 못 들어감
```

---

## Combinatorial 부분

> 데이터를 N등분 → k개를 검증으로 선택하는 모든 조합 사용

```
N=6, k=2 → C(6,2) = 15 조합

검증 = {1,2}, 학습 = {3,4,5,6}
검증 = {1,3}, 학습 = {2,4,5,6}
검증 = {1,4}, 학습 = {2,3,5,6}
...
검증 = {5,6}, 학습 = {1,2,3,4}
```

→ 이렇게 하면 **여러 백테스트 path**가 생성됨 → 성과 분포 측정 가능

---

## 효과 (논문 결과)

📄 [Backtest overfitting comparison ML era](https://www.sciencedirect.com/science/article/abs/pii/S0950705124011110)

CPCV vs 다른 방법:
- **PBO 가장 낮음** (과적합 위험 최저)
- **DSR 가장 높음** (실전 성능 추정 정확)
- 학습 데이터 활용도 높음 (Purged K-Fold보다)

---

## Python (mlfinlab)

```python
from mlfinlab.cross_validation import CombinatorialPurgedKFold

cv_gen = CombinatorialPurgedKFold(
    n_splits=10,           # N=10 등분
    n_test_splits=2,       # k=2 (검증 부분)
    samples_info_sets=t1,  # 라벨 시작/종료 시간
    pct_embargo=0.01,      # 1% embargo
)

paths = []
for train_idx, test_idx in cv_gen.split(X):
    model.fit(X[train_idx], y[train_idx])
    pred = model.predict(X[test_idx])
    paths.append(compute_returns(pred))

# 결과: 여러 path의 성과 분포
sharpe_distribution = [calc_sharpe(p) for p in paths]
print(f"Mean Sharpe: {np.mean(sharpe_distribution)}")
print(f"5%-95% range: {np.percentile(sharpe_distribution, [5, 95])}")
```

---

## skfolio (대안)

```python
from skfolio.model_selection import CombinatorialPurgedCV

cv = CombinatorialPurgedCV(
    n_folds=10,
    n_test_folds=2,
    purged_size=5,
    embargo_size=2
)
```

🌐 [skfolio docs](https://skfolio.org/generated/skfolio.model_selection.CombinatorialPurgedCV.html)

---

## CPCV vs Walk-Forward

| 항목 | Walk-Forward | CPCV |
|---|---|---|
| 시계열 보존 | ✅ | ✅ |
| 데이터 누설 방지 | △ | ✅✅ |
| Path 수 | 1 | 다수 (수십~수백) |
| 학습 데이터 활용 | 50~70% | 80~90% |
| 구현 난이도 | ★★ | ★★★★ |
| 통계적 검정 가능 | 단일 점추정 | 분포 |

→ **Walk-Forward는 입문, CPCV는 표준**

---

## 출처

📕 López de Prado (2018) — *Advances in Financial Machine Learning*, Ch 12
🌐 [Quant Beckman — CPCV with Code](https://www.quantbeckman.com/p/with-code-combinatorial-purged-cross)
🌐 [Towards AI — CPCV](https://towardsai.net/p/l/the-combinatorial-purged-cross-validation-method)
📄 [SSRN-id4778909 — CPCV Insights](https://www.scribd.com/document/725401650/SSRN-id4778909)

---

## 관련

- [[08_Backtesting_Deep/01-walk-forward-analysis|Walk-Forward (이전 단계)]]
- [[03_Methodology/03-backtest-overfitting|PBO]]
- [[04_Tools/05-mlfinlab|mlfinlab]]

#cpcv #cross-validation #lopez-de-prado
