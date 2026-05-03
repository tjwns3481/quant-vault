---
tags: [advanced, factor-investing, fama-french]
created: 2026-05-02
category: advanced
status: published
---

# 팩터 투자 깊이 (Factor Investing)

> "왜 종목 X가 종목 Y보다 수익이 좋은가" 학술적 답변.

---

## 발전사

```
1964 — CAPM (Sharpe, Lintner)         단일 팩터: 시장
1992 — Fama-French 3-Factor           + size, value
2015 — Fama-French 5-Factor           + profitability, investment
1993 — Carhart 4-Factor               + momentum
2014 — Hou-Xue-Zhang Q-Factor         이론 기반
2020+ — 수백 개 팩터 (factor zoo)       대부분 무효
```

---

## Fama-French 3-Factor (1992)

```
R_i - R_f = α_i + β_M·(R_m - R_f) + β_SMB·SMB + β_HML·HML + ε
```

| 팩터 | 의미 | 계산 |
|---|---|---|
| **MKT** | 시장 초과수익 | R_m - R_f |
| **SMB** | Small Minus Big | 소형주 - 대형주 |
| **HML** | High Minus Low | 가치주 - 성장주 (B/M 기준) |

→ 종목 수익을 3개 팩터로 분해

---

## Fama-French 5-Factor (2015)

3-factor에 추가:

| 팩터 | 의미 |
|---|---|
| **RMW** | Robust Minus Weak (수익성 high - low) |
| **CMA** | Conservative Minus Aggressive (투자 보수 - 적극) |

→ "퀄리티 팩터"라고도 불림

📄 Fama, French (2015) — *A Five-Factor Asset Pricing Model* (JFE)

### 2024년 비판 (Robeco)

🌐 [Robeco — 5-Factor Major Concerns](https://www.robeco.com/en-int/insights/2024/10/fama-french-5-factor-model-five-major-concerns)

1. **모멘텀 무시** — 가장 중요한 팩터 누락
2. **저변동성 anomaly 무시**
3. **Investment factor 약함** — Fama 본인도 "less robust"
4. **Profitability와 Investment 상관 높음** — 중복
5. **Out-of-sample 약함** — 실증 약화

→ **6-factor (5 + Momentum) 권장**

---

## Carhart 4-Factor (Momentum 추가)

```
R_i = α + β_M·MKT + β_S·SMB + β_H·HML + β_M·UMD + ε

UMD = Up Minus Down (12개월 모멘텀 high - low)
```

📄 Carhart (1997) — *On Persistence in Mutual Fund Performance*

### 모멘텀의 강력함
- 1927~2025 거의 모든 기간에서 작동
- 한국 시장에서도 유효
- 단, 2009년/2020년 같은 V자 반등에서 박살

---

## 주요 팩터 종합 (실전)

### Style Factors
| 팩터 | 정의 | 가설 |
|---|---|---|
| **Value** | 저PER, 저PBR | 저평가 → 회귀 |
| **Momentum** | 12-1개월 수익 | 추세 지속 |
| **Quality** | 고ROE, 안정 이익 | 우량주 우월 |
| **Low-Vol** | 저변동성 | 변동성 anomaly |
| **Size** | 소형주 | 위험 프리미엄 |
| **Carry** | 배당수익률 | yield 추구 |

### Macro Factors
- 금리 (interest rate sensitivity)
- 인플레이션
- 환율
- 유가
- 신용 스프레드

---

## Smart Beta / Multi-Factor

### Smart Beta ETF (시장 표준)
- iShares MSCI USA Quality (QUAL)
- iShares MSCI USA Momentum (MTUM)
- Invesco S&P 500 Low Volatility (SPLV)
- KODEX 모멘텀Plus (한국)
- KODEX 가치주 (한국)

### 한국 Smart Beta
```
KODEX 200 가치저변동 (251600)
KODEX 200 모멘텀Plus (252610)
TIGER 모멘텀 (147970)
```

---

## 팩터 시그널 구현 (Python)

```python
def momentum_signal(prices, lookback=252, skip=20):
    """12-1개월 모멘텀"""
    return prices.shift(skip) / prices.shift(lookback) - 1

def value_signal(per, pbr):
    """가치 — 낮은 PER/PBR 선호"""
    return -1 * (per.rank(pct=True) + pbr.rank(pct=True)) / 2

def quality_signal(roe, fcf_to_assets, debt_to_equity):
    """퀄리티 — 고ROE + 고FCF + 저부채"""
    return (roe.rank(pct=True) + 
            fcf_to_assets.rank(pct=True) - 
            debt_to_equity.rank(pct=True)) / 3

def low_vol_signal(returns, window=120):
    """저변동성"""
    return -1 * returns.rolling(window).std()

# 다중 팩터 결합
def combined_score(prices, fundamentals):
    factors = pd.DataFrame()
    factors['momentum'] = momentum_signal(prices)
    factors['value'] = value_signal(fundamentals.per, fundamentals.pbr)
    factors['quality'] = quality_signal(...)
    factors['low_vol'] = low_vol_signal(returns)
    
    # Z-score 정규화 후 평균
    z_scores = factors.apply(lambda x: (x - x.mean()) / x.std())
    return z_scores.mean(axis=1)
```

---

## Factor Timing (위험)

> "지금 어떤 팩터가 작동할까?"

❌ **대부분 실패함**
- 학계 합의: factor timing은 거의 불가능
- 다중 팩터 정적 배분이 최선

✅ **할 수 있는 것**
- 거시 레짐과 팩터 상관 모니터링
- 극단적 레짐 (변동성 폭증)에서 일부 비중 조정

---

## 한국 시장 팩터 작동 현황

```yaml
Value (저PBR):    역사적 강함, 2018~2024 약화 후 다시 회복
Momentum:        강함 (글로벌과 일치)
Quality:         강함, 특히 외국인 매수 증가 시
Low-Vol:         약함 (한국은 변동성 anomaly 약함)
Size:            소형주 효과 약함 (유동성 함정)
```

---

## 출처

📄 Fama, French (1992) — *The Cross-Section of Expected Stock Returns*
📄 Fama, French (2015) — *A Five-Factor Asset Pricing Model*
📄 Carhart (1997) — *On Persistence in Mutual Fund Performance*
📄 Hou, Xue, Zhang (2014) — *Digesting Anomalies*
🌐 [Robeco — 5-Factor Concerns 2024](https://www.robeco.com/en-int/insights/2024/10/fama-french-5-factor-model-five-major-concerns)
🌐 [CFA Institute — Low-Vol Factor](https://rpc.cfainstitute.org/blogs/enterprising-investor/2024/the-low-volatility-factor-and-occams-razor)
🌐 [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) — 팩터 데이터 무료

---

## 관련

- [[02_Algorithms/03-alpha-factor-ml|알파 팩터 ML]]
- [[09_Advanced_Topics/01-portfolio-optimization|Portfolio]]

#fama-french #factor-investing
