---
tags: [winning-patterns, ensemble, multi-factor]
created: 2026-05-02
category: winning-patterns
status: published
---

# 3. 다중 팩터 앙상블

> 단일 시그널 = 약한 알파.
> 30~100개 약한 시그널 결합 = 강한 알파.

---

## 왜 작동하는가

```
단일 팩터 IC (Information Coefficient) 평균: 0.02 ~ 0.05
→ 단독 사용 시 노이즈 크고 unstable

50개 팩터 결합 (직교) → 평균 IC × √n
→ √50 ≈ 7배 개선
```

> Renaissance Medallion의 비밀: 수천 개 시그널 앙상블

---

## 4가지 결합 방식

### 1. **Equal Weight (동등 가중)**
```python
def equal_weight_ensemble(factors):
    z_scores = factors.apply(zscore)
    return z_scores.mean(axis=1)
```
- 가장 단순, 강건
- 시작점으로 좋음

### 2. **Inverse Variance (분산 역수)**
```python
def inv_var_ensemble(factors, returns):
    weights = 1 / factors.std()
    weights /= weights.sum()
    return (factors * weights).sum(axis=1)
```
- 변동성 작은 팩터 가중치 ↑
- 안정적

### 3. **IC-weighted (정보 비율 가중)**
```python
def ic_weighted_ensemble(factors, future_returns):
    ics = factors.apply(lambda x: x.corr(future_returns))
    weights = ics / ics.sum()
    return (factors * weights).sum(axis=1)
```
- 예측력 강한 팩터에 가중치 ↑
- ⚠️ Look-ahead 위험 (rolling window 필수)

### 4. **ML 기반 (Stacking)**
```python
# 각 팩터를 1차 모델로 보고, 메타 모델이 결합
from sklearn.linear_model import Ridge

meta = Ridge(alpha=1.0)
meta.fit(factor_predictions, actual_returns)

ensemble_pred = meta.predict(new_factor_predictions)
```
- 가장 강력하나 과적합 위험

---

## 팩터 카테고리 (50~100개 표준)

### 가격/모멘텀 (15~20개)
```python
factors['ret_1d', 'ret_5d', 'ret_20d', 'ret_60d', 'ret_252d']
factors['ret_252d_skip_20d']                   # Carhart 모멘텀
factors['price_to_ma20', 'price_to_ma60', 'price_to_ma200']
factors['rsi_14', 'rsi_28']
factors['macd_signal', 'macd_histogram']
factors['stoch_k', 'stoch_d']
factors['bb_position']                          # Bollinger 내 위치
```

### 거래량/유동성 (8~10개)
```python
factors['volume_ratio_20']                      # 오늘 거래량 / 20일 평균
factors['amihud_illiquidity']                   # |return| / volume
factors['turnover_ratio']                       # 회전율
factors['volume_zscore']
factors['obv_change']                           # On-Balance Volume
```

### 변동성 (8~10개)
```python
factors['realized_vol_5d', 'realized_vol_20d', 'realized_vol_60d']
factors['parkinson_vol']                        # high-low 기반
factors['garman_klass_vol']                     # OHLC
factors['vol_of_vol']                            # 변동성의 변동성
factors['atr_pct']
```

### 가치 (10~15개)
```python
factors['per_inv'] = 1 / per
factors['pbr_inv']
factors['ev_to_ebitda_inv']
factors['fcf_yield']
factors['dividend_yield']
factors['earnings_yield']
factors['book_to_market']
```

### 퀄리티 (10~15개)
```python
factors['roe', 'roic']
factors['roa']
factors['operating_margin']
factors['fcf_to_assets']
factors['debt_to_equity_inv']
factors['interest_coverage']
factors['earnings_stability']                  # 5년 변동성 역수
factors['accruals_inv']
```

### 모멘텀 변형 (5~10개)
```python
factors['52w_high_distance']
factors['earnings_revision']                   # 애널리스트 추정 변화
factors['analyst_recommendation_change']
factors['short_interest_pct']
factors['institutional_flow_5d']
```

### 미시구조 (5~10개, 가능 시)
```python
factors['order_imbalance_5d']
factors['vpin']
factors['kyles_lambda']
factors['quote_intensity']
factors['effective_spread']
```

