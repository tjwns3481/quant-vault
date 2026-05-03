---
tags: [methodology, backtest, overfitting, pbo]
created: 2026-05-02
category: methodology
status: published
---

# 백테스트 과적합 방지 — Probability of Backtest Overfitting (PBO)

> Bailey, Borwein, López de Prado, Zhu (2017)
> **이걸 모르면 백테스트 결과를 절대 믿으면 안 됨.**

---

## 문제: 1000번 시도하면 우연히 좋은 게 나온다

```
시도 1: Sharpe 0.3
시도 2: Sharpe -0.1
시도 3: Sharpe 0.5
...
시도 754: Sharpe 2.8 ← 이거다!
```

**진실**: 754번 시도 중 우연히 잘 나온 것일 가능성. 실거래는 박살.

---

## 해법: PBO (Probability of Backtest Overfitting)

### 핵심 아이디어
> "In-sample에서 최고였던 전략이 Out-of-sample에서도 (중앙값 이상) 좋을 확률" 의 반대.

PBO 높음 → 과적합 가능성 높음
PBO 낮음 → 신뢰 가능

---

## CSCV (Combinatorially Symmetric Cross-Validation)

```
1. 데이터를 N등분 (N=16 권장)
2. 가능한 모든 (N/2 학습, N/2 검증) 조합 생성
   → C(16, 8) = 12,870개 조합
3. 각 조합에서:
   a. 학습 구간에서 최고 전략 선택
   b. 검증 구간에서 그 전략의 성능 측정
4. 검증 성능이 중앙값 이하인 비율 = PBO
```

PBO < 0.5 → 통과
PBO < 0.3 → 신뢰 가능
PBO > 0.7 → 거의 확실히 과적합

---

## 코드 (mlfinlab)

```python
from mlfinlab.cross_validation import combinatorial_purged_cv

# 전략 N개의 PnL 행렬 (시간 × 전략)
returns_matrix = ...  # shape: (T, N)

pbo = compute_pbo(returns_matrix, n_splits=16)
print(f"Probability of Backtest Overfitting: {pbo:.2f}")
```

---

## Walk-Forward Analysis (보완)

```
[학습 1년] [검증 3개월] | 다음 칸으로 이동
            ↓
            [학습 1년] [검증 3개월] | 다음 칸
                        ↓
                        [학습 1년] [검증 3개월]
```

- 시계열 순서 유지 (미래 정보 누설 없음)
- 검증 구간들의 성능을 합쳐서 평가

---

## 실전 체크리스트

매 백테스트마다 다음 확인:

- [ ] 시도한 전략 변형 횟수 = N (반드시 기록)
- [ ] PBO < 0.3
- [ ] [[03_Methodology/04-deflated-sharpe-ratio|DSR]] > 1.0
- [ ] Walk-Forward에서 일관된 성능
- [ ] 거래비용/슬리피지 포함
- [ ] 생존편향 없는 데이터
- [ ] 레짐별 분리 평가

---

## 출처

📄 Bailey, Borwein, López de Prado, Zhu (2017) —
[The Probability of Backtest Overfitting (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253)

📄 [PDF: Probability of Backtest Overfitting](https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf)

💻 [mlfinlab GitHub](https://github.com/hudson-thames/mlfinlab)

---

## 관련

- [[03_Methodology/04-deflated-sharpe-ratio|Deflated Sharpe Ratio]]
- [[03_Methodology/05-data-pitfalls|데이터 함정]]

#backtest #overfitting #pbo
