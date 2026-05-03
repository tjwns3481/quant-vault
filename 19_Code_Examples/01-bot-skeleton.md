---
tags: [code, skeleton]
created: 2026-05-02
category: code
status: published
---

# 봇 전체 골격 (Event-Driven)

```python
# src/main.py
import asyncio
import logging
from src.event_bus import EventBus
from src.market_data import MarketDataSource
from src.strategy import StrategyManager
from src.risk import RiskEngine
from src.oms import OrderManagementSystem
from src.portfolio import Portfolio
from src.config import Config

logger = logging.getLogger(__name__)

class TradingBot:
    def __init__(self, config: Config):
        self.config = config
        self.event_bus = EventBus()
        self.market_data = MarketDataSource(config)
        self.portfolio = Portfolio(initial_capital=config.capital)
        self.risk = RiskEngine(config.risk_limits, self.portfolio)
        self.oms = OrderManagementSystem(config.exchange, self.event_bus)
        self.strategies = StrategyManager(config.strategies)
        self.shutdown_event = asyncio.Event()
    
    async def run(self):
        # 시그널 핸들러
        for sig in ('SIGTERM', 'SIGINT'):
            asyncio.get_event_loop().add_signal_handler(
                getattr(signal, sig),
                self.shutdown_event.set
            )
        
        # 동시 실행
        await asyncio.gather(
            self.market_data_loop(),
            self.event_processor(),
            self.health_check_loop(),
            self.shutdown_handler(),
        )
    
    async def market_data_loop(self):
        async for tick in self.market_data.stream():
            await self.event_bus.publish(MarketEvent(tick))
    
    async def event_processor(self):
        async for event in self.event_bus.subscribe():
            try:
                await self.dispatch(event)
            except Exception as e:
                logger.exception(f"Event handling failed: {e}")
    
    async def dispatch(self, event):
        if isinstance(event, MarketEvent):
            for strategy in self.strategies.active():
                signal = strategy.on_market(event, self.portfolio)
                if signal:
                    await self.event_bus.publish(SignalEvent(signal))
        
        elif isinstance(event, SignalEvent):
            order = self.risk.validate(event.signal)
            if order:
                await self.event_bus.publish(OrderEvent(order))
        
        elif isinstance(event, OrderEvent):
            await self.oms.submit(event.order)
        
        elif isinstance(event, FillEvent):
            self.portfolio.update(event.fill)
            self.strategies.on_fill(event.fill)
    
    async def shutdown_handler(self):
        await self.shutdown_event.wait()
        logger.info("Graceful shutdown started")
        await self.oms.cancel_all_open()
        await self.portfolio.save_state()


# 실행
if __name__ == "__main__":
    config = Config.from_env()
    logging.basicConfig(level=config.log_level)
    
    bot = TradingBot(config)
    asyncio.run(bot.run())
```

---

## 디렉토리 구조

```
quant-bot/
├── src/
│   ├── main.py                # 엔트리포인트
│   ├── config.py              # 설정 로딩
│   ├── event_bus.py           # 이벤트 큐
│   ├── market_data.py         # 데이터 소스 (live/historical)
│   ├── portfolio.py           # 포트폴리오 상태
│   ├── risk.py                # Risk Engine
│   ├── oms.py                 # OMS
│   ├── strategy/
│   │   ├── base.py
│   │   ├── pead.py
│   │   ├── pairs.py
│   │   └── dart.py
│   ├── exchange/
│   │   ├── kis.py             # KIS API wrapper
│   │   └── mock.py            # Mock for testing
│   └── utils/
│       ├── logging.py
│       └── telegram.py
├── tests/
│   ├── unit/
│   ├── integration/
│   └── determinism/
├── private_rules/             # ⚠️ git ignored
├── data/                       # 데이터 (Parquet)
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── .env.example
```

---

#skeleton #event-driven
