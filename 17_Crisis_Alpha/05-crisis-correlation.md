---
tags: [crisis-alpha, correlation]
created: 2026-05-02
category: crisis-alpha
status: published
---

# 위기 시 상관 변화

> "분산하니 안전하다고? 위기 땐 모두 -1로 변한다."

---

## 사례

```yaml
2008 글로벌 금융위기:
  주식-채권: 평소 -0.3 → 위기 +0.2
  주식-금: 평소 -0.2 → 위기 -0.7 (강함)
  국가 분산: 평소 0.5 → 위기 0.9 (모두 같이 폭락)
  
2020 코로나:
  거의 모든 위험자산 +1로 수렴
  → 분산 효과 사라짐
```

---

## 진짜 분산

```yaml
"Decorrelating in Crisis"인 자산:
  ✅ 금 (대체로)
  ✅ US Treasury (장기)
  ✅ 일본엔 (안전 통화)
  ✅ 변동성 (VIX)
  ✅ Trend Following (대체로)

"Correlated in Crisis"인 자산:
  ❌ 모든 신흥국 주식
  ❌ 회사채
  ❌ 부동산 ETF
  ❌ 원자재 (대부분)
  ❌ 크립토
```

---

## 동적 상관 모니터

```python
def crisis_correlation_alert(returns_matrix, window=60):
    """평소 상관 vs 최근 상관"""
    historical_corr = returns_matrix.corr()
    recent_corr = returns_matrix.iloc[-window:].corr()
    
    # 변화량
    change = recent_corr - historical_corr
    
    # 위기 신호: 평균 상관이 0.3+ 증가
    if change.mean().mean() > 0.3:
        return 'crisis_correlation_detected'
```

---

#correlation #crisis
