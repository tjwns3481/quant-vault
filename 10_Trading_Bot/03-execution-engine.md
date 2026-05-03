---
tags: [trading-bot, execution, fill]
created: 2026-05-02
category: bot-engineering
status: published
---

# 체결 엔진 (Execution Engine)

> 주문이 거래소에 가서 체결되어 돌아오는 모든 흐름을 담당.

---

## 책임

```
[OrderEvent] → [Risk Check] → [Exchange API] 
            ↓
            [부분/완전 체결 모니터]
            ↓
            [FillEvent 발행] → Portfolio 업데이트
```

---

## 1. Order Submission Flow

```python
async def execute_order(order: Order):
    # 1. Pre-trade Risk Check
    if not risk_engine.validate(order):
        raise OrderRejectedByRisk(order)
    
    # 2. Idempotency 체크 (DB)
    if await db.order_exists(order.client_order_id):
        return  # 이미 제출됨
    
    # 3. 거래소 제출 (재시도 + 백오프)
    response = await submit_with_retry(order)
    
    # 4. 상태 추적 시작
    asyncio.create_task(monitor_order(order))
    
    return response
```

---

## 2. Partial Fill 처리

> 큰 주문은 부분 체결로 여러 번 들어옴.

### 거래소 → 봇 (체결 통보)
```json
{
  "client_order_id": "strat1_abc123",
  "exchange_order_id": "EX-998877",
  "event_type": "fill",
  "filled_qty": 50,        // 이번에 체결된 수량
  "cumulative_qty": 50,    // 누적 체결 수량
  "leaves_qty": 50,        // 남은 수량 (총 100)
  "fill_price": 82500,
  "timestamp": "2026-05-02T09:30:15.234Z"
}
```

### 봇 처리
```python
async def on_fill(fill_event):
    order = oms.get(fill_event.client_order_id)
    
    # 1. 누적 수량 업데이트
    order.filled_qty = fill_event.cumulative_qty
    order.avg_fill_price = compute_vwap(order.fills + [fill_event])
    
    # 2. 상태 결정
    if fill_event.leaves_qty == 0:
        order.transition(FILLED)
    else:
        order.transition(PARTIALLY_FILLED)
    
    # 3. Portfolio 업데이트 (이번 체결분만)
    portfolio.add_trade(
        ticker=order.ticker,
        side=order.side,
        qty=fill_event.filled_qty,  # 누적 X, 이번분만
        price=fill_event.fill_price,
    )
    
    # 4. DB 기록 (Event Sourcing)
    await db.insert_fill(fill_event)
```

### 함정
- ❌ `cumulative_qty`로 portfolio 업데이트 → 중복 카운트
- ❌ 같은 fill 두 번 처리 (네트워크 이슈) → idempotent 처리 필요

```python
# Idempotent fill 처리
async def on_fill(fill_event):
    # 같은 fill_id가 이미 처리됐으면 무시
    if await db.fill_exists(fill_event.fill_id):
        return
    
    # ... 정상 처리
```

---

## 3. 시장가 vs 지정가

### 시장가 (Market Order)
```python
order.order_type = "market"
order.price = None  # 거래소가 결정
```

- 즉시 체결 보장
- ❌ 슬리피지 큼 (특히 소형주)

### 지정가 (Limit Order)
```python
order.order_type = "limit"
order.price = 82500
```

- 슬리피지 통제
- ❌ 미체결 위험

### IOC / FOK (변형)
- **IOC** (Immediate-Or-Cancel): 즉시 체결 가능한 만큼 체결, 나머지 취소
- **FOK** (Fill-Or-Kill): 전량 체결 안 되면 모두 취소

→ 한국 KIS API는 IOC/FOK 일부 지원

---

## 4. Order Routing (어디로 보낼까)

```python
class OrderRouter:
    def route(self, order: Order) -> str:
        """어느 거래소/엔진으로 보낼지 결정"""
        if order.qty > LARGE_ORDER_THRESHOLD:
            return "vwap_algorithm"  # 분할 집행
        elif order.urgency == "high":
            return "market_order"    # 즉시
        else:
            return "limit_order"     # 지정가
```

→ [[09_Advanced_Topics/06-order-execution-algorithms|VWAP/TWAP/IS]]

---

## 5. Fill Reconciliation

> 거래소 fill report와 봇의 portfolio 일치 확인

```python
async def reconcile_fills(date):
    bot_fills = await db.get_fills(date)
    exchange_fills = await exchange.fetch_executions(date)
    
    bot_set = {(f.client_order_id, f.fill_id) for f in bot_fills}
    exch_set = {(f.client_order_id, f.fill_id) for f in exchange_fills}
    
    missing = exch_set - bot_set
    extra = bot_set - exch_set
    
    if missing or extra:
        alert_critical(f"Fill mismatch — missing: {missing}, extra: {extra}")
```

---

## 6. 한국 거래소 API 특이성 (KIS 기준)

### REST API
- 주문: POST `/uapi/domestic-stock/v1/trading/order-cash`
- 정정: PUT
- 취소: PUT (정정과 같은 엔드포인트, 다른 파라미터)
- 응답 시간: 100~500ms 평균

### WebSocket (실시간)
- 체결 통보: `H0STCNI0` (실시간 체결)
- 호가: `H0STASP0`
- 미체결: 별도 polling 필요

### 주의
- 일일 주문 한도 (계좌별)
- 재해 발생 시 거래소 단절 → 자동 회복 어려움
- 시간외 단일가 별도 처리

---

## 7. Backtesting 시뮬레이션 일관성

```python
class ExecutionEngine(ABC):
    @abstractmethod
    async def submit(self, order): ...

class LiveExecutionEngine(ExecutionEngine):
    async def submit(self, order):
        return await self.exchange.place_order(order)

class SimulatedExecutionEngine(ExecutionEngine):
    """백테스트용 — 슬리피지/지연 시뮬"""
    async def submit(self, order):
        # 1. 슬리피지 모델
        slippage = self.compute_slippage(order)
        fill_price = order.price + slippage
        
        # 2. 부분체결 시뮬 (선택)
        if random.random() < 0.1:
            fill_qty = order.qty * 0.5
        else:
            fill_qty = order.qty
        
        # 3. 같은 FillEvent 반환
        return FillEvent(
            client_order_id=order.client_order_id,
            filled_qty=fill_qty,
            fill_price=fill_price,
        )
```

→ **봇 본체는 ExecutionEngine 타입만 의존 → 백테스트/라이브 코드 동일**

---

## 출처

📄 [Medium — Backtesting to Live Consistency](https://medium.com/@mariamhov/from-backtesting-to-live-trading-how-consistent-indicator-data-improves-strategy-performance-7639949bb791)
📄 [Marketcalls — OpenEngine](https://www.marketcalls.in/openengine/openengine-building-your-first-event-driven-backtesting-engine-a-step-by-step-research-note.html)
📄 [Quantra — Backtesting/Live Consistency](https://quantra.quantinsti.com/community/t/the-problem-of-logical-consistency-between-backtesting-and-live-trading/25335)

---

## 관련

- [[10_Trading_Bot/02-order-management-system|OMS]]
- [[10_Trading_Bot/06-error-handling-resilience|에러 처리]]
- [[09_Advanced_Topics/06-order-execution-algorithms|VWAP/TWAP]]

#execution #fill #idempotency
