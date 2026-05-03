---
tags: [advanced, options, derivatives]
created: 2026-05-02
category: advanced
status: published
---

# 옵션 매매 기본

> 한국 KOSPI200 옵션 + 개별주식 옵션 (제한적).
> 1인 퀀트의 헤징/수익 도구.

---

## 옵션 기초

### 정의
```
Call Option (콜):
  매수자가 행사가(Strike)에 자산을 살 권리
  → 가격 상승에 베팅

Put Option (풋):
  매수자가 행사가(Strike)에 자산을 팔 권리  
  → 가격 하락에 베팅 또는 헤지
```

### Pay-off (만기)
```
Long Call:  max(S_T - K, 0) - premium
Long Put:   max(K - S_T, 0) - premium

Short Call:  -max(S_T - K, 0) + premium  ← 무한 손실 위험
Short Put:   -max(K - S_T, 0) + premium  ← 큰 손실 위험
```

---

## Black-Scholes 모델 (1973)

> 옵션 가격결정의 표준 모델. 노벨상.

### 공식 (콜)
```
C = S₀·N(d₁) - K·e^(-rT)·N(d₂)

d₁ = [ln(S₀/K) + (r + σ²/2)T] / (σ√T)
d₂ = d₁ - σ√T

S₀ = 현재 기초자산 가격
K  = 행사가
r  = 무위험 이자율
T  = 만기까지 시간 (년)
σ  = 변동성
N  = 표준정규 누적분포
```

### Python
```python
from scipy.stats import norm
import numpy as np

def black_scholes_call(S, K, T, r, sigma):
    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    return S*norm.cdf(d1) - K*np.exp(-r*T)*norm.cdf(d2)
```

---

## Greeks (그릭스)

> 옵션 가격의 민감도

| 그릭 | 의미 | 콜 | 풋 |
|---|---|---|---|
| **Delta (Δ)** | 기초자산 1단위 변화 시 | 0~1 | -1~0 |
| **Gamma (Γ)** | Delta의 변화 | + | + |
| **Theta (Θ)** | 시간 감소 | - | - |
| **Vega (ν)** | 변동성 1% 변화 | + | + |
| **Rho (ρ)** | 금리 1% 변화 | + | - |

### 실전 활용
```
Delta Hedging:
  Long Call (Δ=0.6) → Short 0.6 stock으로 델타 중립
  
Gamma Scalping:
  변동성 < 실제 변동성 시 → Long Gamma 수익
  
Theta 매도:
  시간 가치 빠지는 걸로 수익 → 풋/콜 매도 (큰 위험)
```

---

## 변동성 매매

### 1. Long Volatility
```
Strategy: Long Straddle (콜+풋 동시 매수)
View: 변동성 폭증 예상 (방향 모름)
Pay-off: V자 모양

위험: 시간 가치 감소 (Theta 음수)
```

### 2. Short Volatility
```
Strategy: Short Straddle / Iron Condor
View: 변동성 작음 예상
Pay-off: 종 모양

위험: 변동성 폭증 시 무제한 손실 → 절대 권장 X (개인)
```

### 3. Calendar Spread
```
Long 1월 만기 콜 + Short 12월 만기 콜 (같은 행사가)
View: 단기 변동성 < 장기 변동성
```

---

## 한국 옵션 시장

### KOSPI200 옵션
- 가장 활발 (세계 거래량 상위)
- 만기: 매월 둘째 목요일
- 행사가 단위: 2.5포인트
- 세금: 양도세 22%

### 개별주식 옵션
- 매우 비활성 (몇 종목만)
- 사실상 KOSPI200만 의미 있음

### 미니 옵션
- KOSPI200 미니 (1/5 사이즈)
- 개인 접근성 좋음

---

## 1인 퀀트 옵션 활용

### ✅ 추천
1. **포트폴리오 헤지**: KOSPI200 풋 매수 (보험)
2. **변동성 매매**: VIX-style 분석 후 Long Straddle
3. **Covered Call**: 보유 주식 + 풋 매도 (제한적 수익)

### ❌ 비추천 (개인)
1. **Naked Short Option**: 무한 손실 위험
2. **Iron Condor 단독**: 꼬리 위험 큼
3. **고배수 레버리지 옵션**

---

## 옵션 백테스트의 함정

### 추가 함정
- **Bid-Ask Spread 큼** (5~10%, 주식의 100배+)
- **유동성 부족** (행사가 멀면 거의 없음)
- **시간 감소** (매일 옵션 가치 감소)
- **변동성 미소 (Volatility Smile)** 무시 시 가격 잘못

### 권장
- 옵션 백테스트는 **분/일별 호가 데이터** 필수
- 종가 데이터로 백테스트는 부정확

---

## 도구

### Python
- **py_vollib**: Black-Scholes + Greeks
- **QuantLib-Python**: 종합 옵션 가격결정
- **mibian**: 단순 BSM 계산

### 데이터
- KRX 파생상품 시장 (유료)
- IBKR (해외 옵션)

---

## 핵심 책

📕 Hull — *Options, Futures, and Other Derivatives* (옵션 학습 표준)
📕 Natenberg — *Option Volatility & Pricing* (실전)
📕 Sinclair — *Option Trading* (변동성 매매)

---

## 주의 사항 ⚠️

> 옵션은 1인 퀀트의 **first project로 부적합**.
>
> 이유:
> 1. 학습 곡선 가파름
> 2. 데이터 비싸고 부족
> 3. 실수 시 큰 손실
> 4. 한국 시장 유동성 제한
>
> → 주식 알파 팩터 ML 충분히 익힌 후 (1년+) 진입 권장

---

## 관련

- [[09_Advanced_Topics/00-advanced-map|Advanced 맵]]
- [[09_Advanced_Topics/02-risk-management|Risk Management]]

#options #derivatives #black-scholes
