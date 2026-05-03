---
tags: [macro, commodity]
created: 2026-05-02
category: macro-tax
status: published
---

# Commodity Trading

---

## 주요 원자재

```yaml
에너지: WTI 원유, Brent, 천연가스
금속: 금, 은, 구리, 알루미늄, 니켈
농산물: 콩, 옥수수, 밀, 커피
산업: 철광석, 석탄
```

---

## 거래 방법

### 1. 선물 (Futures)
- CME, ICE 등
- 한국에선 대신증권, 키움증권 해외선물
- 큰 자본 필요 ($10K+ per contract)

### 2. ETF
```yaml
한국 상장:
  KODEX 골드선물(H): 132030
  TIGER 원유선물 Enhanced(H): 130680
  KODEX 구리선물(H)
  
미국 상장:
  GLD (금)
  USO (원유)
  DBC (종합)
```

→ 1인 봇 친화적

### 3. 마이닝 주식
- 금광 회사 (Newmont, Barrick)
- 원유 회사 (Exxon)
- 한국 종목: 거의 없음

---

## 트레이딩 전략

### A. Trend Following
```python
# 12개월 모멘텀
mom = price_now / price_252d_ago - 1
if mom > 0.10:
    return 'long'
elif mom < -0.10:
    return 'short'
```

### B. Carry Trade
```python
# Contango vs Backwardation
spot_price = 100
futures_3m = 102  # contango
futures_3m = 98   # backwardation

# Backwardation → carry positive (long)
# Contango → carry negative (avoid long)
```

### C. Seasonal Patterns
```yaml
원유: 여름 강세 (driving season)
천연가스: 겨울 강세 (heating)
농산물: 수확기 약세
금: 인도 결혼시즌 (10~11월)
```

---

## 위험

```yaml
저장 비용 (Contango):
  원유 보유 → 저장료 → 가격 하락 압력
  
공급 충격:
  지정학적 (중동, 우크라이나)
  자연재해 (허리케인, 가뭄)
  
변동성:
  주식보다 큼 (2~5배)
```

---

#commodity #futures
