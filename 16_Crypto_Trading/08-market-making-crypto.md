---
tags: [crypto, market-making]
created: 2026-05-02
category: crypto
status: published
---

# 크립토 마켓 메이킹

> 한국 1인 봇이 시도할 수 있는 market making 영역.

---

## 왜 크립토 MM이 가능한가

```yaml
주식 MM 어려움:
  - HFT 회사 독점
  - 거래소 LP 계약 필요
  - 콜로케이션 필수

크립토 MM 가능:
  - 모두에게 열려있음
  - 코드만 작성하면 됨
  - 24/7 → 자본 회전
  - 다양한 거래소 (작은 곳 경쟁 X)
```

---

## 시작 가이드: Hummingbot

[hummingbot.org](https://hummingbot.org/)

```yaml
오픈소스 MM 봇:
  - Python 기반
  - 100+ 거래소 지원
  - Avellaneda-Stoikov 내장
  - Pure MM 전략
  - Cross-exchange MM

설치:
  Docker로 한 번에
  
설정:
  - 거래소 API key
  - 페어 (예: BTC/USDT)
  - Spread 비율
  - 재고 한도
```

---

## 전략 5가지

### 1. Pure Market Making
```python
# 양방향 호가 제출
mid = (bid + ask) / 2
my_bid = mid - spread/2
my_ask = mid + spread/2
```

### 2. Cross-Exchange MM
```python
# 거래소 A에서 호가 + 거래소 B에서 헤지
A: ETH bid 2999, ask 3001
B: ETH spot 3000

내 행동:
  A에서 buy 2999 체결됨 → 즉시 B에서 sell 3000
  → +1 USD per ETH
```

### 3. Avellaneda-Stoikov ([[13_Strategy_Library/10-market-making-as|상세]])
- 재고 기반 동적 호가 조정
- 변동성 기반 spread

### 4. AMM LP (Uniswap V3)
- Concentrated liquidity
- 가격 범위 내 자동 MM
- Impermanent Loss 위험

### 5. Funding Rate MM
- Perp funding을 추가 수익원으로
- Long perp + short spot funding 수취

---

## 위험 관리

```yaml
Inventory Limits:
  - 한 자산 최대 보유 한도
  - 한도 도달 시 호가 조정 (재고 줄이는 방향)

Volatility Filter:
  - σ > 5% → MM 일시 정지
  - 갑작스런 큰 거래 (whale) → 호가 회수

Adverse Selection:
  - VPIN 높음 → spread 확장
  - 정보 거래자 회피
```

---

## 1인 봇 권장 시작

```yaml
1단계 (학습):
  - Hummingbot 설치 + 페이퍼 모드
  - BTC/USDT pure MM
  - Spread 0.1% (보수적)
  - 1주일 운영 + 분석

2단계 (실거래):
  - 자본 $1,000~$10,000
  - Hummingbot Mining 페어 (수수료 인센티브)
  - 매일 PnL 측정

3단계 (확장):
  - 여러 페어 (3~5개)
  - Cross-exchange MM
  - Avellaneda-Stoikov 적용

수익 기대:
  - 좋은 페어: 일 0.05~0.2% (연 18~73%)
  - 단, 변동성 폭증 시 손실 가능
```

---

## 자원

- [Hummingbot 공식](https://hummingbot.org/)
- [Hummingbot 가이드](https://docs.hummingbot.org/)
- [SaintQuant — Profitable Crypto Bot](https://saintquant.com/blog/161-how-to-build-a-profitable-crypto-trading-bot-in-2026-a-quantitative-guide-for-algorithmic-traders)

---

#market-making #hummingbot
