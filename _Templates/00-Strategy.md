<%*
const title = await tp.system.prompt("전략 이름");
const ticker = await tp.system.prompt("주요 종목/유니버스 (예: kospi200)", "kospi200");
-%>
---
tags: [strategy-library, draft]
created: <% tp.date.now("YYYY-MM-DD") %>
strategy_name: <% title %>
implementation: src/strategy/<% title.toLowerCase().replace(/\s+/g, "_") %>.py
test: tests/strategies/test_<% title.toLowerCase().replace(/\s+/g, "_") %>.py
production_status: research      # research | paper | live | deprecated
spec_version: 0.1.0
backtest_sharpe: null
backtest_dsr: null
backtest_pbo: null
backtest_mdd: null
last_backtest: null
universe: <% ticker %>
holding_days: null
---

# <% title %>

## 🎯 가설 (Hypothesis)
> 한 줄로: 왜 이 전략이 작동해야 하는가?

(경제적 근거 명시. 단순 "통계적 유의"는 부족함.)

## 📋 룰 (Rules)

### 진입 조건
- [ ] 조건 1
- [ ] 조건 2

### 청산 조건
- [ ] 익절: 
- [ ] 손절: 
- [ ] 시간 만료: 

### 필터
- 거래대금 > 10억/일
- 시총 > 1000억
- 

## 🧪 백테스트 결과
| 지표 | 값 | 통과 기준 |
|---|---|---|
| Sharpe | ? | > 1.0 |
| DSR | ? | > 0.85 |
| PBO | ? | < 0.30 |
| MDD | ? | > -25% |
| Win Rate | ? | > 50% |
| R:R | ? | > 1.5 |

## ⚠️ 함정 (Pitfalls)
- 

## 🔗 관련
- 코드: `<% tp.frontmatter.implementation %>`
- 테스트: `<% tp.frontmatter.test %>`
- 이론 근거: [[]]
- 비슷한 전략: [[]]

## 📚 출처
- 

## 📝 변경 이력
- <% tp.date.now("YYYY-MM-DD") %>: 초안 작성
