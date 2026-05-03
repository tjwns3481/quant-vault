---
tags: [tax, korea, crypto]
created: 2026-05-02
category: macro-tax
status: published
---

# 한국 크립토 세금 (2027~)

📄 [South Korea Crypto Tax 2027](https://thepaypers.com/crypto-web3-and-cbdc/news/south-korea-delays-crypto-capital-gains-tax-to-2027)

---

## 현재 (2026)

```
가상자산 양도세: 없음 (한 번 더 연기)
거래소 KYC: 의무
실명계좌: 4대 거래소만 (Upbit/Bithumb/Coinone/Korbit)
```

---

## 2027-01-01 부터 (예정)

```yaml
세율: 20% + 지방세 2% = 총 22%

기준:
  공제: 250만원 / 년
  
계산:
  연 수익 1000만원 - 250만원 공제 = 750만원 × 22% = 165만원

거래소-거래소 이동:
  과세 이벤트 (taxable event)
  → 양도소득 발생

해외 거래소 (Binance 등):
  자진 신고 의무
  미신고 시 페널티 20%+
```

---

## 1인 봇 영향

### 1. 거래 빈도 비용 ↑
```
HFT/스캘핑:
  매 거래가 과세 이벤트
  → 회계 처리 복잡
  → 세금 집계 자동화 필수
```

### 2. 데이터 보관 의무
```yaml
필요한 데이터:
  - 모든 거래 기록
  - 진입/청산 가격
  - 거래 시간
  - 거래소
  - 페어
  
보관: 5년+
```

### 3. 회계 자동화
```python
# 매년 결산
def calculate_capital_gains(year):
    trades = db.crypto_trades.fetch(year)
    
    # FIFO (선입선출) 또는 평균법
    total_gains = 0
    for trade in trades:
        if trade.side == 'sell':
            cost_basis = compute_fifo_cost_basis(trade)
            gain = (trade.price - cost_basis) * trade.qty
            total_gains += gain
    
    deduction = 2_500_000
    taxable = max(0, total_gains - deduction)
    tax = taxable * 0.22
    
    return tax
```

---

## 절세 전략

### 1. 손실 매도 매칭
```
연말에 손실 종목 매도 → 이익 상쇄 (단, 한국은 이월 안 됨)
```

### 2. 250만원 공제 활용
```
연 250만원 이하 이익 → 비과세
→ 큰 자본 분산 (가족 구성원)
```

### 3. Holding 기간 연장
```
짧은 거래 → 자주 과세
긴 holding → 1회 과세
```

### 4. 법인 운용
```
개인: 22%
법인: 법인세 (10~25%)
→ 큰 자본은 법인 검토
```

---

## 도구

```yaml
국내:
  - 빗썸 세금 리포트 (자동)
  - 업비트 거래 내역
  
해외:
  - Koinly (글로벌)
  - CoinTracker
  - TaxBit
  - Waltio (한국 지원)
```

---

## 출처

- [South Korea Crypto Tax Guide](https://help.waltio.com/en/articles/14734614-south-korea-crypto-tax-guide-2026-the-complete-guide)
- [Coinfomania — Korea Crypto Tax](https://coinfomania.com/crypto-taxation-in-south-korea-a-complete-guide/)

#tax #korea #crypto
