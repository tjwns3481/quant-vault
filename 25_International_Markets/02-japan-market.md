---
tags: [international, japan]
created: 2026-05-03
category: international
status: published
---

# 일본 시장 (TOPIX)

> 2024~2026 글로벌 주목. 한국과 시간대 동일.

📄 [Goldman Sachs — Japanese Equities Alpha](https://am.gs.com/en-us/advisors/insights/article/2026/japanese-equities-offer-potential-opportunities)

---

## 시장 개요

```yaml
지수: TOPIX, Nikkei 225
거래소: Tokyo Stock Exchange (TSE)
거래시간:
  09:00~11:30 (오전)
  12:30~15:00 (오후)
  → 한국과 거의 동일 (한국 09:00~15:30)

거래 비중:
  외국인: 60%+ (외국인이 시장을 움직임)
  기관:   30%
  개인:   10% (한국과 정반대)
```

---

## 알파 기회 (2024~)

```yaml
1. Corporate Reform (기업개혁):
   - 자사주 매입 활발
   - PBR < 1 종목 정부 압박
   - 가치주 재평가
   
2. AI/반도체 (도쿄일렉트론, 어드밴테스트):
   - 한국과 동일 테마
   
3. 일본 금리 인상:
   - 제로금리 → 0.5%
   - 은행/보험주 강세
   - 엔/달러 강세 (수출 기업 약세)
   
4. 기업 governance:
   - Tokyo Pro 시장 정비
   - ESG 강조
```

---

## 한국 1인 봇 접근

### KIS / 미래에셋 등
```yaml
일본 주식 거래 가능
- 매매 가능 (KRW → JPY 환전)
- 지정가 / 시장가
- 단, 분봉 미만 데이터 제한

수수료: 0.3~0.5% (한국 0.015 vs 비쌈)
환율 위험: 있음
```

### IBKR
```yaml
- TSE 직접 접근
- 0.05% 수수료
- 영어 자료
- 권장 (자본 1억+)
```

### ETF (한국 상장)
```yaml
TIGER 일본니케이225 (241180)
KODEX 일본TOPIX100 (101280)
KODEX 일본대표주(H) (262560)
```

---

## 트레이딩 전략

### 1. Kospi-Topix Pair
```python
# 한국과 일본 주가 cointegration
# 비슷한 산업 (반도체) 분산
```

### 2. JPY 강세 시 대형주 매도
```yaml
JPY/USD 5%+ 강세:
  - 도요타, 소니 같은 수출주 약세
  - 내수주 (주류, 통신) 강세
```

### 3. PBR < 1 가치주 회복
```yaml
일본 정부 PBR < 1 종목 자사주매입 압박
→ 매년 100+ 종목 발표
→ 발표 후 30일 평균 +5%
```

---

## 함정

❌ 거래시간 차이 (1시간 점심 휴식)
❌ 데이터 비쌈 (Bloomberg)
❌ 영어 자료 제한적

---

#japan #topix
