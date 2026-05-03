---
tags: [behavioral, anchoring]
created: 2026-05-02
category: behavioral
status: published
---

# Anchoring 매매

> 사람들이 특정 가격을 "기준점"으로 anchor.

---

## 주요 Anchor

### 1. 52주 신고가 / 신저가
```
52주 신고가 돌파:
  - "더 가지 마" 의식 → 매도 압력 단기
  - 그러나 돌파 후 12개월 평균 outperform
  - George, Hwang (2004)
```

### 2. 라운드 넘버 (10만원, 100만원)
```
000원 자릿수 (10000, 100000원)
- 매수 호가 자주 모임
- 매도 호가도
- 깨질 때 큰 움직임
```

### 3. IPO 가격
```
IPO 후 첫 매도자: "공모가에라도..."
- 공모가가 anchor
- 공모가 회복 후 추가 상승 패턴
```

### 4. 본인 매수가 (개인)
```
본인 매수 가격 = 가장 강한 anchor
"본전" 가격에 매도 압력 집중
```

---

## 알파 전략

### 1. 52주 신고가 Breakout
```python
def fifty_two_week_high_breakout(close, high_252):
    if close > high_252 and volume > avg_vol * 1.5:
        return 'buy'  # 12개월 보유
```

### 2. 라운드 넘버 Breakout
```python
def round_number_break(close, prev_close):
    round_levels = [10000, 50000, 100000, 500000, 1000000]
    for level in round_levels:
        if prev_close < level <= close:  # 돌파
            return f'breakout_{level}'
```

---

## 출처

- George & Hwang (2004) — *The 52-Week High and Momentum*

#anchoring
