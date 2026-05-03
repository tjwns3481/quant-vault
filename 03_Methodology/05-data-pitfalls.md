---
tags: [methodology, data, pitfalls]
created: 2026-05-02
category: methodology
status: published
---

# 데이터의 5대 함정

> 대부분의 1인 퀀트는 이걸 모르고 백테스트해서 실거래에서 박살남.

---

## 1. 생존편향 (Survivorship Bias)

### 문제
- 현재 상장된 종목만 가지고 백테스트
- 상장폐지된 종목은 데이터에 없음
- → 수익률 부풀려짐 (실제로는 폐지된 종목이 -100%)

### 사례
- 2000년 코스닥 버블 종목 중 90% 폐지됨
- 폐지 종목 빼고 백테스트 → 같은 전략 +50% vs 실제 -10%

### 해결
- 상장폐지 종목 포함 데이터 사용
- 한국: KRX 직접 수집 또는 상용 데이터 (Quantiwise, FnGuide)
- 미국: CRSP, Norgate Data

---

## 2. Look-Ahead Bias (미래 정보 누설)

### 문제
- 12월 발표된 4분기 실적을 11월 시뮬레이션에 사용
- "PER" 같은 지표가 발표일 기준이 아닌 회계 기준 사용

### 해결
- **Point-in-Time (PIT) 데이터** 사용
- 모든 데이터에 `announcement_date` 컬럼 포함
- 백테스트 시: `as_of_date < announcement_date` 필터

```python
# ❌ 틀림
df['per'] = df['price'] / df['eps_2026Q1']  # 미래 EPS

# ✅ 맞음
df['per'] = df['price'] / df['eps_last_announced']  # 발표된 것만
```

---

## 3. Snooping Bias (다중 시도 부풀림)

### 문제
- 같은 데이터로 1000번 가설 테스트 → 우연히 잘 나온 거 채택
- "이 룰 통하네!" 착각

### 해결
- [[03_Methodology/03-backtest-overfitting|PBO]] 측정
- [[03_Methodology/04-deflated-sharpe-ratio|DSR]] 사용
- Out-of-sample 데이터 절대 사전 노출 금지

---

## 4. 거래비용 / 슬리피지 무시

### 문제
- 백테스트: "9시 30분 정확히 시가 매수"
- 실제: 호가 미끄러짐 + 수수료 + 세금

### 보수적 가정
| 항목 | 비율 |
|---|---|
| 수수료 (왕복) | 0.015 ~ 0.025% |
| 슬리피지 (소형주) | 0.1 ~ 0.5% |
| 거래세 (매도) | 0.18% (코스피) / 0.18% (코스닥) |
| **총 비용** | **0.3 ~ 0.7%** |

→ 백테스트에 반드시 0.3% 이상 차감

---

## 5. 레짐 체인지 (Regime Change)

### 문제
- 상승장 학습 → 하락장 박살
- 저금리장 학습 → 고금리장 박살
- 2008, 2020(코로나), 2022(인플레) 같은 레짐 변화

### 해결
- 다양한 레짐 포함 데이터로 검증
- 레짐별 분리 백테스트 (상승/하락/횡보)
- 레짐 분류기 추가 (HMM, 변동성 클러스터)

```python
# 레짐 정의 예시
regime = pd.cut(
    realized_vol_60d,
    bins=[0, 0.15, 0.30, 1.0],
    labels=['low_vol', 'med_vol', 'high_vol']
)

# 레짐별 성능 분리 평가
for r in regime.unique():
    sharpe_in_regime = compute_sharpe(returns[regime == r])
```

---

## 체크리스트

매 백테스트 시작 전:

- [ ] 상장폐지 종목 포함된 데이터인가
- [ ] 모든 지표가 PIT 기준인가
- [ ] 시도한 전략 변형 수 기록했는가
- [ ] 거래비용 0.3%+ 반영했는가
- [ ] 다양한 레짐 데이터에 fit하는가
- [ ] Out-of-sample 데이터를 미리 안 봤는가

---

## 관련

- [[03_Methodology/03-backtest-overfitting|PBO]]
- [[03_Methodology/04-deflated-sharpe-ratio|DSR]]

#data #pitfalls
