---
tags: [trading-bot, failure-modes, checklist]
created: 2026-05-02
category: bot-engineering
status: published
---

# Failure Modes — 실패 모드와 대응

> "이 봇이 어떻게 망가질 수 있나?"
> 망가지는 방식을 모두 알아야 막을 수 있다.

---

## 12가지 실패 모드 (분류 + 대응)

### 🔴 카테고리 1: 데이터 실패

#### F1. 데이터 누락 / 지연
```
증상: 시세 30초+ 안 들어옴
원인: WebSocket 끊김, 거래소 장애, 인터넷 장애
영향: stale 데이터로 잘못된 신호 생성

대응:
- 데이터 staleness 모니터링 (60초 임계)
- staleness 시 모든 신호 거부
- 자동 재연결 + 백오프
- 60초+ 시 Kill Switch
```

#### F2. 데이터 이상치
```
증상: 갑자기 시가 0원, 또는 -1
원인: 거래소 데이터 오류, 거래정지
영향: 시그널이 폭주 또는 잘못된 값

대응:
- Sanity check (가격 > 0, 변화율 < 50%)
- 이상치 발생 시 해당 종목 일시 거부
- 알림: "Anomaly detected on 005930"
```

---

### 🔴 카테고리 2: 주문 실패

#### F3. 주문 거부 (Reject)
```
증상: 거래소가 주문 거부 응답
원인: 잔고 부족, 한도 초과, 호가 단위 오류, 거래정지
영향: 신호는 발생했는데 진입 못 함

대응:
- 거부 사유 로깅 + 분류
- 잔고 부족: portfolio sync 후 재시도
- 호가 단위: 자동 보정 후 재시도
- 거래정지: 해당 종목 차단
```

#### F4. 부분 체결 + 잔여 미체결
```
증상: 100주 주문 → 50주만 체결, 나머지 호가창에
원인: 호가 부족
영향: 의도한 포지션 사이즈 못 채움

대응:
- 5분 후 잔여 취소 + 재주문 (시장가 또는 더 공격적 가격)
- 또는 1시간 후 잔여 청산
- 부분체결 정확히 추적 (cumulative_qty)
```

#### F5. 주문 응답 누락 (네트워크)
```
증상: 주문 보냄, 응답 없음
원인: 네트워크 타임아웃
영향: 주문이 갔는지 모름 → 재시도하면 중복 위험

대응:
- 30초 후 fetch_orders로 확인
- client_order_id로 거래소 측 존재 확인
- 있으면 OMS 동기화, 없으면 idempotent 재시도
```

---

### 🔴 카테고리 3: 상태 불일치

#### F6. Position Mismatch
```
증상: 봇 portfolio = 100주, 거래소 = 80주
원인: fill 누락, 외부 매매, 봇 재시작 시 sync 실패
영향: 잘못된 위험 계산, 잘못된 신호

대응:
- 5분마다 reconcile (거래소 fetch_positions)
- 불일치 발견 시:
  1. 알림
  2. 거래소 데이터로 봇 동기화 (또는 봇 정지)
- 절대 자동으로 큰 차이 무시 X
```

#### F7. Fill 중복 처리
```
증상: 같은 fill이 두 번 portfolio에 추가됨
원인: WebSocket 메시지 재전송, 재연결 시 누락분 재수신
영향: 포지션 부풀려짐

대응:
- fill_id 기반 idempotent 처리
- DB UNIQUE 제약 (fill_id)
- 같은 fill_id 두 번 INSERT = 무시 (DB 레벨)
```

---

### 🔴 카테고리 4: 시스템 실패

#### F8. 봇 프로세스 다운 (OOM, 크래시)
```
증상: Python 프로세스 종료
원인: Memory Leak, 처리 안 한 예외, 시스템 OOM Killer
영향: 매매 중단, 미체결 주문이 거래소에 남음

대응:
- systemd 자동 재시작
- 재시작 시 active_orders 복원 (DB)
- Reconciliation 즉시 수행
- 메모리 모니터링 + 1GB 임계 알림
- 하루 1회 자동 재시작 (메모리 누수 예방)
```

#### F9. DB 다운
```
증상: PostgreSQL 응답 없음
원인: 디스크 풀, Connection 한도, 서버 다운
영향: 상태 저장 불가 → 모든 매매 위험

대응:
- DB 연결 헬스체크 (5초)
- DB 다운 시 즉시 모든 신규 주문 차단
- 미체결 주문은 메모리에 보관 (재연결 시 sync)
- 30초+ 다운 시 Kill Switch
```

