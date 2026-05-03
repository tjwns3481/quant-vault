---
tags: [behavioral, overreaction]
created: 2026-05-02
category: behavioral
status: published
---

# 과반응 후 반전 (Overreaction)

> De Bondt & Thaler (1985) — *Does the Stock Market Overreact?*

---

## 원리

```
악재 발생:
  → 시장 패닉 → 가격 -10%
  → 실제 영향: -3%
  → 7% 회복 (mean reversion)

호재:
  → FOMO → 가격 +10%
  → 실제 영향: +3%
  → 7% 하락
```

---

## 측정

```python
def find_overreaction_candidates():
    """단일 일 큰 갭 종목 찾기"""
    today_returns = compute_daily_returns()
    
    # |return| > 5% (시장 평균보다 4σ+)
    extreme = today_returns[abs(today_returns) > 0.05]
    
    # 단, 펀더멘털 변화 없는 경우만
    no_news = extreme[~has_fundamental_news]
    
    return no_news
```

---

## 매매 룰

### 매수 (-overreaction)
```python
def negative_overreaction_buy(returns_5d):
    if returns_5d < -0.10:           # 5일간 -10% 이상
        if has_fundamental_news() == False:  # 뉴스 없이
            return 'buy'
    # 보유: 30일
    # 손절: -5%
```

### 매도 (+overreaction)
```python
def positive_overreaction_sell(returns_5d):
    if returns_5d > 0.20:            # 5일간 +20%
        return 'sell'  # 또는 short
```

---

## 한국 적용

```yaml
KOSPI 대형주:
  -10% 갭 후 30일 평균 회복: +3~5%
  +20% 폭등 후 30일 평균: -5~-8%
  
승률: 55~60%
R:R: 1:1
거래 빈도: 월 5~10회
```

---

## 함정

❌ **"Catching falling knife"**: 진짜 악재면 추가 하락
   → 펀더멘털 필터 + 시장 동조성 확인

❌ **매도 시 한국 공매도 어려움**:
   → 인버스 ETF 활용

---

## 출처

- De Bondt & Thaler (1985, 1987)

#overreaction #mean-reversion
