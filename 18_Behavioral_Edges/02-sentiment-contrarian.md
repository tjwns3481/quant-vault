---
tags: [behavioral, sentiment, contrarian]
created: 2026-05-02
category: behavioral
status: published
---

# 감성 역배팅 (Contrarian)

---

## 원리

```
"극단의 감정 = 가격 정점"
- 모두가 환호 → 매도
- 모두가 패닉 → 매수
```

---

## 측정 지표

### 1. Put/Call Ratio
```yaml
P/C > 1.5: 너무 많은 풋 (공포 극단) → 매수 신호
P/C < 0.5: 너무 많은 콜 (탐욕 극단) → 매도 신호

한국: 코스피200 옵션 P/C ratio
```

### 2. AAII Sentiment Survey
```yaml
Bull-Bear Spread:
  > 30: 너무 강세 (역신호)
  < -20: 너무 약세 (매수 기회)
```

### 3. CNN Fear & Greed Index
```
0-25:  Extreme Fear → Buy
75-100: Extreme Greed → Sell
```

### 4. VIX (Volatility Index)
```yaml
VIX < 12: 만족 → 위험
VIX 30~40: 두려움 → 기회
VIX 50+: 극단 패닉 → 매수
```

### 5. Retail Flow
```python
# 한국: 개인 순매수 큼 → 역지표 가능성
def retail_flow_signal(retail_net_buy_5d, total_volume_5d):
    if retail_net_buy_5d / total_volume_5d > 0.30:
        return 'distribution_pattern'  # 곧 약세
```

---

## 실전 사례

### 2020년 3월 (코로나 패닉)
```
VIX = 80 (역사적 극단)
P/C = 2.0
AAII: -40
CNN F&G: 5

→ 모든 contrarian 시그널 BUY
→ 6개월 후 +50%
```

### 2024년 (AI 광풍)
```
VIX = 12
P/C = 0.4
AAII: +35
CNN F&G: 80

→ Contrarian SELL 신호
→ 미실현 (시장이 더 오를 수도)
→ 신호 정확하나 timing 불확실
```

---

## 코드

```python
class ContrarianSignal:
    def __init__(self):
        self.thresholds = {
            'put_call_ratio': {'extreme_buy': 1.5, 'extreme_sell': 0.5},
            'vix': {'extreme_buy': 35, 'extreme_sell': 12},
            'aaii_spread': {'extreme_buy': -20, 'extreme_sell': 30},
        }
    
    def signal(self, indicators):
        signals = []
        for ind, val in indicators.items():
            t = self.thresholds.get(ind)
            if t and val > t['extreme_buy']:
                signals.append('contrarian_buy')
            elif t and val < t['extreme_sell']:
                signals.append('contrarian_sell')
        
        # 다수결
        if signals.count('contrarian_buy') >= 2:
            return 'BUY'
        elif signals.count('contrarian_sell') >= 2:
            return 'SELL'
        return 'HOLD'
```

---

## 함정

❌ **너무 일찍 진입**: "Markets can stay irrational longer than you can stay solvent"
   → 트레일링 stop 필수

❌ **단일 지표 의존**: VIX만 보면 부정확
   → 다중 지표 confirmation

---

## 출처

- [Lighthouse Macro — Sentiment Contrarian](https://open.substack.com/pub/lighthousemacro/p/sentiment-and-positioning-the-contrarian-216)
- [TraderHQ — Contrarian Investing](https://traderhq.com/how-to-leverage-behavioral-finance-contrarian-investing/)

#contrarian #sentiment
