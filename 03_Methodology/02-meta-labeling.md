---
tags: [methodology, meta-labeling, lopez-de-prado]
created: 2026-05-02
category: methodology
status: published
---

# Meta-Labeling

> **방향 모델 + 사이즈 모델을 분리하는 트릭**
> 정밀도(Precision)을 극적으로 끌어올림

---

## 문제: 단일 모델의 한계

```
예측: "내일 오를 확률 55%"
→ 진입할까? 얼마나? 안 할까?
```

단일 모델은 방향과 사이즈를 동시 학습 → 둘 다 어중간

---

## 해법: 2단계 분리

### Step 1: Primary Model (방향)
- "오를까/내릴까/모르겠음" 예측
- **Recall 우선** (놓치지 말 것)
- 단순 모델로도 OK (이평선 돌파 같은 룰도 가능)

### Step 2: Meta Model (사이즈/진입 여부)
- "Primary가 1이라고 했는데, 진짜 진입할 가치 있나?"
- **Precision 우선** (잘못 진입 줄일 것)
- 보통 분류기 (LightGBM, RandomForest)
- 출력: [0, 1] → 베팅 사이즈 또는 skip

```
[Primary] → 방향 = 1 (매수 신호)
                ↓
[Meta]    → 진입 확률 0.78 → 실제 진입, 사이즈 = 0.78 * max_size
[Meta]    → 진입 확률 0.32 → skip
```

---

## 왜 통하는가

> 다른 사람이 만든 시그널도 활용 가능 (Primary가 외부 룰이어도 OK)
> 룰 기반 + ML 결합 가능 (이게 핵심)

본인 PDF 매매법(룰 기반) + ML 메타 모델 → **PDF 룰을 살리면서 정밀도 보강**.

---

## 코드 흐름

```python
# Step 1: Primary (예: 본인 룰)
primary_signal = (close > MA20) & (volume > avg_vol * 1.5)
# → 1: 매수 신호, 0: 신호 없음

# Step 2: Meta 모델 학습
# - 입력: Primary가 1일 때의 피처들
# - 라벨: Triple-Barrier 결과 (정답 매매였나?)
features_when_signal = features[primary_signal == 1]
labels_when_signal = triple_barrier_labels[primary_signal == 1]

meta_model = LightGBMClassifier()
meta_model.fit(features_when_signal, labels_when_signal == 1)

# Step 3: 실제 진입 결정
prob_correct = meta_model.predict_proba(features)[:, 1]
position_size = prob_correct  # 0.78 → 78% 사이즈
enter = primary_signal & (prob_correct > 0.6)
```

---

## 효과 (논문 보고)

- 정밀도 +20~40%
- 거짓 양성 감소
- 샤프지수 1.5~2배 개선 사례

---

## 본인 매매법에 적용

```
[Primary]   본인 PDF의 50개 매수 룰
              ↓
[Meta]      "이 룰 발동했을 때 실제로 돈이 됐나?"를
            10년 KRX 데이터로 학습한 LightGBM
              ↓
[Output]    룰 발동 + Meta 확률 0.7+ → 진입, 사이즈 비례
```

→ PDF의 직관을 살리면서 데이터로 보강. **외부 LLM에 PDF 내용 안 들어감**.

---

## 출처

📕 López de Prado — *Advances in Financial Machine Learning*, Ch. 3
🌐 [Hudson & Thames 실증 분석](https://hudsonthames.org/does-meta-labeling-add-to-signal-efficacy-triple-barrier-method/)

---

## 관련

- [[03_Methodology/01-triple-barrier-method|Triple-Barrier]]
- [[06_Personal_Strategy/01-rules-template|본인 룰 템플릿]]

#meta-labeling #ml-trading
