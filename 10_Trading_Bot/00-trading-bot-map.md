---
tags: [trading-bot, moc]
created: 2026-05-02
category: bot-engineering
status: published
---

# 🤖 Trading Bot — MOC

> 검증된 전략 → 실전 자동매매 봇으로 옮기는 엔지니어링.

---

## 핵심 원칙 (먼저 알 것)

> **1. 봇의 90%는 매매가 아니라 예외 처리.**
> 정상 흐름은 5% 코드. 나머지는 네트워크 끊김, API 에러, 부분체결, 데이터 누락, 동시성 처리.

> **2. 백테스트와 라이브의 코드가 같아야 한다.**
> 그렇지 않으면 백테스트 결과 = 실전 결과 보장 X.

> **3. 단순함이 안정성을 이긴다.**
> 모놀리식 단일 파이썬 프로세스가 마이크로서비스보다 1인 봇엔 안전하다.

---

## 학습/구현 순서

### Phase 1: 설계
- [[10_Trading_Bot/01-architecture-patterns|아키텍처 패턴 (Event-Driven vs Pipeline)]]
- [[10_Trading_Bot/05-database-schema|DB 스키마 설계]]

### Phase 2: 핵심 컴포넌트
- [[10_Trading_Bot/02-order-management-system|OMS (Order Management System)]]
- [[10_Trading_Bot/03-execution-engine|체결 엔진 (Fill / Idempotency)]]
- [[10_Trading_Bot/04-risk-engine|Risk Engine (Kill Switch)]]

### Phase 3: 안정성
- [[10_Trading_Bot/06-error-handling-resilience|에러 처리 (Retry / Circuit Breaker)]]
- [[10_Trading_Bot/07-observability|Observability (Logs / Metrics / Traces)]]

### Phase 4: 검증/배포
- [[10_Trading_Bot/08-testing-strategy|Testing 전략]]
- [[10_Trading_Bot/09-failure-modes|Failure Modes 체크리스트]]

---

## 1인 봇 vs 회사 봇

| 항목 | 1인 봇 | 회사 (Citadel/Two Sigma) |
|---|---|---|
| 아키텍처 | 모놀리식 (단일 프로세스) | 마이크로서비스 |
| 언어 | Python | C++/Rust + Python |
| 메시지 큐 | 내부 큐 (asyncio.Queue) | Kafka, RabbitMQ |
| DB | SQLite/PostgreSQL | TimescaleDB, KDB+ |
| 인프라 | EC2 t3.small | 콜로케이션 + FPGA |
| 모니터링 | Telegram + Streamlit | Grafana + Prometheus + PagerDuty |
| 가용성 | 99% | 99.99% |
| 비용 | 월 $20 | 월 $millions |

→ **1인 봇은 1인 봇답게 단순하게**.

---

## 참조 오픈소스

- [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) — Rust + Python, deterministic event-driven (추천 학습)
- [AsyncAlgoTrading/aat](https://github.com/AsyncAlgoTrading/aat) — Async Python event-driven
- [QuantConnect/Lean](https://github.com/QuantConnect/Lean) — C# 기반 종합 플랫폼
- [Freqtrade](https://github.com/freqtrade/freqtrade) — 크립토 봇 (학습용 좋음)

---

## 관련

- [[09_Advanced_Topics/04-live-trading-architecture|기본 아키텍처 (개괄)]]
- [[08_Backtesting_Deep/09-paper-to-live-validation|페이퍼→실거래]]

#trading-bot #moc
