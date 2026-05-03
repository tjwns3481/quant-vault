---
tags: [devops, sre, runbook, incident]
created: 2026-05-02
category: devops
status: published
---

# SRE Runbook + Incident Response

> "잠자다 알림 와도, runbook 보면 누구나 처리 가능"

---

## SLO (Service Level Objectives)

```yaml
1인 트레이딩봇 SLO:
  Availability:        99.0% (장 시간 중)    # 6.5h * 0.99 = 6.5h - 4분
  Order success rate:  > 95%
  Order latency p99:   < 2초
  Data staleness:      < 60초
  Position accuracy:   100% (mismatch 0)

Error Budget:
  월 다운타임 한도: 130분 (장중 기준)
  → 초과 시 신규 기능 개발 정지, 안정성에 집중
```

---

## Incident Severity

| Severity | 정의 | 대응 시간 | 예시 |
|---|---|---|---|
| **SEV-1** | 자본 손실 또는 큰 위험 | 즉시 | Kill switch 작동, 큰 mismatch |
| **SEV-2** | 매매 중단 | 30분 내 | API 단절, DB 다운 |
| **SEV-3** | 성능 저하 | 4시간 내 | 슬리피지 증가, 알림 지연 |
| **SEV-4** | 사용자 영향 없음 | 1일 내 | 대시보드 일부 안 보임 |

---

## Incident Response 5-Step

```
1. DETECT    — 알림 수신
2. ASSESS    — Severity 판단 (5분 내)
3. MITIGATE  — 일단 멈추거나 우회 (즉시)
4. RESOLVE   — 근본 원인 수정
5. POSTMORTEM — 사후 분석 + 재발 방지
```

---

## Runbook 1: 봇 다운 (SEV-2)

### 증상
- Prometheus alert: `BotDown`
- 텔레그램 🚨 메시지

### 확인
```bash
# 1. 컨테이너 상태
docker ps | grep trading-bot
# 또는 K8s
kubectl get pod -l app=trading-bot

# 2. 로그
docker logs --tail 100 trading-bot
# 또는
kubectl logs -l app=trading-bot --tail=100

# 3. 최근 종료 이유
kubectl describe pod ... | grep -A5 "Last State"
```

### 즉시 조치 (5분)
```bash
# 1. 거래소에서 미체결 주문 확인
curl https://api.kis.com/orders/active

# 2. 위험 큰 미체결 → 즉시 취소
curl -X DELETE https://api.kis.com/orders/{id}

# 3. 봇 재시작
docker compose restart trading-bot
# 또는
kubectl rollout restart deployment/trading-bot

# 4. 시작 후 reconciliation 통과 확인
kubectl logs -l app=trading-bot | grep "reconciliation"
```

### 근본 원인 분석
- 메모리 누수? → `docker stats` 히스토리
- 처리 안 한 예외? → traceback 분석
- DB 연결? → DB 자체 헬스체크

### 재발 방지
- 메모리 누수: 24h 자동 재시작 추가
- 예외: 핸들러 추가 + 테스트
- DB: connection pool 재시도 로직

---

## Runbook 2: Position Mismatch (SEV-1)

### 증상
- Alert: `PositionMismatch`
- 봇 portfolio ≠ 거래소 portfolio

### 즉시 조치 (10분)
```bash
# 1. 봇 일시 정지 (신규 주문 금지)
curl -X POST http://bot/admin/pause

# 2. 차이 분석
python -m src.tools.reconcile_diff
# 출력:
#   ticker  bot  exchange  diff
#   005930  100  80        +20

# 3. 원인 분석
# - Fill 누락? (DB에 없는데 거래소에 있음)
# - 외부 매매? (수동으로 거래소 직접 주문?)
# - 봇 버그?

# 4. 결정
# A) 거래소가 정답 → 봇 portfolio 수정
python -m src.tools.sync_from_exchange

# B) 봇이 정답 → 거래소 차이만큼 매매
python -m src.tools.flatten_difference

# C) 모르겠음 → 모두 청산 (안전)
python -m src.tools.flatten_all
```

### 사후 분석
- WebSocket 끊겼을 때 fill 누락?
- API 응답 처리 버그?
- 외부 매매 가능성? (계정 보안)

