---
tags: [korean, institution]
created: 2026-05-03
category: korean-alpha
status: published
---

# 기관 매매 추종 (Institution Flow)

---

## 기관 분류 (한국)

```yaml
연기금:        보수적, 장기, 큰 자본
국민연금:      가장 큼 (국부펀드 성격)
보험사:        장기, 안정 추구
투신:          액티브 펀드, 단기
사모펀드:      집중, 변동성
은행:          제한적, 자기매매
기타금융:      캐피탈, 종합금융

→ pykrx에서는 통합 "기관"으로 표시
```

---

## 시그널 (외국인과 차이)

```yaml
외국인 매수: 시장 방향성 (방향 일치)
기관 매수:   기술적 (반발, 분할 매매)

→ 둘 다 양수 = 강한 신호
→ 기관만 양수 = 약한 신호
→ 외국인 + 개인 양수 (기관 음수) = 단기 distribution
```

---

## 국민연금 효과

```yaml
국민연금 자산: 1000조 원
연 매수 규모: 수십조

특징:
  - 연 1회 자산배분 변경
  - 분기마다 리밸런싱
  - 발표 후 중장기 보유

영향:
  - 보유 종목 가격 안정
  - 신규 편입 → 단기 +5%
  - 비중 축소 → 단기 -3%
```

---

## 트레이딩 전략

### 1. 신규 편입 종목 매수
```python
def npp_new_addition_signal(announcement):
    """국민연금 신규 5%+ 보유 공시"""
    if announcement.report_nm == '주식등의대량보유':
        if announcement.holder == '국민연금공단':
            if is_new_holding(announcement):
                return 'long', 60_days
```

### 2. 기관 매수 + 미시구조 동조
```python
# 기관 매수 + 외국인 동조 + 호가 매수 우세
def smart_alignment(ticker):
    flow = get_5d_flow(ticker)
    book = get_orderbook(ticker)
    
    if (
        flow['institution'] > 0 and
        flow['foreign'] > 0 and
        book.bid_volume > book.ask_volume * 1.5
    ):
        return 'strong_buy'
```

---

## 함정

❌ ETF 운용사 자금 = 기관으로 분류
   → 패시브 자금, 알파 X
   
❌ 사모펀드 = 큰 매매로 시장 충격
   → 한 종목 5% 매도 시 가격 -5%

---

#institution #korean
