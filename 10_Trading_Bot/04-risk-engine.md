---
tags: [trading-bot, risk, kill-switch]
created: 2026-05-02
category: bot-engineering
status: published
---

# Risk Engine

> 봇의 마지막 방어선. **무조건 분리된 모듈**이어야 한다.

---

## 왜 분리해야 하는가

```
❌ 잘못된 구조 (전략 안에 위험 로직):
class Strategy:
    def on_signal(self, signal):
        if account.balance > X:
            # ... 위험 체크
            submit_order(...)
```
- 전략 버그가 위험 체크 우회 가능
- 여러 전략 일관 관리 X
- Kill Switch 없음

```
✅ 올바른 구조 (Risk Engine 분리):
[Strategy] → SignalEvent → [Risk Engine] → OrderEvent → [OMS]
                              ↓ reject
                              raises RiskViolation
```

---

## 4-Layer Risk Check

### Layer 1: Order-Level (각 주문)
```python
def check_order_level(order):
    # 1. 주문 사이즈
    if order.qty * order.price > MAX_SINGLE_ORDER:
        raise RiskViolation("Order too large")
    
    # 2. 가격 sanity
    last_price = market_data.last_price(order.ticker)
    if abs(order.price - last_price) / last_price > 0.10:
        raise RiskViolation("Price 10% away from market")
    
    # 3. 호가단위 정확
    if not is_valid_tick_size(order.price, order.ticker):
        raise RiskViolation("Invalid tick size")
```

### Layer 2: Position-Level (포지션 한도)
```python
def check_position_level(order):
    current = portfolio.get_position(order.ticker)
    new_position = current + order.signed_qty
    
    # 1. 한 종목 한도
    position_value = abs(new_position * order.price)
    if position_value > capital * MAX_POSITION_PCT:
        raise RiskViolation("Position concentration")
    
    # 2. 동시 보유 종목 수
    if len(portfolio.open_positions) >= MAX_POSITIONS:
        if order.ticker not in portfolio.open_positions:
            raise RiskViolation("Too many open positions")
```

### Layer 3: Portfolio-Level (전체 포트폴리오)
```python
def check_portfolio_level():
    # 1. 일일 손실 한도
    today_pnl = portfolio.realized_pnl_today + portfolio.unrealized_pnl
    if today_pnl < -capital * MAX_DAILY_LOSS:
        kill_switch_activate("Daily loss limit")
    
    # 2. 변동성 한도
    if portfolio.realized_vol_60d > MAX_VOLATILITY:
        raise RiskViolation("Portfolio too volatile")
    
    # 3. MDD 한도
    if portfolio.current_drawdown < -MAX_DRAWDOWN:
        kill_switch_activate("MDD breach")
```

### Layer 4: System-Level (시스템 건강성)
```python
def check_system_level():
    # 1. API 연결
    if not exchange.is_connected():
        kill_switch_activate("Exchange disconnected")
    
    # 2. 데이터 신선도
    if market_data.last_update_age() > 60:  # 60초 이상 오래됨
        pause_trading("Stale data")
    
    # 3. 에러율
    if oms.error_rate_last_hour() > 0.10:  # 10% 이상 에러
        pause_trading("High error rate")
```

---

## Risk Engine 구현

```python
class RiskEngine:
    def __init__(self, config, portfolio, market_data, oms):
        self.config = config
        self.portfolio = portfolio
        self.market_data = market_data
        self.oms = oms
        self.is_paused = False
        self.is_killed = False
    
    def validate(self, order: Order) -> Order | None:
        """주문 검증. 통과 시 order 반환, 실패 시 None"""
        if self.is_killed:
            log.error("System killed, rejecting order")
            return None
        
        if self.is_paused:
            log.warn("System paused, rejecting order")
            return None
        
        try:
            self._check_order_level(order)
            self._check_position_level(order)
            self._check_portfolio_level()
            self._check_system_level()
            return order
        
        except RiskViolation as e:
            alert(f"Risk reject: {e}", level='warn')
            return None
    
    def kill_switch_activate(self, reason: str):
        """비상 정지 — 즉시 모든 활동 중단"""
        self.is_killed = True
        alert_critical(f"KILL SWITCH: {reason}")
        
        # 1. 신규 주문 거부 (위에서 처리됨)
        # 2. 미체결 주문 취소
        asyncio.create_task(self._cancel_all_orders())
        # 3. (선택) 모든 포지션 시장가 청산
        if self.config.kill_close_positions:
            asyncio.create_task(self._flatten_all_positions())
```

