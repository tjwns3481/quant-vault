---
tags: [code, pead]
created: 2026-05-02
category: code
status: published
---

# PEAD 구현 (전체 코드)

```python
# src/strategy/pead.py
import pandas as pd
import numpy as np
from datetime import datetime, timedelta
from dataclasses import dataclass
import OpenDartReader

@dataclass
class PEADSignal:
    ticker: str
    side: str  # 'buy' / 'sell'
    sue: float
    entry_date: datetime
    holding_days: int = 63
    stop_loss_pct: float = 0.10
    confidence: float = 0.5

class PEADStrategy:
    def __init__(self, dart_api_key: str, top_pct: float = 0.10):
        self.dart = OpenDartReader(dart_api_key)
        self.top_pct = top_pct
        self.consensus_provider = ConsensusProvider()
    
    async def daily_run(self, today: datetime) -> list[PEADSignal]:
        """장 마감 후 신호 생성"""
        # 1. 오늘 분기보고서 발표 종목
        announcements = self._fetch_today_announcements(today)
        if announcements.empty:
            return []
        
        # 2. SUE 계산
        sue_data = []
        for _, ann in announcements.iterrows():
            sue = await self._compute_sue(ann.corp_code, today)
            if sue is not None and not np.isnan(sue):
                sue_data.append({
                    'ticker': ann.stock_code,
                    'sue': sue,
                    'corp_name': ann.corp_name,
                })
        
        if not sue_data:
            return []
        
        df = pd.DataFrame(sue_data)
        
        # 3. 상위 10분위 매수 + 하위 10분위 매도(또는 회피)
        upper_threshold = df.sue.quantile(1 - self.top_pct)
        lower_threshold = df.sue.quantile(self.top_pct)
        
        signals = []
        
        for _, row in df.iterrows():
            if row.sue > upper_threshold:
                signals.append(PEADSignal(
                    ticker=row.ticker,
                    side='buy',
                    sue=row.sue,
                    entry_date=today + timedelta(days=1),
                    confidence=min(row.sue / 3, 1.0),
                ))
            elif row.sue < lower_threshold:
                # 한국은 공매도 어려움, 회피 신호
                signals.append(PEADSignal(
                    ticker=row.ticker,
                    side='avoid',
                    sue=row.sue,
                    entry_date=today,
                    confidence=min(abs(row.sue) / 3, 1.0),
                ))
        
        return signals
    
    async def _compute_sue(self, corp_code: str, date: datetime) -> float | None:
        """SUE = (실제 EPS - 추정 평균) / 추정 표준편차"""
        actual_eps = await self._get_actual_eps(corp_code, date)
        if actual_eps is None:
            return None
        
        consensus = await self.consensus_provider.get_consensus(corp_code, date)
        if consensus is None or consensus['count'] < 3:
            return None
        
        return (actual_eps - consensus['mean']) / consensus['std']
    
    async def manage_positions(self, positions, today):
        """기존 포지션 관리"""
        actions = []
        for pos in positions:
            # 1. 보유 기간 만료
            if (today - pos.entry_date).days >= pos.holding_days:
                actions.append({'ticker': pos.ticker, 'action': 'close', 'reason': 'time'})
                continue
            
            # 2. 손절
            current = await self._get_price(pos.ticker)
            loss_pct = (current / pos.entry_price - 1)
            if pos.side == 'buy' and loss_pct < -pos.stop_loss_pct:
                actions.append({'ticker': pos.ticker, 'action': 'close', 'reason': 'stop_loss'})
            
            # 3. Trailing stop (10% 이익 후)
            if pos.side == 'buy' and pos.high_since_entry >= pos.entry_price * 1.10:
                trailing = pos.high_since_entry * 0.93
                if current < trailing:
                    actions.append({'ticker': pos.ticker, 'action': 'close', 'reason': 'trailing'})
        
        return actions
```

---

## 사용

```python
strategy = PEADStrategy(dart_api_key=os.environ['DART_KEY'])

# 매일 17:00 실행
signals = await strategy.daily_run(today=datetime.today())

for signal in signals:
    if signal.side == 'buy':
        position_size = capital * 0.05 * signal.confidence
        order = create_order(signal.ticker, 'buy', position_size)
        await oms.submit(order)
```

---

## 백테스트 (vectorbt)

```python
import vectorbt as vbt

def backtest_pead(prices, signals, holding_days=63):
    entries = pd.DataFrame(False, index=prices.index, columns=prices.columns)
    exits = pd.DataFrame(False, index=prices.index, columns=prices.columns)
    
    for sig in signals:
        if sig.side == 'buy':
            entry_date = sig.entry_date
            exit_date = entry_date + timedelta(days=holding_days)
            entries.loc[entry_date, sig.ticker] = True
            exits.loc[exit_date, sig.ticker] = True
    
    pf = vbt.Portfolio.from_signals(
        prices, entries, exits,
        init_cash=100_000_000,
        fees=0.0015,
        slippage=0.001,
        freq='D',
    )
    return pf
```

---

#code #pead
