---
tags: [microstructure, vpin, toxicity]
created: 2026-05-02
category: microstructure
status: published
---

# VPIN — Volume-Synchronized Probability of Informed Trading

> Easley, López de Prado, O'Hara (2012)
> 시장 toxicity 측정 — 마켓메이커가 쫓겨나는 정도.

📄 [VPIN PDF](https://www.quantresearch.org/VPIN.pdf)
📄 [From PIN to VPIN](https://www.quantresearch.org/From%20PIN%20to%20VPIN.pdf)

---

## 핵심

```
VPIN = mean(|buy_vol - sell_vol| / total_vol) over recent N volume buckets

높을수록 → 정보 비대칭 거래자 많음 → toxic flow
극단 → 마켓메이커 이탈 → 변동성 폭증 예고
```

---

## 알고리즘

```python
def compute_vpin(trades, bucket_volume=50000, n_buckets=50):
    """
    1. 시간 X. 같은 거래량 버킷으로 분할
    2. 각 버킷에서 매수/매도 분류 (BVC)
    3. VPIN = mean(|buy_vol - sell_vol| / bucket_volume) of last 50 buckets
    """
    buckets = []
    bucket_buy = 0
    bucket_sell = 0
    bucket_total = 0
    
    # BVC (Bulk Volume Classification)
    sigma_returns = trades['return'].std()
    
    for trade in trades:
        z = trade['return'] / sigma_returns
        buy_proba = norm.cdf(z)
        
        bucket_buy += trade.volume * buy_proba
        bucket_sell += trade.volume * (1 - buy_proba)
        bucket_total += trade.volume
        
        if bucket_total >= bucket_volume:
            imbalance = abs(bucket_buy - bucket_sell) / bucket_total
            buckets.append(imbalance)
            
            bucket_buy = bucket_sell = bucket_total = 0
    
    if len(buckets) >= n_buckets:
        return np.mean(buckets[-n_buckets:])
    return None
```

---

## 활용

### A. 변동성 예고
```python
# VPIN 99% 백분위 도달 → 큰 가격 움직임 임박
def vpin_warning(current_vpin, historical_vpins):
    threshold = np.percentile(historical_vpins, 99)
    if current_vpin > threshold:
        return 'high_toxicity_alert'
```

### B. 마켓메이킹 일시 정지
```python
if vpin > critical_threshold:
    pause_market_making()      # 호가 다 취소
    wait_for_volatility_to_settle()
```

### C. 헤지 신호
```python
# VPIN 폭증 → 변동성 매수 (long volatility)
# 풋 옵션 매수 또는 인버스 ETF 매수
```

---

## 사례: 2010 Flash Crash

> VPIN이 5월 6일 폭락 직전 며칠 동안 점진 상승.
> 만약 모니터링했다면 며칠 전에 경고 가능.

---

## 한국 적용

```yaml
KOSPI200 ETF:
  - 거래량 충분 → VPIN 계산 가능
  - 평소 VPIN: 0.2~0.3
  - 위기 시: 0.5+
  
1인 봇 활용:
  - 일별 VPIN 추적
  - 0.4 초과 시 새 진입 자제
  - 0.5 초과 시 청산 + cash
```

---

## 출처

📄 Easley, López de Prado, O'Hara (2012) — *Flow Toxicity and Liquidity in a High Frequency World*
📄 Andersen & Bondarenko (2013) — *Assessing Order Flow Toxicity*

---

## 관련

- [[14_Microstructure/02-order-flow-imbalance|OFI]]
- [[12_Winning_Patterns/06-microstructure-edge|미시구조 우위]]

#vpin #toxicity #flash-crash
