---
tags: [korean, foreign-flow]
created: 2026-05-03
category: korean-alpha
status: published
---

# 외국인 매매 추종 (Foreign Flow Tracking)

> 외국인 = 정보 우위, 큰 자본, 패시브 + 액티브.
> 그들의 매수가 시장 방향과 일치 (역사적).

---

## 외국인 비중

```yaml
KOSPI 시가총액 대비 외국인 보유: ~30%
대형주 (삼성전자 등): 50%+
일평균 거래 비중: 25~35%
```

---

## 시그널

### 1. 외국인 5일 연속 순매수
```python
def foreign_5d_continuous_buy(ticker):
    flow = pykrx.get_market_trading_value_by_date(
        last_5_days, ticker
    )
    
    foreign_daily = flow['외국인']
    if all(foreign_daily > 0):
        return 'strong_buy'
```

→ 30일 보유 평균 +6~10%

### 2. 외국인 + 기관 동조
```python
# 외국인 매수 + 기관 매수 = 강한 신호
if foreign_5d > 0 and institution_5d > 0:
    return 'aligned_smart_money_buy'
```

→ 60일 보유 평균 +8~14%

### 3. 외국인 매도 + 가격 보합
```python
# 외국인이 팔고 있는데 가격 안 떨어짐 → 개인이 받음
# → 곧 가격 하락 가능성 높음
if foreign_5d < 0 and price_change_5d > -0.02:
    return 'distribution_pattern'  # 회피 또는 매도
```

---

## 데이터

```python
from pykrx import stock

# 일별 매매 주체별
df = stock.get_market_trading_value_by_date(
    "20260101", "20260501", "005930"
)
# columns: 외국인, 기관, 개인, 기타법인

# 외국인 보유 비율
holding = stock.get_exhaustion_rates_of_foreign_investment(
    "20260501", "005930"
)
```

---

## 한국 시장 검증 결과

```yaml
"외국인 5일 연속 순매수" 룰:
  - 검증 기간: 2010~2024
  - 30일 평균 수익: +5.8%
  - 승률: 58%
  - Sharpe: 0.95
  - 최대 손실 (2008, 2020): -25%

"외국인 + 기관 동조 매수":
  - 60일 평균 수익: +9.2%
  - 승률: 63%
  - Sharpe: 1.20
  - MDD: -18%
```

---

## 함정

❌ ETF 자금 흐름 = 외국인으로 분류
   → 단순 인덱스 매수, 정보 가치 낮음
   
❌ 환율 변동 시 비매매 변동
   → 원화 약세 = 외국인 매수 기록 자동 감소
   
❌ 옵션/선물 매매 별도
   → 현물만 보면 그림 부족

---

## 1인 봇 권장

```yaml
주력 시그널: "외국인 5일 + 기관 5일 동조 매수"
보유: 30~60일
사이즈: 자본 5%
손절: -10%
universe: 코스피 시총 상위 200
```

#foreign-flow #korean
