---
tags: [macro, fx, carry-trade]
created: 2026-05-02
category: macro-tax
status: published
---

# FX Carry Trade

> 저금리 통화 빌려 고금리 통화에 투자.

---

## 원리

```
JPY 빌림 (금리 0.5%): -0.5% 비용
AUD 매수 (금리 4.5%): +4.5% 수익
순 수익: +4.0% / 년 (interest rate differential)

조건: 환율이 안정 (또는 우호적)
```

---

## 인기 페어

```yaml
AUD/JPY:  +4% 차이
NZD/JPY:  +4.5%
USD/JPY:  +5%
EUR/JPY:  +3.5%
KRW/JPY:  +3%
```

---

## 위험

### 1. Currency Risk
```
JPY 강세 (-5%) 발생 → 4% 수익이 -1% 손실로
```

### 2. Volatility Spike
```
2024-08 일본 금리 인상 → 엔케리 청산
USD/JPY -10% / 며칠 → carry trader 박살
```

### 3. Black Swan
```
1998 LTCM (USD/JPY 폭등)
2008 위기 (모든 carry 청산)
```

---

## 한국 1인 봇

```yaml
가능 (해외 브로커 통해):
  Interactive Brokers
  Saxo Bank
  Oanda

레버리지: 10~30배 (FX 표준)
1인 봇 권장: 1~3배 (안전)

수익 기대:
  레버리지 1배: 연 3~5%
  레버리지 5배: 연 15~25% (위험 큼)
```

---

## 출처

- [FX Carry Trade — Quantpedia](https://quantpedia.com/strategies/fx-carry-trade)
- [BIS — Sizing Carry Trades](https://www.bis.org/publ/qtrpdf/r_qt2409y.htm)

#fx #carry-trade
