---
tags: [trading-bot, error, resilience, circuit-breaker]
created: 2026-05-02
category: bot-engineering
status: published
---

# 에러 처리 / 복원력 (Resilience)

> 트레이딩봇 코드의 90%는 예외 처리.

---

## 3대 패턴

### 1. **Retry** — 일시적 실패 재시도
### 2. **Circuit Breaker** — 반복 실패 시 차단
### 3. **Idempotency** — 중복 실행 안전

📄 [Slys.dev — Retries, Circuit Breakers, Idempotency](https://iam.slys.dev/p/how-systems-handle-failure-retries)
📄 [GeeksforGeeks — Circuit Breaker vs Retry](https://www.geeksforgeeks.org/system-design/circuit-breaker-vs-retry-pattern/)

---

## 1. Retry 패턴

### 적용 대상
- 네트워크 일시 단절
- API 5xx 에러
- DB 락 충돌
- Rate limit (429) 단기

### 적용 금지
- 4xx 클라이언트 에러 (재시도해도 같은 결과)
- 비멱등 작업 (idempotency 보장 없으면)
- 인증 실패

### Exponential Backoff + Jitter
```python
import asyncio
import random

async def retry_with_backoff(
    func,
    max_retries=5,
    base_delay=1.0,
    max_delay=60.0,
    backoff_factor=2.0,
):
    last_exception = None
    for attempt in range(max_retries):
        try:
            return await func()
        except RetryableError as e:
            last_exception = e
            if attempt == max_retries - 1:
                raise
            
            # 지수 백오프 + 무작위
            delay = min(
                base_delay * (backoff_factor ** attempt),
                max_delay
            )
            jitter = random.uniform(0, delay * 0.1)
            await asyncio.sleep(delay + jitter)
        except NonRetryableError:
            raise
    
    raise last_exception
```

### 재시도 정책 (한국 KIS API)
```yaml
HTTP 5xx:           max_retries=5, backoff=exp
HTTP 429 (rate):    max_retries=3, backoff=linear * Retry-After 헤더
Network timeout:    max_retries=3, backoff=exp
HTTP 4xx:           재시도 X
Order rejected:     재시도 X (이유 분석 필요)
```

---

## 2. Circuit Breaker 패턴

> 반복 실패 → 차단 → 회복 시도 → 정상화

### 3가지 상태
```
[CLOSED] ─ failure rate > threshold ─→ [OPEN]
   ↑                                      │
   │                                      │ wait timeout
   │                                      ↓
   └──── successful test ──── [HALF-OPEN]
```

### Python 구현
```python
from enum import Enum
from datetime import datetime, timedelta

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitBreaker:
    def __init__(
        self,
        failure_threshold=5,
        success_threshold=3,
        timeout_seconds=60,
    ):
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.success_count = 0
        self.failure_threshold = failure_threshold
        self.success_threshold = success_threshold
        self.timeout = timedelta(seconds=timeout_seconds)
        self.opened_at = None
    
    async def call(self, func):
        if self.state == CircuitState.OPEN:
            if datetime.now() - self.opened_at < self.timeout:
                raise CircuitBreakerOpen("Service unavailable")
            self.state = CircuitState.HALF_OPEN
            self.success_count = 0
        
        try:
            result = await func()
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise
    
    def _on_success(self):
        if self.state == CircuitState.HALF_OPEN:
            self.success_count += 1
            if self.success_count >= self.success_threshold:
                self.state = CircuitState.CLOSED
                self.failure_count = 0
        elif self.state == CircuitState.CLOSED:
            self.failure_count = 0
    
    def _on_failure(self):
        self.failure_count += 1
        
        if self.state == CircuitState.HALF_OPEN:
            self.state = CircuitState.OPEN
            self.opened_at = datetime.now()
        
        elif self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
            self.opened_at = datetime.now()
            alert(f"Circuit breaker opened")
```

### 적용 위치
```python
# API 호출 단위로 감싸기
exchange_breaker = CircuitBreaker()
db_breaker = CircuitBreaker()
ws_breaker = CircuitBreaker()

async def submit_order(order):
    return await exchange_breaker.call(
        lambda: exchange.place_order(order)
    )
```

---

## 3. Idempotency

> 같은 작업이 두 번 실행돼도 결과 동일

### Idempotent 보장
```python
# Client Order ID 기반
async def submit_order(order):
    if await db.order_exists(order.client_order_id):
        # 이미 제출됨 — 중복 방지
        existing = await db.get_order(order.client_order_id)
        return existing
    
    response = await exchange.place_order(
        client_order_id=order.client_order_id  # 거래소도 dedup
    )
    return response
```

### Idempotency Token 패턴
```python
async def execute_with_idempotency(operation_key, func):
    # 1. 키 + 결과 캐시
    cached = await db.idempotency_cache.get(operation_key)
    if cached:
        return cached.result
    
    # 2. 실행
    result = await func()
    
    # 3. 캐시 저장 (TTL 24h)
    await db.idempotency_cache.put(
        operation_key, result, ttl=86400
    )
    return result
```

📄 [DZone — Idempotency in Event-Driven Systems](https://dzone.com/articles/idempotency-and-reliability-in-event-driven-systems)

---

## 실패 시나리오와 대응

### 시나리오 1: 주문 제출 후 응답 못 받음
```
봇 → 거래소: 주문 전송
거래소 → 봇: 응답 (네트워크 끊김)
봇: 주문이 갔는지 모름

대응:
1. 30초 대기
2. 거래소 fetch_orders() 호출
3. client_order_id로 조회
   - 있으면: 정상 처리됨, OMS 동기화
   - 없으면: 재시도 (idempotent하게)
```

### 시나리오 2: 부분 체결 후 거래소 단절
```
봇: 100주 주문, 50주 체결됨
거래소 단절

대응:
1. 단절 감지 → Kill Switch 활성화
2. 미체결 주문 추적 (DB에 WORKING 상태)
3. 재연결 후 reconcile → 잔여 50주가 살아있는지 확인
4. 필요 시 취소
```

### 시나리오 3: 봇 자체가 죽음 (OOM, 전원)
```
봇 프로세스 종료
포지션은 거래소에 남음

대응:
1. systemd 자동 재시작
2. 재시작 시:
   a. DB에서 active_orders 복원
   b. 거래소 fetch → reconcile
   c. discrepancy 있으면 알림
3. Dead Man Switch (외부 watchdog)
```

→ [[10_Trading_Bot/04-risk-engine|Dead Man Switch]]

---

## Graceful Shutdown

```python
import signal

class TradingBot:
    def __init__(self):
        self.shutdown_event = asyncio.Event()
    
    async def run(self):
        # 시그널 핸들러
        for sig in (signal.SIGTERM, signal.SIGINT):
            signal.signal(sig, lambda s, f: self.shutdown_event.set())
        
        try:
            await self.main_loop()
        finally:
            await self.cleanup()
    
    async def cleanup(self):
        log.info("Graceful shutdown started")
        
        # 1. 신규 신호 차단
        self.disable_strategies()
        
        # 2. 미체결 주문 취소
        await self.oms.cancel_all_open()
        
        # 3. 이벤트 큐 비우기
        while not self.event_queue.empty():
            await self.process_one()
        
        # 4. DB 커넥션 닫기
        await self.db.close()
        
        # 5. 알림
        send_telegram("Bot shutdown gracefully")
```

---

## Logging 정책

```python
log.debug(...)    # 모든 이벤트, 시세 (개발 시만)
log.info(...)     # 주문, 체결, 상태 변화 (항상 기록)
log.warning(...)  # 재시도, Circuit Breaker open
log.error(...)    # 실패한 주문, API 에러
log.critical(...) # Kill Switch, 데이터 불일치, 시스템 다운
```

→ [[10_Trading_Bot/07-observability|Observability]]

---

## 출처

📄 [Implementing Circuit Breakers and Retry Logic](https://medium.com/@sohail_saifii/implementing-circuit-breakers-and-retry-logic-that-actually-works-a3af9ec5f141)
📄 [Hw.glich — Circuit Breaker vs Retry](https://hw.glich.co/p/circuit-breaker-vs-retry)
📄 [GeeksforGeeks — Retry Strategies](https://www.geeksforgeeks.org/system-design/retries-strategies-in-distributed-systems/)
📄 [GeeksforGeeks — Error Handling EDA](https://www.geeksforgeeks.org/system-design/error-handling-in-event-driven-architecture/)
📄 [Codecurated — Designing Retry](https://www.codecurated.com/blog/designing-a-retry-mechanism-for-reliable-systems/)

---

## 관련

- [[10_Trading_Bot/04-risk-engine|Risk Engine]]
- [[10_Trading_Bot/09-failure-modes|Failure Modes]]

#error-handling #resilience #circuit-breaker
