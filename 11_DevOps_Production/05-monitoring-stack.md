---
tags: [devops, monitoring, prometheus, grafana]
created: 2026-05-02
category: devops
status: published
---

# 모니터링 스택 (Prometheus + Grafana + Loki)

> 봇이 돌아가는지, 잘 돌아가는지, 돈을 벌고 있는지 — 전부 숫자로.

---

## 표준 스택

```
[Trading Bot]
   ├─ Prometheus client → /metrics 엔드포인트
   ├─ Loki client       → 구조화 로그
   └─ OpenTelemetry     → 분산 추적

[Prometheus]   ← scrape every 15s
   └─ 시계열 메트릭 저장

[Loki]
   └─ 로그 집계

[Grafana]      ← 시각화
   └─ Prometheus + Loki 데이터 통합

[Alertmanager] ← Prometheus 룰 기반 알림
   └─ Telegram / PagerDuty / Slack
```

---

## Prometheus Metrics 정의

```python
from prometheus_client import Counter, Gauge, Histogram, start_http_server

# === Counter (단조증가) ===
orders_submitted = Counter(
    'trading_orders_submitted_total',
    'Total orders submitted',
    ['ticker', 'side', 'strategy']
)
fills_received = Counter(
    'trading_fills_received_total',
    'Total fills received',
    ['ticker', 'side']
)
errors_total = Counter(
    'trading_errors_total',
    'Errors by type',
    ['error_type', 'component']
)

# === Gauge (현재 상태) ===
portfolio_value = Gauge(
    'trading_portfolio_value_krw',
    'Current portfolio value in KRW'
)
open_positions = Gauge(
    'trading_open_positions_count',
    'Number of open positions'
)
daily_pnl = Gauge(
    'trading_daily_pnl_krw',
    'Today P&L in KRW'
)
event_queue_size = Gauge(
    'trading_event_queue_size',
    'Pending events in queue'
)
data_staleness_seconds = Gauge(
    'trading_data_staleness_seconds',
    'Seconds since last market data'
)

# === Histogram (분포) ===
order_latency = Histogram(
    'trading_order_latency_seconds',
    'Order submission latency',
    buckets=[0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0]
)
api_request_duration = Histogram(
    'exchange_api_duration_seconds',
    'Exchange API call duration',
    ['endpoint']
)

# 사용
with order_latency.time():
    response = await exchange.submit(order)
orders_submitted.labels(
    ticker=order.ticker, side=order.side, strategy=order.strategy_id
).inc()

# /metrics 엔드포인트 노출
start_http_server(8080)
```

---

## Prometheus Config

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'trading-bot'
    static_configs:
      - targets: ['trading-bot:8080']
    metrics_path: /metrics

  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

rule_files:
  - alerts.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: [alertmanager:9093]
```

---

## Alert Rules

```yaml
# alerts.yml
groups:
- name: trading-critical
  rules:
  - alert: BotDown
    expr: up{job="trading-bot"} == 0
    for: 30s
    annotations:
      summary: "Trading bot is down"
      severity: critical

  - alert: DailyLossLimit
    expr: trading_daily_pnl_krw < -2000000   # -200만원
    for: 1m
    annotations:
      summary: "Daily loss limit approaching"
      severity: critical

  - alert: DataStale
    expr: trading_data_staleness_seconds > 60
    for: 30s
    annotations:
      summary: "Market data stale {{ $value }}s"
      severity: warning

  - alert: HighErrorRate
    expr: rate(trading_errors_total[5m]) > 0.1
    for: 2m
    annotations:
      summary: "Error rate {{ $value }}/s"
      severity: warning

  - alert: OrderLatencyHigh
    expr: histogram_quantile(0.99, rate(trading_order_latency_seconds_bucket[5m])) > 2.0
    for: 5m
    annotations:
      summary: "P99 order latency {{ $value }}s"
      severity: warning

  - alert: QueueGrowing
    expr: trading_event_queue_size > 1000
    for: 1m
    annotations:
      summary: "Event queue size {{ $value }}"
      severity: warning
```

---

## Grafana Dashboard (필수 패널)

### Panel 1: 봇 헬스 (상단)
- ✅/❌ 봇 가동 상태
- 가동률 (24h, 7d)
- Uptime since deploy

### Panel 2: 매매 성과
- Today P&L (그래프 + 큰 숫자)
- This week P&L
- Equity curve (지난 30일)
- MDD 표시

### Panel 3: 운영 지표
- Orders/minute
- Fill rate (%)
- Reject rate (%)
- API latency (p50, p99)

### Panel 4: 시스템
- CPU / Memory
- Event queue size
- DB connection pool
- Network I/O

### Panel 5: 알림
- Active alerts
- Recent errors (Loki)
- Latest fills (DB)

---

## Alertmanager → Telegram

```yaml
# alertmanager.yml
route:
  receiver: 'telegram-default'
  routes:
    - match: { severity: critical }
      receiver: 'telegram-critical'
      group_wait: 10s
      repeat_interval: 5m

receivers:
  - name: 'telegram-default'
    webhook_configs:
      - url: http://telegram-bot:8080/alert
  - name: 'telegram-critical'
    webhook_configs:
      - url: http://telegram-bot:8080/alert/critical
```

```python
# telegram-bot.py (간단 webhook)
from fastapi import FastAPI, Request
import requests

app = FastAPI()
TG_TOKEN = os.environ['TELEGRAM_BOT_TOKEN']
CHAT_ID = os.environ['TELEGRAM_CHAT_ID']

@app.post('/alert/{level}')
async def alert(level: str, request: Request):
    body = await request.json()
    icons = {'critical': '🚨', 'warn': '⚠️'}
    
    for alert in body.get('alerts', []):
        msg = f"{icons.get(level, '📊')} {alert['annotations']['summary']}"
        requests.post(
            f"https://api.telegram.org/bot{TG_TOKEN}/sendMessage",
            json={'chat_id': CHAT_ID, 'text': msg}
        )
    return {'ok': True}
```

---

## 비용 최적화 (1인 봇)

```yaml
Prometheus retention: 30d  (그 이상은 cold storage)
Loki retention:       7d   (debug 후 정리)
Grafana DB:           SQLite (단일 사용자)

EC2 t3.small에 모두 호스팅 시:
  Prometheus: 200MB RAM
  Grafana:    150MB RAM
  Loki:       100MB RAM
  Bot:        500MB RAM
  ─────────────────────
  Total:      950MB → t3.small (2GB)에 여유
```

---

#monitoring #prometheus #grafana #observability
