---
tags: [advanced-ml, drl]
created: 2026-05-02
category: advanced-ml
status: published
---

# Deep RL for Trading

> 학술 인기. 실전 검증 약함.

📄 Liu et al. (2021) — [FinRL](https://arxiv.org/abs/2111.09395)

---

## 표준 알고리즘

### 1. PPO (Proximal Policy Optimization)
- 가장 안정적
- 입문 표준

### 2. A2C/A3C
- 빠름
- Actor-Critic

### 3. SAC (Soft Actor-Critic)
- 연속 행동
- 탐험 강함

### 4. TD3 (Twin Delayed DDPG)
- DDPG 개선
- 안정적

---

## 환경 정의

```python
import gym
import numpy as np

class TradingEnv(gym.Env):
    def __init__(self, prices, initial_cash=1e6):
        self.prices = prices
        self.initial_cash = initial_cash
        self.action_space = gym.spaces.Discrete(3)  # 0=hold, 1=buy, 2=sell
        self.observation_space = gym.spaces.Box(
            low=-np.inf, high=np.inf, shape=(10,)
        )
    
    def reset(self):
        self.t = 0
        self.cash = self.initial_cash
        self.shares = 0
        return self._get_state()
    
    def step(self, action):
        price = self.prices[self.t]
        
        if action == 1 and self.cash > 0:  # buy
            self.shares += self.cash / price
            self.cash = 0
        elif action == 2 and self.shares > 0:  # sell
            self.cash += self.shares * price
            self.shares = 0
        
        self.t += 1
        done = self.t >= len(self.prices) - 1
        
        # Reward: portfolio change
        portfolio = self.cash + self.shares * price
        reward = (portfolio - self.initial_cash) / self.initial_cash
        
        return self._get_state(), reward, done, {}
    
    def _get_state(self):
        # 최근 10일 수익률
        return self.prices[max(0, self.t-10):self.t+1].pct_change().fillna(0)[-10:]
```

---

## FinRL 사용 (실전)

```python
from finrl.agents.stablebaselines3.models import DRLAgent
from finrl.meta.env_stock_trading.env_stocktrading import StockTradingEnv

env = StockTradingEnv(df=data, **env_kwargs)
agent = DRLAgent(env=env)

model_ppo = agent.get_model("ppo")
trained_ppo = agent.train_model(
    model=model_ppo, total_timesteps=100_000
)

# 거래 실행
df_account_value, df_actions = DRLAgent.DRL_prediction(
    model=trained_ppo, environment=test_env
)
```

---

## 위험

```yaml
1. Distribution shift:
   학습 분포 ≠ 실거래 분포
   레짐 변화 시 박살
   
2. Overfitting:
   백테스트 화려, 실전 X
   
3. Sample inefficiency:
   많은 데이터 필요
   금융 데이터는 한정

→ 1인 봇은 학습용으로만 권장
```

---

#drl
