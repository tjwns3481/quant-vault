---
tags: [winning-patterns, edge, information, dart]
created: 2026-05-02
category: winning-patterns
status: published
---

# 5. 정보 우위 (DART 공시 / PEAD)

> 한국에서 가장 강한 알파의 원천.
> 일반인이 못 읽거나 늦게 읽는 정보를 빠르게 처리.

---

## PEAD (Post-Earnings Announcement Drift) ⭐⭐⭐

> 1968년 Ball & Brown 발견. 50년+ 지속되는 가장 persistent한 anomaly.

📄 [Wikipedia: Post-earnings-announcement drift](https://en.wikipedia.org/wiki/Post%E2%80%93earnings-announcement_drift)
📄 [DayTrading.com — PEAD Strategy](https://www.daytrading.com/post-earnings-announcement-drift-pead-strategy)
📄 [Quantpedia — Post-Earnings Announcement Effect](https://quantpedia.com/strategies/post-earnings-announcement-effect)

### 현상
- 어닝 서프라이즈 후 가격이 **수일~수주에 걸쳐** drift
- 양의 서프라이즈 → 추가 상승
- 음의 서프라이즈 → 추가 하락

### 역사적 수익률
```
연 8.76% ~ 43.08% (다양한 연구)
최근: 상위 SUE 10분위 - 하위 10분위 → 3개월 5.1% (연 20%+)
```

### SUE (Standardized Unexpected Earnings) 계산
```python
def standardized_unexpected_earnings(eps_actual, eps_estimate, eps_std):
    """
    eps_actual:    발표된 EPS
    eps_estimate:  애널리스트 추정 평균
    eps_std:       추정의 표준편차
    """
    return (eps_actual - eps_estimate) / eps_std
```

### 거래 룰
```python
def pead_signal(announcements, holding_days=63):
    """
    announcements: 어닝 발표 일자 + SUE
    holding_days: 보유 기간 (보통 60~90일)
    """
    # 1. SUE 상위 10분위 매수, 하위 10분위 매도
    today_announcements = announcements[announcements.date == today]
    
    sue_quantile = today_announcements.sue.rank(pct=True)
    long_universe = today_announcements[sue_quantile > 0.9]
    short_universe = today_announcements[sue_quantile < 0.1]
    
    return {
        'long': long_universe.ticker.tolist(),
        'short': short_universe.ticker.tolist(),
        'hold_until': today + timedelta(days=holding_days),
    }
```

### 한국 적용
- DART API로 실적 발표 일자/내용 수집
- 컨센서스: FnGuide, Wisefn, 네이버금융
- 분기 발표 직후 1~3일 내 진입
- 보유: 30~60일 (90일 표준)

### 왜 약화되는가?
- 미국 시장은 약화됨 (효율성 ↑)
- 한국은 **여전히 강함** (애널리스트 커버리지 낮음, 외국인 미진입 종목)

### 고도화 (CNN 활용 2024 연구)
- CNN으로 매수 확률 예측 → 상위 10분위 vs 하위 → +3.6% / 63일
- 단순 SUE보다 우월

---

## DART 공시 모니터링

### 알파가 있는 공시 종류
```yaml
강한 알파:
  - 자사주 매입 / 소각
  - 임원 자사주 매수 (내부자 매수)
  - 주식분할 / 액면병합 발표
  - 무상증자 비율 큰 것
  - 대규모 신규 계약
  - 주요 사업 부문 매각
  - 경영권 변경

중간 알파:
  - 분기 실적 (별도 분석 필요)
  - 매출/영업이익 정정공시
  - 신규사업 진출
  - 투자 결정

약한 알파 (또는 노이즈):
  - 주주총회 일반 안건
  - 임원 변경 (대표이사 외)
  - 일반 자율공시
```

### 한국 DART NLP 알파 발굴

```python
import OpenDartReader

dart = OpenDartReader('YOUR_API_KEY')

# 1. 자사주 매입 결정
buyback = dart.list(
    corp_code=ticker,
    kind='C',  # C = 발행공시
    bgn_de='20260101',
    end_de='20260501'
)
buyback_announcements = buyback[
    buyback.report_nm.str.contains('자기주식취득')
]

# → 매입 발표 후 30~60일 평균 +5~8% (역사적)
```

### 임원 매수 (내부자 정보)
```python
# 등기 임원의 자사주 매수 = 강한 신호
insider_buys = dart.list(
    kind='I',  # I = 지분공시
    bgn_de='20260101'
)

filtered = insider_buys[
    insider_buys.report_nm.str.contains('주식등의대량보유') &
    insider_buys.report_nm.str.contains('취득')
]

# 임원 매수 후 1~3개월 평균 +6%+ (소형주에서 더 강함)
```

---

## 정보 우위의 4단계

### Level 1: 같은 정보, 빠른 처리
- 누구나 볼 수 있는 공시
- 자동화로 1초 내 분석
- 한국 1인 봇이 가능 ⭐

### Level 2: 같은 정보, 깊은 처리
- 분기보고서 MD&A 변화 분석
- 사업보고서 N-gram 변화
- LLM으로 의미 추출
- 가능하나 시간 투자 큼

### Level 3: 비공개 정보 (insider)
- 임원 매수 (공시되긴 함)
- 애널리스트 사전 정보 (불법)
- 기업탐방
- 일반인은 어려움

### Level 4: 대안 데이터
- 위성 영상 (매장 트래픽)
- 신용카드 결제
- SNS 감성 ([[09_Advanced_Topics/07-nlp-for-finance-korean]])
- 자본 필요

→ **한국 1인 봇 = Level 1 + Level 2 자동화**

---

## DART 자동 모니터링 시스템

```python
import asyncio
from datetime import datetime

class DARTMonitor:
    def __init__(self, dart_client, interest_filters):
        self.dart = dart_client
        self.filters = interest_filters
        self.last_check = datetime.now()
    
    async def poll_loop(self):
        """5분마다 신규 공시 체크"""
        while True:
            new_disclosures = await self.fetch_new()
            for d in new_disclosures:
                signal = self.classify(d)
                if signal:
                    await self.event_bus.publish(
                        DisclosureEvent(d, signal)
                    )
            self.last_check = datetime.now()
            await asyncio.sleep(300)
    
    def classify(self, disclosure):
        """공시 분류 + 알파 점수"""
        title = disclosure.report_nm
        
        # 룰 기반 (빠름)
        if '자기주식취득' in title:
            return Signal('long', strength=0.7, hold_days=60)
        elif '주식소각' in title:
            return Signal('long', strength=0.8, hold_days=90)
        elif '횡령' in title or '배임' in title:
            return Signal('avoid', strength=1.0)
        
        # NLP 분석 (느림, 필요 시)
        if disclosure.is_quarterly_report:
            return self.analyze_quarterly_with_llm(disclosure)
        
        return None
```

---

## 검증된 알파의 예시 (한국)

```yaml
자사주 매입 발표 → +3~8% / 60일:
  성공률: 65%
  최대 손실: -10% (시장 전반 하락 시)
  
임원 매수 (대량 매수, 5%+):
  +5~12% / 90일
  성공률: 60%
  
무상증자 (50%+ 비율):
  +2~5% / 30일 (배당락 직후)
  
장기간 적자 → 흑자 전환:
  +10~30% / 6개월 (PEAD의 강한 케이스)
```

---

## 사업화 가치 ⭐⭐⭐⭐⭐

> **한국 1인 퀀트 사업화 1순위.**

### 가능한 서비스
1. **DART 알림 SaaS** — 특정 공시 발생 시 텔레그램 (월 9,900~)
2. **공시 분석 리포트** — 알파 점수 부여 (월 19,900~)
3. **자동매매 신호** — DART 신호 + 기술적 분석 (월 49,900~)
4. **백테스트된 룰북** — DART 알파 룰 50개 (1회 99,000)

---

## 관련

- [[02_Algorithms/05-alternative-data|대안 데이터]]
- [[09_Advanced_Topics/07-nlp-for-finance-korean|한국어 NLP]]
- [[13_Strategy_Library/02-pead-strategy|PEAD 전략 코드]]

#information-edge #pead #dart
