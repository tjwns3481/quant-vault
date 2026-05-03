---
tags: [code, meta-labeling]
created: 2026-05-02
category: code
status: published
---

# Meta-Labeling 구현

```python
# src/ml/meta_labeling.py
import pandas as pd
import numpy as np
import lightgbm as lgb
from sklearn.metrics import precision_score, recall_score
from mlfinlab.labeling import get_events, get_bins
from mlfinlab.cross_validation import PurgedKFold

class MetaLabelingPipeline:
    def __init__(self, primary_signal_func, target_pt_sl=(2, 1), holding_days=21):
        self.primary_signal_func = primary_signal_func
        self.target_pt_sl = target_pt_sl  # (익절 σ배수, 손절 σ배수)
        self.holding_days = holding_days
        self.meta_model = None
    
    def fit(self, prices, features):
        """전체 파이프라인 학습"""
        # 1. Primary 신호 생성
        primary_signal = self.primary_signal_func(features)
        signal_dates = primary_signal.index[primary_signal == 1]
        
        # 2. 변동성 계산
        daily_vol = self._compute_volatility(prices)
        
        # 3. Triple-Barrier 라벨링
        t1 = pd.Series([d + pd.Timedelta(days=self.holding_days) for d in signal_dates], index=signal_dates)
        events = get_events(
            close=prices,
            t_events=signal_dates,
            pt_sl=self.target_pt_sl,
            target=daily_vol,
            min_ret=0.005,
            num_threads=4,
            vertical_barrier_times=t1,
        )
        labels = get_bins(events, prices)
        # bin: -1 (손절), 0 (시간만료), 1 (익절)
        meta_labels = (labels['bin'] == 1).astype(int)
        
        # 4. Meta 모델 학습 (Purged K-Fold)
        X_meta = features.loc[meta_labels.index]
        
        cv = PurgedKFold(
            n_splits=5,
            samples_info_sets=events['t1'],
            pct_embargo=0.01,
        )
        
        self.meta_model = lgb.LGBMClassifier(
            n_estimators=300,
            max_depth=6,
            learning_rate=0.01,
            min_child_samples=100,
            reg_alpha=0.1,
            reg_lambda=0.1,
        )
        
        # CV 평가
        for train_idx, test_idx in cv.split(X_meta):
            X_train = X_meta.iloc[train_idx]
            y_train = meta_labels.iloc[train_idx]
            X_test = X_meta.iloc[test_idx]
            y_test = meta_labels.iloc[test_idx]
            
            self.meta_model.fit(X_train, y_train, eval_set=[(X_test, y_test)])
            
            pred = self.meta_model.predict(X_test)
            print(f"Precision: {precision_score(y_test, pred):.3f}")
            print(f"Recall: {recall_score(y_test, pred):.3f}")
        
        # 최종 모델 (전체 데이터)
        self.meta_model.fit(X_meta, meta_labels)
        
        return self
    
    def predict(self, features):
        """진입 결정"""
        primary = self.primary_signal_func(features)
        if not primary.iloc[-1]:
            return {'enter': False, 'size_multiplier': 0}
        
        # Meta 확률
        meta_proba = self.meta_model.predict_proba(features.iloc[-1:])[:, 1][0]
        
        if meta_proba > 0.6:
            return {
                'enter': True,
                'size_multiplier': meta_proba,  # 확률 비례
                'meta_proba': meta_proba,
            }
        else:
            return {'enter': False, 'size_multiplier': 0, 'meta_proba': meta_proba}
    
    def _compute_volatility(self, prices, span=100):
        returns = prices.pct_change()
        return returns.ewm(span=span).std()
```

---

## 사용

```python
def my_primary_rule(features):
    """본인 PDF 룰 (의사코드)"""
    return (
        (features['close'] > features['ma20']) &
        (features['volume'] > features['avg_vol_20'] * 1.5) &
        (features['rsi_14'] < 70)
    ).astype(int)

pipeline = MetaLabelingPipeline(
    primary_signal_func=my_primary_rule,
    target_pt_sl=(2, 1),
    holding_days=21,
)

pipeline.fit(prices, features)

# 실거래 시
prediction = pipeline.predict(today_features)
if prediction['enter']:
    qty = base_qty * prediction['size_multiplier']
    submit_order(...)
```

---

#code #meta-labeling
