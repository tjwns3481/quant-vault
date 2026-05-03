---
tags: [international, fx, hedging]
created: 2026-05-03
category: international
status: published
---

# 환율 헤지

> 해외 자산 보유 시 환율 위험.

---

## 사례

```yaml
시나리오:
  KRW 1,300/USD에 미국주식 $10,000 매수 = 1,300만원
  
1년 후:
  주가 +20% → $12,000
  환율 KRW 1,200/USD
  KRW 가치: $12,000 × 1,200 = 1,440만원
  
주식 +20% but KRW로 +10.8%
→ 환율 -7.7% 손실 (KRW 강세)
```

---

## 헤지 방법

### 1. ETF 환헤지 (H 표시)
```yaml
TIGER 미국S&P500 (360750)        ← 환헤지 X
TIGER 미국S&P500선물(H) (143850)  ← 환헤지 O

장점: 단순
단점: 헤지 비용 (연 1~2%)
```

### 2. 통화선물 / NDF
```yaml
원/달러 선물 (KRX):
  CME KRW futures
  Forward / NDF 거래

비용: 매우 작음 (0.1%)
필요: 큰 자본 + 전문성
```

### 3. 통화 ETF
```yaml
KODEX 달러선물 (261240): 달러 강세 시 수익
KODEX 달러선물인버스(H): 달러 약세 시 수익

→ 매크로 베팅으로도 활용
```

### 4. Natural Hedge
```yaml
미국 주식 보유 + 한국 부동산 보유
→ 자산 분산으로 환율 영향 일부 상쇄
```

---

## 헤지 비율 결정

```python
def optimal_hedge_ratio(asset_returns, fx_returns):
    """
    Asset과 환율의 상관 분석
    완전 헤지 vs 부분 헤지
    """
    cov = np.cov(asset_returns, fx_returns)[0, 1]
    var_fx = np.var(fx_returns)
    
    # Minimum variance hedge ratio
    hedge_ratio = cov / var_fx
    return hedge_ratio
```

---

## 1인 봇 권장

```yaml
자본 < 1억:
  ETF 환헤지 버전 사용
  단순하고 안전

자본 1~10억:
  부분 헤지 (50%)
  - 환율 movement도 알파 가능
  - 완전 헤지는 비용 큼

자본 10억+:
  통화선물 활용
  세부 위험 관리
```

---

#fx #hedging