---

## Kill Switch (비상 정지)

```python
async def _cancel_all_orders(self):
    """모든 미체결 주문 취소"""
    open_orders = self.oms.get_open_orders()
    for order in open_orders:
        try:
            await self.oms.cancel(order.client_order_id)
        except Exception as e:
            log.error(f"Cancel failed: {e}")

async def _flatten_all_positions(self):
    """모든 포지션 시장가 청산"""
    positions = self.portfolio.get_positions()
    for ticker, qty in positions.items():
        if qty == 0:
            continue
        flatten_order = Order(
            client_order_id=f"FLATTEN_{ticker}_{uuid4().hex[:8]}",
            ticker=ticker,
            side='sell' if qty > 0 else 'buy',
            qty=abs(qty),
            order_type='market',
        )
        await self.oms.submit(flatten_order)
```

### Kill Switch 트리거
- 일일 손실 한도 초과
- API 연결 30초+ 단절
- 거래소 단절
- 봇 자체 에러율 폭증
- 수동 명령 (Telegram `/kill`)

---

## Pre-Trade vs Post-Trade Risk

### Pre-Trade (주문 전)
- ✅ 신속함 (μs 수준)
- 위 Layer 1~2 대부분
- 매 주문마다 실행

### Post-Trade (체결 후)
- 더 정밀한 체크 (여유 있음)
- 일일/주간 리스크 측정
- 회계 및 보고

---

## Risk Limits 설정 (한국 1인 봇)

```yaml
order_level:
  max_single_order: 5,000,000      # 500만원
  max_price_deviation: 0.05        # 시장 ±5%

position_level:
  max_position_pct: 0.10           # 자본 10%
  max_open_positions: 10
  max_pos_concentration: 0.30      # 한 종목 30%

portfolio_level:
  max_daily_loss_pct: 0.02         # -2% 도달 시 정지
  max_drawdown_pct: 0.20           # -20% 도달 시 kill
  max_orders_per_day: 50
  max_orders_per_minute: 5

system_level:
  max_api_error_rate: 0.05
  max_data_staleness_sec: 60
  required_uptime_pct: 0.95
```

---

## Dead Man Switch

> 봇이 죽으면 자동으로 모든 포지션 청산

```python
class DeadManSwitch:
    """1분마다 ping. 5분 ping 없으면 자동 청산"""
    def __init__(self):
        self.last_ping = datetime.now()
    
    async def heartbeat_loop(self):
        while True:
            self.last_ping = datetime.now()
            await asyncio.sleep(60)
    
    async def watchdog_loop(self):
        while True:
            if (datetime.now() - self.last_ping).seconds > 300:
                # 봇이 5분간 ping 안 보냄 → 죽었다고 판단
                await self.flatten_all_via_external_api()
                send_critical_alert("Bot died, flattened positions")
            await asyncio.sleep(30)
```

→ 봇 프로세스가 죽어도 외부 watchdog이 청산

---

## 출처

📄 [PMC — Systemic Failures in Algo Trading](https://pmc.ncbi.nlm.nih.gov/articles/PMC8978471/)
📄 [Algorithmic Trading and Flash Crash](https://www.sciencedirect.com/science/article/pii/S2214845013000082)

---

## 관련

- [[09_Advanced_Topics/02-risk-management|Risk Management 이론]]
- [[10_Trading_Bot/06-error-handling-resilience|에러 처리]]
- [[10_Trading_Bot/09-failure-modes|Failure Modes]]

#risk #kill-switch #safety
