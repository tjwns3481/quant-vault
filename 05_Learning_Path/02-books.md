---
tags: [learning-path, books]
created: 2026-05-02
category: learning
status: published
---

# 필독 도서 (이 순서대로)

---

## 1. Stefan Jansen — *Machine Learning for Algorithmic Trading*, 2nd Ed (2020) ⭐

> **개인 퀀트 입문 표준**. 800p, 23챕터, GitHub에 150+ Jupyter 노트북.

💻 [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading)
🌐 [공식 사이트](https://stefan-jansen.github.io/machine-learning-for-trading/)

### 챕터 구조
- **Part 1**: 데이터·피처·전략 입문
- **Part 2**: ML 기초 (선형, 트리, SVM)
- **Part 3**: 자연어 처리 (뉴스/공시)
- **Part 4**: 딥러닝 + RL + GAN

### 추천 학습
- 1독: Ch 1, 4, 5, 6, 7, 12 (핵심)
- 2독: 자기 영역 (ML / NLP / RL 중 택)

---

## 2. Marcos López de Prado — *Advances in Financial Machine Learning* (2018) ⭐

> **함정 회피의 바이블**. 백테스트 과적합 방지의 모든 것.

💻 [hudson-thames/mlfinlab](https://github.com/hudson-thames/mlfinlab) (코드 구현)

### 핵심 챕터
- **Ch 2**: Information-Driven Bars
- **Ch 3**: [[03_Methodology/01-triple-barrier-method|Triple-Barrier Labeling]]
- **Ch 4**: Sample Weights
- **Ch 7**: Purged K-Fold CV
- **Ch 8**: Feature Importance
- **Ch 10**: Bet Sizing + [[03_Methodology/02-meta-labeling|Meta-Labeling]]
- **Ch 11**: [[03_Methodology/04-deflated-sharpe-ratio|DSR]]
- **Ch 14**: 백테스트 통계학

### 난이도
- 수학 무거움 (행렬, 확률, 선형대수)
- 1독 후 천천히 2독, 3독 권장

---

## 3. Ernest Chan — *Machine Trading* (2017)

> 실전 친화적. 페어트레이딩, 코인테그레이션 등.

### 다른 Chan 책
- *Algorithmic Trading: Winning Strategies and Their Rationale* (2013)
- *Quantitative Trading* (2nd Ed, 2021)

진입 친화적인 순서: *Algorithmic Trading* → *Quantitative Trading* → *Machine Trading*

---

## 4. Yves Hilpisch — *Python for Finance*, 2nd Ed (2018)

> Python 기초가 부족하면 먼저.

- pandas, numpy, scipy 깊이
- 시계열 분석, 옵션 가격결정
- 데이터 시각화

---

## 5. Lopez de Prado — *Machine Learning for Asset Managers* (2020)

> *Advances in Financial Machine Learning*의 후속, 더 짧음 (170p)

- 핵심 압축판
- HRP (Hierarchical Risk Parity) 포트폴리오 최적화
- Backtest 통계학

---

## 6. (선택) Cartea, Jaimungal, Penalva — *Algorithmic and High-Frequency Trading* (2015)

> HFT/마켓메이킹 학술서. 수학 무거움.

→ [[02_Algorithms/01-hft-market-making|HFT]]에 깊이 들어갈 때만.

---

## 7. (한국) 진규의 — *수학과 코드로 정복하는 퀀트 투자*

> 한국어 자료. 입문자에게 친절.

---

## 우선순위

```
초급 (1~3개월):
  Hilpisch (필요시) → Stefan Jansen (필독)

중급 (3~6개월):
  Chan → López de Prado AFML

고급 (6개월+):
  ML for Asset Managers → Cartea HFT
```

---

## 관련

- [[05_Learning_Path/01-5-week-roadmap|5주 로드맵]]
- [[05_Learning_Path/03-papers|필독 논문]]

#books #learning
