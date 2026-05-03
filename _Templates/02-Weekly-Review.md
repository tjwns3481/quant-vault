---
tags: [weekly, review]
week: <% tp.date.now("YYYY-[W]WW") %>
---

# 📅 Week <% tp.date.now("WW") %> (<% tp.date.now("YYYY-MM-DD", -7) %> ~ <% tp.date.now("YYYY-MM-DD") %>)

## 📊 주간 성과

### 자본
- 시작: ___ KRW
- 종료: ___ KRW
- 주간 수익률: ___ %
- 누적 수익률 (YTD): ___ %

### 지표
- Sharpe (rolling 30d): ___
- Sortino: ___
- MDD (current): ___ %
- Win Rate: ___ %

## 🎯 활성 전략 리뷰

```dataview
TABLE 
  production_status as "상태",
  backtest_sharpe as "Sharpe",
  last_backtest as "최근 검증"
FROM "13_Strategy_Library"
WHERE production_status != "deprecated" AND production_status != null
SORT backtest_sharpe DESC
```

## ⚠️ 이슈 / 인시던트
- 

## 🧠 이번 주 학습
- 

## 📚 새 노트
```dataview
LIST
FROM ""
WHERE file.cday >= date(<% tp.date.now("YYYY-MM-DD", -7) %>)
SORT file.cday DESC
```

## 🎯 다음 주 계획
- [ ] 

## 🔗
- [[<% tp.date.now("YYYY-MM-DD", -7) %>|지난 주 일일 노트들]]
- [[00_BOT_DASHBOARD]]
