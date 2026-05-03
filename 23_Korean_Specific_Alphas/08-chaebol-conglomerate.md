---
tags: [korean, chaebol]
created: 2026-05-03
category: korean-alpha
status: published
---

# 재벌 그룹 매매

---

## 한국 재벌 그룹

```yaml
삼성그룹: 삼성전자, 삼성SDI, 삼성물산, 삼성전기, ...
SK그룹: SK하이닉스, SK이노베이션, SK텔레콤, ...
LG그룹: LG전자, LG화학, LG에너지솔루션, ...
현대차그룹: 현대차, 기아, 현대모비스, ...
롯데그룹: 롯데케미칼, 롯데쇼핑, ...
```

---

## 그룹 내 상관

```yaml
삼성전자 ↑ → 삼성SDI, 삼성전기 ↑ (시간차)
LG전자 ↑ → LG디스플레이 ↑

지주사 ↑ → 자회사 ↑ (보통)
자회사 ↑ → 지주사 (NAV 상승) ↑
```

---

## 알파 발굴

### 1. 그룹 내 lag 추종
```python
# 삼성전자 +5% 다음날 → 삼성SDI 매수
def follow_group_leader():
    if samsung_electronics_today > 0.05:
        return 'long_samsung_sdi_tomorrow'
```

→ 평균 +1~2% / 1일

### 2. 지주사 NAV 디스카운트
```python
# 지주사 가격 vs 보유 자회사 가치 합
def holding_company_discount(holding, subsidiaries):
    nav = sum(price * shares for price, shares in subsidiaries)
    holding_market_cap = price * shares
    discount = (nav - holding_market_cap) / nav
    
    if discount > 0.40:  # 40% 디스카운트
        return 'long_holding'  # 디스카운트 축소 베팅
```

### 3. 그룹 신사업 발표
```yaml
삼성: 반도체 투자 발표 → 삼성전자, 삼성SDI 동조 상승
SK: AI/배터리 → SK하이닉스, SK이노베이션
```

---

## Pair Trading (그룹 내)

```python
INTRA_GROUP_PAIRS = [
    ('005930', '006400'),    # 삼성전자, 삼성SDI
    ('000660', '034730'),    # SK하이닉스, SK
    ('051910', '373220'),    # LG화학, LG에너지솔루션 (분사 후 cointegration 약함)
    ('005380', '012330'),    # 현대차, 현대모비스
]

# 주의: 일부 페어는 사업 분리/M&A로 cointegration 깨짐
# 분기 1회 재검증 필수
```

---

## 함정

❌ 그룹 내부 거래 (계열사 간 매매)
   → 단기 가격 왜곡 가능

❌ 정치 리스크 (재벌 회장 사건)
   → 그룹 전체 폭락

❌ 분할/합병
   → cointegration 깨짐

---

#chaebol #korean
