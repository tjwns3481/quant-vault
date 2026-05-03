---
tags: [backtesting, sins, lopez-de-prado]
created: 2026-05-02
category: backtesting
status: published
---

# 백테스팅의 7대 죄악 (Seven Sins of Backtesting)

> 대부분의 1인 퀀트가 99% 시점에 실패하는 이유.

📄 [Pseudo-Mathematics and Financial Charlatanism (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2308659)
📕 López de Prado — *Advances in Financial Machine Learning*

---

## 죄악 1: Survivorship Bias (생존편향)

### 죄
- 현재 상장된 종목만으로 백테스트
- 상장폐지 종목 빼면 → 수익률 크게 부풀려짐

### 사례
```
2000년 코스닥 버블기 종목 중 90%+ 폐지
폐지 종목 빠진 데이터로 백테스트:
  실제: 평균 -10%
  계산: 평균 +30%
```

### 해결
- Delisted 종목 포함 데이터
- KRX 직접 수집 / 상용 데이터 (Quantiwise, FnGuide)

→ [[03_Methodology/05-data-pitfalls#1. 생존편향]]

---

## 죄악 2: Look-Ahead Bias (미래 정보 누설)

### 죄
- 12월 발표된 4분기 실적을 11월 시뮬레이션에 사용
- "2025-Q1 PER" 같은 데이터를 발표 시점 무시하고 사용

### 해결
- **Point-in-Time (PIT)** 데이터만
- `as_of_date < announcement_date` 필터

```python
# ❌ 죄
df['per'] = df['price'] / df['eps_2025q4']

# ✅ 안전
df['per'] = df['price'] / df['eps_last_announced_at_date']
```

---

## 죄악 3: Storytelling (사후 합리화)

### 죄
- "이 룰이 통한 이유는 ~~ 때문이다" (백테스트 후 설명)
- 가설 → 검증이 아니라 검증 → 가설 (역순)

### 해결
- **사전 등록 (Pre-registration)**: 백테스트 전 가설/룰/지표 문서화
- 가설을 깨도 OK. 하지만 사후에 합리화 X

---

## 죄악 4: Data Mining / Snooping (다중 시도 부풀림)

### 죄
- 1000개 변형 시도 → 우연히 좋은 거 채택
- 같은 데이터에 가설 100번 테스트

### 해결
- 시도 횟수 N 기록
- [[03_Methodology/04-deflated-sharpe-ratio|DSR]] 계산
- [[08_Backtesting_Deep/04-whites-reality-check-spa|RC/SPA Test]]
- 시도들을 OOS 데이터로 옮길 때 보수적

---

## 죄악 5: Transaction Costs Ignored (거래비용 무시)

### 죄
- 슬리피지 0% 가정
- 매수 = 시가 정확히
- 거래세/수수료 무시

### 해결
- 보수적 비용 가정 (한국 0.3~0.7% 왕복)
- 슬리피지 모델 ([[08_Backtesting_Deep/05-execution-slippage-models]])
- 거래량 대비 큰 주문은 추가 임팩트

---

## 죄악 6: Outliers / Single Period Reliance (이상치 의존)

### 죄
- 단일 큰 수익으로 평균 부풀려짐
- "2020년 코로나 회복기"에만 통한 전략

### 해결
- **위험 조정 수익** 사용 (Sharpe, Sortino, Calmar)
- 분기/연도별 분리 평가
- 상위 5% 거래 빼고도 수익 나는지 확인

```python
returns_no_outlier = returns[(returns > returns.quantile(0.05)) & 
                             (returns < returns.quantile(0.95))]
sharpe_robust = sharpe(returns_no_outlier)
```

---

## 죄악 7: Shorting Without Reality (숏 비용 무시)

### 죄
- 공매도 비용 (대차료, 가용물량) 무시
- 음의 거래세 / 업틱 룰 무시
- 한국에선 사실상 개인은 코스피200만 가능

### 해결
- 한국에서 일반 주식 숏: **시뮬레이션만, 실거래 X**
- 인버스 ETF로 대체 (예: KODEX 200 인버스)
- 숏 비용 명시 (대차료 연 5~30%)

---

## 추가: 8번째 죄악 — Regime Bias

### 죄
- 학습 기간이 한 레짐만 (예: 2010~2020 저금리 상승장)
- 다른 레짐에서 박살

### 해결
- 다양한 레짐 포함 (2008, 2018, 2020, 2022)
- 레짐별 분리 평가
- → [[08_Backtesting_Deep/07-regime-aware-backtesting|Regime-Aware]]

---

## 7대 죄악 체크리스트

```yaml
체크리스트 (백테스트 시작 전):
  - [ ] Delisted 종목 포함 (생존편향)
  - [ ] PIT 데이터만 사용 (look-ahead)
  - [ ] 가설 사전 문서화 (storytelling)
  - [ ] 시도 횟수 기록 (data mining)
  - [ ] 거래비용 0.3%+ 반영
  - [ ] Sharpe + 분기별 평가 (outlier)
  - [ ] 숏 가능 여부 / 비용 (한국 현실)
  - [ ] 다양한 레짐 포함 (regime bias)

체크리스트 (백테스트 종료 후):
  - [ ] DSR > 1.0
  - [ ] PBO < 0.3
  - [ ] WFE > 0.5
  - [ ] 분기별 SR 분포 안정
  - [ ] 상위 5% 트레이드 제외해도 수익
```

---

## López de Prado의 3대 법칙 (재강조)

> 1. 백테스팅은 연구 도구가 아니다. **피처 중요도가 연구 도구**다.
> 2. 연구하면서 백테스팅은 **음주운전**과 같다.
> 3. 모든 백테스트는 **모든 시도와 함께** 보고하라.

---

## 출처

📄 [Pseudo-Mathematics and Financial Charlatanism — Bailey, Borwein, Lopez de Prado, Zhu (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2308659)
🌐 [Reasonable Deviations — AFML 노트](https://reasonabledeviations.com/notes/adv_fin_ml/)
🌐 [Portfolio Optimization Book — Dangers of Backtesting](https://portfoliooptimizationbook.com/book/8.3-dangers-backtesting.html)
🎤 [Imperial College — López de Prado Lecture](https://www.imperial.ac.uk/events/107662/marcos-lopez-de-prado-backtesting-the-performance-of-trading-strategies-pitfalls-and-solutions/)

---

## 관련

- [[03_Methodology/05-data-pitfalls|데이터 함정 (기본)]]
- [[08_Backtesting_Deep/08-pitfalls-deep-checklist|심화 체크리스트]]

#sins #pitfalls #backtesting
