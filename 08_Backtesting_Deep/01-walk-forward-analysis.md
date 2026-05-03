---
tags: [backtesting, walk-forward, pardo]
created: 2026-05-02
category: backtesting
status: published
---

# Walk-Forward Analysis (Robert Pardo, 1992)

> "백테스팅의 골드 스탠다드"
> 시계열 순서를 보존하면서 미래 정보 누설 없이 검증

📕 Pardo, R. — *The Evaluation and Optimization of Trading Strategies*, 2nd Ed (2008)
🌐 [Wikipedia: Walk Forward Optimization](https://en.wikipedia.org/wiki/Walk_forward_optimization)

---

## 핵심 아이디어

```
[학습 1년]      [검증 3개월]                                  ← 1번째 윈도우
       [학습 1년]      [검증 3개월]                           ← 윈도우 미래로 이동
              [학습 1년]      [검증 3개월]
                     [학습 1년]      [검증 3개월]
                            ...
                                   [학습 1년]      [검증 3개월] ← 마지막
```

각 윈도우에서:
1. 학습 구간으로 파라미터 최적화
2. 다음 검증 구간(out-of-sample)에서 그 파라미터로 거래
3. 윈도우를 한 칸 미래로 이동 (rolling)

---

## 두 가지 모드

### 1. Rolling Window (추천)
- 과거 데이터를 잘라냄 (예: 항상 최근 1년만 학습)
- 시장 변화에 빠르게 적응
- 노이즈에 민감

### 2. Anchored / Expanding
- 시작점 고정, 끝만 늘려감
- 더 많은 데이터로 학습
- 옛 레짐에 묶일 위험

---

## Walk-Forward Efficiency (WFE)

```
WFE = (Annualized OOS Return) / (Annualized IS Return)
```

- WFE > 0.5 → 일반화 잘 됨
- WFE < 0.3 → 과적합 위험
- WFE > 1.0 → 매우 좋음 (드뭄)

---

## Python 의사코드

```python
def walk_forward(
    data, 
    strategy_func,
    train_window=252,    # 1년 학습
    test_window=63,      # 3개월 검증
    step=63              # 한 분기씩 미래로
):
    results = []
    n = len(data)
    
    for start in range(0, n - train_window - test_window, step):
        train = data[start : start + train_window]
        test  = data[start + train_window : start + train_window + test_window]
        
        # IS 최적화
        best_params = optimize(strategy_func, train)
        
        # OOS 평가
        oos_perf = strategy_func(test, best_params)
        results.append({
            'period': test.index[0],
            'oos_sharpe': oos_perf.sharpe,
            'oos_return': oos_perf.return_,
            'params': best_params,
        })
    
    return pd.DataFrame(results)
```

---

## 분석 포인트

WFA 결과를 받으면 다음 확인:

### 1. OOS Sharpe의 분포
- 전 구간 SR > 0인가?
- 큰 변동 있으면 → 레짐별 다름

### 2. 파라미터의 안정성
- 매 윈도우 최적 파라미터가 비슷한가?
- 매번 크게 다르면 → 과적합

### 3. WFE 일관성
- 평균 WFE > 0.5
- 표준편차 낮음

---

## 한계

❌ **단일 시계열 path** — 행운/불운에 영향
❌ **윈도우 길이 선택**도 과적합 가능
❌ **다중 전략 동시 비교 X** → [[08_Backtesting_Deep/04-whites-reality-check-spa|Reality Check]] 필요

→ 보완: [[08_Backtesting_Deep/02-combinatorial-purged-cv|CPCV]] 와 함께 사용

---

## 도구

- **vectorbt**: `from_signals` + 직접 루프
- **backtrader**: 외부 루프로 구현
- **bt** (backtrader 다른 패키지): WFA 내장
- **PyAlgoTrade**

---

## 출처

🌐 [QuantInsti — Walk-Forward Optimization](https://blog.quantinsti.com/walk-forward-optimization-introduction/)
🌐 [PyQuantNews — WFA Deep Dive](https://www.pyquantnews.com/free-python-resources/the-future-of-backtesting-a-deep-dive-into-walk-forward-analysis)
📄 [arXiv 2512.12924 — Hypothesis-Driven WFA Framework](https://arxiv.org/html/2512.12924v1)

---

## 관련

- [[08_Backtesting_Deep/02-combinatorial-purged-cv|CPCV (다중 path)]]
- [[08_Backtesting_Deep/06-seven-sins-of-backtesting|7대 죄악]]

#walk-forward #pardo #backtesting
