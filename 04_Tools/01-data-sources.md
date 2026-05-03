---
tags: [tools, data]
created: 2026-05-02
category: tool
status: published
---

# 데이터 소스 (한국 1인 퀀트)

---

## 1. pykrx (가장 많이 씀, 무료)

```bash
pip install pykrx
```

```python
from pykrx import stock

# 코스피200 종목 코드
tickers = stock.get_index_portfolio_deposit_file("1028")

# 일봉 OHLCV
df = stock.get_market_ohlcv("20210101", "20260501", "005930")
#               시가    고가    저가    종가      거래량
# 2021-01-04   81000   84400   80200   83000   38655276

# 시총/PER/PBR
fundamental = stock.get_market_fundamental("20260501", "005930")

# ETF
etfs = stock.get_etf_ticker_list()
```

장점: 무료, KRX 공식 데이터, 펀더멘털 포함
단점: 분봉 X, 호가 X, 실시간 X

---

## 2. FinanceDataReader (FDR)

```bash
pip install -U finance-datareader
```

```python
import FinanceDataReader as fdr

# 한국 + 미국 모두
df = fdr.DataReader('005930', '2021-01-01')  # 삼성전자
df = fdr.DataReader('AAPL', '2021-01-01')    # 애플

# 종목 리스트
kospi = fdr.StockListing('KOSPI')
```

장점: 글로벌 + 국내 통합, 사용 편함
단점: 펀더멘털 부족

---

## 3. KIS Open API (실거래 가능)

[한국투자증권 Open API](https://apiportal.koreainvestment.com/)

- REST API + WebSocket (실시간)
- 모의투자 + 실거래 모두 지원
- 일봉/분봉/호가/체결 모두 가능
- Python 샘플 코드 GitHub에 있음

```python
# 모의투자 계좌 만들기 → API key 발급 → 인증 → 주문
# 자세한 건 [공식 GitHub](https://github.com/koreainvestment/open-trading-api)
```

⚠️ 실거래 전 6개월 페이퍼 트레이딩 필수

---

## 4. DART API (공시)

[DART OpenAPI](https://opendart.fss.or.kr/)

```python
import dart_fss as dart
dart.set_api_key('YOUR_KEY')

# 사업보고서
report = dart.api.get_report('00126380', '2025', '11011')
```

---

## 5. 추가 (대안 데이터)

- **네이버 뉴스 API** — 종목 뉴스
- **한국은행 ECOS API** — 거시지표
- **공공데이터포털** — 다양함
- **Quantiwise/FnGuide** — 상용 (비싸지만 PIT 데이터)

---

## 데이터 저장 권장

```
~/workspace/quant/data/
├── ohlcv/
│   ├── kospi_daily.parquet      # 코스피 전체 일봉
│   ├── kosdaq_daily.parquet
│   └── etf_daily.parquet
├── fundamental/
│   └── per_pbr_quarterly.parquet
├── corporate/
│   ├── disclosures.parquet      # DART 공시
│   └── delisted_history.csv     # 상장폐지 이력 (생존편향 방지)
└── alternative/
    ├── news_sentiment.parquet
    └── ...
```

→ Parquet 사용 권장 (CSV보다 10배 빠름, 압축률 좋음)

---

## 관련

- [[03_Methodology/05-data-pitfalls|데이터 함정]]
- [[04_Tools/02-backtest-engines|백테스트 엔진]]

#data-sources #pykrx #kis
