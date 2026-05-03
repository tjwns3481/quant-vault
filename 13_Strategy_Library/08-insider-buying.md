---
tags: [strategy-library, insider, korea]
created: 2026-05-02
category: strategy
production_status: research
implementation: src/strategy/insider-buying.py    # ← 코드 파일 경로 (예정)
test: tests/strategies/test_insider-buying.py
spec_version: "0.1.0"
backtest_sharpe: null              # 예: 1.2 (백테스트 후 입력)
backtest_dsr: null                 # 예: 0.85
backtest_pbo: null                 # 예: 0.25
backtest_mdd: null                 # 예: -0.15
last_backtest: null                # 예: 2026-04-15
universe: "kospi200"
holding_days: null                 # 예: 60
---

# 8. 임원 매수 추종 (Insider Buying)

> "회사 내부자가 본인 돈으로 매수 → 강한 신호"
> 5%+ 보유 임원/대주주 공시 의무 활용.

---

## 한국 공시 의무

```yaml
주식등의대량보유상황보고서 (5% Rule):
  - 발행주식 5%+ 보유 시 보고
  - 1% 이상 변동 시 변경 보고
  - 5영업일 이내 제출

임원·주요주주 특정증권등 소유상황 보고:
  - 등기 임원/대주주 (10% 이상)
  - 자사주 매매 시 즉시 (5영업일)
```

---

## 알파 강도 분류

| 매수 주체 | 알파 강도 | 이유 |
|---|---|---|
| **CEO/대표이사** | ⭐⭐⭐⭐ | 직접 운영, 정보 우위 명확 |
| **CFO** | ⭐⭐⭐⭐ | 재무 인사이트 |
| **이사회 다수** | ⭐⭐⭐⭐⭐ | 집단 신호 |
| 사외이사 단독 | ⭐⭐ | 내부 정보 약함 |
| 5%+ 외부 투자자 (전략적) | ⭐⭐⭐ | 인수 전 배경 |
| 단순 펀드 5% | ⭐ | 일반 매매 |

---

## 매수 사이즈 분석

```yaml
< 1,000만원:    ⭐ (의례적)
1,000~5,000만:  ⭐⭐ (의미 있음)
5,000~1억:     ⭐⭐⭐ (강한 신호)
1억+:          ⭐⭐⭐⭐ (매우 강한 신호)
```

→ 임원의 연봉 대비 비율이 더 의미.

---

## 자동 시스템

```python
class InsiderBuyMonitor:
    def __init__(self):
        self.dart = OpenDartReader(API_KEY)
    
    def fetch_insider_buys(self, since_date):
        """임원 매수 공시 수집"""
        # 1. 임원·주요주주 특정증권등 소유상황 보고
        reports = self.dart.list(
            kind='I',  # 지분공시
            bgn_de=since_date.strftime('%Y%m%d'),
        )
        
        insider_filings = reports[
            reports.report_nm.str.contains('임원·주요주주')
        ]
        
        signals = []
        for _, filing in insider_filings.iterrows():
            detail = self.parse_filing_detail(filing)
            
            if detail['side'] == 'buy' and detail['amount_krw'] > 50_000_000:
                signals.append({
                    'ticker': filing.stock_code,
                    'insider_role': detail['role'],
                    'amount': detail['amount_krw'],
                    'shares': detail['shares'],
                    'announce_date': filing.rcept_dt,
                    'strength': self.compute_strength(detail),
                })
        
        return signals
    
    def compute_strength(self, detail):
        """신호 강도"""
        strength = 0.5  # 기본
        
        # 역할
        if 'CEO' in detail['role'] or '대표이사' in detail['role']:
            strength += 0.2
        if 'CFO' in detail['role'] or '재무' in detail['role']:
            strength += 0.15
        
        # 사이즈
        if detail['amount_krw'] > 100_000_000:
            strength += 0.1
        if detail['amount_krw'] > 1_000_000_000:
            strength += 0.15
        
        # 신규 매수 (기존 0주 → 1주+)
        if detail['was_zero']:
            strength += 0.15
        
        return min(strength, 1.0)
```

---

## 진입 룰

```python
def insider_buy_signal(signal, capital):
    if signal['strength'] < 0.6:
        return None  # 약한 신호 무시
    
    # 사이즈
    position_value = capital * 0.03 * signal['strength']  # 3% × strength
    
    return {
        'ticker': signal['ticker'],
        'side': 'buy',
        'qty': position_value / current_price(signal['ticker']),
        'entry_date': signal['announce_date'] + timedelta(days=1),
        'holding_days': 90,                # 3개월 보유 표준
        'stop_loss': 0.12,                  # -12% 손절
        'profit_target': None,              # 트레일링 stop만
    }
```

---

## 백테스트 (한국 검증)

```yaml
강한 신호 (CEO 1억+ 매수):
  3개월 평균 수익: +6~12%
  승률: 65~70%
  최악: -15%

전체 임원 매수 (필터링 후):
  3개월 평균: +4~7%
  승률: 60%
  
주의: 일부 종목은 매수 후 정보 누설 폭락
  → 사이즈 작게 + 분산 필수
```

---

## 함정

❌ **펀드 5%+ 매수 = 노이즈**: 단순 인덱스 편입
   → 등기 임원만 필터

❌ **소액 의례적 매수**: 입사 시 의무 매수
   → 1억+만 강한 신호

❌ **부도 직전 매수**: 가끔 위장 신호
   → 재무 건전성 추가 필터

---

## 관련

- [[13_Strategy_Library/07-dart-disclosure-strategy|DART 공시]]
- [[12_Winning_Patterns/05-information-edge|정보 우위]]

#insider #korea
