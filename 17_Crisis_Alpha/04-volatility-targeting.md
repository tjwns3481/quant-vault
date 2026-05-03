---
tags: [crisis-alpha, volatility-targeting]
created: 2026-05-02
category: crisis-alpha
status: published
---

# Volatility Targeting

> "포트폴리오 변동성을 일정하게 유지" → 위기 시 사이즈 자동 축소.

---

## 핵심

```python
def vol_targeted_size(target_vol=0.10, realized_vol=None, capital=None):
    """
    target_vol: 연 변동성 목표 (예: 10%)
    realized_vol: 최근 60일 실제 변동성
    """
    if realized_vol > target_vol:
        leverage = target_vol / realized_vol  # 축소
    else:
        leverage = min(target_vol / realized_vol, 1.5)  # 최대 1.5배
    
    return capital * leverage
```

---

## 효과

```yaml
정상 시장 (vol 12%):
  목표 10% → leverage 0.83
  
위기 시작 (vol 30%):
  목표 10% → leverage 0.33  ← 자동 축소
  
극단 위기 (vol 60%):
  목표 10% → leverage 0.17  ← 더 축소
  
→ 위기 자동 방어
```

---

## 전략과 결합

```python
# 모든 전략의 사이즈에 곱함
final_position_size = (
    base_size *               # 기본 사이즈
    vol_target_multiplier *   # 변동성 보정
    confidence_score          # 신호 강도
)
```

---

## 한국 적용

```yaml
KOSPI 변동성:
  평소: 13~18% (연환산)
  위기: 30~50% (2008, 2020, 2022)

Target:
  Conservative: 10%
  Moderate: 15%
  Aggressive: 20%

권장:
  1인 봇: 12% (보수적)
```

---

## 함정

❌ **Vol 추정 시점 지연**: 위기 발생 후 추정에 60일 → 늦음
   → EWMA로 빠르게 반영

❌ **상승장 미달**: 변동성 작아도 leverage 1.5+ 위험
   → Cap 설정

---

#volatility-targeting
