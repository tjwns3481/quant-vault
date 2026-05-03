---
tags: [microstructure, moc]
created: 2026-05-02
category: microstructure
status: published
---

# 🔬 Market Microstructure — MOC

> 호가창과 주문 흐름의 정량 분석.

---

## 노트

1. [[14_Microstructure/01-limit-order-book-anatomy|LOB 해부]]
2. [[14_Microstructure/02-order-flow-imbalance|Order Flow Imbalance (OFI)]]
3. [[14_Microstructure/03-vpin-toxicity|VPIN — Order Flow Toxicity]]
4. [[14_Microstructure/04-kyles-lambda-impact|Kyle's Lambda — 시장 충격]]
5. [[14_Microstructure/05-trade-classification|Trade Classification (Tick / BVC)]]
6. [[14_Microstructure/06-information-asymmetry|정보 비대칭과 적대적 선택]]

---

## 핵심 개념

```
호가창 = 시장 의사결정의 실시간 기록
모든 거래자(개인/기관/HFT)가 남기는 발자국
```

→ 가격 변화의 leading indicator.

---

## 사용 시그널

| 시그널 | 시간대 | 강도 |
|---|---|---|
| OFI | 분~10분 | ⭐⭐⭐ |
| VPIN | 10분~시간 | ⭐⭐ |
| Bid-Ask Spread | 분 | ⭐⭐ |
| Quote Intensity | 분 | ⭐⭐ |
| Kyle's Lambda | 시간~일 | ⭐⭐ |
| Trade Imbalance | 분 | ⭐⭐⭐ |

---

## 한국 1인 봇 적용

```yaml
가능:
  - 분 단위 OFI (KIS WebSocket)
  - 일별 Kyle's Lambda
  - 시간대 spread 분석

어려움:
  - 초 단위 (HFT 경쟁)
  - 본격 마켓메이킹

학습 가치:
  - 매우 큼 (시장 작동 원리 이해)
  - 사업화 직접 X, 다른 전략 보강
```

#microstructure #moc
