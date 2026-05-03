---
tags: [behavioral, disposition-effect]
created: 2026-05-02
category: behavioral
status: published
---

# Disposition Effect

> Shefrin & Statman (1985)
> "수익 종목 빨리 팔고, 손실 종목 못 판다."

---

## 메커니즘

```
손실 회피 + 후회 회피:
  - 익절 = 확정 이익 (만족)
  - 손절 = 확정 손실 (후회)
  - "본전 찾자" → 손실 종목 보유 지속

평균 결과:
  - 작은 이익 자주 (손익비 낮음)
  - 큰 손실 가끔 (꼬리 위험)
  - Sharpe 매우 낮음
```

---

## 시장 영향

```
이미 +20% 종목:
  - 보유자들 익절 → 매도 압력
  - 일시 가격 정체
  - 그 후 추가 상승 (continuation)

이미 -20% 종목:
  - 보유자들 손절 못 함 → 추가 하락 시 패닉 매도
  - 캐피추레이션 (capitulation)
  - 바닥 형성
```

---

## 알파 활용

### 1. Capitulation Buying
```python
def capitulation_signal(ticker):
    # -20% 이상 + 거래량 폭증 = 패닉 매도
    if (
        returns_30d < -0.20 and
        volume_today > avg_volume * 3 and
        rsi_14 < 25
    ):
        return 'capitulation_buy'
```

### 2. Continuation Long (대중 매도 후)
```python
def continuation_after_breakout():
    # +20% 후 며칠 정체 (대중 익절)
    # 다시 돌파 → 매수
    if (
        max_30d > entry * 1.20 and
        consolidating_5d() and
        breaks_consolidation_high()
    ):
        return 'continuation_buy'
```

---

## 본인 매매에 적용

```yaml
시스템화:
  - 모든 진입 시 stop loss + take profit 미리 설정
  - 사람 개입 차단 (자동매매)
  - 매매 일지로 자기 행동 추적
  - 손실 종목 보유 시간 측정

체크:
  - 평균 손실 보유 시간 > 평균 이익 보유 시간?
  - YES → Disposition Effect 발현 중
  - 시스템 매매로 강제 수정
```

---

#disposition-effect
