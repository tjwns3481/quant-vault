---
tags: [code, dart, monitor]
created: 2026-05-02
category: code
status: published
---

# DART 모니터링 시스템

```python
# src/data/dart_monitor.py
import OpenDartReader
import asyncio
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)

class DARTMonitor:
    SIGNAL_RULES = {
        # title pattern → (action, strength, holding_days)
        '자기주식취득결정':       ('buy',   0.7, 60),
        '자기주식소각결정':       ('buy',   0.8, 90),
        '주식분할결정':          ('buy',   0.5, 30),
        '무상증자결정':          ('buy',   0.5, 30),
        '단일판매·공급계약체결':  ('buy',   0.6, 30),
        '주식등의대량보유':       ('buy',   0.6, 90),  # 임원 5%+ 매수
        
        '횡령배임':             ('exit',  1.0, 0),
        '감사의견한정':          ('exit',  1.0, 0),
        '관리종목지정':          ('exit',  1.0, 0),
        '거래정지':             ('exit',  1.0, 0),
    }
    
    def __init__(self, api_key: str, event_bus, telegram):
        self.dart = OpenDartReader(api_key)
        self.event_bus = event_bus
        self.telegram = telegram
        self.processed_ids = set()
        self.last_check = None
    
    async def poll_loop(self):
        """5분마다 신규 공시 체크"""
        logger.info("DART monitor started")
        
        while True:
            try:
                await self._check_new_disclosures()
            except Exception as e:
                logger.exception(f"DART poll error: {e}")
            
            await asyncio.sleep(300)  # 5분
    
    async def _check_new_disclosures(self):
        today = datetime.now()
        from_date = (today - timedelta(hours=1)).strftime('%Y%m%d')
        to_date = today.strftime('%Y%m%d')
        
        try:
            disclosures = await asyncio.to_thread(
                self.dart.list,
                bgn_de=from_date,
                end_de=to_date,
            )
        except Exception as e:
            logger.error(f"DART API failed: {e}")
            return
        
        if disclosures.empty:
            return
        
        for _, d in disclosures.iterrows():
            # 중복 처리 방지
            if d.rcept_no in self.processed_ids:
                continue
            self.processed_ids.add(d.rcept_no)
            
            signal = self._classify(d)
            if signal:
                await self._handle_signal(d, signal)
    
    def _classify(self, disclosure):
        """공시 분류 + 알파 점수"""
        title = disclosure.report_nm
        
        for pattern, (action, strength, days) in self.SIGNAL_RULES.items():
            if pattern in title:
                # 추가 강화 조건
                if action == 'buy' and pattern == '주식등의대량보유':
                    if not self._is_insider_buy(disclosure):
                        continue  # 단순 펀드 매수는 제외
                
                return {
                    'ticker': disclosure.stock_code,
                    'corp_name': disclosure.corp_name,
                    'action': action,
                    'strength': strength,
                    'holding_days': days,
                    'announce_time': disclosure.rcept_dt,
                    'title': title,
                    'pattern': pattern,
                }
        return None
    
    def _is_insider_buy(self, disclosure):
        """대량보유보고서가 임원 매수인지 확인"""
        # 추가 API 호출로 detail 가져와 분석
        # 간단 휴리스틱: report_nm에 '임원' 포함
        return '임원' in disclosure.report_nm or self._is_named_insider(disclosure)
    
    async def _handle_signal(self, disclosure, signal):
        # 1. Telegram 알림
        emoji = '📈' if signal['action'] == 'buy' else '🚨'
        msg = (
            f"{emoji} DART 신호\n"
            f"종목: {signal['ticker']} ({signal['corp_name']})\n"
            f"공시: {signal['title']}\n"
            f"Action: {signal['action']} (강도 {signal['strength']:.1f})\n"
            f"보유: {signal['holding_days']}일"
        )
        await self.telegram.send(msg)
        
        # 2. 이벤트 발행
        await self.event_bus.publish(DisclosureSignal(**signal))
        
        # 3. DB에 기록
        await self.db.insert_disclosure_signal(signal)
        
        logger.info(f"Signal generated: {signal['ticker']} - {signal['pattern']}")
```

---

## 사용

```python
async def main():
    monitor = DARTMonitor(
        api_key=os.environ['DART_API_KEY'],
        event_bus=event_bus,
        telegram=telegram_client,
    )
    await monitor.poll_loop()
```

---

#code #dart
