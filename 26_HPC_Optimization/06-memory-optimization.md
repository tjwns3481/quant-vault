---
tags: [hpc, memory]
created: 2026-05-03
category: hpc
status: published
---

# 메모리 최적화

---

## 데이터 타입 (가장 큰 효과)

```python
# Bad
df = pd.DataFrame({'price': [...]}, dtype=np.float64)
# 8 bytes per element

# Good
df = pd.DataFrame({'price': [...]}, dtype=np.float32)
# 4 bytes (절반)

# 정수
df['volume'] = df['volume'].astype(np.int32)  # vs int64
df['flag'] = df['flag'].astype(np.int8)        # 0/1
```

---

## Categorical for Strings

```python
# Bad
df['ticker'] = ['005930', '005930', ...]  # 100,000개
# 메모리: ~7MB

# Good
df['ticker'] = df['ticker'].astype('category')
# 메모리: ~100KB (70배)
```

---

## Parquet > CSV

```yaml
CSV:    1GB (text, 압축 X)
Parquet: 50MB (binary, snappy 압축)
        + 컬럼 partition
        + 빠른 read
```

```python
df.to_parquet('data.parquet', compression='snappy')
df = pd.read_parquet('data.parquet', columns=['close', 'volume'])  # 필요한 컬럼만
```

---

## Generators (큰 파일)

```python
# Bad: 모든 데이터 메모리에
df = pd.read_csv('huge.csv')  # 5GB

# Good: 청크 단위
for chunk in pd.read_csv('huge.csv', chunksize=10000):
    process(chunk)
```

---

## In-Place 연산

```python
# Bad: 새 배열 생성
result = array * 2 + 1

# Good: 원본 수정
np.multiply(array, 2, out=array)
np.add(array, 1, out=array)
```

---

## 객체 삭제

```python
import gc

del big_dataframe
gc.collect()

# 또는 with statement
with pd.read_csv('huge.csv') as f:
    ...  # 자동 cleanup
```

---

## 메모리 측정

```python
import psutil
import os

process = psutil.Process(os.getpid())
print(f"Memory: {process.memory_info().rss / 1e9:.2f} GB")

# DataFrame
df.info(memory_usage='deep')
```

---

## 1인 봇 권장

```yaml
시세 데이터:
  - Parquet 저장 (CSV X)
  - float32 (float64 X, 정밀도 충분)
  - ticker는 category

대용량 백테스트:
  - 청크 처리
  - 결과만 메모리 유지
  - 중간 결과 disk

24/7 운영:
  - 메모리 모니터 (Prometheus)
  - 24h마다 자동 재시작 (메모리 누수)
```

---

#memory
