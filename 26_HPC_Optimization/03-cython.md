---
tags: [hpc, cython]
created: 2026-05-03
category: hpc
status: published
---

# Cython

> Python → C 컴파일. Numba 한계 시 사용.

---

## 사용

`fast_compute.pyx`:
```python
import numpy as np
cimport numpy as cnp
cimport cython

@cython.boundscheck(False)
@cython.wraparound(False)
def cython_returns(cnp.ndarray[double, ndim=1] prices):
    cdef int n = len(prices)
    cdef cnp.ndarray[double, ndim=1] returns = np.empty(n - 1)
    cdef int i
    
    for i in range(n - 1):
        returns[i] = (prices[i+1] - prices[i]) / prices[i]
    
    return returns
```

`setup.py`:
```python
from setuptools import setup
from Cython.Build import cythonize
import numpy as np

setup(
    ext_modules=cythonize("fast_compute.pyx"),
    include_dirs=[np.get_include()],
)
```

빌드:
```bash
python setup.py build_ext --inplace
```

---

## Numba vs Cython

| | Numba | Cython |
|---|---|---|
| 학습 | 쉬움 (decorator) | 중간 (별도 문법) |
| 컴파일 | JIT (런타임) | AOT (빌드 시) |
| 배포 | requirements만 | C 컴파일러 필요 |
| 디버깅 | Python 같음 | 어려움 |
| 성능 | 90% C | 99% C |
| 권장 | **대부분 OK** | 극단적 최적화 시 |

---

## 1인 봇

```yaml
대부분 Numba로 충분:
  - 학습 곡선 낮음
  - 배포 단순
  - 99% 케이스 커버

Cython 검토 시:
  - 매우 큰 데이터 (TB)
  - HFT (μs)
  - C 라이브러리 통합
  → 실제 1인 봇엔 거의 불필요
```

---

#cython
