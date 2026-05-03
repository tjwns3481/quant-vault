---
tags: [korean, anomaly]
created: 2026-05-03
category: korean-alpha
status: published
---

# 한국 Mispricing Anomaly

📄 [Korean Mispricing Study (MDPI)](https://www.mdpi.com/2071-1050/12/4/1420)

---

## 핵심 발견

> "Long-short mispricing portfolio: 월 2.74% (연 33%)
> Fama-French 3-factor alpha: 2.49% / 월"

```yaml
Mispricing Index = 11개 anomaly의 합산
  - Net stock issuance
  - Composite equity issuance
  - Asset growth
  - Investment-to-assets
  - Net operating assets
  - Accruals
  - Gross profitability
  - ROA
  - O-score
  - Failure probability
  - Momentum

→ 종목별 11개 점수의 평균
→ 상위 10분위 매도, 하위 10분위 매수
```

---

## 한국 시장 검증

```yaml
1995-2018 검증:
  - Long-short 월 수익: 2.74%
  - 통계적 유의성: t = 6.5+
  - 다양한 sub-period에서 robust

투자자 그룹별 행동:
  외국인 net-buy: +1.19  (mispricing 줄이려 함)
  기관 net-buy:    +3.81  (강하게 활용)
  개인 net-buy:    -3.01  (반대 방향, anomaly 유지)
```

---

## 1인 봇 적용

```python
def compute_mispricing_score(ticker):
    factors = {
        'asset_growth':       compute_asset_growth(ticker),
        'roa':                compute_roa(ticker),
        'gross_profitability': compute_gp(ticker),
        'momentum_12_1':      compute_momentum(ticker),
        'accruals':           compute_accruals(ticker),
        'net_issuance':       compute_net_issuance(ticker),
        # ... 11개
    }
    
    # Z-score 정규화 + 평균
    z_scores = {k: zscore(v) for k, v in factors.items()}
    return np.mean(list(z_scores.values()))


def daily_signal(universe):
    scores = {ticker: compute_mispricing_score(ticker) for ticker in universe}
    
    sorted_tickers = sorted(scores.items(), key=lambda x: x[1])
    
    # 하위 10% 매수, 상위 10% 매도(또는 회피)
    n = len(sorted_tickers) // 10
    long_universe = [t for t, s in sorted_tickers[:n]]
    short_universe = [t for t, s in sorted_tickers[-n:]]
    
    return long_universe, short_universe
```

---

## 한국 1인 봇

```yaml
유니버스: 코스피 시총 상위 200
리밸런싱: 월 1회
보유: 1개월

성과 기대 (논문 + 단순 구현):
  연 수익 12~20%
  Sharpe 0.9~1.3
  MDD -15~-25%
  
주의:
  - 펀더멘털 데이터 정확도 (FnGuide, Wisefn)
  - PIT (Point-in-Time) 데이터
  - 리밸런싱 거래비용
```

---

#anomaly #korean
