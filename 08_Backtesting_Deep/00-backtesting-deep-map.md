---
tags: [backtesting, deep, moc]
created: 2026-05-02
category: backtesting
status: published
---

# 🎯 백테스팅 심화 — MOC

> 백테스팅은 "수익률 측정"이 아니라 **"미래 성과의 추정량"**.
> 좋은 백테스트는 추정량의 **편향과 분산을 동시에 낮춘다**.

---

## López de Prado의 3대 법칙

> **1법칙**: 백테스팅은 연구 도구가 아니다. 피처 중요도가 연구 도구다.
> **2법칙**: 연구하면서 백테스팅하는 것은 음주운전과 같다.
> **3법칙**: 모든 백테스트는 시도된 모든 트라이얼과 함께 보고되어야 한다.

[출처: Imperial College Lecture](https://www.imperial.ac.uk/events/107662/marcos-lopez-de-prado-backtesting-the-performance-of-trading-strategies-pitfalls-and-solutions/)

---

## 학습 순서 (이 순서대로)

### 🥉 Foundation
- [[08_Backtesting_Deep/06-seven-sins-of-backtesting|7대 죄악 (백테스팅의 함정)]]
- [[08_Backtesting_Deep/08-pitfalls-deep-checklist|심화 체크리스트]]

### 🥈 Validation Methods
- [[08_Backtesting_Deep/01-walk-forward-analysis|Walk-Forward Analysis (Pardo, 1992)]]
- [[08_Backtesting_Deep/02-combinatorial-purged-cv|Combinatorial Purged CV (López de Prado)]]
- [[08_Backtesting_Deep/03-monte-carlo-permutation|Monte Carlo Permutation Tests]]
- [[08_Backtesting_Deep/04-whites-reality-check-spa|White's Reality Check & Hansen SPA]]

### 🥇 Execution Modeling
- [[08_Backtesting_Deep/05-execution-slippage-models|체결/슬리피지 모델 (Almgren-Chriss)]]
- [[08_Backtesting_Deep/07-regime-aware-backtesting|레짐 인지 백테스팅]]

### 🏆 Live Validation
- [[08_Backtesting_Deep/09-paper-to-live-validation|페이퍼→실거래 검증 프로토콜]]

---

## 백테스팅의 "올바른 추정량"이란

```
실거래 성과 = 백테스트 성과 + 편향 + 노이즈

[편향 원인]:                          [방지법]
- Look-ahead leakage        →  Purged CV
- 생존편향                   →  Delisted 데이터 포함
- 다중 시도 부풀림            →  DSR, PBO
- 거래비용 과소               →  보수적 슬리피지
- 레짐 고정                  →  다양한 레짐 데이터

[분산 원인]:                          [감소법]
- Single path                →  CPCV (다중 path)
- Single regime              →  Regime-stratified
- Lucky window               →  Walk-Forward
- Bootstrap absent           →  Block Bootstrap
```

---

## 6가지 검증 기법 비교표

| 기법 | 데이터 누설 방지 | 다중 path | 시계열 보존 | 구현 난이도 | 추천도 |
|---|---|---|---|---|---|
| Single In/Out Sample | ❌ | ❌ | ✅ | ★ | ❌ 절대 X |
| Standard K-Fold | ❌❌ | ✅ | ❌ | ★ | ❌ 시계열 X |
| Walk-Forward | ✅ | ❌ | ✅ | ★★ | ⭐ 입문 |
| Purged K-Fold | ✅✅ | ✅ | ✅ | ★★★ | ⭐ |
| **CPCV** | ✅✅✅ | ✅✅ | ✅ | ★★★★ | ⭐⭐⭐ **표준** |
| Monte Carlo Perm | ✅✅ | ✅✅✅ | ✅ | ★★★ | ⭐ 보조 |

---

## 통계 검정 비교

| 검정 | 무엇을 묻는가 | 보정 |
|---|---|---|
| **t-test on returns** | 평균이 0보다 큰가 | 단일 (다중시도 X) |
| **DSR** | 다중시도 후에도 SR 유의한가 | 시도 수, 첨도, 왜도 |
| **PBO** | 백테스트가 운빨일 확률 | CSCV 기반 |
| **White's Reality Check** | 룰셋 중 최고가 우연인가 | Bootstrap |
| **Hansen's SPA** | RC 개선 (덜 보수적) | Studentized |
| **Step-SPA** | 어떤 룰들이 살아남는가 | Multiple testing |

---

## 핵심 출처

📕 Pardo (2008) — *The Evaluation and Optimization of Trading Strategies*, 2nd Ed
📕 López de Prado (2018) — *Advances in Financial Machine Learning*, Ch 7, 11-15
📄 [Bailey et al. — Pseudo-Mathematics and Financial Charlatanism (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2308659)
📄 [Backtest overfitting comparison in ML era (Elsevier)](https://www.sciencedirect.com/science/article/abs/pii/S0950705124011110)

---

## 관련

- [[03_Methodology/00-methodology-map|기본 방법론]]
- [[03_Methodology/03-backtest-overfitting|PBO 기본]]
- [[03_Methodology/04-deflated-sharpe-ratio|DSR 기본]]

#backtesting #moc #deep
