---
tags: [advanced-ml, causal]
created: 2026-05-02
category: advanced-ml
status: published
---

# Causal Inference

> 상관 ≠ 인과. 트레이딩 알파의 진짜 원천.

---

## 문제

```
"비 오는 날 우산 판매 ↑" → 비가 우산 판매 증가시킴 (인과)
"아이스크림 판매 + 익사 사고 ↑" → 둘 다 더위가 원인 (상관, 인과 X)

트레이딩:
"X와 Y 상관 0.8" → 인과 X
"X 변화시키면 Y 변화" → 인과 (알파)
```

---

## 도구

### Granger Causality
```python
from statsmodels.tsa.stattools import grangercausalitytests

# X가 Y를 일으키는가?
result = grangercausalitytests(
    np.column_stack([y, x]),
    maxlag=5
)
# p-value < 0.05면 X → Y causal
```

### Counterfactual Reasoning
```
"만약 ETF에 안 들었다면 가격이 어떻게 변했을까?"
→ Synthetic Control Method
→ Difference-in-Differences
```

### DAG (Directed Acyclic Graph)
- 변수 간 인과 관계 그래프
- do-calculus

---

## 활용

```yaml
1. 진짜 알파 발굴:
   상관만 보이는 가짜 알파 제거
   
2. 정책 효과:
   "이 룰 변경이 시장에 어떤 영향?"
   
3. ETF 편입 효과:
   "MSCI 편입이 가격을 올렸나?"
   → counterfactual 비교
```

---

## 함정

❌ 단순 상관 모델 → 가짜 알파
❌ Confounders 무시
❌ Reverse causality

---

#causal
