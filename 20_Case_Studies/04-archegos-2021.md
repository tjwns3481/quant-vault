---
tags: [case-studies, archegos, leverage]
created: 2026-05-02
category: case-study
status: published
---

# Archegos 붕괴 (2021-03)

> 가족 사무실(family office) Bill Hwang의 Archegos.
> 5배 레버리지 + 집중 + 마진콜 → $20B 손실 + 은행 $10B 손실.

---

## 사건

```yaml
2020~2021:
  Archegos 자본: $5B → $20B (1년 만에 4배)
  Total Return Swap (TRS) 활용
  - 5~7배 레버리지
  - $80B+ 명목 포지션
  - 5~10개 종목 집중 (ViacomCBS, Discovery, GSX)

2021-03-22 (월):
  ViacomCBS 신주 발행 발표
  → 주가 -10%
  → Archegos 마진콜
  
2021-03-26 (금):
  Goldman, Morgan Stanley 먼저 청산 시작
  → Credit Suisse, Nomura 청산 늦음
  
손실:
  Archegos: 자본 $20B → $0 (전액 손실)
  Credit Suisse: -$5.5B
  Nomura: -$2.9B
  Morgan Stanley: -$911M
  → CS는 결국 UBS에 인수됨
```

---

## 왜 실패했나 (3가지)

### 1. ❌ 과도한 집중
```
5~10 종목에 $80B+
ViacomCBS 한 종목에 $20B+
→ 단일 종목 가격 변동 = 전체 자본 영향
```

### 2. ❌ 5~7배 레버리지
```
자본 $20B
명목 포지션 $80B+ (5~7배)
→ 종목 -15% = 자본 -100%
```

### 3. ❌ 정보 비대칭 (은행 간)
```
Archegos가 여러 prime broker에서 거래
각 은행은 자기 노출만 알고 전체 모름
→ 동시 마진콜 시 cascade
```

---

## 1인 봇이 배울 4가지

### 1. ✅ 분산
```yaml
한 종목 최대: 자본 5~10%
동시 보유: 최소 10 종목
업종 분산: 단일 섹터 30% 미만
```

### 2. ✅ 레버리지 제한
```yaml
1인 봇:
  Cash: 1배 (기본)
  Margin: 1.5배 max
  Futures: 2배 max
```

### 3. ✅ 이벤트 리스크 인지
```yaml
종목 매수 전 확인:
  - 분기 발표 임박? (-10% 가능)
  - 주식분할/감자/M&A?
  - 신주 발행?
  - 정치적 이슈?

이벤트 1주 전: 사이즈 50% 축소
```

### 4. ✅ Position Sizing 룰
```python
def safe_position_size(capital, ticker, signal_strength):
    base_size = capital * 0.05  # 5%
    
    # 변동성 보정
    vol = realized_vol(ticker, 60)
    target_vol = 0.12
    vol_adjusted = base_size * (target_vol / vol)
    
    # 최종 한도
    return min(vol_adjusted, capital * 0.10)
```

---

## TRS (Total Return Swap) 학습

```
Archegos가 사용한 도구:
- 은행이 명의상 보유 (회계상)
- Archegos는 가격 변화만 받음
- 마진만 예치 (10~20%)
- → 5~10배 레버리지 가능

1인 투자자엔 불가능 (institutional만)
```

---

#archegos #leverage #concentration
