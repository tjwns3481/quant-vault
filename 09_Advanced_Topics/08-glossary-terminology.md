---
tags: [advanced, glossary, terminology]
created: 2026-05-02
category: advanced
status: published
---

# 퀀트 용어집 (한/영)

> 자주 헷갈리는 용어 + 한국어 매핑

---

## 📊 성과 지표

| 영어 | 한국어 | 의미 |
|---|---|---|
| **Sharpe Ratio** | 샤프 지수 | (수익 - 무위험) / 변동성 |
| **Sortino Ratio** | 소르티노 지수 | (수익 - 무위험) / 하방 변동성 |
| **Calmar Ratio** | 칼마 지수 | 연수익 / MDD |
| **Information Ratio** | 정보 비율 | 초과수익 / 추적오차 |
| **Treynor Ratio** | 트레이너 지수 | (수익 - 무위험) / 베타 |
| **Maximum Drawdown (MDD)** | 최대낙폭 | 고점 대비 저점 하락률 |
| **CAGR** | 연복리 수익률 | (1+R)^(1/n) - 1 |
| **Win Rate** | 승률 | 수익 거래 / 전체 거래 |
| **Payoff Ratio** | 손익비 | 평균 수익 / 평균 손실 |
| **Profit Factor** | 손익 팩터 | 총 수익 / 총 손실 |
| **Recovery Factor** | 회복 팩터 | 순수익 / MDD |

---

## 🎯 통계 / 검증

| 영어 | 한국어 | 의미 |
|---|---|---|
| **Backtest** | 백테스트 | 과거 데이터 시뮬레이션 |
| **Out-of-Sample (OOS)** | 표본외 | 학습에 안 쓴 데이터 |
| **In-Sample (IS)** | 표본내 | 학습 데이터 |
| **Cross-Validation** | 교차검증 | K-fold 등 |
| **Walk-Forward Analysis** | 워크포워드 분석 | 시간 슬라이딩 검증 |
| **Overfitting** | 과적합 | 학습 데이터에만 fit |
| **Look-Ahead Bias** | 미래정보 누설 | 미래 데이터 사용 오류 |
| **Survivorship Bias** | 생존편향 | 살아남은 종목만 |
| **Snooping** | 데이터 스누핑 | 다중 시도 부풀림 |
| **Deflated Sharpe (DSR)** | 보정 샤프 | 다중시도 보정 |
| **PBO** | 백테스트 과적합 확률 | Probability of Backtest Overfitting |
| **Permutation Test** | 순열 검정 | Monte Carlo 무작위 |

---

## 📈 데이터 / 차트

| 영어 | 한국어 | 의미 |
|---|---|---|
| **OHLCV** | 시고저종 + 거래량 | Open/High/Low/Close/Volume |
| **Tick Data** | 틱 데이터 | 거래 단위별 |
| **Bar / Candle** | 봉 / 캔들 | 일정 기간 OHLC |
| **Bid / Ask** | 매수호가 / 매도호가 | 호가 |
| **Spread** | 스프레드 | Ask - Bid |
| **Limit Order Book (LOB)** | 호가창 | 호가 목록 |
| **Slippage** | 슬리피지 | 의도 가격 - 실제 체결 |
| **Liquidity** | 유동성 | 거래 가능 정도 |
| **Volatility** | 변동성 | 가격 변동 크기 |
| **Realized Volatility** | 실현 변동성 | 과거 데이터 기반 |
| **Implied Volatility** | 내재 변동성 | 옵션 가격 기반 |
| **Drawdown** | 낙폭 | 고점 대비 하락 |

---

## 🤖 ML / AI

| 영어 | 한국어 | 의미 |
|---|---|---|
| **Feature** | 피처 / 특징 | 입력 변수 |
| **Label** | 라벨 / 레이블 | 정답 (예측 대상) |
| **Triple-Barrier** | 삼중장벽 | 라벨링 방법 |
| **Meta-Labeling** | 메타라벨링 | 2차 라벨 |
| **Purged K-Fold** | 정제 K-Fold | 시계열 CV |
| **Embargo** | 격리 | CV 후 일정기간 제외 |
| **Random Forest** | 랜덤 포레스트 | 트리 앙상블 |
| **Gradient Boosting** | 그래디언트 부스팅 | XGBoost, LightGBM |
| **LSTM** | 장단기 메모리 | RNN 변형 |
| **Transformer** | 트랜스포머 | Attention 기반 |
| **Reinforcement Learning** | 강화학습 | 정책 학습 |
| **PPO** | 근접 정책 최적화 | RL 알고리즘 |

---

## 💰 매매 / 자본

