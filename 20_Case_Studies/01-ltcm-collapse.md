---
tags: [case-studies, ltcm, failure]
created: 2026-05-02
category: case-study
status: published
---

# LTCM 붕괴 (1998)

> 노벨상 수상자 2명이 만든 펀드가 4년 만에 붕괴.
> 양적 금융의 가장 비싼 교훈.

📄 [Wikipedia: LTCM](https://en.wikipedia.org/wiki/Long-Term_Capital_Management)
📄 [Berkeley — LTCM Lessons](https://eml.berkeley.edu/~webfac/craine/e137_f03/137lessons.pdf)

---

## 타임라인

```yaml
1994: 펀드 설립 (자본 $1.25B)
        멤버: Myron Scholes (노벨상), Robert Merton (노벨상),
              John Meriwether (Salomon Brothers 전 부회장)

1995-1997: 연 +40% 수익률
            펀드 자본 $7B로 성장
            레버리지 25:1 → 250:1 폭증

1998-08-17: 러시아 디폴트 + 루블 평가절하
            전 세계 신용 스프레드 동시 폭발
            모든 헤지 전략 동시 손실

1998-09-23: 14개 은행 $3.65B 구제
            연방준비제도 개입
            손실 $4.6B
```

---

## 전략 (왜 작동했는가)

### 1. Convergence Trades
```
미국 30년 국채 vs 29.75년 국채
→ 가격 수렴 베팅
→ 작은 차이로 큰 레버리지
```

### 2. 통계적 차익
```
페어 트레이딩
역사적으로 highly cointegrated 자산들
```

### 3. Black-Scholes 옵션 미스프라이싱
```
Scholes 본인이 만든 모델로
시장 가격 vs 이론 가격 차이 활용
```

---

## 왜 실패했는가 (5가지)

### 1. ❌ VaR 모델 한계
```
5년 데이터로 학습:
"이 손실은 우주 나이만큼 일어나야 발생"
→ 1987 폭락도 빠진 데이터
→ Tail event 과소평가
```

### 2. ❌ 레버리지 250:1
```
자기자본 $5B
부채 $125B
포지션 $1.25T
→ 1% 손실 = $12.5B → 자본 2.5배 증발
```

### 3. ❌ 위기 시 상관 = 1
```
이론: 다양한 자산에 분산되어 안전
현실: 위기 발생 시 모든 risk asset 동시 폭락

→ "유동성, 신용, 변동성 스프레드"가 동시 widening
```

### 4. ❌ Counterparty Concentration
```
같은 월스트리트 사람들이 LP 겸 거래상대방
모두가 같은 포지션 → 위기 시 동시 청산
```

### 5. ❌ 모델 과신
```
"수학자가 만든 모델은 완벽"
→ 시장 = 사람들의 행동
→ 모델로 못 잡는 panic
```

---

## 1인 봇이 배울 5가지

### 1. 레버리지 통제
```yaml
회사 레버리지: 250:1
1인 봇 권장:    1~2배
```

### 2. Tail Event 가정
```yaml
"이건 절대 안 일어남" 가정 X
스트레스 테스트:
  - 시장 -30% / 1주
  - 변동성 5배
  - 모든 상관 +1
```

### 3. 위기 시 상관 인식
```yaml
"분산되어 안전" 거짓
[[17_Crisis_Alpha/05-crisis-correlation]]
```

### 4. Capacity 한계
```yaml
$1.25B 자본 → 거래 자체가 시장을 움직임
큰 자본일수록 capacity 낮음
1인 봇은 capacity 충분
```

### 5. 모델 + 인간 판단
```yaml
모델 100% 의존 X
극단 상황 인지 → 시스템 정지
[[10_Trading_Bot/04-risk-engine|Kill Switch]]
```

---

## 인용

> **"수학에는 능통했지만 역사에는 부족했다."**
> — Niall Ferguson, *Ascent of Money*

---

#ltcm #failure
