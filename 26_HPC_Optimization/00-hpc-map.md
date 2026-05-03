---
tags: [hpc, optimization, moc]
created: 2026-05-03
category: hpc
status: published
---

# ⚡ HPC & Performance Optimization — MOC

> Python으로 빠르게. 1ms → 100μs까지.

---

## 노트

1. [[26_HPC_Optimization/01-vectorization-numpy|Vectorization (numpy)]]
2. [[26_HPC_Optimization/02-numba-jit|Numba JIT]]
3. [[26_HPC_Optimization/03-cython|Cython]]
4. [[26_HPC_Optimization/04-parallel-processing|병렬 처리]]
5. [[26_HPC_Optimization/05-async-io|Async I/O]]
6. [[26_HPC_Optimization/06-memory-optimization|메모리 최적화]]

---

## 우선순위

```
1. 알고리즘 개선 (O(n²) → O(n log n))   ← 가장 큰 효과
2. Numpy vectorization                    ← 10~100배
3. Numba JIT                               ← 10~1000배
4. 병렬 처리 (multiprocessing/asyncio)   ← CPU/IO 분리
5. Cython (필요 시)                        ← Numba 한계 시
6. Rust (극단)                              ← Python 한계 시
```

---

## 1인 봇 권장

```yaml
일봉 백테스트: numpy + pandas (충분)
분봉 백테스트: numba (필수)
실시간 매매: asyncio + 일부 numba
HFT 수준: Rust/C++ (포기 권장)
```

📄 [Boost Python Performance](https://wittgeo.medium.com/boost-python-performance-with-cython-numba-and-pyo3-486d59d8c2c6)

#hpc #moc
