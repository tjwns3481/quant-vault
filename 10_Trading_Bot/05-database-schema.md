---
tags: [trading-bot, database, schema]
created: 2026-05-02
category: bot-engineering
status: published
---

# DB 스키마 설계

> 봇의 영속 상태. **이게 곧 진실의 원천 (Source of Truth)**.

---

## DB 선택

### 1인 봇 권장

| 용도 | 선택 |
|---|---|
| OLTP (주문/거래) | **PostgreSQL** ⭐ |
| 시계열 시세 | TimescaleDB (PostgreSQL extension) |
| 캐시/큐 | Redis |
| 메트릭 | InfluxDB or Prometheus |

### 선택 기준
- **소규모 (자본 < 1억)**: SQLite로 시작 OK
- **중규모**: PostgreSQL + Redis
- **대규모**: TimescaleDB + Kafka + ClickHouse

📄 [Selecting a Database for Algo Trading](https://medium.com/prooftrading/selecting-a-database-for-an-algorithmic-trading-system-2d25f9648d02)

---

## 핵심 테이블 8개

### 1. `orders` (주문)
```sql
CREATE TABLE orders (
    client_order_id VARCHAR(64) PRIMARY KEY,
    exchange_order_id VARCHAR(64) UNIQUE,
    
    strategy_id VARCHAR(32) NOT NULL,
    ticker VARCHAR(16) NOT NULL,
    side VARCHAR(8) NOT NULL,         -- 'buy' / 'sell'
    qty INTEGER NOT NULL,
    price DECIMAL(15,2),
    order_type VARCHAR(16) NOT NULL,  -- 'limit' / 'market'
    
    status VARCHAR(24) NOT NULL,      -- FSM state
    filled_qty INTEGER DEFAULT 0,
    avg_fill_price DECIMAL(15,2),
    
    created_at TIMESTAMPTZ DEFAULT NOW(),
    submitted_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    closed_at TIMESTAMPTZ,
    
    metadata JSONB                     -- 전략 별 추가 데이터
);

CREATE INDEX idx_orders_status ON orders(status) WHERE status NOT IN ('filled','canceled','rejected');
CREATE INDEX idx_orders_ticker_date ON orders(ticker, created_at);
CREATE INDEX idx_orders_strategy ON orders(strategy_id, created_at);
```

### 2. `fills` (체결, immutable)
```sql
CREATE TABLE fills (
    fill_id VARCHAR(64) PRIMARY KEY,    -- 거래소 부여 ID
    client_order_id VARCHAR(64) NOT NULL REFERENCES orders,
    exchange_order_id VARCHAR(64),
    
    ticker VARCHAR(16) NOT NULL,
    side VARCHAR(8) NOT NULL,
    qty INTEGER NOT NULL,
    price DECIMAL(15,2) NOT NULL,
    
    fee DECIMAL(15,4),
    tax DECIMAL(15,4),                  -- 한국 거래세
    
    filled_at TIMESTAMPTZ NOT NULL,
    received_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_fills_order ON fills(client_order_id);
CREATE INDEX idx_fills_ticker_date ON fills(ticker, filled_at);
```

> ⚠️ Fills은 **append-only**. UPDATE/DELETE 절대 금지.

### 3. `positions` (현재 포지션)
```sql
CREATE TABLE positions (
    ticker VARCHAR(16) PRIMARY KEY,
    qty INTEGER NOT NULL,                -- + 매수, - 매도
    avg_entry_price DECIMAL(15,2),
    realized_pnl DECIMAL(15,2) DEFAULT 0,
    unrealized_pnl DECIMAL(15,2) DEFAULT 0,
    
    last_updated TIMESTAMPTZ DEFAULT NOW()
);
```

### 4. `events` (이벤트 소싱)
```sql
CREATE TABLE events (
    id BIGSERIAL PRIMARY KEY,
    event_type VARCHAR(32) NOT NULL,    -- 'MarketEvent', 'SignalEvent', ...
    aggregate_id VARCHAR(64),            -- 관련 ticker, order_id 등
    payload JSONB NOT NULL,
    
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 시계열 인덱스
CREATE INDEX idx_events_time ON events(created_at);
CREATE INDEX idx_events_type ON events(event_type, created_at);
```

> Event Sourcing: 모든 상태 변화를 이벤트로 기록. 필요 시 재생.

### 5. `daily_pnl` (일별 PnL)
```sql
CREATE TABLE daily_pnl (
    date DATE PRIMARY KEY,
    starting_capital DECIMAL(15,2),
    ending_capital DECIMAL(15,2),
    
    realized_pnl DECIMAL(15,2),
    unrealized_pnl DECIMAL(15,2),
    fees DECIMAL(15,2),
    taxes DECIMAL(15,2),
    
    n_trades INTEGER,
    n_wins INTEGER,
    
    high_water_mark DECIMAL(15,2),
    drawdown_pct DECIMAL(5,4)
);
```

### 6. `signals` (전략이 생성한 신호)
```sql
CREATE TABLE signals (
    id BIGSERIAL PRIMARY KEY,
    strategy_id VARCHAR(32) NOT NULL,
    ticker VARCHAR(16) NOT NULL,
    side VARCHAR(8) NOT NULL,
    
    confidence DECIMAL(5,4),            -- meta-label 확률
    target_price DECIMAL(15,2),
    stop_loss DECIMAL(15,2),
    
    triggered_rules TEXT[],             -- ['B01', 'B05']
    metadata JSONB,
    
    generated_at TIMESTAMPTZ DEFAULT NOW(),
    acted_on BOOLEAN DEFAULT FALSE,
    rejected_reason TEXT
);
```

### 7. `market_data` (시세, TimescaleDB hypertable)
```sql
CREATE TABLE market_data (
    ticker VARCHAR(16) NOT NULL,
    ts TIMESTAMPTZ NOT NULL,
    open DECIMAL(15,2),
    high DECIMAL(15,2),
    low DECIMAL(15,2),
    close DECIMAL(15,2),
    volume BIGINT,
    PRIMARY KEY (ticker, ts)
);

SELECT create_hypertable('market_data', 'ts');  -- TimescaleDB
CREATE INDEX idx_md_ticker_ts ON market_data(ticker, ts DESC);
```

### 8. `audit_log` (감사 로그)
```sql
CREATE TABLE audit_log (
    id BIGSERIAL PRIMARY KEY,
    actor VARCHAR(32),                  -- 'risk_engine', 'oms', 'kill_switch'
    action VARCHAR(64),                 -- 'order_submit', 'kill_activated'
    entity_type VARCHAR(32),
    entity_id VARCHAR(64),
    details JSONB,
    
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Event Sourcing 패턴

```python
# 모든 상태 변화 = 이벤트 추가
async def submit_order(order):
    await db.events.insert({
        'event_type': 'OrderSubmitted',
        'aggregate_id': order.client_order_id,
        'payload': order.to_dict(),
    })
    # ... 거래소 제출

# 상태 재구성: 이벤트 재생
def rebuild_position(ticker):
    events = db.events.filter(
        event_type='Fill',
        ticker=ticker
    ).order_by('created_at')
    
    qty = 0
    for event in events:
        qty += event.signed_qty
    return qty
```

장점:
- 디버깅 (특정 시점 상태 재구성)
- 감사 (왜 이 주문이 갔나)
- 백테스트 일관성

📄 [Event-Driven Backtesting + DB](https://www.marketcalls.in/openengine/openengine-building-your-first-event-driven-backtesting-engine-a-step-by-step-research-note.html)

---

## 트랜잭션 패턴

> 주문 + 이벤트는 같은 트랜잭션에

```python
async def submit_with_event(order):
    async with db.transaction():
        # 1. 주문 INSERT
        await db.orders.insert(order)
        
        # 2. 이벤트 INSERT (같은 tx)
        await db.events.insert({
            'event_type': 'OrderCreated',
            'aggregate_id': order.client_order_id,
            'payload': order.to_dict(),
        })
        
        # 3. 거래소 제출 (tx 외부 — 외부 시스템 호출)
    
    # 트랜잭션 커밋 후 거래소 제출
    response = await exchange.place(order)
```

---

## 백업 / 복제

```yaml
일일 백업:    pg_dump → S3 (매일 18:00, 장 마감 후)
시간별 WAL:   PostgreSQL WAL → S3
복제:         프라이머리 → 핫스탠바이 (옵션)
보관 기간:    fills/audit_log 영구, market_data 5년
```

---

## 데이터 무결성 체크

```sql
-- 매일 자정 검증
-- 1. positions가 fills의 합과 일치하는가
SELECT 
    p.ticker,
    p.qty as position_qty,
    SUM(CASE WHEN f.side = 'buy' THEN f.qty ELSE -f.qty END) as fill_sum,
    p.qty - SUM(CASE WHEN f.side = 'buy' THEN f.qty ELSE -f.qty END) as diff
FROM positions p
LEFT JOIN fills f ON p.ticker = f.ticker
GROUP BY p.ticker, p.qty
HAVING p.qty != COALESCE(SUM(...), 0);
```

---

## 출처

📄 [Selecting Database for Algo Trading](https://medium.com/prooftrading/selecting-a-database-for-an-algorithmic-trading-system-2d25f9648d02)
📄 [Event-Driven Backtest Engine](https://timkimutai.medium.com/how-i-built-an-event-driven-backtesting-engine-in-python-25179a80cde0)

---

## 관련

- [[10_Trading_Bot/02-order-management-system|OMS]]
- [[10_Trading_Bot/07-observability|Observability]]

#database #schema #event-sourcing
