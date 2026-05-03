---
tags: [trading-bot, architecture, patterns]
created: 2026-05-02
category: bot-engineering
status: published
---

# 트레이딩봇 아키텍처 패턴

> 패턴 선택이 코드 양과 안정성의 70%를 결정.

---

## 1. Event-Driven (이벤트 기반) ⭐ 표준

> 모든 상태 변화를 이벤트로 표현. 큐에 넣고 순차 처리.

### 구조
```
[Market Data] → MarketEvent → 
[Strategy]    → SignalEvent → 
[Risk Check]  → OrderEvent  → 
[Execution]   → FillEvent   → 
[Portfolio]   → portfolio_updated
```

### 이벤트 타입 (5가지가 표준)
```python
class MarketEvent: pass        # 시세 도착
class SignalEvent: pass        # 매수/매도 신호 발생
class OrderEvent: pass         # 주문 생성
class FillEvent: pass          # 체결 통보
class PortfolioEvent: pass     # 포트폴리오 갱신
```

### 장점
- ✅ **백테스트와 라이브 코드 동일** — 데이터 소스만 교체
- ✅ 순차 처리로 race condition 없음
- ✅ 디버깅 쉬움 (이벤트 순서로 재현 가능)
- ✅ Event Sourcing으로 상태 재구성 가능

### 단점
- 단일 큐 → 처리량 한계 (1초 수만 이벤트면 충분, HFT 아님)
- 더 많은 코드

### 권장 라이브러리
- [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) — 학습 자료로 최고
- [AsyncAlgoTrading/aat](https://github.com/AsyncAlgoTrading/aat)
- 직접 구현 (asyncio.Queue로 충분)

📄 [QuantStart — Event-Driven Backtesting](https://www.quantstart.com/articles/Event-Driven-Backtesting-with-Python-Part-I/)
📄 [PyQuantNews — Event-Driven Architecture](https://www.pyquantnews.com/free-python-resources/event-driven-architecture-in-python-for-trading)

---

## 2. Pipeline (파이프라인)

> 함수형 단계 연쇄. 각 단계가 다음으로 데이터 전달.

### 구조
```
fetch_data() → compute_indicators() → check_rules() 
            → generate_signal() → check_risk() → submit_order()
```

### 장점
- ✅ 매우 단순
- ✅ 학습 곡선 낮음
- ✅ 단위 테스트 쉬움

### 단점
- 비동기 처리 어려움
- 부분 실패 처리 제한적
- 동시 다종목 처리 복잡

### 적용
- 일봉 기반 전략 (장 마감 후 1회 실행)
- 단순 1인 봇 (5종목 미만)

---

## 3. Reactive (반응형, RxPython)

> Stream 기반. Observable + Operators.

```python
from rx import operators as ops

market_stream.pipe(
    ops.map(parse_tick),
    ops.filter(lambda t: t.volume > threshold),
    ops.map(compute_signal),
    ops.flat_map(submit_order_async),
).subscribe(on_fill, on_error)
```

### 장점
- 함수형 우아함
- 백프레셔 처리

### 단점
- 학습 곡선 높음
- Python 생태계에서 비주류
- 디버깅 어려움

→ **권장 X** (1인 봇엔 오버킬)

---

## 4. Microservices (마이크로서비스)

> 컴포넌트별 독립 프로세스. 메시지 큐로 통신.

```
[market-data-service] → Kafka → 
[signal-service]      → Kafka → 
[risk-service]        → Kafka → 
[execution-service]   → Kafka → 
[portfolio-service]
```

### 장점
- ✅ 확장성 (대규모 자본/다전략)
- ✅ 컴포넌트별 독립 배포

### 단점
- ❌ 인프라 복잡도 폭증
- ❌ 디버깅 지옥
- ❌ 네트워크 지연

→ **1인 봇엔 비추천** (회사 규모일 때)

---

## 1인 봇 권장: Event-Driven Monolith

```python
# 단일 Python 프로세스 + asyncio
import asyncio
from collections import deque

class TradingBot:
    def __init__(self):
        self.event_queue = asyncio.Queue()
        self.strategies = []
        self.oms = OrderManagementSystem()
        self.risk = RiskEngine()
        self.portfolio = Portfolio()
    
    async def run(self):
        # 동시 실행: 데이터 수집 + 이벤트 처리
        await asyncio.gather(
            self.market_data_loop(),
            self.event_processor(),
            self.health_check_loop(),
        )
    
    async def market_data_loop(self):
        async with KISWebSocket() as ws:
            async for tick in ws:
                await self.event_queue.put(MarketEvent(tick))
    
    async def event_processor(self):
        while True:
            event = await self.event_queue.get()
            await self.dispatch(event)
    
    async def dispatch(self, event):
        if isinstance(event, MarketEvent):
            for strategy in self.strategies:
                signal = strategy.on_market(event)
                if signal:
                    await self.event_queue.put(SignalEvent(signal))
        
        elif isinstance(event, SignalEvent):
            order = self.risk.validate(event.signal)
            if order:
                await self.event_queue.put(OrderEvent(order))
        
        elif isinstance(event, OrderEvent):
            fill = await self.oms.submit(event.order)
            if fill:
                await self.event_queue.put(FillEvent(fill))
        
        elif isinstance(event, FillEvent):
            self.portfolio.update(event.fill)
```

### 왜 좋은가
1. **단일 프로세스** → 디버깅 쉬움
2. **asyncio.Queue** → 순차 처리, race condition 없음
3. **이벤트 타입 명확** → 백테스트와 라이브 동일 코드
4. **확장 가능** → 나중에 split 가능

---

## 백테스트와 라이브 통합

```python
class DataSource(ABC):
    @abstractmethod
    async def stream(self): ...

class HistoricalSource(DataSource):
    """백테스트용 — 과거 데이터 시간순 재생"""
    async def stream(self):
        for tick in self.historical_data:
            yield tick

class LiveSource(DataSource):
    """실거래용 — 실시간 호가"""
    async def stream(self):
        async with KISWebSocket() as ws:
            async for tick in ws:
                yield tick

# 봇은 추상화된 DataSource만 의존
class Bot:
    def __init__(self, source: DataSource): ...
```

→ **데이터 소스만 교체하면 백테스트/라이브 동일**

📄 [Medium — Consistent Indicator Data](https://medium.com/@mariamhov/from-backtesting-to-live-trading-how-consistent-indicator-data-improves-strategy-performance-7639949bb791)

---

## 출처

📄 [Stuart Reid — Algorithmic Trading System Architecture](https://www.turingfinance.com/algorithmic-trading-system-architecture-post/)
📄 [Brenndoerfer — Quant Trading System Architecture](https://mbrenndoerfer.com/writing/quant-trading-system-architecture-infrastructure)
📄 [Medium — HFT Algo Trading Bots Patterns](https://medium.com/@halljames9963/architectural-design-patterns-for-high-frequency-algo-trading-bots-c84f5083d704)
📄 [DEV — Building QuantFlow](https://dev.to/iwtxokhtd83/building-quantflow-an-event-driven-quantitative-trading-framework-in-python-3cg7)

---

## 관련

- [[10_Trading_Bot/02-order-management-system|OMS]]
- [[10_Trading_Bot/05-database-schema|DB 스키마]]

#architecture #event-driven #pipeline
