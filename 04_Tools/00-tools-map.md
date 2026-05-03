---
tags: [tools, moc]
created: 2026-05-02
category: tool
status: published
---

# 도구 맵

> 한국 1인 퀀트 표준 스택

---

## 카테고리별

### 데이터 — [[04_Tools/01-data-sources]]
- pykrx, FinanceDataReader (한국 무료)
- KIS Open API (한국투자증권)
- yfinance (글로벌)

### 백테스트 — [[04_Tools/02-backtest-engines]]
- vectorbt (요즘 표준, 빠름)
- backtrader (기능 풍부)
- zipline (Quantopian 유산)

### 통합 플랫폼
- [[04_Tools/03-qlib|Microsoft Qlib]] — 데이터+모델+백테스트 통합
- [[04_Tools/04-finrl|AI4Finance FinRL]] — 강화학습 표준
- [[04_Tools/05-mlfinlab|Hudson & Thames mlfinlab]] — López de Prado 책 구현

### ML/모델링
- LightGBM, XGBoost — 1순위
- PyTorch + transformers — 딥러닝
- scikit-learn — 기본 ML

### 시각화/분석
- matplotlib, plotly
- pandas, numpy
- TA-Lib, pandas-ta — 기술적 지표

---

## 권장 가상환경

```bash
python3 -m venv ~/quant
source ~/quant/bin/activate

pip install pykrx FinanceDataReader \
            vectorbt backtrader \
            lightgbm xgboost \
            pandas numpy matplotlib \
            jupyterlab \
            scikit-learn ta-lib-python pandas-ta \
            mlfinlab
```

(고급) 추가:
```bash
pip install qlib finrl
```

---

## 한국 자동매매 API

| API | 특징 | 비용 |
|---|---|---|
| **KIS Open API** | 한국투자증권. REST/WebSocket | 무료 |
| **이베스트 xingAPI** | 윈도우만. COM | 무료 |
| **키움증권 OpenAPI+** | 윈도우만. ActiveX | 무료 |
| **대신증권 CYBOS Plus** | 윈도우만 | 무료 |

→ Mac/Linux 사용자는 **KIS Open API** 권장

---

#tools #moc