| 영어 | 한국어 | 의미 |
|---|---|---|
| **Long / Short** | 매수 / 매도 (공매도) | 포지션 방향 |
| **Position Sizing** | 포지션 사이징 | 베팅 크기 결정 |
| **Stop Loss** | 손절 | 손실 한도 |
| **Take Profit** | 익절 | 수익 실현 |
| **Trailing Stop** | 추적 손절 | 고점 대비 하락 |
| **Leverage** | 레버리지 | 자기자본 대비 |
| **Margin** | 증거금 | 신용/대주 담보 |
| **Kelly Criterion** | 켈리 공식 | 최적 베팅 비율 |
| **Risk-Adjusted Return** | 위험조정수익 | Sharpe 등 |

---

## 🇰🇷 한국 시장 용어

| 한국어 | 영어 | 의미 |
|---|---|---|
| 동시호가 | Single Price Auction | 시초/종가 결정 |
| 시간외 단일가 | After-hours Single Price | 시간외 매매 |
| 가격제한폭 | Price Limit | 일일 ±30% |
| 상한가 / 하한가 | Daily Limit Up / Down | 가격제한 도달 |
| 서킷브레이커 | Circuit Breaker | 일시 정지 |
| 네 마녀의 날 | Quadruple Witching | 선물옵션 동시만기 |
| 외인 / 외국인 | Foreign Investor | 외국 자본 |
| 기관 | Institution | 기관 투자자 |
| 개인 | Retail | 개인 투자자 |
| 대주거래 | Stock Lending | 공매도 차입 |
| 신용거래 | Margin Trading | 증권사 자금 |
| 단주 | Odd Lot | 1주 미만 |
| 권리락 | Ex-Rights | 신주인수권락 |
| 배당락 | Ex-Dividend | 배당락 |
| 액면분할 | Stock Split | 주식 분할 |
| 액면병합 | Reverse Split | 주식 병합 |
| 무상증자 | Bonus Issue | 무상 신주 |
| 유상증자 | Rights Offering | 유상 신주 |
| 자사주 | Treasury Stock | 회사 자기 주식 |

---

## 🏛 금융 인프라

| 영어 | 한국어 | 의미 |
|---|---|---|
| **Exchange** | 거래소 | KRX, NYSE 등 |
| **Broker** | 증권사 | 매개 회사 |
| **Clearing House** | 청산소 | 결제 보증 |
| **Custodian** | 수탁기관 | 자산 보관 |
| **Market Maker** | 마켓메이커 | 호가 제공자 |
| **HFT** | 초단타 매매 | High-Frequency Trading |
| **Co-location** | 코로케이션 | 거래소 옆 서버 |
| **Latency** | 지연시간 | 신호→체결 |

---

## 🎓 학술

| 영어 | 한국어 | 의미 |
|---|---|---|
| **CAPM** | 자본자산가격결정모델 | β 기반 모델 |
| **Efficient Market Hypothesis (EMH)** | 효율적 시장 가설 | 시장이 효율적 |
| **Random Walk** | 랜덤 워크 | 가격 = 무작위 |
| **Martingale** | 마팅게일 | 미래 기댓값 = 현재 |
| **Stationarity** | 정상성 | 시계열 통계적 안정 |
| **Cointegration** | 공적분 | 두 시계열 장기 균형 |
| **GARCH** | 일반화 자기회귀 조건부 이분산 | 변동성 모델 |
| **HMM** | 은닉 마르코프 모델 | 레짐 식별 |
| **PCA** | 주성분 분석 | 차원 축소 |

---

## 📊 시장 미시구조

| 영어 | 한국어 | 의미 |
|---|---|---|
| **VPIN** | 거래량 동기 정보비대칭 | Volume-Synchronized PIN |
| **Kyle's Lambda** | 카일 람다 | 가격 영향 측정 |
| **Order Flow** | 주문 흐름 | 매수/매도 균형 |
| **Adverse Selection** | 역선택 | 정보 우위자 손실 |
| **Toxic Flow** | 독성 흐름 | 정보 우위 주문 |

---

## 자주 헷갈리는 것

### 변동성
- **Realized Vol** = 과거 실제 변동성
- **Implied Vol** = 옵션 가격에서 추출 (미래 예상)
- **Historical Vol** = Realized와 동의

### 수익률
- **Simple Return** = (P_t - P_{t-1}) / P_{t-1}
- **Log Return** = ln(P_t / P_{t-1}) ← 분석엔 이게 더 좋음

### Sharpe vs Information
- **Sharpe** = (R - R_f) / σ ← 무위험 대비
- **Information** = (R - R_b) / σ_excess ← 벤치마크 대비

### Beta vs Correlation
- **β = Cov(R,M) / Var(M)** ← 시장 민감도 (스케일 있음)
- **ρ = Cov(R,M) / (σ_R · σ_M)** ← 상관 (-1~1)

---

## 관련

- [[00_INDEX|메인 INDEX]]
- [[09_Advanced_Topics/00-advanced-map|Advanced 맵]]

#glossary #terminology
