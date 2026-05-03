---
tags: [case-studies, knight-capital, software-bug]
created: 2026-05-02
category: case-study
status: published
---

# Knight Capital 재앙 (2012-08-01)

> 코드 배포 실수로 45분 만에 $440M 손실.
> 회사 시가총액 -75% 2일.

📄 [Henrico Dolfing Case Study](https://www.henricodolfing.ch/en/case-study-4-the-440-million-software-error-at-knight-capital/)
📄 [CIO — Software Testing Lessons](https://www.cio.com/article/286790/software-testing-lessons-learned-from-knight-capital-fiasco.html)

---

## 사건 요약

```yaml
2012-08-01 09:30 EST:
  새 SOC (SMARS) 코드 배포 후 시장 개장
  
09:30:00: 의도하지 않은 주문 폭주 시작
09:30:30: 분당 1,000+ 주문
09:34:    Knight 직원들 비상 회의
09:50:    System 차단 시도
10:15:    System 정상화
  
결과: 45분간
  - 397M 주식 거래
  - 154 종목
  - 4M+ 체결
  - $440M 손실
```

---

## 원인 (3가지 누적)

### 1. ❌ "Power Peg" 코드 미제거
```
8년 전 사용 → 비활성화
하지만 코드는 남음
새 RLP 기능에 같은 flag 재사용
→ 한 서버에서 옛 코드가 활성화됨
```

### 2. ❌ 배포 누락 (8대 중 1대)
```
8 SMARS 서버에 새 RLP 코드 배포
→ 기술자가 1대 서버에 복사 누락
→ 그 서버는 옛 Power Peg 코드 활성화
```

### 3. ❌ 검증 부재
```
배포 후 실제 동작 확인 X
모니터링 알림 무시 (또는 없음)
30분간 손실 인지 못 함
```

---

## 코드 (Power Peg가 한 일)

```python
# 의도하지 않은 동작 (개념)
while True:
    submit_buy_order(price=ask_price)  # 가장 비싼 가격으로 매수
    submit_sell_order(price=bid_price)  # 가장 싼 가격으로 매도
    # → spread만큼 즉시 손실
    # → 시장 충격으로 더 손실
```

→ 분당 수천 건 → 45분에 $440M 손실.

---

## 1인 봇이 배울 7가지

### 1. ✅ 코드 배포 자동화
```yaml
수동 SCP 금지:
  - Docker 이미지로 통합 배포
  - 모든 서버 동일성 보장
  - 자동 검증 (헬스체크)
```

→ [[11_DevOps_Production/01-docker-containerization]]

### 2. ✅ Feature Flag 정리
```
사용 안 하는 코드는 즉시 제거
"비활성화"가 아니라 "삭제"
```

### 3. ✅ Pre-deploy Smoke Test
```python
# 배포 직후 모든 주문 타입 1회씩 실행
async def smoke_test():
    test_cases = [
        ('limit', 'buy', 1, 'far_below_market'),  # 미체결 시도
        ('cancel', ...),
    ]
    for case in test_cases:
        result = await execute_test(case)
        assert result.status == 'expected'
```

### 4. ✅ Order Rate Limiting
```python
# 분당 최대 주문 한도
MAX_ORDERS_PER_MINUTE = 10

if orders_in_last_minute > MAX_ORDERS_PER_MINUTE:
    pause_trading()
    alert_critical("Order rate exceeded")
```

→ Power Peg 같은 폭주 즉시 차단

### 5. ✅ 자동 Kill Switch
```python
# 일일 손실 한도
if today_pnl < -capital * 0.05:  # -5%
    activate_kill_switch()
```

→ Knight는 30분간 모름. 1인 봇은 분 단위 감지.

### 6. ✅ 장중 배포 금지
```bash
KOREAN_HOUR=$(TZ=Asia/Seoul date +%H)
if [ $HOUR -ge 9 ] && [ $HOUR -le 16 ]; then
    echo "Trading hours, deploy rejected"
    exit 1
fi
```

### 7. ✅ 페어 리뷰
```
모든 코드 변경: 다른 사람 (또는 다음날 본인) 리뷰
1인이면: 24시간 후 다시 보고 배포
```

---

## 비용 분석

```yaml
손실: $440M
회사 가치: $1B → $250M (75% 하락)
직원: 절반 해고
회사: 6개월 후 Getco가 인수

→ 한 번의 배포 실수가 회사 끝냄
```

---

#knight-capital #software-bug
