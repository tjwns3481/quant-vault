---
tags: [dashboard, moc]
created: 2026-05-03
category: general
status: published
---

# 🤖 Trading Bot Dashboard

> **이 노트가 vault의 컨트롤 센터.**
> 매일 첫 화면으로 열고 시작하세요.

---

## 🎯 빠른 액션

| 단축키 | 동작 |
|---|---|
| `Cmd + O` | 노트 빠른 검색 |
| `Cmd + P` | 명령어 팔레트 |
| `Cmd + Shift + G` | 그래프 뷰 |
| `Cmd + Shift + D` | 오늘 일일 노트 |
| `Cmd + Shift + T` | Templater 삽입 |
| `Cmd + Shift + P` | Git push |

---

## 📊 활성 전략 현황

```dataview
TABLE 
  production_status as "상태",
  backtest_sharpe as "Sharpe",
  backtest_dsr as "DSR",
  backtest_mdd as "MDD",
  last_backtest as "최근 검증"
FROM "13_Strategy_Library"
WHERE production_status != null AND production_status != "deprecated"
SORT backtest_sharpe DESC
```

## 🎯 검증 통과 후보 (Production-Ready)

```dataview
LIST
FROM "13_Strategy_Library"
WHERE backtest_sharpe > 1.0 
  AND backtest_dsr > 0.85
  AND backtest_pbo < 0.30
SORT backtest_sharpe DESC
```

## 📋 미완료 작업 (전체 vault)

```dataview
TASK
FROM ""
WHERE !completed
GROUP BY file.folder
LIMIT 20
```

## 📅 최근 7일 새 노트

```dataview
TABLE 
  file.cday as "생성일",
  file.folder as "폴더"
FROM ""
WHERE file.cday >= date(today) - dur(7 days)
SORT file.cday DESC
LIMIT 15
```

## 🚨 활성 인시던트

```dataview
TABLE 
  severity as "Severity",
  date as "발생일",
  status as "상태"
FROM "_Incidents"
WHERE status = "open"
SORT severity ASC
```

---

## 🗂 폴더 맵

### 🎯 핵심 (매일 참조)
- [[00_INDEX|📚 전체 INDEX]]
- [[12_Winning_Patterns/00-winning-patterns-map|🏆 Winning Patterns]]
- [[13_Strategy_Library/00-strategy-library-map|📚 Strategy Library]]
- [[23_Korean_Specific_Alphas/00-korean-alphas-map|🇰🇷 Korean Alphas]]

### 🛠 시스템 (구현 시 참조)
- [[10_Trading_Bot/00-trading-bot-map|🤖 Trading Bot]]
- [[11_DevOps_Production/00-devops-map|🚢 DevOps]]
- [[19_Code_Examples/00-code-examples-map|💻 Code]]

### 🔬 깊이 (필요 시 참조)
- [[03_Methodology/00-methodology-map|📐 Methodology]]
- [[08_Backtesting_Deep/00-backtesting-deep-map|🎯 Backtesting]]
- [[24_Performance_Risk_Analysis/00-performance-risk-map|📊 Performance]]

### 🔒 Personal
- [[06_Personal_Strategy/00-README|🔒 본인 전략 (보안)]]

---

## 🚀 워크플로우

### 매일 아침 (장 시작 전)
1. 봇 헬스체크
2. 어제 일일 노트 리뷰: [[_Daily/]]
3. 오늘 일일 노트 생성 (`Cmd + Shift + D`)

### 장 마감 후
1. PnL 확인 → 일일 노트에 기록
2. 이상한 결과 → Incident 노트 작성
3. 발견한 것 → Research Note

### 주간 (일요일)
1. 주간 리뷰 노트 생성
2. 약한 전략 → strategy_decay 분석
3. Git push

### 월간
1. 모든 spec_version 갱신
2. References 새 논문 추가

---

## 📈 vault 통계

```dataview
TABLE WITHOUT ID
  length(rows) as "노트 수"
FROM ""
GROUP BY file.folder
SORT length(rows) DESC
```

---

## 🔗 외부 자원

- [GitHub repo (private)]() — 봇 코드
- [Telegram Bot]() — 알림
- [Streamlit Dashboard]() — 실시간 모니터
- [DART API](https://opendart.fss.or.kr/) — 공시
- [KIS API](https://apiportal.koreainvestment.com/) — 매매

---

#dashboard #moc
