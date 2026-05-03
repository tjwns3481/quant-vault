---
tags: [crisis-alpha, portable-alpha]
created: 2026-05-02
category: crisis-alpha
status: published
---

# Portable Alpha 구조

> Beta + Alpha 분리. 베타는 인덱스, 알파는 별도 운용.

---

## 구조

```
포트폴리오 = β (인덱스 노출) + α (활성 운용)

전통: 주식 100% (β + α 혼재)
Portable: ETF 100% (β) + Alpha 추가

알파 추가 방법:
  - Long-Short 시장중립 알파
  - Trend Following CTA
  - Tail Risk Hedge
  - Pairs Trading

각각 자본 < 100% (overlay)
```

---

## 실전 예시

```yaml
자본 1억:
  KODEX 200 ETF: 1억 (베타 100%)
  + Funding Arbitrage: 0.1억 (위 자본의 추가 알파)
  + Pairs Trading: 0.1억 (또 추가 알파)
  + Trend Following CTA: 0.1억

레버리지:
  총 노출 = 1.3억 (1.3배)
  → Vol target 보정 권장
```

---

## 효과

```yaml
β (KOSPI ETF): 연 6%, MDD -25%
α (Pairs + Trend): 연 5%, MDD -10%

결합:
  연 11%
  MDD -25% (베타 따라)
  Sharpe 1.0 (각각 0.5보다 좋음)
```

---

## 한국 1인 봇 권장

```yaml
β: KODEX 200 ETF (장기 보유)
α1: PEAD 전략 (분기마다)
α2: DART 공시 알람
α3: 우선주/보통주 페어 (시장중립)

자본 배분:
  β:  60%
  α1: 15%
  α2: 15%
  α3: 10%
```

---

#portable-alpha
