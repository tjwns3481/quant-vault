---
tags: [advanced, architecture, live-trading]
created: 2026-05-02
category: advanced
status: published
---

# 1인 자동매매 시스템 아키텍처

> 검증된 전략을 실거래로 옮기는 인프라 설계.

---

## 6-Layer 시스템 구조

```
┌──────────────────────────────────────────────┐
│ L6. 모니터링 — 텔레그램 알림, 대시보드          │
├──────────────────────────────────────────────┤
│ L5. 실행 엔진 — 주문 라우팅, 체결 확인          │
├──────────────────────────────────────────────┤
│ L4. 신호 생성 — 매수/매도 시그널 계산          │
├──────────────────────────────────────────────┤
│ L3. 데이터 파이프라인 — 시세/공시 실시간 수집   │
├──────────────────────────────────────────────┤
│ L2. 데이터 저장 — TimescaleDB / Parquet       │
├──────────────────────────────────────────────┤
│ L1. 인프라 — 서버/네트워크/백업                │
└──────────────────────────────────────────────┘
```

---

## L1. 인프라 (서버)

### 옵션 A: 클라우드 (추천)
```yaml
AWS EC2 t3.small (2 vCPU, 2GB):
  - 월 비용: ~$15
  - 24/7 가동
  - 안정적 네트워크

DigitalOcean Droplet ($6~12/월):
  - 더 저렴
  - 한국 region (서울) 있음
```

### 옵션 B: 라즈베리파이
```yaml
Raspberry Pi 4 (8GB):
  - 일회성 ~15만원
  - 전력 5W
  - 단점: 인터넷/전원 의존
```

### 옵션 C: 본인 노트북
```yaml
- 비용 0
- 단점: 잠자기/재시작 시 매매 정지
- 비추천 (실거래 자본 작을 때만)
```

---

## L2. 데이터 저장

### 시세 데이터
```
일봉: Parquet 파일 (S3 or 로컬)
분봉: TimescaleDB (PostgreSQL extension)
틱:   ClickHouse 또는 InfluxDB
```

### 거래 로그
```sql
CREATE TABLE trades (
  id BIGSERIAL PRIMARY KEY,
  timestamp TIMESTAMPTZ NOT NULL,
  ticker TEXT NOT NULL,
  side TEXT,  -- 'buy', 'sell'
  qty INT,
  price DECIMAL(12,2),
  signal_id TEXT,  -- 어느 신호로 진입
  strategy TEXT
);
```

---

## L3. 데이터 파이프라인

### 일별 수집 (장 마감 후)
```python
# cron: 매일 16:00
def daily_data_collection():
    today = datetime.today().strftime("%Y%m%d")
    
    # 1. KRX 시세
    df = stock.get_market_ohlcv(today, today, market="ALL")
    df.to_parquet(f"data/daily/{today}.parquet")
    
    # 2. DART 공시
    disclosures = fetch_dart_disclosures(today)
    insert_to_db(disclosures)
    
    # 3. 시장 지표
    fetch_kospi_ratios(today)
```

### 실시간 수집 (장 중)
```python
# KIS WebSocket
async def realtime_quote_handler(ticker):
    async with KISWebSocket() as ws:
        await ws.subscribe(f"KRX:{ticker}")
        async for tick in ws:
            store_tick(ticker, tick)
            check_signal(ticker, tick)
```

---

## L4. 신호 생성 엔진

### 일일 신호 (장 마감 후)
```python
def generate_daily_signals(date):
    # 1. 데이터 로드
    universe = load_universe()
    df = load_recent_data(universe, days=300)
    
    # 2. 피처 생성
    features = compute_features(df)
    
    # 3. 룰 적용
    signals = pd.DataFrame()
    for rule in active_rules:
        signals[rule.id] = rule.evaluate(features)
    
    # 4. 메타 모델 (필요 시)
    signals['final'] = meta_model.predict_proba(features)
    
    # 5. 진입 결정
    entries = signals[signals['final'] > 0.6]
    
    # 6. 다음날 주문 큐에 등록
    queue_orders(entries, scheduled_time="09:00")
```

