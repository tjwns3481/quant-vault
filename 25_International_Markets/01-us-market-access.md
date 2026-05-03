---
tags: [international, us]
created: 2026-05-03
category: international
status: published
---

# 미국 시장 접근 (한국 1인 봇)

---

## 옵션 1: 한국 broker 해외주식

```yaml
한국투자증권 / 키움증권 / 미래에셋:
  장점:
    - KRW로 직접 거래
    - 한국 세금 처리
    - 익숙한 UI
    - 통합 자산관리

  단점:
    - 환전 수수료 (1~2%)
    - 거래수수료 높음 (0.25~0.5%)
    - 시간외 거래 제한
    - API 일부 제한

  세금:
    - 양도세 22% (250만원 공제)
    - 매년 신고
```

---

## 옵션 2: 해외 broker 직접

### Interactive Brokers (IBKR)
```yaml
장점:
  - 가장 저렴한 수수료 (0.005/share)
  - 글로벌 (135 시장, 33 통화)
  - 좋은 API (TWS, IB Gateway)
  - Margin / Futures 가능

단점:
  - 영어 UI
  - 한국 세금 직접 처리
  - 외환 신고 (5만 달러+)
  - 입출금 복잡 (한국에서)
```

### Schwab / Fidelity
- 미국 거주자만 (한국에서 어려움)

### TastyTrade
- 옵션 트레이딩 전문
- 한국에서 가입 가능

---

## 옵션 3: ETF로 간접

### 한국 상장 미국 ETF
```yaml
TIGER 미국S&P500 (360750)
KODEX 미국S&P500 (379800)
TIGER 미국나스닥100 (133690)
KODEX 미국빅테크10 (488180)

→ KRW로 미국 시장 노출
→ 환율 위험 (헤지 안 됨)
→ 환헷지 ETF: 360200 (TIGER 미국S&P500H)
```

장점:
- 환전/세금 단순
- KRW 입출금
- 양도세 0% (개인 일반)

단점:
- 종목 선택 X (인덱스만)
- 시간대 갭 (개장 시 갭)

---

## API 비교 (KIS vs IBKR)

| 항목 | KIS Open API | IBKR API |
|---|---|---|
| 시장 | 한국 + 일부 해외 | 글로벌 |
| 비용 | 무료 | 무료 |
| 언어 | 한국어 | 영어 |
| WebSocket | ✅ | ✅ |
| Python 라이브러리 | 공식 GitHub | ib_insync (커뮤니티) |
| 학습 곡선 | 쉬움 | 중간 |

---

## 권장 (1인 봇)

```yaml
초급 (자본 < 1억):
  KIS API + 한국 상장 미국 ETF
  
중급 (자본 1~10억):
  KIS API (한국) + IBKR (미국)
  병행 운영
  
고급 (자본 10억+):
  IBKR 메인
  Bloomberg Terminal 검토
```

---

#us-market #ibkr #kis
