---
tags: [strategy-library, moc]
created: 2026-05-02
category: strategy
production_status: research
---

# 📚 Strategy Library — MOC

> 검증된 전략 10개 + 코드. 각 전략의 강한 레짐, 약한 레짐, 한국 적용성 명시.

---

## 전략 목록

### Trend / Momentum (3)
1. [[13_Strategy_Library/01-momentum-cross-sectional|Cross-Sectional Momentum]]
2. [[13_Strategy_Library/02-pead-strategy|PEAD (Post-Earnings Drift)]]
3. [[13_Strategy_Library/03-volatility-breakout|Volatility Breakout]]

### Mean Reversion (3)
4. [[13_Strategy_Library/04-pairs-trading-code|Pairs Trading]]
5. [[13_Strategy_Library/05-statistical-arbitrage-code|Statistical Arbitrage]]
6. [[13_Strategy_Library/06-bollinger-mean-reversion|Bollinger Mean Reversion]]

### Information / Event (2)
7. [[13_Strategy_Library/07-dart-disclosure-strategy|DART 공시 전략]]
8. [[13_Strategy_Library/08-insider-buying|임원 매수 추종]]

### Market Microstructure (2)
9. [[13_Strategy_Library/09-order-imbalance|Order Imbalance]]
10. [[13_Strategy_Library/10-market-making-as|Market Making (AS 모델)]]

---

## 전략 비교 매트릭스

| 전략 | 승률 | R:R | 보유 | 자본효율 | 한국 적용 |
|---|---|---|---|---|---|
| 1. Momentum | 45% | 2:1 | 1~3개월 | 중 | ⭐⭐⭐ |
| 2. PEAD | 60% | 1.5:1 | 1~3개월 | 중 | ⭐⭐⭐ |
| 3. Vol Breakout | 40% | 3:1 | 1주~1개월 | 중 | ⭐⭐ |
| 4. Pairs | 65% | 1:1 | 1~30일 | 중 | ⭐⭐ |
| 5. Stat Arb | 55% | 1:1 | 분~일 | 낮 | ⭐⭐ |
| 6. Bollinger MR | 55% | 1:1 | 일~주 | 중 | ⭐⭐ |
| 7. DART | 60% | 2:1 | 일~월 | 높 | ⭐⭐⭐⭐ |
| 8. Insider | 65% | 2:1 | 1~3개월 | 높 | ⭐⭐⭐ |
| 9. Order Imb | 55% | 1:1 | 분 | 낮 | ⭐ |
| 10. MM | 75% | 0.5:1 | 초~분 | 매우낮 | ❌ |

---

## 다중 전략 운영 (실전)

> 단일 전략 X. 3~5개 직교 전략 동시 운영.

```python
ACTIVE_STRATEGIES = {
    'pead':       {'weight': 0.30, 'max_positions': 5},
    'dart_alert': {'weight': 0.25, 'max_positions': 3},
    'pairs':      {'weight': 0.20, 'max_positions': 3},
    'momentum':   {'weight': 0.15, 'max_positions': 5},
    'bollinger':  {'weight': 0.10, 'max_positions': 5},
}
```

장점:
- 분산 효과 (한 전략 죽어도 나머지 살아있음)
- 레짐별로 다른 전략이 작동
- Sharpe 1.5~2배 개선 (앙상블 효과)

---

## 한국 1인 봇 추천 조합

```yaml
초보자 (자본 1000만):
  - PEAD (단일)
  - 보수적 사이즈 (자본 5%)
  - 6개월 검증 후 확장

중급 (자본 1억):
  - PEAD (40%)
  - DART (30%)
  - Pairs (30%)
  - 동시 보유 5~10 종목

고급 (자본 10억+):
  - 위 3개 + Insider (10%)
  - + Momentum (10%)
  - 동시 보유 10~20 종목
```

---

## 관련

- [[12_Winning_Patterns/00-winning-patterns-map|승률 패턴 맵]]
- [[02_Algorithms/00-algorithms-map|알고리즘 분류]]

#strategy-library #moc
