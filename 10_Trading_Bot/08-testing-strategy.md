---
tags: [trading-bot, testing, paper-trading]
created: 2026-05-02
category: bot-engineering
status: published
---

# Testing 전략

> 봇은 **돈이 걸린 코드**. 테스트가 부족하면 실거래 손실이 곧 학습 비용.

---

## 5-Layer 테스트 피라미드

```
        ▲ Live (자본 1~100%)
        ▲ Paper Trading (모의)
        ▲ Integration Tests (외부 API mock)
        ▲ Component Tests (모듈 통합)
        ▼ Unit Tests (함수 단위)        ← 빠르고 많이
```

---

## 1. Unit Tests (가장 많이, 빠르게)

### 테스트 대상
- 시그널 함수 (입력 → 시그널)
- 룰 평가 (조건문)
- 포지션 사이징 계산
- FSM 전이 검증

```python
# pytest 예시
def test_ma_breakout_signal():
    df = pd.DataFrame({
        'close': [100, 101, 102, 103, 104, 110, 115],
        'volume': [1000, 1000, 1000, 1000, 1000, 3000, 2500],
    })
    signals = ma_breakout_signal(df, ma_period=5, vol_mult=1.5)
    
    assert signals.iloc[5] == True   # 거래량 3배 + MA 돌파
    assert signals.iloc[6] == False  # 거래량 2.5배지만 이미 돌파됨

def test_fsm_invalid_transition():
    order = Order(status=OrderStatus.FILLED)
    with pytest.raises(InvalidStateTransition):
        order.transition(OrderStatus.WORKING)

def test_position_size_kelly():
    size = fractional_kelly_size(
        capital=10_000_000,
        win_rate=0.55,
        payoff_ratio=1.5,
        kelly_fraction=0.25,
        entry_price=80_000,
    )
    expected = 10_000_000 * (0.55 - 0.45/1.5) * 0.25 / 80_000
    assert abs(size - expected) < 1
```

### 커버리지 목표
- 핵심 로직 (시그널, 위험, FSM): **95%+**
- 그 외: 70%+

---

## 2. Component Tests (모듈 통합)

> 여러 모듈이 함께 작동하는지

```python
async def test_signal_to_order_flow():
    """전략 → 위험엔진 → OMS 흐름"""
    # Arrange
    bot = TestBot()
    bot.market_data.add_tick(MOCK_TICK)
    
    # Act: 시그널 발생 → 주문 흐름
    signal = bot.strategy.on_market(MOCK_TICK)
    order = bot.risk.validate(signal)
    response = await bot.oms.submit(order)
    
    # Assert
    assert response.status == 'submitted'
    assert bot.db.get_order(order.client_order_id) is not None

async def test_kill_switch_cancels_all():
    bot = TestBot()
    await bot.oms.submit(MOCK_ORDER_1)
    await bot.oms.submit(MOCK_ORDER_2)
    assert len(bot.oms.active_orders) == 2
    
    # Kill switch
    bot.risk.kill_switch_activate("test")
    await asyncio.sleep(0.1)  # cancel propagation
    
    assert len(bot.oms.active_orders) == 0
```

---

## 3. Integration Tests (외부 API mock)

> 거래소 API를 mock으로 시뮬

```python
class MockExchange:
    """거래소 시뮬레이터"""
    def __init__(self):
        self.orders = {}
    
    async def place_order(self, **kwargs):
        order_id = f"MOCK_{uuid4()}"
        self.orders[order_id] = kwargs
        # 즉시 체결 시뮬
        return {'order_id': order_id, 'status': 'filled', 'fill_price': kwargs['price']}
    
    async def cancel_order(self, order_id):
        if order_id in self.orders:
            del self.orders[order_id]
            return {'status': 'canceled'}
        raise OrderNotFound

async def test_full_trading_flow():
    exchange = MockExchange()
    bot = TradingBot(exchange=exchange)
    
    # 1. 시그널 → 주문 → 체결 → portfolio 업데이트
    await bot.process_signal(MOCK_SIGNAL)
    
    assert bot.portfolio.get_position('005930') == 100
    assert len(exchange.orders) == 1
```

---

## 4. Paper Trading (실시간 모의)

> 실제 시장 데이터, 가짜 자본

### KIS 모의투자
```python
config = {
    'mode': 'paper',
    'kis_endpoint': 'https://openapivts.koreainvestment.com:29443',  # 모의투자 URL
    'capital': 100_000_000,  # 가상 1억
}

bot = TradingBot(config)
await bot.run()  # 실제 시장 데이터로 6개월 운영
```

