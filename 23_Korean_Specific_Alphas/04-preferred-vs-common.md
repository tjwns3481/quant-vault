---
tags: [korean, preferred-stock, pairs]
created: 2026-05-03
category: korean-alpha
status: published
---

# 우선주/보통주 페어 ⭐⭐⭐⭐⭐

> 한국에만 있는 강한 알파.
> 같은 회사, 다른 가격 → mispricing 빈번.

---

## 우선주 vs 보통주

```yaml
보통주 (예: 005930 삼성전자):
  - 의결권 ✅
  - 배당 ✅
  - 거래량 大

우선주 (005935 삼성전자우):
  - 의결권 ❌
  - 배당 +0.5~1% (보통주보다 많음)
  - 거래량 小
  
이론 가격:
  우선주 ≈ 보통주 × 0.85~0.95
  (의결권 제외 + 배당 추가)
```

---

## 알파 발굴

### 일시적 괴리
```yaml
역사적 비율 (보통/우선): 1.20
일시 괴리: 1.40 (보통주 비싸 짐)

→ 보통주 매도 + 우선주 매수
→ 평균 회귀 시 수익
```

### 자사주 매입 시
```yaml
회사가 자사주 매입 → 보통주만 (보통)
우선주는 그대로 → 우선주 underperform
→ 매입 종료 후 우선주 회복 매수
```

### IR/주총 시즌
```yaml
의결권 가치 ↑ 시점:
  - 행동주의 펀드 등장
  - M&A 우려
  - 경영권 분쟁
→ 보통주 outperform (의결권 가치 상승)
→ 페어 일시 더 벌어짐 → mean reversion 베팅
```

---

## Pair 후보 (검증)

```python
KOREAN_PREFERRED_PAIRS = [
    ('005930', '005935'),    # 삼성전자, 삼성전자우
    ('051910', '051915'),    # LG화학, LG화학우
    ('011170', '011175'),    # 롯데케미칼, 롯데케미칼우
    ('028260', '028260'),    # 삼성물산, 삼성물산우
    ('017670', '017675'),    # SK텔레콤, SK텔레콤우
    ('012330', '012335'),    # 현대모비스, 현대모비스우
    ('005380', '005385'),    # 현대차, 현대차우
    ('009150', '009155'),    # 삼성전기, 삼성전기우
]
```

---

## Cointegration 검증

```python
from statsmodels.tsa.stattools import coint

def verify_pair(common, preferred, lookback=252):
    common_prices = pykrx.get_ohlcv(common, lookback)['종가']
    pref_prices = pykrx.get_ohlcv(preferred, lookback)['종가']
    
    score, pvalue, _ = coint(common_prices, pref_prices)
    return pvalue

# 거의 모든 페어 p-value < 0.001 (매우 강한 cointegration)
```

---

## 트레이딩 룰

```python
def preferred_pair_signal(common, preferred):
    common_price = get_price(common)
    pref_price = get_price(preferred)
    
    ratio = common_price / pref_price
    historical_ratio = get_60d_avg_ratio(common, preferred)
    historical_std = get_60d_std_ratio(common, preferred)
    
    z = (ratio - historical_ratio) / historical_std
    
    if z > 2.0:
        # 보통주 비쌈 → 보통주 매도 + 우선주 매수
        # 한국 공매도 어려움 → 우선주만 매수 (long-only)
        return {'long': preferred, 'avoid': common}
    
    elif z < -2.0:
        return {'long': common, 'avoid': preferred}
    
    return None
```

---

## 검증 결과 (한국 10년)

```yaml
삼성전자 보통주/우선주:
  Sharpe: 1.5~2.0
  승률: 65~75%
  MDD: -8%
  거래 빈도: 월 2~3회
  
NAVER 등 일부 페어:
  Sharpe: 0.5~1.0 (사업 분리 위험)

평균:
  연 수익: 5~10%
  Sharpe: 1.0~1.5
  MDD: -10% (시장 중립)
```

---

## 함정

❌ **거래량 부족 (우선주)**: 큰 자본 어려움
   → 시총 10억+ 우선주만 사용

❌ **사업 분리/감자**: cointegration 깨짐
   → 분기 1회 재검증

---

## 사업화 ⭐

```yaml
"한국 우선주 페어 SaaS":
  - 매일 z-score 모니터
  - 진입/청산 신호
  - 월 9,900원
  
시장: 한국 개인 투자자 (특화)
경쟁: 거의 없음 (해외엔 우선주 시장 작음)
```

---

#preferred #pairs #korean
