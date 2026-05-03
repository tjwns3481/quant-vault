---
tags: [strategy-library, pead, earnings]
created: 2026-05-02
category: strategy
production_status: research
implementation: src/strategy/pead-strategy.py    # ← 코드 파일 경로 (예정)
test: tests/strategies/test_pead-strategy.py
spec_version: "0.1.0"
backtest_sharpe: null              # 예: 1.2 (백테스트 후 입력)
backtest_dsr: null                 # 예: 0.85
backtest_pbo: null                 # 예: 0.25
backtest_mdd: null                 # 예: -0.15
last_backtest: null                # 예: 2026-04-15
universe: "kospi200"
holding_days: null                 # 예: 60
---

# 2. PEAD (Post-Earnings Announcement Drift) ⭐⭐⭐

> 한국 1인 봇 1순위 전략. 50년+ 검증된 가장 persistent한 anomaly.

---

## 핵심

> 어닝 서프라이즈 후 가격이 1~3개월 동안 같은 방향으로 drift.

📄 [Wikipedia: PEAD](https://en.wikipedia.org/wiki/Post%E2%80%93earnings-announcement_drift)
📄 [Quantpedia — PEAD](https://quantpedia.com/strategies/post-earnings-announcement-effect)

---

## 전체 코드 (한국 적용)

```python
import pandas as pd
import numpy as np
from datetime import timedelta
import OpenDartReader

class PEADStrategy:
    def __init__(self, holding_days=63, top_pct=0.1, stop_pct=0.10):
        self.holding_days = holding_days
        self.top_pct = top_pct
        self.stop_pct = stop_pct
        self.dart = OpenDartReader('YOUR_API_KEY')
    
    def compute_sue(self, ticker, announcement_date):
        """SUE = (실제 EPS - 컨센서스) / 컨센서스 표준편차"""
        actual_eps = self.get_reported_eps(ticker, announcement_date)
        consensus = self.get_analyst_consensus(ticker, announcement_date)
        
        if consensus.std() == 0 or pd.isna(consensus.mean()):
            return None
        
        return (actual_eps - consensus.mean()) / consensus.std()
    
    def daily_signals(self, today):
        """장 마감 후 신호 생성"""
        # 오늘 발표한 종목들
        announcements = self.dart.list(
            kind='A',
            bgn_de=today.strftime('%Y%m%d'),
            end_de=today.strftime('%Y%m%d'),
        )
        announcements = announcements[
            announcements.report_nm.str.contains('분기보고서|반기보고서|사업보고서')
        ]
        
        # SUE 계산
        sue_data = []
        for _, ann in announcements.iterrows():
            sue = self.compute_sue(ann.corp_code, today)
            if sue is not None:
                sue_data.append({'ticker': ann.stock_code, 'sue': sue})
        
        if not sue_data:
            return []
        
        df = pd.DataFrame(sue_data)
        threshold = df.sue.quantile(1 - self.top_pct)
        
        # 상위 10분위 long 신호
        signals = df[df.sue > threshold].copy()
        signals['side'] = 'long'
        signals['exit_date'] = today + timedelta(days=self.holding_days)
        signals['stop_loss'] = self.stop_pct
        
        return signals.to_dict('records')
    
    def manage_position(self, position, current_price):
        """포지션 관리"""
        # 1. 시간 만료
        if datetime.now() >= position['exit_date']:
            return 'close'
        
        # 2. 손절
        loss_pct = (current_price / position['entry_price'] - 1)
        if loss_pct < -self.stop_pct:
            return 'stop_loss'
        
        # 3. Trailing stop (선택)
        if position.get('high_since_entry'):
            trailing = position['high_since_entry'] * (1 - self.stop_pct)
            if current_price < trailing:
                return 'trailing_stop'
        
        return 'hold'
```

---

## 백테스트 결과 기대치

```yaml
한국 KOSPI200 (10년 백테스트):
  연 수익: 8~15%
  Sharpe: 0.9~1.3
  MDD: -15~-20%
  승률: 58~63%
  R:R: 1.5:1
  
약점:
  - 시장 전체 폭락 시 (코로나, 인플레)
  - 어닝 시즌 외 신호 적음 (분기 4번)
```

---

## 강화 변형 3가지

### A. SUE + 가격 모멘텀 결합
```python
# PEAD + 발표 직후 1일 가격 반응 강화
def enhanced_pead_signal(ticker, announce_date):
    sue = compute_sue(ticker, announce_date)
    
    # 발표 후 1일 가격 반응
    next_day_return = price[announce_date + 1] / price[announce_date] - 1
    
    # 둘 다 양이면 강한 신호
    if sue > 1.5 and next_day_return > 0.02:
        return 'strong_long', 1.0
    elif sue > 0.5 and next_day_return > 0.01:
        return 'long', 0.5
    return None, 0
```

### B. CNN 기반 (2024 연구)
```yaml
입력: 발표 직후 5일 차트 이미지 (CNN)
출력: 매수 확률
효과: +3.6% / 63일 (단순 SUE 대비)
```

### C. 컨센서스 정정 결합
```python
# 발표 후 애널리스트 추정 상향 조정 → 추가 강한 신호
def consensus_revision_signal(ticker, days_after_announce=5):
    estimates_before = consensus_5_days_before
    estimates_after = consensus_5_days_after
    revision = (estimates_after - estimates_before) / abs(estimates_before)
    
    if revision > 0.05:
        return 'strong_long_continuation'
```

---

## 한국 시장 특이성

```yaml
유리한 점:
  - 애널리스트 커버리지 낮음 → mispricing 큼
  - 외국인 미진입 종목에서 더 강함
  - 분기 발표 일정 명확 (4월/8월/11월/3월)

불리한 점:
  - 컨센서스 데이터 무료 X (FnGuide 유료)
  - 일부 종목 거래량 부족
  - 공매도 어려움 (long-only로 운영)
```

---

## 구현 체크리스트

- [ ] DART API 키 발급
- [ ] 컨센서스 데이터 소스 (FnGuide / Wisefn)
- [ ] 분기 발표 일정 모니터
- [ ] SUE 계산 + 백테스트
- [ ] 진입 규칙 (장 마감 후, 다음날 시가)
- [ ] 보유 60~90일
- [ ] 손절 -10~-15%

---

## 사업화 가치 ⭐⭐⭐⭐⭐

```yaml
SaaS:
  "분기 PEAD 알림 + 백테스트 룰북"
  월 19,900원

Premium:
  "자동매매 신호 + 메타 분석"
  월 49,900원
```

---

## 출처

📄 Ball & Brown (1968) — 첫 발견
📄 Bernard & Thomas (1989) — *Post-Earnings-Announcement Drift*
📄 [SSRN — Recent PEAD Research](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4589824)

---

## 관련

- [[12_Winning_Patterns/05-information-edge|정보 우위]]
- [[13_Strategy_Library/07-dart-disclosure-strategy|DART 전략]]

#pead #earnings #strategy
