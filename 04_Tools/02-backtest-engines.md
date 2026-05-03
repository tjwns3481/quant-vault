---
tags: [tools, backtest]
created: 2026-05-02
category: tool
status: published
---

# 백테스트 엔진

---

## vectorbt ⭐ (요즘 표준)

```bash
pip install vectorbt
```

### 장점
- **빠름** (numpy 벡터화, backtrader 100배 빠름)
- 수만 개 파라미터 조합 그리드 서치
- HTML 인터랙티브 차트
- pandas 통합

### 단점
- 학습 곡선 (벡터 사고 필요)
- 이벤트 기반 시뮬레이션 약함

### 예시
```python
import vectorbt as vbt
import pandas as pd

price = pd.read_csv('data.csv', index_col=0, parse_dates=True)['close']

# 이동평균선 매매
ma_fast = vbt.MA.run(price, 5)
ma_slow = vbt.MA.run(price, 20)
entries = ma_fast.ma_crossed_above(ma_slow)
exits = ma_fast.ma_crossed_below(ma_slow)

pf = vbt.Portfolio.from_signals(
    price, entries, exits,
    init_cash=10_000_000,
    fees=0.0015,    # 0.15%
    freq='D'
)

print(pf.stats())
pf.plot().show()
```

---

## backtrader

```bash
pip install backtrader
```

### 장점
- 기능 풍부 (실시간 거래, 라이브 트레이딩 지원)
- 이벤트 기반 (현실적)
- 한국에서 자료 많음

### 단점
- vectorbt보다 느림
- Pythonic하지 않은 API

### 예시
```python
import backtrader as bt

class MaCross(bt.Strategy):
    def __init__(self):
        self.ma_fast = bt.indicators.SMA(self.data.close, period=5)
        self.ma_slow = bt.indicators.SMA(self.data.close, period=20)
    
    def next(self):
        if not self.position:
            if self.ma_fast > self.ma_slow:
                self.buy()
        elif self.ma_fast < self.ma_slow:
            self.close()

cerebro = bt.Cerebro()
cerebro.addstrategy(MaCross)
cerebro.adddata(...)
cerebro.run()
```

---

## zipline-reloaded

- Quantopian의 유산 (Quantopian 폐쇄됨)
- AlgoTrader 입문에 좋음
- 최근 업데이트 적음

---

## 어떤 걸 쓸까?

| 용도 | 추천 |
|---|---|
| 빠른 그리드 서치 | **vectorbt** |
| 단일 전략 정밀 시뮬 | backtrader |
| 라이브 트레이딩 연동 | backtrader |
| 강화학습 환경 | [[04_Tools/04-finrl\|FinRL Env]] |
| 알파 팩터 ML 통합 | [[04_Tools/03-qlib\|Qlib]] |

---

## 백테스트 표준 출력

각 전략마다 다음 메트릭 출력:

```yaml
Total Return:        +320%
CAGR:                +25%
Sharpe Ratio:        1.8
Sortino Ratio:       2.4
Calmar Ratio:        1.5
Max Drawdown:        -18%
Win Rate:            54%
Avg Win / Avg Loss:  1.7

# 추가 (반드시!)
PBO:                 0.22  ← [[03_Methodology/03-backtest-overfitting]]
DSR:                 0.91  ← [[03_Methodology/04-deflated-sharpe-ratio]]
```

---

## 관련

- [[03_Methodology/00-methodology-map|통계 방법론]]

#backtest #vectorbt #backtrader
