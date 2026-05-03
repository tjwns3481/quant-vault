---
tags: [trading-bot, oms, fsm]
created: 2026-05-02
category: bot-engineering
status: published
---

# OMS — Order Management System

> 봇의 심장. 주문 생성 → 제출 → 체결 → 청산까지 모든 상태 추적.

---

## OMS 책임

> "어떤 주문을 보냈고, 어떤 게 체결됐고, 어떤 게 미체결인가?"
> 이걸 **항상 정확히** 알아야 함.

📄 [Databento — OMS](https://databento.com/microstructure/oms)
📄 [QuantInsti — Automated Trading OMS](https://blog.quantinsti.com/automated-trading-order-management-system/)

### 핵심 기능
1. 주문 생성 + 검증
2. 거래소 제출
3. 상태 추적 (FSM)
4. 부분 체결 처리
5. 취소 / 정정
6. 거부 / 만료 처리
7. **권위 있는 진실의 원천** (Single Source of Truth)

---

## Order State Machine (FSM)

```
        ┌────────────┐
        │  CREATED   │  ← 봇이 결정
        └─────┬──────┘
              │ submit()
              ↓
        ┌────────────┐
        │ SUBMITTED  │  ← 거래소에 보냄
        └─────┬──────┘
              ├─→ REJECTED (거래소 거부)
              ├─→ ACCEPTED
              │       │
              │       ↓
              │   ┌─────────┐
              │   │ WORKING │  ← 호가창에 있음
              │   └────┬────┘
              │        ├─→ PARTIALLY_FILLED ──┐
              │        │                       │
              │        ├─→ FILLED  (완전 체결) │
              │        ├─→ CANCELED            │
              │        └─→ EXPIRED             │
              │                                 │
              │   PARTIALLY_FILLED ─────────────┘
              │        ├─→ FILLED
              │        ├─→ CANCELED
              │        └─→ EXPIRED
```

### Python 구현
```python
from enum import Enum
from dataclasses import dataclass, field
from datetime import datetime

class OrderStatus(Enum):
    CREATED = "created"
    SUBMITTED = "submitted"
    ACCEPTED = "accepted"
    WORKING = "working"
    PARTIALLY_FILLED = "partially_filled"
    FILLED = "filled"
    CANCELED = "canceled"
    REJECTED = "rejected"
    EXPIRED = "expired"
    
    @property
    def is_terminal(self):
        return self in {
            OrderStatus.FILLED, OrderStatus.CANCELED,
            OrderStatus.REJECTED, OrderStatus.EXPIRED
        }

@dataclass
class Order:
    client_order_id: str           # 봇이 생성하는 ID (idempotency)
    exchange_order_id: str = None  # 거래소가 부여
    ticker: str = ""
    side: str = ""                  # "buy" / "sell"
    qty: int = 0
    price: float = 0
    order_type: str = "limit"
    status: OrderStatus = OrderStatus.CREATED
    filled_qty: int = 0
    avg_fill_price: float = 0
    created_at: datetime = field(default_factory=datetime.now)
    submitted_at: datetime = None
    updated_at: datetime = None
    
    @property
    def remaining_qty(self):
        return self.qty - self.filled_qty
    
    def transition(self, new_status: OrderStatus):
        # 유효한 전이만 허용
        valid_transitions = {
            OrderStatus.CREATED: {OrderStatus.SUBMITTED},
            OrderStatus.SUBMITTED: {OrderStatus.ACCEPTED, OrderStatus.REJECTED},
            OrderStatus.ACCEPTED: {OrderStatus.WORKING},
            OrderStatus.WORKING: {
                OrderStatus.PARTIALLY_FILLED,
                OrderStatus.FILLED,
                OrderStatus.CANCELED,
                OrderStatus.EXPIRED
            },
            OrderStatus.PARTIALLY_FILLED: {
                OrderStatus.FILLED,
                OrderStatus.CANCELED,
                OrderStatus.EXPIRED
            },
        }
        
        if new_status not in valid_transitions.get(self.status, set()):
            raise InvalidStateTransition(
                f"{self.status} -> {new_status}"
            )
        
        self.status = new_status
        self.updated_at = datetime.now()
```

---

## OMS 핵심 인터페이스

```python
class OrderManagementSystem:
    def __init__(self, exchange_client, db, event_bus):
        self.exchange = exchange_client
        self.db = db
        self.event_bus = event_bus
        self.active_orders: dict[str, Order] = {}
    
    async def create_order(self, signal: Signal) -> Order:
        """봇이 주문 생성"""
        order = Order(
            client_order_id=self._generate_client_id(),
            ticker=signal.ticker,
            side=signal.side,
            qty=signal.qty,
            price=signal.price,
        )
        await self.db.insert_order(order)
        return order
    
    async def submit(self, order: Order):
        """거래소 제출 (idempotent)"""
        try:
            response = await self.exchange.place_order(
                client_order_id=order.client_order_id,  # idempotency key
                ticker=order.ticker,
                side=order.side,
                qty=order.qty,
                price=order.price,
            )
            order.exchange_order_id = response.order_id
            order.transition(OrderStatus.SUBMITTED)
            self.active_orders[order.client_order_id] = order
            await self.db.update_order(order)
        
        except DuplicateOrderError:
            # 이미 제출된 것 — idempotent 보장
            pass
    
    async def on_exchange_update(self, update):
        """거래소 → OMS 상태 업데이트"""
        order = self.active_orders.get(update.client_order_id)
        if not order:
            return
        
        order.filled_qty = update.filled_qty
        order.avg_fill_price = update.avg_price
        order.transition(update.new_status)
        
        await self.db.update_order(order)
        await self.event_bus.publish(FillEvent(order))
        
        if order.status.is_terminal:
            del self.active_orders[order.client_order_id]
    
    async def cancel(self, client_order_id: str):
        """취소 (idempotent)"""
        order = self.active_orders.get(client_order_id)
        if not order or order.status.is_terminal:
            return  # 이미 종료
        
        await self.exchange.cancel_order(order.exchange_order_id)
        # 거래소 응답으로 CANCELED 상태 업데이트됨
```

---

## Idempotency (중복 방지)

> 같은 주문이 두 번 보내지면 안 됨.

### Client Order ID 패턴
```python
import uuid

def generate_client_order_id(strategy_id: str) -> str:
    """봇이 생성. 거래소 재시도 시에도 동일 ID로."""
    return f"{strategy_id}_{uuid.uuid4().hex[:12]}"

# 거래소 API에 client_order_id 포함
# 같은 ID로 다시 보내면 거래소가 거부 (또는 같은 주문 반환)
```

### DB 레벨 보장
```sql
CREATE TABLE orders (
    client_order_id VARCHAR(64) PRIMARY KEY,  -- UNIQUE 제약
    exchange_order_id VARCHAR(64) UNIQUE,
    ...
);
```

→ 동일 client_id 두 번 INSERT = 에러 → 중복 방지

📄 [DZone — Idempotency in Event-Driven Systems](https://dzone.com/articles/idempotency-and-reliability-in-event-driven-systems)

---

## Position Reconciliation (정합성 확인)

> 봇이 생각하는 포지션 vs 거래소 실제 포지션 ← **반드시 주기적 확인**

```python
async def reconcile_positions(self):
    """5분마다 거래소와 동기화"""
    bot_positions = self.portfolio.get_positions()
    exchange_positions = await self.exchange.fetch_positions()
    
    discrepancies = []
    for ticker, bot_qty in bot_positions.items():
        exch_qty = exchange_positions.get(ticker, 0)
        if bot_qty != exch_qty:
            discrepancies.append({
                'ticker': ticker,
                'bot': bot_qty,
                'exchange': exch_qty,
                'diff': bot_qty - exch_qty,
            })
    
    if discrepancies:
        alert_critical(f"Position mismatch: {discrepancies}")
        # 1) 봇 정지 또는
        # 2) 거래소 데이터로 봇 동기화
```

---

## OMS의 5대 원칙

1. **Single Source of Truth**: OMS만이 주문 상태의 권위
2. **Idempotency**: 모든 작업은 멱등
3. **State Machine**: 유효한 상태 전이만
4. **Event Sourcing**: 모든 변경은 DB에 기록
5. **Reconciliation**: 정기적 거래소 동기화

---

## 출처

📄 [Horizon Trading — What is OMS](https://www.horizontrading.io/what-is-an-order-management-system-oms/)
📄 [Limina — Trade OMS](https://www.limina.com/solutions/trade-order-management-system)
📄 [Springer — Building an OMS Case Study](https://link.springer.com/chapter/10.1007/978-1-4302-1010-8_7)

---

## 관련

- [[10_Trading_Bot/03-execution-engine|체결 엔진]]
- [[10_Trading_Bot/05-database-schema|DB 스키마]]
- [[10_Trading_Bot/06-error-handling-resilience|에러 처리]]

#oms #fsm #idempotency
