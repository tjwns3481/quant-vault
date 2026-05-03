---
tags: [advanced, portfolio, optimization, hrp]
created: 2026-05-02
category: advanced
status: published
---

# Portfolio Optimization

> 여러 종목/전략 간 자본 배분의 수학.

---

## 1. Markowitz Mean-Variance Optimization (MVO, 1952)

> 노벨상 받은 고전. **현대 포트폴리오 이론의 출발**.

### 핵심
```
maximize: w^T μ - λ/2 · w^T Σ w
subject to: sum(w) = 1, w >= 0

w = 가중치 벡터
μ = 기대수익률 벡터
Σ = 공분산 행렬
λ = 위험회피계수
```

### 한계
- **Σ 추정 불안정**: 작은 추정 오차가 가중치를 극단적으로 바꿈
- **집중 문제**: 1~2개 종목에 90%+ 가중치 흔함
- **공분산 역행렬** 필요 → 종목 많으면 ill-conditioned

→ 학술적으로는 표준이지만 **실전엔 거의 쓰이지 않음**

---

## 2. Hierarchical Risk Parity (HRP) ⭐ 2016

> López de Prado의 ML 기반 포트폴리오. **현 표준**.

📄 [Building Diversified Portfolios that Outperform Out-of-Sample (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2708678)
🌐 [Wikipedia: Hierarchical Risk Parity](https://en.wikipedia.org/wiki/Hierarchical_Risk_Parity)

### 3단계 알고리즘

```
1. Tree Clustering
   상관관계 기반 거리 행렬 → 계층적 클러스터링

2. Quasi-Diagonalization
   공분산 행렬을 클러스터 순서로 재배열

3. Recursive Bisection
   재귀적 이등분으로 가중치 배분 (역분산 비율)
```

### MVO 대비 장점
- **공분산 역행렬 불필요** — 특이행렬에서도 작동
- **안정성** — Monte Carlo 실험에서 lower OOS variance
- **분산 우수** — 자동으로 클러스터별 분산
- **해석 가능** — 클러스터 트리 시각화

### Python (skfolio)

```python
from skfolio.optimization import HierarchicalRiskParity
from skfolio.distance import KendallDistance

model = HierarchicalRiskParity(
    distance_estimator=KendallDistance(),
    linkage_method="single"
)
model.fit(returns)
weights = model.weights_
```

또는 mlfinlab:

```python
from mlfinlab.portfolio_optimization import HierarchicalRiskParity

hrp = HierarchicalRiskParity()
hrp.allocate(asset_prices=prices, asset_names=tickers)
weights = hrp.weights
```

---

## 3. Black-Litterman (1990)

> 시장 균형 + 투자자 견해 결합

### 아이디어
```
prior = 시장 균형 가중치 (CAPM 함의)
view = 투자자 견해 ("종목 A가 종목 B 대비 +5% 우월")
posterior = Bayesian 결합 → 최종 가중치
```

### 장점
- 직관적 (당신의 견해 입력 가능)
- MVO보다 안정적
- 시장 정보 반영

### 단점
- 견해의 confidence 정하기 어려움
- 여전히 Σ 의존

---

## 4. Risk Parity (단순 버전)

```
weight_i = (1 / σ_i) / sum(1 / σ_j)
```

- 변동성 역수 비례
- 매우 단순, 안정적
- 베이스라인으로 좋음

---

## 5. Minimum Variance

```
minimize: w^T Σ w
subject to: sum(w) = 1
```

- 분산만 최소화 (수익 무시)
- Low-volatility anomaly 활용
- HRP의 단순 버전

---

## 비교표

| 방법 | 안정성 | 직관성 | 구현 난이도 | 실전 |
|---|---|---|---|---|
| MVO | ❌ | ★★★ | ★★ | 낮음 |
| Black-Litterman | △ | ★★★★ | ★★★ | 중 |
| Risk Parity | ⭐ | ★★★ | ★ | 높음 |
| Min Variance | ⭐⭐ | ★★ | ★★ | 중 |
| **HRP** | ⭐⭐⭐ | ★★ | ★★★ | **표준** |

---

## 도구

- [PyPortfolioOpt](https://github.com/robertmartin8/PyPortfolioOpt)
- [Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib)
- [skfolio](https://github.com/skfolio/skfolio) — sklearn 호환
- [mlfinlab.portfolio_optimization](https://github.com/hudson-thames/mlfinlab)

---

## 출처

📄 [HRP 원논문 (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2708678)
📄 [HRP 이론 분석 (SSRN 4748151)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4748151)
🌐 [Hudson & Thames — HRP 해설](https://hudsonthames.org/portfolio-optimisation-with-portfoliolab-hierarchical-risk-parity/)
🌐 [NVIDIA — HRP on RAPIDS](https://developer.nvidia.com/blog/hierarchical-risk-parity-on-rapids-an-ml-approach-to-portfolio-allocation/)

---

## 관련

- [[09_Advanced_Topics/02-risk-management|Risk Management]]
- [[04_Tools/05-mlfinlab|mlfinlab]]

#hrp #portfolio #optimization
