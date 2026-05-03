---
tags: [code, kis-api]
created: 2026-05-02
category: code
status: published
---

# KIS API 래퍼

```python
# src/exchange/kis.py
import asyncio
import aiohttp
import json
import os
from datetime import datetime
from typing import Optional

class KISClient:
    """한국투자증권 Open API 클라이언트"""
    
    BASE_URL = "https://openapi.koreainvestment.com:9443"
    BASE_URL_VTS = "https://openapivts.koreainvestment.com:29443"  # 모의투자
    
    def __init__(self, api_key: str, api_secret: str, account_no: str, is_paper: bool = True):
        self.api_key = api_key
        self.api_secret = api_secret
        self.account_no = account_no
        self.base_url = self.BASE_URL_VTS if is_paper else self.BASE_URL
        self._access_token = None
        self._token_expires_at = None
    
    async def _ensure_token(self):
        """Access token 갱신 (자동)"""
        if self._access_token and datetime.now() < self._token_expires_at:
            return
        
        async with aiohttp.ClientSession() as session:
            async with session.post(
                f"{self.base_url}/oauth2/tokenP",
                json={
                    "grant_type": "client_credentials",
                    "appkey": self.api_key,
                    "appsecret": self.api_secret,
                }
            ) as resp:
                data = await resp.json()
                self._access_token = data['access_token']
                self._token_expires_at = datetime.fromisoformat(data['access_token_token_expired'])
    
    async def _request(self, method, path, headers=None, json_body=None, params=None):
        await self._ensure_token()
        
        all_headers = {
            'content-type': 'application/json; charset=utf-8',
            'authorization': f'Bearer {self._access_token}',
            'appkey': self.api_key,
            'appsecret': self.api_secret,
        }
        if headers:
            all_headers.update(headers)
        
        async with aiohttp.ClientSession() as session:
            async with session.request(
                method, f"{self.base_url}{path}",
                headers=all_headers,
                json=json_body,
                params=params,
            ) as resp:
                return await resp.json()
    
    async def get_price(self, ticker: str) -> dict:
        """현재 시세"""
        return await self._request(
            'GET', '/uapi/domestic-stock/v1/quotations/inquire-price',
            headers={'tr_id': 'FHKST01010100'},
            params={
                'fid_cond_mrkt_div_code': 'J',
                'fid_input_iscd': ticker,
            }
        )
    
    async def get_orderbook(self, ticker: str) -> dict:
        """호가"""
        return await self._request(
            'GET', '/uapi/domestic-stock/v1/quotations/inquire-asking-price-exp-ccn',
            headers={'tr_id': 'FHKST01010200'},
            params={
                'fid_cond_mrkt_div_code': 'J',
                'fid_input_iscd': ticker,
            }
        )
    
    async def place_order(self, ticker: str, side: str, qty: int, 
                         price: Optional[int] = None, order_type: str = 'limit'):
        """주문 (현금 매수/매도)"""
        tr_id = 'TTTC0802U' if side == 'buy' else 'TTTC0801U'
        if self.base_url == self.BASE_URL_VTS:
            tr_id = 'VTTC0802U' if side == 'buy' else 'VTTC0801U'
        
        ord_dvsn = '00' if order_type == 'limit' else '01'  # 01: 시장가
        
        return await self._request(
            'POST', '/uapi/domestic-stock/v1/trading/order-cash',
            headers={'tr_id': tr_id},
            json_body={
                'CANO': self.account_no.split('-')[0],
                'ACNT_PRDT_CD': self.account_no.split('-')[1],
                'PDNO': ticker,
                'ORD_DVSN': ord_dvsn,
                'ORD_QTY': str(qty),
                'ORD_UNPR': str(price or 0),
            }
        )
    
    async def cancel_order(self, original_order_no: str):
        """주문 취소"""
        return await self._request(
            'POST', '/uapi/domestic-stock/v1/trading/order-rvsecncl',
            headers={'tr_id': 'TTTC0803U'},
            json_body={
                'CANO': self.account_no.split('-')[0],
                'ACNT_PRDT_CD': self.account_no.split('-')[1],
                'KRX_FWDG_ORD_ORGNO': '',
                'ORGN_ODNO': original_order_no,
                'ORD_DVSN': '00',
                'RVSE_CNCL_DVSN_CD': '02',  # 02: 취소
                'ORD_QTY': '0',
                'ORD_UNPR': '0',
                'QTY_ALL_ORD_YN': 'Y',
            }
        )
    
    async def fetch_positions(self) -> list:
        """현재 포지션"""
        result = await self._request(
            'GET', '/uapi/domestic-stock/v1/trading/inquire-balance',
            headers={'tr_id': 'TTTC8434R'},
            params={
                'CANO': self.account_no.split('-')[0],
                'ACNT_PRDT_CD': self.account_no.split('-')[1],
                'AFHR_FLPR_YN': 'N',
                'OFL_YN': '',
                'INQR_DVSN': '02',
                'UNPR_DVSN': '01',
                'FUND_STTL_ICLD_YN': 'N',
                'FNCG_AMT_AUTO_RDPT_YN': 'N',
                'PRCS_DVSN': '01',
                'CTX_AREA_FK100': '',
                'CTX_AREA_NK100': '',
            }
        )
        return result.get('output1', [])
```

---

## WebSocket (실시간 호가)

```python
import websockets

class KISWebSocket:
    def __init__(self, api_key, api_secret):
        self.api_key = api_key
        self.api_secret = api_secret
        self.uri = "ws://ops.koreainvestment.com:21000"
        self.subscribers = {}
    
    async def subscribe_price(self, ticker, callback):
        async with websockets.connect(self.uri) as ws:
            sub_msg = {
                "header": {
                    "approval_key": await self._get_approval_key(),
                    "custtype": "P",
                    "tr_type": "1",  # 등록
                    "content-type": "utf-8",
                },
                "body": {
                    "input": {
                        "tr_id": "H0STCNT0",  # 실시간 체결가
                        "tr_key": ticker,
                    }
                }
            }
            await ws.send(json.dumps(sub_msg))
            
            async for msg in ws:
                data = self._parse_msg(msg)
                if data:
                    await callback(data)
```

---

#code #kis-api
