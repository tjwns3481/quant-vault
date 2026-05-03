---
tags: [code, telegram, alerts]
created: 2026-05-02
category: code
status: published
---

# Telegram 알림 시스템

```python
# src/utils/telegram.py
import aiohttp
import asyncio
from collections import deque
from datetime import datetime, timedelta

class TelegramAlerter:
    BASE_URL = "https://api.telegram.org"
    
    def __init__(self, bot_token: str, chat_id: str):
        self.token = bot_token
        self.chat_id = chat_id
        self.recent_messages = deque(maxlen=100)
        self.dedup_window = timedelta(minutes=5)
    
    async def send(self, text: str, level: str = 'info', parse_mode: str = 'Markdown'):
        """메시지 전송 (중복 방지 + 레벨별 처리)"""
        # 중복 체크 (5분 내 동일 메시지)
        msg_hash = hash(text)
        now = datetime.now()
        for h, t in self.recent_messages:
            if h == msg_hash and (now - t) < self.dedup_window:
                return  # 중복, skip
        
        self.recent_messages.append((msg_hash, now))
        
        # 이모지
        icons = {
            'info': '📊',
            'warn': '⚠️',
            'critical': '🚨',
            'pnl_up': '💰',
            'pnl_down': '📉',
            'order': '🎯',
            'fill': '✅',
        }
        formatted = f"{icons.get(level, '')} {text}"
        
        try:
            async with aiohttp.ClientSession() as session:
                await session.post(
                    f"{self.BASE_URL}/bot{self.token}/sendMessage",
                    json={
                        'chat_id': self.chat_id,
                        'text': formatted,
                        'parse_mode': parse_mode,
                    },
                    timeout=aiohttp.ClientTimeout(total=5),
                )
        except Exception as e:
            # 텔레그램 실패해도 봇 죽으면 안 됨
            print(f"Telegram send failed: {e}")
    
    async def send_daily_report(self, pnl, equity, n_trades, win_rate, drift_status):
        msg = f"""📊 일일 리포트 {datetime.now().date()}

PnL: {pnl:,.0f}원 ({pnl/equity*100:+.2f}%)
Equity: {equity:,.0f}원
Trades: {n_trades}
Win Rate: {win_rate:.1%}

System:
  Drift: {drift_status}
"""
        await self.send(msg, level='info')
    
    async def send_critical(self, text):
        """SMS도 함께 (필요 시)"""
        await self.send(text, level='critical')
        # SMS API 호출 (Twilio 등)
        # await self.sms_client.send(text)


# 명령어 받기 (양방향)
class TelegramCommandBot:
    def __init__(self, token, chat_id, bot_controller):
        self.token = token
        self.chat_id = chat_id
        self.bot = bot_controller   # 트레이딩봇 객체
        self.last_update_id = 0
    
    async def listen(self):
        """텔레그램 명령 폴링"""
        while True:
            try:
                async with aiohttp.ClientSession() as session:
                    async with session.get(
                        f"https://api.telegram.org/bot{self.token}/getUpdates",
                        params={'offset': self.last_update_id + 1, 'timeout': 30}
                    ) as resp:
                        data = await resp.json()
                        for update in data.get('result', []):
                            self.last_update_id = update['update_id']
                            await self._handle_command(update.get('message', {}))
            except Exception as e:
                logger.error(f"Telegram listen error: {e}")
                await asyncio.sleep(5)
    
    async def _handle_command(self, message):
        text = message.get('text', '').strip()
        chat_id = str(message.get('chat', {}).get('id'))
        
        if chat_id != self.chat_id:
            return  # 다른 채팅방에서 온 메시지 무시
        
        if text == '/status':
            status = await self.bot.get_status()
            await self.send_response(status)
        
        elif text == '/pause':
            await self.bot.pause()
            await self.send_response("⏸ 봇 일시정지")
        
        elif text == '/resume':
            await self.bot.resume()
            await self.send_response("▶ 봇 재개")
        
        elif text == '/kill':
            # 비상 정지 (확인 필요)
            await self.send_response("🚨 KILL SWITCH 활성화? '/confirm_kill'로 확인")
        
        elif text == '/confirm_kill':
            await self.bot.kill_switch()
            await self.send_response("☠ KILL SWITCH 활성화됨")
        
        elif text == '/positions':
            positions = await self.bot.get_positions()
            msg = "포지션:\n" + "\n".join(
                f"  {p['ticker']}: {p['qty']} @ {p['entry']:,}" for p in positions
            )
            await self.send_response(msg)
```

---

#code #telegram
