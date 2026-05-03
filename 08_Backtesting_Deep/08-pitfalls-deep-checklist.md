---
tags: [backtesting, checklist, pitfalls]
created: 2026-05-02
category: backtesting
status: published
---

# 백테스팅 심화 체크리스트

> 모든 백테스트 전후로 점검. 하나라도 빠지면 결과 신뢰 X.

---

## 📋 사전 체크리스트 (Pre-Backtest)

### A. 가설 설정

- [ ] 가설을 1줄로 명확히 적었는가
- [ ] 가설의 **경제적 근거**가 있는가 (그냥 통계적 우연 X)
- [ ] 사전에 **성공/실패 기준**을 정의했는가
  - 예: "Sharpe > 1.0, MDD < -25%, OOS WFE > 0.5"
- [ ] 시도할 룰 변형 수 N을 미리 정했는가
- [ ] OOS 데이터 구간을 정해놓고 **건드리지 않을 다짐**을 했는가

### B. 데이터 품질

- [ ] 데이터 시작/끝 날짜
- [ ] 상장폐지 종목 포함 (생존편향)
- [ ] 액면분할/배당 조정 (adjusted close)
- [ ] PIT (Point-in-Time) 데이터
- [ ] 휴장일/거래정지일 처리
- [ ] 거래대금/유동성 필터 (얇은 종목 제외)

### C. 환경 설정

- [ ] 가상환경 분리
- [ ] 라이브러리 버전 고정 (requirements.txt)
- [ ] random seed 고정
- [ ] 백테스트 결과 저장 경로 정함

---

## 📋 백테스트 중 체크리스트 (During)

### D. 룰 구현

- [ ] 룰이 **현재 시점에 사용 가능한 정보만** 사용하는가
- [ ] 신호 생성 시점과 진입 시점 분리 (T 신호 → T+1 진입)
- [ ] 동시호가/시간외 처리
- [ ] 일중 청산이면 분봉 데이터 사용
- [ ] **rolling window** 함수 사용 시 `min_periods` 명시

```python
# ✅ 안전
ma = close.rolling(20, min_periods=20).mean()  # 20개 모이기 전엔 NaN

# ❌ 위험
ma = close.rolling(20).mean()  # 데이터 부족해도 평균 계산
```

### E. 거래비용

- [ ] 매수/매도 수수료 (왕복 0.015~0.05%)
- [ ] 거래세 (매도 시 0.18%)
- [ ] 슬리피지 모델 (최소 0.05%, 보수적 0.2%+)
- [ ] 큰 주문 시 시장 충격 추가
- [ ] 호가 부족 시 체결 안 됨 처리

### F. 리스크 관리

- [ ] 포지션 사이징 룰 명시
- [ ] 동시 보유 종목 한도
- [ ] 손절 룰 명시
- [ ] 자본 대비 1포지션 한도 (예: 10%)
- [ ] 일일/주간 최대 거래 횟수

---

## 📋 사후 체크리스트 (Post-Backtest)

### G. 통계적 검증

- [ ] **Sharpe Ratio** > 1.0
- [ ] **[[03_Methodology/04-deflated-sharpe-ratio|Deflated Sharpe]]** > 0.85
- [ ] **[[03_Methodology/03-backtest-overfitting|PBO]]** < 0.3
- [ ] **t-test on returns** p-value < 0.05
- [ ] **[[08_Backtesting_Deep/03-monte-carlo-permutation|Monte Carlo]]** p-value < 0.05
- [ ] (다중전략) **[[08_Backtesting_Deep/04-whites-reality-check-spa|RC/SPA]]** p-value < 0.05

### H. Robustness

- [ ] **[[08_Backtesting_Deep/01-walk-forward-analysis|Walk-Forward]]** WFE > 0.5
- [ ] **[[08_Backtesting_Deep/02-combinatorial-purged-cv|CPCV]]** path 분포 검토
- [ ] **[[08_Backtesting_Deep/07-regime-aware-backtesting|레짐별]]** SR 모두 > 0
- [ ] 파라미터 ±10% 변경해도 결과 유사
- [ ] 데이터 시작 ±1년 이동해도 결과 유사
- [ ] 종목 5% 무작위 제외해도 결과 유사

### I. 위험 지표

- [ ] **MDD** > -30% (한국 시장 보수적)
- [ ] **MDD 회복기간** < 12개월
- [ ] **Calmar Ratio** > 0.5
- [ ] **Sortino Ratio** > 1.5
- [ ] 월별 수익률 분포 (꼬리 위험 확인)

### J. 외부 비교

- [ ] vs KOSPI 단순보유 (Excess Sharpe > 0)
- [ ] vs 동일 거래 빈도 무작위 매매
- [ ] vs 같은 카테고리의 표준 전략 (예: 모멘텀 전략 표준)

### K. 외부 환경

- [ ] 자본 규모 변경 시뮬 (100만 / 1억 / 10억)
  - 큰 자본에선 시장충격으로 수익 감소
- [ ] 슬리피지 ±50% 시뮬
- [ ] 거래비용 2배 시뮬

---

## 🚨 빨간 깃발 (즉시 폐기)

다음 중 하나라도 발견 시 **전략 폐기**:

- ❌ 단일 종목/단일 거래가 전체 수익의 30%+
- ❌ 한 달 수익이 전체의 50%+
- ❌ 파라미터 ±5% 변경 시 SR 절반 이하
- ❌ 데이터 시작 1년 이동 시 SR 음수
- ❌ 거래 빈도가 비상식적 (월 100회+ 또는 연 0~2회)
- ❌ 윈레이트 90%+ (보통 데이터 누설 의심)
- ❌ MDD < -50%

---

## 📦 결과 보고 템플릿

```markdown
## 전략 백테스트 리포트

### 메타 정보
- 전략명: ___________
- 가설: ___________
- 데이터: 2015-01-01 ~ 2026-05-01 (코스피200)
- 시도한 변형: N=__
- 백테스트 일자: 2026-05-__

### 성과
- CAGR: __%
- Sharpe: __
- DSR: __
- MDD: __%
- Calmar: __

### 검증
- PBO: __
- Walk-Forward Efficiency: __
- 레짐별 SR: bull __, bear __, sideways __
- vs KOSPI: +__% (alpha)

### 한계 / 가정
- ___________
- ___________

### 결정
[ ] 페이퍼 트레이딩 진행
[ ] 추가 검증 필요
[ ] 폐기
```

---

## 관련

- [[08_Backtesting_Deep/06-seven-sins-of-backtesting|7대 죄악]]
- [[08_Backtesting_Deep/09-paper-to-live-validation|페이퍼→실거래]]

#checklist #pitfalls
