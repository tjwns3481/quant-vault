---
tags: [code-examples, moc]
created: 2026-05-02
category: code
status: published
---

# 💻 Code Examples — MOC

> 통합 Python 예제. 복붙 후 수정 시작 가능 수준.

---

## 노트

1. [[19_Code_Examples/01-bot-skeleton|봇 전체 골격 (Event-Driven)]]
2. [[19_Code_Examples/02-pead-implementation|PEAD 구현]]
3. [[19_Code_Examples/03-pairs-trading-implementation|Pairs Trading 구현]]
4. [[19_Code_Examples/04-meta-labeling-implementation|Meta-Labeling 구현]]
5. [[19_Code_Examples/05-vectorbt-backtest|vectorbt 백테스트]]
6. [[19_Code_Examples/06-kis-api-wrapper|KIS API 래퍼]]
7. [[19_Code_Examples/07-dart-monitor|DART 모니터링]]
8. [[19_Code_Examples/08-telegram-alerter|Telegram 알림]]

---

## 사용법

```bash
git clone https://github.com/yourname/quant-bot
cd quant-bot
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # API key 입력
python -m src.main --strategy pead
```

---

#code #moc