#### F10. 거래소 단절
```
증상: API 호출 모두 실패
원인: 거래소 점검, 네트워크, IP 차단
영향: 매매 불가, 포지션 모니터링 불가

대응:
- Circuit Breaker open
- 신규 주문 차단
- 재연결 시도 (exponential backoff)
- 30분+ 단절 시 모든 미체결 주문 만료 가정
- 외부 watchdog으로 봇 자체는 살아있도록
```

---

### 🔴 카테고리 5: 로직 실패

#### F11. 시그널 폭주
```
증상: 1분에 1000개 신호 생성
원인: 버그 (예: 같은 조건 반복 검증), 시장 이상
영향: 거래소 rate limit 초과, 거부율 폭증

대응:
- Rate limit (분당 N개 신호 한도)
- 같은 종목 5분 내 중복 신호 차단
- 폭증 감지 시 Kill Switch
```

#### F12. 백테스트와 실거래 큰 격차
```
증상: 백테스트 +30%, 실거래 -10%
원인:
  - 슬리피지 과소 가정
  - 거래비용 누락
  - 시장 충격 무시
  - 데이터 누설 (백테스트에 미래정보)
  - 레짐 변화

대응:
- 일별 expected vs actual PnL 비교
- 격차 30%+ 시 알림
- 격차 50%+ 시 자동 자본 축소
- 격차 100%+ 시 시스템 정지
```

---

## 사전 점검 체크리스트 (라이브 시작 전)

### 코드/테스트
- [ ] 단위 테스트 커버리지 90%+
- [ ] FSM 전이 모든 케이스 테스트
- [ ] Idempotency 보장 (client_order_id)
- [ ] Backtest 재현 가능 (seed 고정)
- [ ] Mock 거래소로 통합 테스트 통과

### 안전장치
- [ ] Risk Engine 분리됨
- [ ] Kill Switch 구현됨 + 테스트됨
- [ ] Circuit Breaker (거래소/DB)
- [ ] Dead Man Switch (외부 watchdog)
- [ ] Position Reconciliation (5분 주기)

### 데이터/DB
- [ ] PIT 데이터 보장 (look-ahead 없음)
- [ ] 상장폐지 종목 포함
- [ ] DB 백업 자동화
- [ ] WAL 로깅 활성

### 모니터링
- [ ] Telegram 봇 작동
- [ ] Critical 알림 SMS/이메일
- [ ] Dashboard (Streamlit)
- [ ] 일일 리포트 자동
- [ ] Heartbeat (1분)

### 운영
- [ ] systemd 자동 재시작
- [ ] 정기 메모리 재시작 (24h)
- [ ] DB/로그 백업 → S3
- [ ] 비밀키 .env 분리, git 미포함
- [ ] 비상 연락처 + 수동 정지 방법

### 페이퍼 트레이딩
- [ ] 6개월+ 페이퍼 운영
- [ ] 슬리피지 가정 ±50% 내
- [ ] API 거부율 < 5%
- [ ] Sharpe 백테스트 50%+ 유지

### Capital Ramp
- [ ] 자본 1% 시작
- [ ] 3개월 통과 → 5%
- [ ] 6개월 통과 → 10%
- [ ] 12개월 통과 → 30%

---

## 매일 체크 (운영 중)

```yaml
🌅 장 시작 전 (08:30):
  - [ ] 봇 헬스체크 OK
  - [ ] DB 연결 OK
  - [ ] 거래소 API 응답 OK
  - [ ] 어제 reconciliation 통과
  - [ ] 미체결 주문 0건 (또는 의도된 것만)

🕐 장 중 (모니터링):
  - [ ] PnL 한도 내
  - [ ] 에러율 < 5%
  - [ ] 데이터 staleness < 60초

🌇 장 마감 후 (16:00):
  - [ ] 일일 PnL 리포트
  - [ ] reconciliation 수행
  - [ ] 백테스트 vs 실거래 격차 측정
  - [ ] 다음날 신호 생성

🌙 자정:
  - [ ] DB 백업
  - [ ] 메트릭 집계
  - [ ] 24h 메모리 재시작
```

---

## 매주 체크

- 주간 PnL 리포트
- 슬리피지/체결률 트렌드
- 시스템 가동률
- 룰별 성과 (어떤 룰이 살아있나)
- DSR/Sharpe 30일 rolling

---

## 매월 체크

- 월간 성과 vs 백테스트
- 레짐 변화 감지
- 룰 성능 저하 (decay)
- 자본 ramp 의사결정
- 시스템 점검 (취약점/업그레이드)

---

## 관련

- [[10_Trading_Bot/04-risk-engine|Risk Engine]]
- [[10_Trading_Bot/06-error-handling-resilience|에러 처리]]
- [[08_Backtesting_Deep/08-pitfalls-deep-checklist|백테스팅 함정]]

#failure-modes #checklist #safety
