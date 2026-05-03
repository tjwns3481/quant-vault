---
tags: [crypto, on-chain, analytics]
created: 2026-05-02
category: crypto
status: published
---

# On-Chain Analytics

> 블록체인의 모든 거래가 공개 → 데이터 활용 가능.
> 주식엔 없는 강력한 알파.

---

## 핵심 지표

### 1. Whale Movements (고래 움직임)
```
1,000+ BTC를 보유한 지갑들의 매매
거래소로 전송 → 매도 의도
거래소에서 콜드월렛으로 → HODL 의도
```

### 2. Exchange Inflow/Outflow
```python
# 거래소 입금 증가 → 매도 압력
def exchange_inflow_signal(daily_inflow, ma_30d):
    if daily_inflow > ma_30d * 2:
        return 'sell_pressure'
    if daily_inflow < ma_30d * 0.5:
        return 'accumulation'
```

### 3. NUPL (Net Unrealized Profit/Loss)
```
보유자들의 현재 미실현 손익
NUPL > 0.5: Euphoria (매도 압력 강함)
NUPL < 0.0: Capitulation (저점 가능)
```

### 4. MVRV Z-Score
```
Market Value vs Realized Value
극단치에서 시장 전환점
```

### 5. Stablecoin Supply
```
USDC/USDT 발행량 증가 → 시장 자금 유입
감소 → 자금 이탈
```

---

## 데이터 소스

```yaml
무료/저비용:
  - Glassnode (일부 무료)
  - CryptoQuant
  - Santiment
  - Etherscan (직접 query)
  
RPC 직접:
  - Infura, Alchemy (API)
  - 직접 노드 운영 (비싸나 자유)

DEX:
  - The Graph (Subgraphs)
  - Dune Analytics (무료 query)
```

---

## 활용 사례

### 사례 1: Whale Buy → Long
```python
async def detect_whale_accumulation():
    """1000 BTC+ 매수 감지"""
    transactions = fetch_recent_transactions(last_hour=1)
    
    for tx in transactions:
        if tx.amount_btc > 1000 and tx.from_exchange:
            await event_bus.publish(WhaleSignal(
                action='buy',
                amount=tx.amount_btc,
                ticker='BTC',
            ))
```

### 사례 2: 거래소 입금 폭증 → Short
```python
def daily_exchange_inflow():
    inflow = fetch_exchange_inflow(today)
    historical = fetch_exchange_inflow_30d_avg()
    
    if inflow > historical * 3:
        return 'short_signal'  # 매도 압력 임박
```

### 사례 3: 스테이블코인 입금 → Long
```python
def stablecoin_to_exchange():
    """스테이블코인이 거래소로 → 매수 자금 준비"""
    usdt_inflow = fetch_usdt_to_exchange(today)
    if usdt_inflow > threshold:
        return 'long_signal'
```

---

## DeFi 특화

### TVL (Total Value Locked) 변화
```
프로토콜 TVL 급증 → 인기 상승 → 토큰 가격 상승 가능성
TVL 급감 → 자금 이탈 → 단기 약세
```

### Yield Curve
```
스테이블코인 lending 수익률
높음 → 자금 수요 강함 → 시장 활기
낮음 → 자금 정체 → 시장 약화
```

### Liquidation Cascade
```python
# 청산 가격 누적 분포 확인
# 가격 -5% 도달 시 1억 청산 → cascade 가능성
```

---

## 출처

- [Glassnode](https://glassnode.com/)
- [CryptoQuant](https://cryptoquant.com/)
- [Dune Analytics](https://dune.com/)
- [DefiLlama](https://defillama.com/)

#on-chain #analytics
