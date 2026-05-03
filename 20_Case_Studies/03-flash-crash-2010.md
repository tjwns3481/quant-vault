---
tags: [case-studies, flash-crash, market-structure]
created: 2026-05-02
category: case-study
status: published
---

# Flash Crash (2010-05-06)

> Dow Jones 9분에 -9% (~1000 포인트). 5분 후 회복.
> HFT 시대의 시장 인프라 취약성.

---

## 사건

```yaml
14:32 EDT:
  Waddell & Reed (뮤츄얼펀드) E-mini S&P 500 매도
  알고리즘: VWAP, $4.1B (75K 계약)
  
14:42:
  HFT 마켓메이커들 유동성 회수
  → bid 사라짐
  → "stub quote" $0.01 ~ $99,999 호가만
  
14:45:
  많은 종목 $0.01 거래
  Accenture: $40 → $0.01 (1초)
  Apple:     $250 → $100,000 (1초)
  
14:46:
  자동 차단 발동 ("LULD")
  
14:50:
  대부분 회복
  
결과:
  20,000+ 거래 취소 ("clearly erroneous")
  몇 분간 시장 구조 와해
```

---

## 왜 발생했나 (4가지)

### 1. 큰 알고리즘 매도
- $4.1B / 짧은 시간
- 가격 조건 무시 (시장 흡수 능력 무시)

### 2. HFT 마켓메이커 이탈
- 빠른 가격 하락 → toxicity 감지
- VPIN 폭증 → 호가 회수
- 유동성 사라짐

### 3. 시장 분할
- 미국 11개 거래소
- 각각 다른 가격 → 차익 거래자 혼란
- ETF는 underlying 사라짐

### 4. Stub Quote 시스템
- 마켓메이커 "최소" 호가 $0.01
- 호가 사라지면 stub로 채워짐
- 시장가 주문이 stub에 체결

→ [[14_Microstructure/03-vpin-toxicity|VPIN]]

---

## 1인 봇이 배울 4가지

### 1. ✅ 시장가 주문 회피
```python
# 시장가 = 최악의 호가에 체결 가능
order_type = 'limit'  # 항상 limit
```

### 2. ✅ Liquidity Filter
```python
def liquidity_filter(book):
    """호가 깊이 부족 시 주문 안 함"""
    bid_depth = sum(book.bids[:5].volume)
    ask_depth = sum(book.asks[:5].volume)
    
    if bid_depth < threshold or ask_depth < threshold:
        return 'no_trade'  # 호가 부족
```

### 3. ✅ 변동성 폭증 시 정지
```python
def volatility_circuit_breaker():
    realized_vol_1min = compute_realized_vol(window=60)
    if realized_vol_1min > NORMAL_VOL * 5:
        pause_trading_for_minutes(15)
```

### 4. ✅ 자체 거래 검증
```python
# 체결가 sanity check
if abs(fill_price - mid_price) / mid_price > 0.05:
    # 5% 이상 미스프라이싱
    flag_for_review(fill)
    # 거래소에 정정 요청
```

---

## 한국 적용

```yaml
한국에선:
  - 가격제한폭 ±30% (자동 차단)
  - 동시호가 (가격 안정화)
  - LP 의무 (KOSPI200 ETF)
  
유사 사건:
  - 옵션쇼크 (2013-12-12)
  - 한맥투자증권 462억 손실
  - HMM이 아닌 알고 매매 사고
```

---

#flash-crash #market-structure
