---
tags: [tools, finrl, rl]
created: 2026-05-02
category: tool
status: published
---

# AI4Finance FinRL

> 강화학습 기반 자동매매 표준 프레임워크.

📄 Liu et al. (2021) — [arXiv 2111.09395](https://arxiv.org/abs/2111.09395)
💻 [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL)

---

## 3-Layer 아키텍처

```
┌─────────────────────────────────────┐
│ [Application Layer]                 │
│ 학습·거래 데모, 백테스트              │
├─────────────────────────────────────┤
│ [DRL Agent Layer]                   │
│ PPO, A2C, DDPG, SAC, TD3, ...       │
├─────────────────────────────────────┤
│ [Environment Layer]                 │
│ OpenAI Gym 호환 시장 시뮬레이터       │
│ (단일 종목 / 포트폴리오 / 일중)      │
└─────────────────────────────────────┘
```

---

## 빠른 시작

```bash
pip install finrl
```

```python
from finrl.config import (
    INDICATORS, TRAIN_START_DATE, TRAIN_END_DATE,
    TEST_START_DATE, TEST_END_DATE
)
from finrl.meta.preprocessor.yahoodownloader import YahooDownloader
from finrl.meta.env_stock_trading.env_stocktrading import StockTradingEnv
from finrl.agents.stablebaselines3.models import DRLAgent

# 데이터
df = YahooDownloader(
    start_date='2009-01-01',
    end_date='2026-05-01',
    ticker_list=['AAPL', 'MSFT', 'GOOG']
).fetch_data()

# 환경
env_kwargs = {
    "hmax": 100,
    "initial_amount": 1_000_000,
    "transaction_cost_pct": 0.001,
    ...
}
env = StockTradingEnv(df=df, **env_kwargs)

# PPO 에이전트
agent = DRLAgent(env=env)
model_ppo = agent.get_model("ppo")
trained_ppo = agent.train_model(
    model=model_ppo,
    tb_log_name="ppo",
    total_timesteps=100_000
)

# 거래 실행
df_account_value, df_actions = DRLAgent.DRL_prediction(
    model=trained_ppo,
    environment=test_env
)
```

---

## 하위 프로젝트

- **FinRL-Meta**: 1000+ 시장 환경
- **FinRL-Tutorial**: 입문 노트북
- **FinGPT**: LLM 기반 금융 분석

---

## 한국 적용

기본 어댑터 없음. 직접 작성:

```python
# pykrx → DataFrame (FinRL 형식)
from pykrx import stock
import pandas as pd

def get_korean_data(tickers, start, end):
    dfs = []
    for ticker in tickers:
        df = stock.get_market_ohlcv(start, end, ticker)
        df['tic'] = ticker
        df['date'] = df.index
        dfs.append(df.reset_index(drop=True))
    return pd.concat(dfs).rename(columns={
        '시가': 'open', '고가': 'high', '저가': 'low',
        '종가': 'close', '거래량': 'volume'
    })
```

---

## 솔직한 평가

### 장점
- 입문 친화적
- 다양한 알고리즘 한 번에 비교 가능
- 활발한 커뮤니티

### 단점
- **실전 성능 검증 약함** (논문에선 좋아 보이는데)
- Hyperparameter 매우 민감
- Distribution shift에 취약

→ **학습용 추천. 실전 매매는 [[02_Algorithms/03-alpha-factor-ml|알파 팩터 ML]] 후에**

---

## 관련

- [[02_Algorithms/04-reinforcement-learning|RL 트레이더]]
- [[04_Tools/03-qlib|Qlib]]

#finrl #rl