---

## L5. 실행 엔진

### 주문 라우팅 (KIS API 예시)
```python
class OrderRouter:
    def __init__(self, kis_client):
        self.kis = kis_client
    
    def submit_order(self, order):
        try:
            # 사전 체크
            self.check_balance(order)
            self.check_risk_limits(order)
            
            # 주문
            response = self.kis.place_order(
                ticker=order.ticker,
                qty=order.qty,
                price=order.price,
                side=order.side,
                order_type='limit',
            )
            
            # 로그
            log_order(order, response)
            
            # 모니터
            self.monitor_fill(response.order_id)
        
        except OrderError as e:
            alert_telegram(f"Order failed: {e}")
            raise
```

### Risk Limits
```python
RISK_LIMITS = {
    'max_position_pct': 0.10,        # 10% 한 종목
    'max_daily_loss_pct': 0.02,      # 일일 -2% 도달 시 정지
    'max_open_positions': 10,
    'max_orders_per_day': 20,
}
```

---

## L6. 모니터링

### 텔레그램 봇
```python
def telegram_alert(message, level='info'):
    bot = TelegramBot(token=TELEGRAM_TOKEN)
    icons = {'info': '📊', 'warn': '⚠️', 'critical': '🚨'}
    bot.send_message(
        chat_id=CHAT_ID,
        text=f"{icons[level]} {message}"
    )

# 사용
telegram_alert("매수 체결: 005930 100주 @ 82,500", 'info')
telegram_alert("일일 손실 -1.5% 도달", 'warn')
telegram_alert("주문 거부: 거래정지", 'critical')
```

### 대시보드 (Streamlit)
```python
import streamlit as st
import pandas as pd

st.title("Trading Dashboard")

col1, col2, col3 = st.columns(3)
col1.metric("Today P&L", f"{today_pnl:.2%}")
col2.metric("Open Positions", n_positions)
col3.metric("MDD this month", f"{mdd:.2%}")

# 차트
st.line_chart(equity_curve)
```

---

## 자동화 / 스케줄

### Crontab
```bash
# 매일 16:00 데이터 수집
0 16 * * 1-5 /usr/bin/python3 /home/user/quant/daily_collect.py

# 매일 17:00 신호 생성
0 17 * * 1-5 /usr/bin/python3 /home/user/quant/generate_signals.py

# 매일 08:55 주문 실행 (시가)
55 8 * * 1-5 /usr/bin/python3 /home/user/quant/execute_orders.py

# 매시간 헬스체크
0 * * * * /usr/bin/python3 /home/user/quant/healthcheck.py
```

---

## 비상 / 안전장치

### Kill Switch
```python
# 즉시 모든 포지션 청산
def kill_switch():
    positions = get_open_positions()
    for p in positions:
        submit_market_sell(p.ticker, p.qty)
    cancel_all_pending_orders()
    disable_signal_generation()
    telegram_alert("KILL SWITCH ACTIVATED", 'critical')
```

### Health Check
```python
def healthcheck():
    checks = {
        'api_connection': test_kis_connection(),
        'database': test_db_connection(),
        'data_fresh': last_data_age() < 3600,
        'no_errors': error_count_last_hour() == 0,
    }
    if not all(checks.values()):
        telegram_alert(f"Health failed: {checks}", 'critical')
```

---

## 보안

- API 키: `.env` 파일, git에 커밋 금지
- 서버: SSH key 기반 접속만 (패스워드 X)
- 방화벽: 22/443만 열기
- 정기 백업: 거래 로그, DB
- 로컬 보관: PDF 룰 자료 (외부 유출 금지)

→ [[06_Personal_Strategy/00-README|보안 원칙]]

---

## 관련

- [[09_Advanced_Topics/02-risk-management|Risk Management]]
- [[09_Advanced_Topics/03-korean-market-specifics|한국 시장]]
- [[08_Backtesting_Deep/09-paper-to-live-validation|페이퍼→실거래]]

#architecture #live-trading #automation
