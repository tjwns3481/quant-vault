---
tags: [foundations, overview]
created: 2026-05-02
category: foundation
status: published
---

# 퀀트란 무엇인가

> **한 줄 정의**: 감/촉이 아니라 **숫자·룰·확률**로 매매하는 모든 투자.

매수/매도 결정을 사람이 매번 내리지 않고, 미리 정한 알고리즘이 데이터를 보고 자동으로 신호를 만든다.

---

## 가장 중요한 진실

> "단일 천재 모델이 시장을 이긴다"는 거짓말이다.

- **Renaissance Medallion** (연 39%, 30년)의 비결은 **수천 개의 약한 시그널 앙상블**
- **Two Sigma PM 인터뷰**: "우리가 쓰는 시그널 중 단독으로 의미 있는 건 거의 없다"

AI 퀀트는 **모델 게임이 아니라 데이터·실험인프라·통계적 엄밀성 게임**이다.

---

## 4단 구조 (퀀트의 본질)

```
[1] 데이터 수집 → [2] 시그널/팩터 발굴 → [3] 백테스트 → [4] 실거래
```

| 단계 | 내용 | 비중 |
|---|---|---|
| 1. 데이터 | 시세/공시/뉴스/대안데이터 | 30% |
| 2. 시그널 | 가설 만들고 깨기 | 40% |
| 3. 백테스트 | 통계적 검증 + 과적합 방지 | 25% |
| 4. 실거래 | 주문/체결/슬리피지 | 5% |

**90%의 시간은 [2]+[3]에서 쓴다.**

---

## 전통 퀀트 vs AI 퀀트

### 🅰️ 전통 (Rule-based)
사람이 룰 작성, 컴퓨터는 실행만.
```python
if price > MA20 and volume > avg_volume * 1.5:
    buy()
```
- 장점: 해석 가능, 디버깅 쉬움
- 단점: 비선형 패턴 못 잡음

### 🅱️ AI/ML (Data-driven)
데이터 던지면 모델이 패턴 학습.
- 지도학습: XGBoost/LightGBM/Transformer로 수익률 예측
- 강화학습: PPO/SAC로 매매 정책 학습
- LLM 기반: 뉴스/공시 감성 분석

장단점은 [[02_Algorithms/03-alpha-factor-ml|알파 팩터 ML]] 참고.

---

## 관련 문서

- [[01_Foundations/02-quant-2.0-architecture|Quant 2.0 아키텍처]]
- [[02_Algorithms/00-algorithms-map|상황별 알고리즘]]
- [[05_Learning_Path/01-5-week-roadmap|5주 로드맵]]

#quant #foundations
