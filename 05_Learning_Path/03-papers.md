---
tags: [learning-path, papers]
created: 2026-05-02
category: learning
status: published
---

# 필독 논문 (5+편)

> 학회/저널 게재된 검증된 자료. 블로그·유튜브와 차원이 다름.

---

## 1. Avellaneda & Stoikov (2008) — *High-Frequency Trading in a Limit Order Book*

📄 [PDF (Cornell)](https://people.orie.cornell.edu/sfs33/LimitOrderBook.pdf)
🏛 *Quantitative Finance* 8.3 (2008): 217-224

### 왜 중요
- 마켓 메이킹의 표준 모델
- 모든 HFT 회사의 출발점
- 재고 리스크 + 호가 스프레드 동시 최적화

### 후속/확장
- Cartea, Jaimungal, Penalva (2015)
- Guéant, Lehalle, Fernandez-Tapia (2013)

→ [[02_Algorithms/01-hft-market-making]]

---

## 2. Bailey & López de Prado (2014) — *The Deflated Sharpe Ratio*

📄 [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551)
📄 [PDF](https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf)
🏛 *Journal of Portfolio Management*

### 왜 중요
- 다중 시도 + 비정규 분포 보정
- 백테스트 결과 신뢰성 측정의 표준

→ [[03_Methodology/04-deflated-sharpe-ratio]]

---

## 3. Bailey, Borwein, López de Prado, Zhu (2017) — *The Probability of Backtest Overfitting*

📄 [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253)
📄 [PDF](https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf)

### 왜 중요
- CSCV 방법 도입
- "이 백테스트가 운빨일 확률" 정량화

→ [[03_Methodology/03-backtest-overfitting]]

---

## 4. Liu et al. (2021) — *FinRL: Deep Reinforcement Learning Framework*

📄 [arXiv 2111.09395](https://arxiv.org/abs/2111.09395)
📄 [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3955949)
🏛 ACM Conference

### 왜 중요
- 강화학습 트레이딩 입문 표준 프레임워크
- 3-layer 모듈화

→ [[04_Tools/04-finrl]]

---

## 5. Yang et al. (2020) — *Qlib: An AI-oriented Quantitative Investment Platform*

📄 [arXiv 2009.11189](https://arxiv.org/abs/2009.11189)

### 왜 중요
- Microsoft Research의 통합 퀀트 플랫폼
- 알파 발굴부터 실행까지 풀 스택

→ [[04_Tools/03-qlib]]

---

## 6. Sirignano & Cont (2018) — *Universal Features of Price Formation in Financial Markets*

📄 [arXiv 1803.06917](https://arxiv.org/abs/1803.06917)

### 왜 중요
- 호가창 데이터 기반 딥러닝
- "가격 형성의 보편 패턴" 발견

---

## 7. Avellaneda & Lee (2010) — *Statistical Arbitrage in the U.S. Equities Market*

🏛 *Quantitative Finance* 10.7 (2010): 761-782

### 왜 중요
- Stat Arb 학술 표준
- PCA 잔차 + OU 프로세스

→ [[02_Algorithms/02-statistical-arbitrage]]

---

## 최신 (2024~2026 SOTA 딥러닝)

### Ensemble VAE+Transformer+LSTM (2025)
📄 [arXiv 2503.22192](https://arxiv.org/abs/2503.22192)

### Advanced LSTM Stock Prediction (2025)
📄 [arXiv 2505.05325](https://arxiv.org/abs/2505.05325)

### Hybrid LSTM + Transformer Sentiment
📄 [Anser Press](https://www.anserpress.org/journal/jea/4/3/109/pdf)

---

## 읽는 순서

```
초급 (이론 형성):
  Avellaneda-Stoikov 2008
       ↓
  López de Prado DSR + PBO

중급 (실전 도구):
  FinRL + Qlib

고급 (최신):
  Sirignano-Cont
  최신 Transformer 시계열
```

---

## 관련

- [[05_Learning_Path/02-books|필독서]]
- [[03_Methodology/00-methodology-map|방법론]]

#papers #research
