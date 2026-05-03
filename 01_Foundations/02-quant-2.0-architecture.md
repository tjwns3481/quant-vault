---
tags: [foundations, architecture]
created: 2026-05-02
category: foundation
status: published
---

# Quant 2.0 — 모듈형 클라우드 아키텍처

> 2024~2026 트렌드: 모놀리식 시스템 → **모듈형 + 피드백 기반 + 동적 구성**

---

## 5계층 스택

```
┌──────────────────────────────────────────────────────┐
│ L5. EXECUTION — 주문 라우팅, 체결, 슬리피지 최적화    │ ← μs ~ ms
├──────────────────────────────────────────────────────┤
│ L4. PORTFOLIO/RISK — 포트폴리오 최적화, 리스크 한도   │ ← 분 ~ 일
├──────────────────────────────────────────────────────┤
│ L3. SIGNAL/ALPHA — 100~10,000개 시그널 발굴+검증     │ ← 일 ~ 주
├──────────────────────────────────────────────────────┤
│ L2. FEATURE STORE — 피처/라벨 저장소                 │ ← 정형/비정형
├──────────────────────────────────────────────────────┤
│ L1. DATA LAKE — 시세/공시/뉴스/대안데이터            │ ← 페타바이트
└──────────────────────────────────────────────────────┘
```

---

## 각 층의 도구 (2026 표준)

| 층 | 도구 |
|---|---|
| **L1 데이터** | Snowflake / Databricks Delta Lake, ArcticDB, KDB+ |
| **L2 피처** | Feast, Tecton, 자체 Feature Store |
| **L3 시그널** | PyTorch + LightGBM, [[04_Tools/03-qlib\|Qlib]], [[04_Tools/04-finrl\|FinRL]] |
| **L4 포트폴리오** | PyPortfolioOpt, Riskfolio-Lib |
| **L5 실행** | C++/Rust 전용 엔진. Python은 못 따라감 |

---

## 사례: Citadel Securities 클라우드 마이그레이션

> 백테스트가 **하룻밤 → 5분**으로 단축
> 1만 개 ephemeral cores 사용
> 하루 50개 전략 변형 테스트 가능 (이전 3~5개)

[Source: Quant 2.0 Architecture | AltStreet](https://altstreet.investments/blog/quant-2-architecture-modern-trading-stack-ai-mlops)

---

## 한국 1인 퀀트 vs 실리콘밸리

| 항목 | 실리콘밸리 | 한국 1인 |
|---|---|---|
| 인프라 | 1M+ cores 클라우드 | 노트북 1대 |
| 데이터 | 페타바이트, 대안데이터 | KRX + pykrx |
| 인력 | PhD 100~1000명 | 본인 1명 |
| 시그널 수 | 1,000~10,000개 | 30~100개 |
| 검증 | DSR + PBO 표준 | 대부분 안 함 ❌ |

**개인이 모방할 것은 "구조"가 아니라 "원리"**: 통계적 엄밀성 + 앙상블 + 과적합 방지.

---

## 관련

- [[03_Methodology/03-backtest-overfitting|백테스트 과적합]]
- [[01_Foundations/03-silicon-valley-firms|주요 회사]]

#quant #architecture
