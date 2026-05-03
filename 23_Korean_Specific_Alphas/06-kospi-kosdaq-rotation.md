---
tags: [korean, rotation, kospi-kosdaq]
created: 2026-05-03
category: korean-alpha
status: published
---

# 코스피-코스닥 회전 (Rotation)

---

## 두 시장의 차이

```yaml
KOSPI:
  대형주 중심
  외국인 비중 高
  변동성 中
  유동성 大

KOSDAQ:
  중소형주 중심
  개인 비중 高 (80%+)
  변동성 高
  성장주 / 바이오 / 게임
```

---

## Rotation 패턴

### 시장 환경별
```yaml
강세장 초기:
  KOSPI 대형주 먼저
  → 외국인 매수
  
강세장 중기:
  KOSDAQ 중소형주 outperform
  → 개인 매수 가세
  
강세장 말기:
  KOSDAQ 광기 (개인 폭증)
  → distribution 시작
  
약세장:
  KOSPI 우선 회복 (외국인 우선 매수)
  KOSDAQ 더 깊게 추락
```

---

## 시그널

### 1. KOSDAQ/KOSPI 비율
```python
def kosdaq_kospi_ratio_signal():
    ratio = kosdaq_index / kospi_index
    historical_avg = ratio.rolling(252).mean()
    
    if ratio > historical_avg * 1.15:
        return 'kosdaq_overheated'  # 광기 → 곧 약세
    elif ratio < historical_avg * 0.85:
        return 'kosdaq_undervalued'  # 회복 가능성
```

### 2. KOSPI 외국인 매수 → KOSDAQ에 시간차
```python
# 외국인 KOSPI 매수 후 4~8주 KOSDAQ outperform
def lagged_rotation_signal():
    foreign_kospi_4w = pykrx.get_foreign_flow('KOSPI', 4w)
    if foreign_kospi_4w > 0 and time_since > 4w:
        return 'kosdaq_long_now'
```

### 3. 신용잔고 (Margin Debt)
```yaml
KOSDAQ 신용잔고 사상 최대:
  → 개인 단타 광기 → 곧 폭락 가능
  
신용잔고 폭락 후 안정:
  → 매수 기회
```

---

## 트레이딩 전략

```python
def market_rotation_strategy():
    regime = classify_market_regime()
    
    if regime == 'early_bull':
        return long_kospi_etf()  # KODEX 200
    elif regime == 'mid_bull':
        return long_kosdaq_etf()  # KOSDAQ 150 ETF
    elif regime == 'late_bull':
        return reduce_kosdaq_or_short_via_inverse()
    elif regime == 'bear':
        return cash_or_inverse()
```

---

#rotation #kospi-kosdaq
