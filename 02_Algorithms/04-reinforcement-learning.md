---
tags: [algorithms, rl, drl]
created: 2026-05-02
category: algorithm
status: published
---

# D. 강화학습 트레이더

> **시간대**: 가변 (정책에 따라)
> **개인 진입**: △ 학습용은 OK, 실전은 위험
> **현실**: 백테스트에선 화려한데 실전에선 자주 실패

---

## RL의 매매 매핑

```
- State (상태):    OHLCV + 기술지표 + 포지션
- Action (행동):   매수 / 매도 / 홀드 (또는 연속 사이즈)
- Reward (보상):   수익률 - 거래비용 - 위험 페널티
- Policy (정책):   상태 → 행동 함수 (학습 대상)
```

---

## 알고리즘 적용 순서

| 알고리즘 | 특성 | 추천 순서 |
|---|---|---|
| **PPO** (Proximal Policy Optimization) | 안정적, 입문 표준 | 1순위 |
| **A2C** (Advantage Actor-Critic) | 빠름 | 2순위 |
| **DDPG** (Deep Deterministic PG) | 연속 행동 공간 | 3순위 |
| **SAC** (Soft Actor-Critic) | 탐험 강함 | 3순위 |
| **TD3** (Twin Delayed DDPG) | DDPG 개선 | 4순위 |

---

## 표준 프레임워크: [[04_Tools/04-finrl|FinRL]]

📄 Liu et al. (2021) — [arXiv 2111.09395](https://arxiv.org/abs/2111.09395)
💻 [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL)

3-layer 아키텍처:
```
[Application] 학습/거래 데모
[Agent]       PPO/SAC/TD3 등 DRL 에이전트
[Environment] OpenAI Gym 호환 시장 시뮬레이터
```

---

## RL의 4대 위험 (반드시 알 것)

### 1. 분포 변화 (Distribution Shift)
- 학습 데이터 분포와 실거래 분포가 다름
- 2020년 코로나 같은 레짐 체인지에 모델 박살

### 2. 보상 해킹 (Reward Hacking)
- "수익만 최대화" 보상 → 위험한 거대 포지션 학습
- 위험 조정 보상 (Sharpe-based) 필수

### 3. 오버피팅
- 백테스트 환경에 너무 fit → 실전 성능 추락
- → [[03_Methodology/03-backtest-overfitting|PBO]] 검증 필수

### 4. 훈련 불안정성
- Hyperparameter에 매우 민감
- 같은 코드, 같은 데이터, seed만 바꿔도 결과 천차만별

---

## 추천 학습 경로

1. **Gym 기본 (CartPole)**부터 시작
2. **Stable-Baselines3**로 PPO 익히기
3. **FinRL** 예제 (DJI 30 종목)로 진입
4. 한국 데이터 어댑터 작성 (pykrx → FinRL Env)
5. ⚠️ **실거래는 페이퍼 트레이딩 6개월 후 결정**

---

## 솔직한 권고

> RL은 학습용으로는 매우 매력적이지만, **개인 1인 퀀트의 첫 실전 매매에는 비추천**.
> [[02_Algorithms/03-alpha-factor-ml|알파 팩터 ML]] (LightGBM 기반)이 ROI가 훨씬 높다.

#rl #drl #finrl
