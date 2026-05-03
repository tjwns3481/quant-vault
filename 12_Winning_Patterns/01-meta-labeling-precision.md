---
tags: [winning-patterns, meta-labeling, precision]
created: 2026-05-02
category: winning-patterns
status: published
---

# 1. Meta-Labeling으로 정밀도 ↑

> 승률을 직접 올리는 가장 강력한 기법.
> 1차 모델 + 2차 모델 분리.

---

## 효과 (논문 검증)

> Hudson & Thames 실증: Meta-Labeling 적용 시
> - 정밀도 **+20~40%**
> - 거짓 양성(False Positive) 감소
> - Sharpe 1.5~2배 개선 사례

📄 [Hudson & Thames — Meta-Labeling 효과](https://hudsonthames.org/does-meta-labeling-add-to-signal-efficacy-triple-barrier-method/)

---

## 패턴

```
[Primary Model: 방향]
"이 종목 살까/팔까?"
   → Recall 우선 (놓치지 말 것)
   → 단순 룰 또는 약한 모델 OK
   ↓
[Meta Model: 진입 여부 + 사이즈]
"Primary가 사라고 했는데, 진짜 진입할 가치?"
   → Precision 우선 (잘못 진입 줄임)
   → LightGBM 등 강력한 모델
   ↓
출력: 진입 확률 → 베팅 사이즈
```

---

## 본인 PDF 룰에 적용

```python
# Primary: 본인 PDF의 룰들 (예: 50개)
def primary_signal(features):
    return (
        features['close'] > features['ma20']
    ) & (
        features['volume'] > features['avg_vol_20'] * 1.5
    ) & (
        features['rsi_14'] < 70
    )
    # 또는 본인 룰 50개 OR 결합

# Meta: 그 시그널이 떴을 때만 학습
signal_dates = features.index[primary_signal(features)]
X_meta = features.loc[signal_dates]
y_meta = triple_barrier_labels.loc[signal_dates]  # 1=익절, -1=손절, 0=만료

from lightgbm import LGBMClassifier
meta_model = LGBMClassifier(n_estimators=200, max_depth=6)
meta_model.fit(X_meta, (y_meta == 1).astype(int))

# 실거래
def trade_signal(features):
    if not primary_signal(features):
        return 0  # 진입 안 함
    
    prob = meta_model.predict_proba(features.iloc[-1:])[0, 1]
    if prob > 0.65:
        return prob  # 사이즈는 확률 비례
    return 0
```

---

## 왜 작동하는가

### 1. **분리된 학습 목표**
- Primary: 가능한 많은 신호 캡쳐 (Recall)
- Meta: 가짜 신호 제거 (Precision)

### 2. **학습 데이터 집중**
- Meta는 "신호 발생 시"만 학습
- 시장 전체가 아닌 특정 상황만 → 더 정확한 패턴

### 3. **외부 룰 활용 가능**
- Primary가 본인 PDF의 매매법
- Meta는 그 룰의 정확도를 높임

### 4. **베팅 사이즈와 통합**
```python
# Kelly + Meta-Label 결합
def position_size(meta_prob, capital, ...):
    if meta_prob < 0.5:
        return 0
    
    # 확률을 손익비 기반 Kelly로 변환
    payoff = expected_payoff(...)
    kelly = meta_prob - (1 - meta_prob) / payoff
    
    return capital * kelly * 0.25  # Quarter Kelly
```

→ [[09_Advanced_Topics/02-risk-management|Kelly]]

---

## 피처 추가 (Meta 모델용)

> Primary는 단순 룰로 OK. Meta는 다양한 피처로 정확도 ↑.

```python
meta_features = [
    # Primary 룰 자체
    'primary_signal',                  # 0/1
    'primary_strength',                # 룰 만족 강도
    'n_rules_triggered',                # 발동된 룰 수
    
    # 시장 컨텍스트
    'market_regime',                   # bull/bear/sideways
    'realized_vol_20d',
    'atr_pct',
    
    # 종목 컨텍스트
    'liquidity_score',                 # 거래대금 기반
    'price_pct_from_ma200',
    'days_since_earnings',
    
    # 미시구조 (있으면)
    'bid_ask_spread',
    'order_imbalance',
    
    # 매크로
    'kospi_trend',
    'foreign_net_buy_5d',
]
```

---

## 백테스트 통과 기준

```yaml
Meta-Label 성능:
  - Precision (진입 시 익절률): > 60%
  - Recall (놓친 익절 비율): 50%+ OK
  - F1: > 0.55
  
실거래 시뮬:
  - 단순 Primary vs Primary+Meta
  - Sharpe 개선: 1.5x+ 기대
  - MDD 감소: 30%+
```

---

## 함정

❌ Meta 모델이 Primary 룰의 입력을 그대로 사용 → 정보 누설
   → 다른 피처 사용 (특히 macro/regime)

❌ Meta 학습 데이터 = 백테스트 데이터 (look-ahead)
   → 시간순으로 분리, Purged CV

❌ Meta 모델 자체가 과적합
   → 정규화 강하게 (max_depth=4, min_samples=50+)

---

## 출처

- López de Prado (2018) Ch 3 *Advances in Financial Machine Learning*
- [Hudson & Thames 실증](https://hudsonthames.org/does-meta-labeling-add-to-signal-efficacy-triple-barrier-method/)

---

## 관련

- [[03_Methodology/02-meta-labeling|Meta-Labeling 기본]]
- [[03_Methodology/01-triple-barrier-method|Triple-Barrier]]
- [[12_Winning_Patterns/04-asymmetric-payoff|비대칭 손익비]]

#meta-labeling #precision
