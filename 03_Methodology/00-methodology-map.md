---
tags: [methodology, moc]
created: 2026-05-02
category: methodology
status: published
---

# 통계적 엄밀성 — 방법론 맵

> **이게 진짜 차별화 포인트.**
> 1인 퀀트가 99% 실패하는 이유가 모두 여기에 있음.

---

## 왜 중요한가

대형 펀드는 **수학적으로** 과적합을 막음. 1인 퀀트는 대부분 안 함 → 백테스트 화려한데 실전 박살.

---

## 핵심 5가지 (이 순서대로 학습)

### 1. [[03_Methodology/05-data-pitfalls|데이터의 5대 함정]]
- 생존편향, look-ahead, snooping, 거래비용, 레짐체인지

### 2. [[03_Methodology/01-triple-barrier-method|Triple-Barrier Labeling]]
- López de Prado 표준 라벨링
- "내일 오를까?" → "익절·손절·만료 중 무엇 먼저?"

### 3. [[03_Methodology/02-meta-labeling|Meta-Labeling]]
- 방향 모델 + 사이즈 모델 분리
- 정밀도 끌어올리는 핵심 트릭

### 4. [[03_Methodology/03-backtest-overfitting|백테스트 과적합 방지]]
- Probability of Backtest Overfitting (PBO)
- Combinatorially Symmetric Cross-Validation (CSCV)

### 5. [[03_Methodology/04-deflated-sharpe-ratio|Deflated Sharpe Ratio]]
- 다중 시도 보정 후 진짜 샤프
- Bailey & López de Prado (2014)

---

## 추가: Walk-Forward Analysis

```
[학습 기간] → [검증 기간] → [학습] → [검증] → ...
        ↑ 한 칸씩 미래로 이동 (rolling window)
```

- Cross-validation의 시계열 버전
- 데이터 누설 없이 미래 예측력 측정

---

## 핵심 원칙 5개

1. **단일 백테스트 결과는 무조건 의심하라** (PBO 측정)
2. **수익률만 보지 말고 MDD, Calmar 함께** (꼬리위험)
3. **거래비용·슬리피지 보수적으로** (실거래는 백테스트의 60~80%)
4. **레짐별로 따로 평가** (상승장/하락장/횡보)
5. **Out-of-sample = 신성불가침** (실거래 가기 전엔 절대 안 봄)

---

## 추천 자료

- 📕 López de Prado — *Advances in Financial Machine Learning* (2018)
- 💻 [hudson-thames/mlfinlab](https://github.com/hudson-thames/mlfinlab)
- 📄 [Bailey & López de Prado — Deflated Sharpe (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551)

#methodology #moc
