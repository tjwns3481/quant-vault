---
tags: [advanced-ml, meta-learning]
created: 2026-05-02
category: advanced-ml
status: published
---

# Meta-Learning ("Learning to Learn")

---

## 아이디어

```
일반 ML:    한 task 학습
Meta-ML:    여러 task로 "학습 방법" 학습
            → 새 task 빠르게 적응
```

---

## 트레이딩 활용

### MAML (Model-Agnostic Meta-Learning)
```
Tasks: 다양한 시장/시기/종목
Meta-Train: 기본 가중치
New Task: 적은 데이터로 빠르게 fine-tune
```

### 활용 예시
```yaml
시나리오:
  - 새 종목 (IPO, 1달 데이터만)
  - 새 시장 레짐 시작
  - 새 자산 클래스

기존: 데이터 부족 → 모델 학습 X
Meta-Learning: 빠른 적응 가능
```

---

## 1인 봇 적용

```yaml
어려움:
  - 학습 비용 큼
  - 충분한 task 수 필요
  - GPU 필수

대안:
  - Transfer learning (간단)
  - Domain adaptation
```

---

#meta-learning
