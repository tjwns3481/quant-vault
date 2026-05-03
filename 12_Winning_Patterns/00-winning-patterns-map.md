---
tags: [winning-patterns, moc, ⭐]
created: 2026-05-02
category: winning-patterns
status: published
---

# 🏆 Winning Patterns — MOC

> 승률을 높이는 핵심 패턴들. 이게 봇의 알파를 만든다.

---

## 핵심 원칙 (먼저 이해할 것)

### 승률 ≠ 수익
> 승률 90% 전략이 손실날 수 있음 (한 번 큰 손실).
> 승률 40% 전략이 수익날 수 있음 (손익비 3:1).

```
기대값 = 승률 × 평균수익 - 패율 × 평균손실
        = p × W - (1-p) × L

기댓값 > 0 이려면:
  높은 p (고승률) + 낮은 W/L 또는
  낮은 p (저승률) + 높은 W/L
```

> **둘 다 필요**: 승률을 올리고 동시에 손익비도 올린다. 그게 진짜 알파.

---

## 8가지 승률 향상 패턴

### Patterns
1. [[12_Winning_Patterns/01-meta-labeling-precision|Meta-Labeling으로 정밀도 ↑]]
2. [[12_Winning_Patterns/02-regime-filter-trading|레짐 필터로 함정 회피]]
3. [[12_Winning_Patterns/03-multi-factor-ensemble|다중 팩터 앙상블]]
4. [[12_Winning_Patterns/04-asymmetric-payoff|비대칭 손익비 (R:R 3:1+)]]

### Edges
5. [[12_Winning_Patterns/05-information-edge|정보 우위 (DART/공시)]]
6. [[12_Winning_Patterns/06-microstructure-edge|호가 미시구조 우위]]
7. [[12_Winning_Patterns/07-time-of-day-edge|시간대 효과]]
8. [[12_Winning_Patterns/08-correlation-breakdown|상관 붕괴 매매]]

---

## 진짜 작동하는 알파의 5가지 특성

```yaml
1. 경제적 근거: 왜 작동하는지 설명 가능
   - 행동편향, 정보 비대칭, 구조적 요인

2. 통계적 유의성: DSR > 1.0, PBO < 0.3
   - [[03_Methodology/04-deflated-sharpe-ratio|DSR]]
   - [[03_Methodology/03-backtest-overfitting|PBO]]

3. 시간 안정성: 10년 중 7년+ 작동
   - 레짐 변화에 강건

4. 자본 캐파시티: 자본 늘려도 작동
   - 대형주에서 작동하면 confidence ↑

5. 다른 사람도 알지만 못 따라하는 이유:
   - 인내심 (느린 알파)
   - 정신력 (drawdown)
   - 자본 (캐파)
   - 인프라 (HFT)
   - 정보 (도메인)
```

---

## 함정 — 가짜 알파

```yaml
❌ 백테스트 SR 5.0
❌ 거의 매일 수익
❌ MDD < 5%
❌ 모든 시장 환경에서 작동
❌ 단순한 룰 1개로 시장 이김

→ 거의 확실히 데이터 누설 또는 과적합
→ [[08_Backtesting_Deep/06-seven-sins-of-backtesting]]
```

---

## 사업화 매핑

| 패턴 | 사업화 가치 | 한국 적용 |
|---|---|---|
| Meta-Labeling | ⭐⭐⭐ SaaS 코어 | ⭐⭐⭐ |
| 레짐 필터 | ⭐⭐⭐ | ⭐⭐⭐ |
| 다중 팩터 앙상블 | ⭐⭐⭐ | ⭐⭐⭐ |
| 비대칭 손익비 | ⭐⭐ | ⭐⭐⭐ |
| 정보 우위 (DART) | ⭐⭐⭐ | ⭐⭐⭐ ⭐ |
| 미시구조 | ⭐⭐ | ⭐⭐ |
| 시간대 | ⭐⭐ | ⭐⭐⭐ |
| 상관 붕괴 | ⭐⭐ | ⭐⭐ |

→ 한국 1인 봇은 **DART + 메타라벨링 + 레짐 필터** 조합이 가장 현실적.

---

#winning-patterns #moc #alpha