### 거시 / 시장 (5~10개)
```python
factors['kospi_trend_60d']
factors['vix_proxy']
factors['interest_rate_change']
factors['exchange_rate_change']
factors['sector_relative_strength']
```

---

## 직교화 (Orthogonalization)

> 비슷한 팩터끼리 중복 제거.

```python
from sklearn.decomposition import PCA

# 70개 팩터 → 직교 PC 30개
pca = PCA(n_components=30)
orthogonal_factors = pca.fit_transform(factor_zscore_matrix)

# 또는 카테고리별로 PCA (해석성 유지)
momentum_pcs = PCA(n_components=3).fit_transform(momentum_factors)
volume_pcs = PCA(n_components=2).fit_transform(volume_factors)
...
```

---

## ML 결합 (LightGBM 표준)

```python
import lightgbm as lgb

# X = 50~100개 팩터 (모든 종목 × 모든 날짜)
# y = Triple-Barrier 라벨 (+1, 0, -1)

model = lgb.LGBMClassifier(
    n_estimators=500,
    max_depth=6,
    num_leaves=31,
    learning_rate=0.01,
    min_child_samples=100,         # 과적합 방지
    reg_alpha=0.1,
    reg_lambda=0.1,
    objective='multiclass',
    num_class=3,
)

model.fit(X_train, y_train, 
          eval_set=[(X_val, y_val)],
          callbacks=[lgb.early_stopping(50)])

# 피처 중요도 확인
importance = pd.Series(
    model.feature_importances_,
    index=X.columns
).sort_values(ascending=False)
```

---

## Cross-Sectional vs Time-Series

### Cross-Sectional (오늘 모든 종목 비교)
```python
# 오늘 코스피 200개 종목 중 어떤 게 더 매력적?
today_factors = factors.loc[today]
ranks = today_factors.rank(pct=True)
top_decile = ranks > 0.9   # 상위 10%
buy_universe = top_decile.index
```

### Time-Series (한 종목의 시간별 비교)
```python
# 삼성전자가 평소 대비 매력적인가?
samsung_factors = factors['005930']
zscore = (samsung_factors - samsung_factors.rolling(252).mean()) / samsung_factors.rolling(252).std()
buy_signal = zscore > 1.5
```

→ **둘 다 결합** 시 가장 강력.

---

## IC (Information Coefficient) 측정

```python
def compute_ic(factor_today, return_next_5d):
    """팩터의 예측력 측정"""
    return factor_today.rank().corr(return_next_5d.rank(), method='spearman')

# 매일 IC 계산 → 시계열
daily_ic = pd.Series(
    [compute_ic(factor.loc[d], next_returns.loc[d]) 
     for d in dates]
)

# IC 통계
print(f"Mean IC: {daily_ic.mean():.4f}")
print(f"IC IR: {daily_ic.mean() / daily_ic.std():.2f}")
print(f"% positive: {(daily_ic > 0).mean():.2%}")
```

좋은 팩터:
- Mean IC > 0.02
- IC IR (Sharpe of IC) > 0.5
- % positive > 55%

---

## 함정

❌ 100개 팩터 모두 비슷한 것 (예: ret_5d, ret_10d, ret_20d 다 추가)
   → 직교화 또는 카테고리별 1개만

❌ 팩터별로 다른 정규화 (rank, zscore 혼용)
   → 일관되게 (전부 zscore)

❌ Look-ahead in 팩터 계산 (예: y이래 30일 수익률을 피처로)
   → 시간 정렬 명확

❌ 거래비용 무시
   → 신호 변경 빈도 모니터링, 너무 자주 변하면 비용 폭증

---

## 출처

- Grinold & Kahn — *Active Portfolio Management* (Information Ratio 이론)
- López de Prado *Advances in Financial Machine Learning* Ch 8 (Feature Importance)

---

## 관련

- [[02_Algorithms/03-alpha-factor-ml|알파 팩터 ML]]
- [[09_Advanced_Topics/05-factor-investing-deep|팩터 투자 깊이]]

#ensemble #multi-factor
