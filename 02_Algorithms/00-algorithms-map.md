---
tags: [algorithms, moc]
created: 2026-05-02
category: algorithm
status: published
---

# 상황별 알고리즘 맵

> 시간대(holding period)와 데이터 종류로 분류

---

## 시간대별 매핑

| 시간대 | 알고리즘 | 회사 | 개인 진입 |
|---|---|---|---|
| **μs ~ ms** | [[02_Algorithms/01-hft-market-making\|HFT/마켓메이킹]] | Citadel, Jane Street | ❌ 불가 |
| **분 ~ 시간** | [[02_Algorithms/02-statistical-arbitrage\|통계적 차익]] | D.E. Shaw, Two Sigma | △ 어려움 |
| **일 ~ 주** | [[02_Algorithms/03-alpha-factor-ml\|알파 팩터 ML]] | AQR, BlackRock | ⭐ **가능** |
| **월 ~ 년** | 팩터 투자 (Fama-French) | AQR | ⭐ 가능 |
| **이벤트** | [[02_Algorithms/05-alternative-data\|뉴스/공시 NLP]] | Two Sigma, Voleon | △ 가능 |

---

## 데이터 종류별

### 정형 데이터
- 시세 OHLCV → 기술적 분석, 시계열 ML
- 재무제표 → 가치/퀄리티 팩터
- 호가창(LOB) → 마이크로구조, HFT

### 비정형 데이터
- 뉴스/공시 → FinBERT, FinGPT
- SNS → 감성 분석
- 위성 영상 → 매장 트래픽
- 신용카드 결제 → 매출 선행지표

→ [[02_Algorithms/05-alternative-data|대안 데이터]]

---

## 학습/추론 방식별

| 방식 | 대표 모델 | 용도 |
|---|---|---|
| **지도학습** | LightGBM, XGBoost, Transformer | 수익률 예측 (가장 실전적) |
| **비지도** | k-means, autoencoder | 클러스터링, 이상탐지 |
| **강화학습** | PPO, SAC, TD3 | 매매 정책, 호가 결정 |
| **생성형** | GAN, VAE, Diffusion | 합성 데이터 생성 |
| **LLM 기반** | GPT-4, FinGPT | 뉴스 분석, 에이전트 |

---

## 개인이 시작할 영역 ⭐

> **알파 팩터 ML (일~주)** 이 1순위.
> 인프라 부담 적고, 데이터 공개되어 있고, 통계적 검증 표준이 잘 정립됨.

→ [[02_Algorithms/03-alpha-factor-ml|상세]]

#algorithms #moc