### 측정 항목
```python
# 매일 비교
slippage_actual_vs_backtest_assumption  # 슬리피지 가정 정확도
fill_rate                               # 주문 체결 비율
api_error_rate
order_rejection_rate
sharpe_actual_vs_backtest
```

### 통과 기준 (3개월)
- 슬리피지가 백테스트 가정의 ±50%
- API 에러율 < 5%
- 거부율 < 5%
- Sharpe가 백테스트의 50%+ 유지

→ [[08_Backtesting_Deep/09-paper-to-live-validation|상세]]

---

## 5. Stress Tests (스트레스 테스트)

> 극단 시나리오 시뮬

### 시나리오 1: Flash Crash
```python
async def test_flash_crash():
    bot = TestBot()
    # 1분 동안 -10% 폭락
    crash_data = generate_flash_crash_data()
    for tick in crash_data:
        await bot.process_tick(tick)
    
    # 봇이 살아남았는가?
    assert bot.is_alive()
    # 손절 룰이 작동했는가?
    assert any(o.status == FILLED and o.side == 'sell' 
               for o in bot.oms.history)
```

### 시나리오 2: 거래소 단절
```python
async def test_exchange_disconnect():
    bot = TestBot()
    bot.exchange.simulate_disconnect(duration_seconds=300)
    
    # 5분 단절 동안:
    # 1. 봇이 패닉하지 않음
    # 2. 신규 주문 거부
    # 3. 재연결 시 reconcile 수행
    
    assert bot.is_alive()
    assert len(bot.alerts.critical) > 0  # 알림 보냄
```

### 시나리오 3: 부분체결 + 거래소 응답 지연
```python
async def test_partial_fill_slow_exchange():
    bot = TestBot()
    bot.exchange.simulate_latency(median=5000, p99=30000)  # 5s, 30s
    bot.exchange.simulate_partial_fills(probability=0.8)
    
    # 100건 주문
    for _ in range(100):
        await bot.submit_test_order()
    
    # 모든 주문이 정확히 추적되었는가
    assert bot.oms.fill_consistency_check() == True
```

---

## 6. Pre-live Smoke Test

> 라이브 직전 체크리스트

```python
async def smoke_test():
    """모든 주문 타입을 1회씩 실행"""
    test_orders = [
        ('limit', 'buy', 1, 'far_below_market'),    # 미체결 시도
        ('limit', 'buy', 1, 'at_market'),            # 즉시 체결
        ('market', 'sell', 1, None),                 # 시장가
        ('cancel_test', None, None, None),           # 취소 테스트
    ]
    
    results = []
    for order_type, side, qty, price_strategy in test_orders:
        result = await execute_test(order_type, side, qty, price_strategy)
        results.append(result)
    
    # 모든 케이스 성공해야 라이브 진입
    assert all(r.status == 'pass' for r in results)
```

---

## 7. Backtest Determinism

> 같은 데이터로 같은 결과가 나오는가

```python
def test_backtest_deterministic():
    result_1 = run_backtest(seed=42)
    result_2 = run_backtest(seed=42)
    
    # 정확히 같아야 함
    assert result_1.trades == result_2.trades
    assert result_1.pnl == result_2.pnl
```

---

## 8. CI/CD Pipeline

```yaml
# .github/workflows/test.yml
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
      
      - name: Install
        run: pip install -e .[dev]
      
      - name: Lint
        run: ruff check . && black --check .
      
      - name: Type Check
        run: mypy src/
      
      - name: Unit Tests
        run: pytest tests/unit/ -v --cov
      
      - name: Integration Tests
        run: pytest tests/integration/ -v
      
      - name: Backtest Determinism
        run: pytest tests/determinism/ -v
```

---

## 출처

🌐 [Gunbot — Paper Trading Strategy Testing](https://www.gunbot.com/topics/implementing-paper-trading-for-trading-bot-strategy-testing/)
🌐 [Crypto Bot Paper Trading](https://quantitativepy.substack.com/p/building-a-crypto-trading-bot-from-2bb)
🌐 [Biz4Group — AI Paper Trading Bot](https://www.biz4group.com/blog/ai-paper-trading-bot-development)
🌐 [OctoBot — Risk-free Testing](https://www.octobot.cloud/en/investing/paper-trading-a-strategy)

---

## 관련

- [[08_Backtesting_Deep/09-paper-to-live-validation|페이퍼→실거래]]
- [[10_Trading_Bot/09-failure-modes|Failure Modes]]

#testing #paper-trading #ci-cd
