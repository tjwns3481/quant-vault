---
tags: [crisis-alpha, defensive, portfolio]
created: 2026-05-02
category: crisis-alpha
status: published
---

# Defensive Portfolio Construction

---

## All-Weather (Ray Dalio)

```yaml
30% 주식
40% 장기 채권
15% 중기 채권
7.5% 원자재
7.5% 금

→ 모든 환경에서 작동:
  성장 ↑: 주식
  성장 ↓: 채권
  인플레 ↑: 원자재 + 금
  인플레 ↓: 채권
```

성과 (1996~2025):
- 연 6~8%
- MDD < -15%
- Sharpe 0.7

---

## Risk Parity

```python
# 모든 자산이 동일 위험 기여
weights = (1/vol) / (1/vol).sum()

# 또는 marginal contribution to risk 균등
```

---

## Defensive Equity (공격 방어)

```yaml
방어주 카테고리:
  - Utilities (KEPCO 한전)
  - Consumer Staples (이마트)
  - Healthcare (셀트리온)
  - Telecom (KT, SKT)

특징:
  - Low beta (β < 0.7)
  - 배당 높음
  - Earnings 안정
  - 위기 시 outperform
```

---

## Korean 1인 봇 Defensive

```yaml
간단 구성 (자본 1억):
  - KOSPI ETF: 40% (KODEX 200)
  - 채권 ETF: 30% (KODEX 종합채권)
  - 금 ETF: 10% (KODEX 골드선물)
  - 미국 주식 ETF: 15% (TIGER 미국S&P500)
  - Cash: 5%

리밸런싱: 분기 1회

성과:
  연 6~9%
  MDD: -10~-15%
```

---

#defensive #portfolio