---

## Runbook 3: API 단절 (SEV-2)

### 증상
- `exchange_api_duration_seconds` 모두 timeout
- Circuit Breaker open

### 단계별 대응
```bash
# 1. 우리 쪽 인터넷 확인
curl -I https://google.com
ping kis.com

# 2. 거래소 상태 페이지
# - https://www.koreainvestment.com/notice
# - 거래소 점검 일정?

# 3. 다른 API 키 시도 (rotation 키)

# 4. 단절 30분 초과 시:
#    - Kill Switch 활성화 (이미 자동)
#    - 미체결 주문은 거래소에 그대로 (나중에 처리)
#    - 봇은 살아있으나 매매 안 함
```

### 30분+ 단절 시
```python
# 모든 미체결 주문이 timeout 됐다고 가정
# 재연결 후 reconcile에서 실제 상태 확인
```

---

## Runbook 4: 일일 손실 한도 도달 (SEV-1)

### 증상
- Alert: `DailyLossLimit`
- Today P&L < -2%

### 즉시 조치 (자동)
```python
# 자동 발생 (Kill Switch가 처리)
# Risk Engine이 자동으로:
#   1. 신규 주문 차단
#   2. 미체결 취소
#   3. (옵션) 전체 청산
```

### 인간 개입
```
1. 알림 받음 → 봇 정지 확인
2. 손실 분석:
   - 한 종목? 한 전략? 시장 전반?
   - 백테스트 예상 범위 내?
3. 결정:
   - 일시적 → 다음날 재개
   - 시스템 문제 → 수정 후 재개
   - 전략 자체 문제 → 페이퍼로 복귀
```

---

## Runbook 5: 슬리피지 폭증 (SEV-3)

### 증상
- 평균 슬리피지가 백테스트 가정 2배+

### 분석
```sql
-- 종목별 슬리피지 비교
SELECT 
    ticker,
    AVG(actual_price - signal_price) / AVG(signal_price) * 10000 as slippage_bps,
    COUNT(*) as trades
FROM fills f JOIN signals s USING (signal_id)
WHERE date >= CURRENT_DATE - 7
GROUP BY ticker
ORDER BY slippage_bps DESC;
```

### 대응
- 특정 종목 → universe에서 제외
- 시간대 (장 시작 1분) → 그 시간 매매 금지
- 거래량 부족 → 더 큰 종목으로
- 시장가 → 지정가로 변경

---

## Postmortem 템플릿

```markdown
# Incident Postmortem: YYYY-MM-DD-{title}

## 요약
- 시작: 14:23 KST
- 종료: 15:01 KST
- 영향: 미체결 12건, 손실 45만원

## 타임라인
- 14:23 — 첫 알림 수신
- 14:25 — DB 다운 확인
- 14:27 — DB 재시작 시도
- 14:35 — DB 복구
- 15:01 — 봇 정상화

## 근본 원인
PostgreSQL connection pool 한도 초과.
hourly cron이 leaked connections.

## 해결
- Connection 명시적 close
- Pool size 20 → 50
- Connection lifecycle test 추가

## 재발 방지
- [ ] Connection leak 모니터링 alert 추가
- [ ] Pool exhausted 시 자동 재시작
- [ ] 부하 테스트 시 Pool 모니터링

## Lessons
- DB는 봇만큼 critical
- Connection pool은 명시적 close 필수
```

---

## On-call (1인 운영 시)

```yaml
대원칙:
  - 장 시간 중엔 항상 connectivity 유지 (휴대폰 알림 켜기)
  - 새벽엔 critical만 실시간, warn은 다음날 아침

대응 능력:
  - 휴대폰에서 SSH 가능 (Termius 앱)
  - 휴대폰에서 K8s 가능 (Kubenav)
  - 휴대폰에서 텔레그램 명령 가능 (/kill, /pause)

휴가/여행 시:
  - 봇 정지 또는
  - 자본 50% 축소 + 보수적 룰
```

---

## 관련

- [[10_Trading_Bot/09-failure-modes|Failure Modes]]
- [[11_DevOps_Production/05-monitoring-stack|모니터링]]

#sre #runbook #incident
