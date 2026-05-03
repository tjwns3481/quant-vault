---
tags: [trading-bot, observability, monitoring, logging]
created: 2026-05-02
category: bot-engineering
status: published
---

# Observability (관측 가능성)

> 봇이 잘 돌아가는지 어떻게 아는가?
> 답: **데이터로 본다**.

---

## 3대 기둥

```
[Logs]      — 무슨 일이 있었나? (이벤트 시퀀스)
[Metrics]   — 시스템 상태가 어떤가? (수치)
[Traces]    — 한 요청이 어디로 갔나? (분산 추적)
```

1인 봇은 **Logs + Metrics만으로 충분** (Traces는 마이크로서비스 시).

---

## 1. Logs

### Structured Logging (JSON)
```python
import structlog

log = structlog.get_logger()

log.info("order_submitted",
    client_order_id=order.client_order_id,
    ticker=order.ticker,
    side=order.side,
    qty=order.qty,
    price=order.price,
    strategy=order.strategy_id
)

# 출력:
# {"event": "order_submitted", "client_order_id": "abc", 
#  "ticker": "005930", "side": "buy", ...,
#  "timestamp": "2026-05-02T09:30:15Z", "level": "info"}
```

### 로그 카테고리
```python
TRADING_LOG  = "trading"     # 주문, 체결, 신호
SYSTEM_LOG   = "system"      # 시작, 종료, 헬스
ERROR_LOG    = "error"       # 에러, 예외
AUDIT_LOG    = "audit"       # 감사 (위험 거부, kill 등)
```

### 저장
```yaml
실시간 (1주): SQLite or PostgreSQL
중기 (1년):    S3 + Athena
장기:          압축 후 cold storage
```

### 검색 가능 형태
```bash
# CLI로 빠른 분석
zcat logs/2026-05-02.json.gz | jq 'select(.event=="order_submitted")'
```

---

## 2. Metrics

### 핵심 메트릭 (반드시 측정)

#### Performance
```python
metrics = {
    'pnl_today':              today_realized_pnl + unrealized_pnl,
    'pnl_today_pct':          today_pnl / starting_capital,
    'sharpe_30d':             sharpe(returns_30d),
    'mdd_30d':                max_drawdown(equity_30d),
    'win_rate_today':         wins_today / trades_today,
}
```

#### Operational
```python
metrics = {
    'orders_per_minute':      orders_count_60s,
    'fill_rate':              fills_count / orders_count,
    'avg_latency_ms':         mean(api_latency_60s),
    'p99_latency_ms':         p99(api_latency_60s),
    'error_rate':             errors_60s / total_60s,
    'data_staleness_sec':     now - last_market_data_ts,
}
```

#### System
```python
metrics = {
    'memory_mb':              process.memory_info().rss / 1e6,
    'cpu_pct':                process.cpu_percent(),
    'queue_size':             event_queue.qsize(),
    'open_orders':            len(oms.active_orders),
    'open_positions':         len(portfolio.positions),
    'circuit_breaker_state':  breaker.state.value,
}
```

#### Business
```python
metrics = {
    'realized_vs_backtest':   today_pnl / expected_today_pnl_from_bt,
    'slippage_avg':           mean_slippage_today,
    'reject_rate':            rejected_orders / total_orders,
}
```

### 도구 — Prometheus + Grafana (오버킬 가능, 단순화)

#### 단순 (1인 봇)
```python
import json
from datetime import datetime

# 1분마다 metrics.json 갱신
async def metrics_loop():
    while True:
        m = collect_metrics()
        with open('metrics.json', 'w') as f:
            json.dump({'ts': datetime.now().isoformat(), **m}, f)
        await asyncio.sleep(60)
```

#### 표준 (Prometheus)
```python
from prometheus_client import Counter, Gauge, Histogram

orders_total = Counter('trading_orders_total', 'Total orders', ['ticker', 'side'])
pnl_gauge = Gauge('trading_pnl_total', 'Current P&L')
latency_histogram = Histogram('api_latency_seconds', 'API latency')

# 사용
orders_total.labels(ticker='005930', side='buy').inc()
pnl_gauge.set(today_pnl)
with latency_histogram.time():
    await api.call()
```

---

## 3. Alerting

### 알림 레벨

| 레벨 | 채널 | 예시 |
|---|---|---|
| **CRITICAL** | SMS + Telegram + Email | Kill Switch, 봇 다운, 큰 손실 |
| **WARN** | Telegram | Circuit Breaker open, 일일 손실 -1% |
| **INFO** | 일일 요약 메일 | 정상 매매, 일일 PnL |

