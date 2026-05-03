---
tags: [algorithms, hft, market-making]
created: 2026-05-02
category: algorithm
status: published
---

# A. HFT / 마켓 메이킹

> **시간대**: μs ~ ms
> **개인 진입**: ❌ 사실상 불가능 (인프라가 회사 자산)

---

## 핵심 알고리즘

### 1. Avellaneda-Stoikov (2008) ⭐
> 마켓 메이킹의 표준 모델. 모든 HFT 회사의 출발점.

**문제**: 마켓메이커는 양방향 호가를 제출해서 스프레드 수익을 얻는데
1. **재고 리스크**: 한쪽에 치우치면 가격 변동에 노출
2. **거래 리스크**: 시장 주문이 Poisson 분포로 도착

**해결**:
- 스프레드 = 변동성 × 시간 + 위험회피계수 × 재고
- 호가를 재고에 따라 비대칭 조정 (재고가 +면 매도호가 낮춤)

**핵심 수식 (단순화)**:
```
reservation_price = mid_price - inventory * gamma * sigma^2 * (T - t)
spread = gamma * sigma^2 * (T - t) + (2/gamma) * ln(1 + gamma/k)
```

📄 [Avellaneda & Stoikov 2008 (PDF)](https://people.orie.cornell.edu/sfs33/LimitOrderBook.pdf)
💻 [GitHub: ragoragino/avellaneda-stoikov](https://github.com/ragoragino/avellaneda-stoikov)

---

### 2. Cartea-Jaimungal-Penalva (2015)
- Avellaneda 확장: 정보비대칭 + 가격 영향 추가
- 적대적 주문 흐름 대응

---

### 3. RL on Limit Order Book
- Sirignano & Cont (2018) — *Universal Features of Price Formation*
- 호가창 상태 → DRL이 호가 결정 학습
- 실전 적용은 회사별 자체 엔진

---

## 인프라 (개인 못 따라감)

- 콜로케이션 (거래소 옆 서버)
- FPGA 하드웨어 가속
- C++/Rust 코드, μs 레벨 최적화
- 전용선 (마이크로웨이브, 레이저)

---

## 개인이 배워서 얻을 것

학술적 가치는 큼:
- 시장 마이크로구조 이해
- 변동성 모델링
- 강화학습 응용 사례

다만 **실전 적용은 개인은 불가능**. 학습 후 [[02_Algorithms/03-alpha-factor-ml|알파 팩터 ML]]로 가는 게 맞음.

---

## 관련

- [[02_Algorithms/00-algorithms-map|알고리즘 맵]]
- [[01_Foundations/03-silicon-valley-firms|HFT 회사들]]

#hft #market-making
