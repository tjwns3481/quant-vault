---
tags: [performance, decay]
created: 2026-05-03
category: performance
status: published
---

# Strategy Decay 감지

> 모든 알파는 영원하지 않다. 사라지기 전에 감지해야.

---

## Decay 원인

```yaml
1. 시장 효율화:
   다른 사람들이 같은 알파 발견
   
2. 시장 구조 변화:
   HFT 등장, ETF 비중 증가, 규제

3. 레짐 변화:
   강세장 → 약세장
   저금리 → 고금리

4. Capacity 한계:
   너무 큰 자본 → 시장 충격
```

---

## 감지 메트릭

### 1. Rolling Sharpe 감소
```python
def detect_sharpe_decay(returns):
    recent_sharpe = sharpe(returns[-60:])
    historical_sharpe = sharpe(returns[:-60])
    
    if recent_sharpe < historical_sharpe * 0.5:
        return 'decay_detected'
```

### 2. T-stat 감소
```python
def t_stat_decay(returns):
    t_recent = returns[-60:].mean() / returns[-60:].sem()
    t_historical = returns[:-60].mean() / returns[:-60].sem()
    
    if t_recent < 1.0 and t_historical > 2.0:
        return 'decay_detected'
```

### 3. 신호 빈도 변화
```python
def signal_frequency_change(signals):
    recent_freq = sum(signals[-30:]) / 30
    avg_freq = sum(signals) / len(signals)
    
    if recent_freq < avg_freq * 0.3:
        return 'few_signals'  # 전략이 작동 안 함
```

### 4. Hit Rate 감소
```python
def hit_rate_decay(trades):
    recent = sum(t.pnl > 0 for t in trades[-30:]) / 30
    historical = sum(t.pnl > 0 for t in trades[:-30]) / len(trades[:-30])
    
    if recent < historical * 0.7:
        return 'hit_rate_decay'
```

---

## 대응

```yaml
경미 (Sharpe 70%로 감소):
  - 사이즈 축소 (50%)
  - 모니터 강화

중간 (Sharpe 50%로 감소):
  - 사이즈 25%로
  - 전략 재학습 (drift 확인)
  - 새 전략 개발 시작

심각 (Sharpe 음수 30일+):
  - 전략 정지
  - 사후 분석 (왜 사라졌나?)
  - 다른 알파 탐색
```

---

## 알파 lifecycle

```yaml
발견:           Sharpe 2.0+
초기 활용:      Sharpe 1.5
포화:           Sharpe 1.0
감소:           Sharpe 0.5
사라짐:         Sharpe 0
역방향:         Sharpe < 0 (가끔)

→ 평균 활용 기간: 1~5년
→ 항상 새 알파 탐색 필수
```

---

#decay #strategy