### Telegram Bot
```python
import requests

def send_telegram(text, level='info'):
    icons = {'info': '📊', 'warn': '⚠️', 'critical': '🚨'}
    msg = f"{icons[level]} {text}"
    
    requests.post(
        f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage",
        json={'chat_id': CHAT_ID, 'text': msg}
    )
```

### 알림 규칙
```yaml
critical:
  - daily_pnl_pct < -0.02
  - circuit_breaker_state == 'open' for > 5min
  - data_staleness_sec > 60
  - bot_down (heartbeat absent)
  - position_mismatch_detected

warn:
  - error_rate > 0.05
  - reject_rate > 0.10
  - p99_latency_ms > 1000
  - queue_size > 1000
  - slippage > 2x backtest

info:
  - daily_summary at 16:00
  - first_trade_of_day
```

### 알림 피로 방지
- 같은 알림 5분 내 중복 X (deduplication)
- INFO 알림은 일별 통합
- 알림 부재(silence) 알림 (모니터링 자체가 죽으면 알 수 없음)

---

## 4. Dashboard (Streamlit 단순)

```python
import streamlit as st
import pandas as pd
import plotly.graph_objects as go

st.set_page_config(page_title="Trading Bot Dashboard", layout="wide")

# 핵심 지표 (상단)
col1, col2, col3, col4 = st.columns(4)
col1.metric("Today P&L", f"{today_pnl:,.0f}원", f"{today_pnl_pct:.2%}")
col2.metric("Open Positions", n_positions)
col3.metric("MDD (30d)", f"{mdd:.2%}")
col4.metric("System", "🟢 OK" if healthy else "🔴 DOWN")

# Equity 차트
st.line_chart(equity_curve_df)

# 최근 거래
st.subheader("Recent Trades")
recent = pd.read_sql("SELECT * FROM fills ORDER BY filled_at DESC LIMIT 50", db)
st.dataframe(recent)

# 미체결 주문
st.subheader("Open Orders")
open_orders = oms.get_open_orders()
st.dataframe(pd.DataFrame(open_orders))
```

→ `streamlit run dashboard.py`

---

## 5. 일일 리포트 (자동 생성)

```python
async def daily_report():
    """장 마감 후 자동 생성"""
    today = datetime.today().date()
    
    summary = {
        'date': today,
        'starting_capital': portfolio.starting_capital,
        'ending_capital': portfolio.ending_capital,
        'pnl': today_pnl,
        'pnl_pct': today_pnl_pct,
        'trades': n_trades_today,
        'win_rate': wins_today / trades_today if trades_today else 0,
        'fees': total_fees_today,
        'slippage_avg': avg_slippage_today,
        
        # 백테스트 대비
        'expected_pnl': backtest_expected_today,
        'pnl_vs_expected': today_pnl - backtest_expected_today,
    }
    
    # PDF 생성
    generate_pdf_report(summary, save_to=f"reports/{today}.pdf")
    
    # Telegram 요약
    send_telegram(format_summary(summary), 'info')
```

---

## 6. 롱 텀 분석 (월별/분기별)

```sql
-- 월별 PnL
SELECT 
    DATE_TRUNC('month', date) as month,
    SUM(realized_pnl) as monthly_pnl,
    SUM(fees) as monthly_fees,
    AVG(drawdown_pct) as avg_dd
FROM daily_pnl
GROUP BY 1
ORDER BY 1;

-- 전략별 비교
SELECT 
    strategy_id,
    COUNT(*) as n_trades,
    AVG(pnl) as avg_pnl,
    STDDEV(pnl) as vol,
    AVG(pnl) / STDDEV(pnl) * SQRT(252) as sharpe
FROM trades
WHERE date >= '2026-01-01'
GROUP BY strategy_id;
```

---

## 출처

🌐 [Pre-live Checks (Gunbot)](https://www.gunbot.com/topics/implementing-paper-trading-for-trading-bot-strategy-testing/)
🌐 [Trading Bot Observability — MOSS](https://moss.sh/news/i-spent-30-days-testing-10-trading-bots-honest-results/)

---

## 관련

- [[10_Trading_Bot/04-risk-engine|Risk Engine]]
- [[10_Trading_Bot/06-error-handling-resilience|에러 처리]]

#observability #monitoring #logging
