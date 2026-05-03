---
tags: [korean, events]
created: 2026-05-03
category: korean-alpha
status: published
---

# 한국 이벤트 트레이딩

---

## 한국 특유 이벤트

### 1. 명절 (구정/추석)
```yaml
직전 1주:  매도 압력 (현금 수요)
직후 1주:  반등 (자금 복귀)

전략:
  명절 5일 전 → 매도 또는 사이즈 축소
  명절 후 첫날 → 매수
```

### 2. MSCI 편입/제외
```yaml
편입:
  - 발표 후 1~2주 강세
  - 패시브 자금 유입

제외:
  - 발표 후 1~2주 약세
  - 큰 매도 압력
```

### 3. 대주주 양도세 회피 (12월)
```yaml
12월 말:
  - 대주주 기준 (10억) 회피용 매도
  - 시총 작은 종목 약세
  
1월 초:
  - 매도분 재매수 (Window Dressing)
  - 1월 효과
```

### 4. 옵션 만기일 (둘째 목요일)
```yaml
선물옵션 동시만기 (Quadruple Witching):
  매월 둘째 목요일 14:00~15:30
  변동성 폭증
  
전략:
  - 만기일 11~15시 거래 자제
  - 만기 익일 평균 회귀
```

### 5. 연기금 자산배분 발표
```yaml
국민연금 연 1회 발표:
  - 신규 편입 종목 발표 시 +5~8%
  - 비중 축소 종목 발표 시 -3~5%
```

### 6. 정부 정책 발표
```yaml
부동산 정책: 건설/은행
산업 정책: K-뉴딜, K-반도체
규제 변화: 게임/플랫폼/공매도

→ 발표 직후 24시간 변동성 폭증
→ 보통 과반응 → 부분 회복
```

---

## 자동화

```python
class EventTrader:
    EVENTS = {
        'option_expiry':  {'avoid_hours': (11, 15)},
        'lunar_new_year_pre': {'days_before': 7, 'reduce_size': 0.5},
        'lunar_new_year_post': {'days_after': 3, 'increase_size': 1.2},
        'msci_inclusion': {'long_for_days': 14, 'size': 1.0},
        'taxation_year_end': {'december_22_to_31': 'avoid_small_caps'},
    }
    
    def adjust_for_events(self, today, base_signals):
        active_events = self.get_active_events(today)
        modified = base_signals.copy()
        
        for event in active_events:
            modifier = self.EVENTS[event]
            modified = apply_modifier(modified, modifier)
        
        return modified
```

---

## 백테스트 결과

```yaml
명절 효과:
  명절 직후 매수 + 5일 보유: 평균 +1.2%
  
12월 양도세 회피 매수 (1월 초):
  소형주 한정: 1월 첫주 평균 +2~3%
  
MSCI 편입 매수 + 14일 보유:
  평균 +4.5%, 승률 65%
```

---

#events #korean
