---
tags: [mlops, feature-store, feast]
created: 2026-05-02
category: mlops
status: published
---

# Feature Store

> 학습 = 백테스트 = 실거래 — 같은 피처 값 보장.

---

## 왜 필요한가

### 문제: Train/Serve Skew
```python
# 학습 시
ma20 = price.rolling(20).mean()       # offline 계산

# 실거래 시
ma20 = realtime_price_sliding_window(20)   # online 계산

→ 둘이 같은 값인가? 검증 필수.
```

### Feature Store의 답
- **Online + Offline 일관성**
- 같은 feature 정의를 양쪽에서 사용
- Point-in-Time 정확한 lookup

---

## 핵심 개념

```
[Feature Definition] ←─ 코드로 정의 (Python decorator)
    │
    ├─→ [Offline Store] (Parquet/S3)    ← 학습용 (대량)
    │
    └─→ [Online Store] (Redis)           ← 추론용 (저지연)

[Feature Service] ← 학습/추론 시 통합 API
```

---

## Feast 예시

```python
from feast import Entity, FeatureView, Field, FileSource
from feast.types import Float32, Int64
from datetime import timedelta

# 1. Entity 정의 (행의 unique key)
ticker = Entity(name="ticker", value_type=String)

# 2. 데이터 소스
price_source = FileSource(
    path="s3://data/prices/parquet/",
    timestamp_field="ts",
)

# 3. Feature View
price_features = FeatureView(
    name="price_features",
    entities=[ticker],
    ttl=timedelta(days=7),
    schema=[
        Field(name="close", dtype=Float32),
        Field(name="returns_1d", dtype=Float32),
        Field(name="ma20", dtype=Float32),
        Field(name="rsi_14", dtype=Float32),
        Field(name="atr_14", dtype=Float32),
    ],
    source=price_source,
)

# 4. 학습 시 사용
training_df = store.get_historical_features(
    entity_df=entity_df,                # ticker + timestamp
    features=[
        "price_features:close",
        "price_features:returns_1d",
        "price_features:ma20",
    ],
).to_df()

# 5. 실거래 시 사용
features = store.get_online_features(
    features=["price_features:close", "price_features:ma20"],
    entity_rows=[{"ticker": "005930"}],
).to_dict()
```

---

## Feature Versioning

```python
# 버전별 관리
@feature_view(version=1)
def momentum_v1(...): ...

@feature_view(version=2)  # 새 정의
def momentum_v2(...):     # 252→126일로 변경
    ...

# 모델별로 어느 버전 쓰는지 명시
model_metadata = {
    'features': {
        'momentum_v2': {'window': 126},
        ...
    }
}
```

---

## Trading 특화 고려

### 1. PIT (Point-in-Time) 정확성
```python
# 2025-03-15에 사용 가능했던 EPS만
features = store.get_historical_features(
    entity_df=df,                          # ts: 2025-03-15
    features=["fundamentals:eps"],
)
# → 2025-03-15 < eps_announcement_date 인 EPS만 반환
```

### 2. 시장 시간 인지
```python
@feature_view
def korean_market_features(...):
    # 09:00~15:30만 유효
    # 그 외엔 마지막 종가 사용
    ...
```

### 3. 비동기 업데이트
```python
# 매분 실시간 피처 업데이트
async def update_realtime_features():
    while market_open:
        for ticker in universe:
            features = compute_realtime(ticker)
            await store.update_online(ticker, features)
        await asyncio.sleep(60)
```

---

## 1인 봇용 경량 버전

> Feast가 오버킬이면 SQLite + 함수로 대체

```python
class LightweightFeatureStore:
    def __init__(self, db_path):
        self.db = sqlite3.connect(db_path)
    
    def upsert_features(self, ticker, ts, features: dict):
        self.db.execute("""
            INSERT OR REPLACE INTO features 
            (ticker, ts, payload) VALUES (?, ?, ?)
        """, (ticker, ts, json.dumps(features)))
    
    def get_features(self, ticker, ts, feature_names):
        row = self.db.execute("""
            SELECT payload FROM features 
            WHERE ticker = ? AND ts = ?
        """, (ticker, ts)).fetchone()
        if row:
            data = json.loads(row[0])
            return {k: data.get(k) for k in feature_names}
```

---

#feature-store #feast
