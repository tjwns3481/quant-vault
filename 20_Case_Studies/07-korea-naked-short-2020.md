---
tags: [case-studies, korea, short-selling]
created: 2026-05-02
category: case-study
status: published
---

# 한국 무차입 공매도 사건 + 코로나

---

## 코로나 공매도 금지 (2020)

```yaml
2020-03-16:
  코로나 폭락 → 코스피 -10%
  
2020-03-16:
  금융위 긴급 공매도 금지 (6개월)
  
2020-09-15:
  6개월 연장 (2021-03-15까지)
  
2021-05-03:
  코스피200/코스닥150 일부 재개
  
2023-11-06:
  전면 재금지 (대규모 무차입 공매도 적발)
  
2025-03-31:
  재개 (예정)
```

---

## 무차입 공매도 적발

```yaml
2018: 삼성증권 사건
  - 직원에게 우리사주 28주 → 28억주 입력 실수
  - 1100억 배당 → 비정상 매도
  
2023: BNP Paribas, HSBC, Crédit Agricole
  - 무차입 공매도 적발
  - 100조 규모

→ 한국 시장 신뢰 훼손
→ 공매도 전면 금지 (2023-11)
```

---

## 1인 봇 영향

### 1. 백테스트 vs 실거래 격차
```yaml
백테스트:
  - 공매도 가능 가정
  - Long-Short 시장중립

실거래:
  - 공매도 불가 (1년+)
  - 갑작스런 정책 변경

→ 백테스트 결과 무용지물
```

### 2. 대안: Long-Only / 인버스 ETF
```python
# 공매도 시그널 → 인버스 ETF
def adapt_short_signal_to_long_only(short_signal):
    if short_signal['ticker'] in INVERSE_ETF_AVAILABLE:
        return Signal('long', INVERSE_ETF_MAP[short_signal['ticker']])
    return Signal('avoid', short_signal['ticker'])  # 단순 회피
```

### 3. 시장 구조 변화 인지
```yaml
공매도 금지 기간:
  - 변동성 ↑
  - 가격 발견 약화
  - "Squeeze" 위험 (좋아 보이는 종목 더 오름)
  - Mean reversion 약화 (공매도 압력 없음)
```

---

## 교훈

> **"규제가 시장을 바꾼다."**
> 백테스트는 "그 시점의 규제"에 기반.
> 변경 시 모든 가정 재검토.

```yaml
정기 점검 (분기 1회):
  - 거래시간 변경?
  - 세금 변경?
  - 공매도 룰?
  - 호가 단위?
  - 거래정지 기준?

변경 시 백테스트 재실행
```

---

#korea #short-selling #regulation
