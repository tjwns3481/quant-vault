---
tags: [crypto, dex, liquidity-pool]
created: 2026-05-02
category: crypto
status: published
---

# DEX 유동성 풀 + Yield Farming

> Decentralized Exchange. AMM (Automated Market Maker) 기반.

---

## AMM 핵심 (Uniswap V2)

```
x × y = k  (constant product)

x: 토큰 A 양
y: 토큰 B 양
k: 상수

거래 시:
  매수: x ↑, y ↓
  가격 변화 자동
```

---

## Liquidity Provider (LP)

### 작동
```
LP가 50% A + 50% B 예치
→ LP 토큰 받음
→ 거래 수수료 (0.3% Uniswap V2) 비례 분배
```

### 위험: Impermanent Loss (IL)
```
A 가격 ↑↑ → x 줄고 y 늘어남
→ LP 청산 시 단순 보유보다 적게 받음

가격 +100% → IL 5.7%
가격 +500% → IL 25.5%
```

📄 [Hacken — Liquidity Pools](https://hacken.io/discover/liquidity-pools/)

---

## DEX Arbitrage

### Cyclic Arbitrage
```
A → B (Uniswap)
B → C (SushiSwap)
C → A (PancakeSwap)
→ 시작과 끝 같은 토큰, 양 늘어남 = 차익
```

📄 [arXiv: Cyclic Arbitrage in DEX](https://arxiv.org/pdf/2105.02784)
📄 [arXiv: Improved DEX Arbitrage](https://arxiv.org/html/2406.16573v1)

```python
def find_arb_cycles(graph_of_pools):
    """
    Bellman-Ford 같은 알고리즘으로
    가중치 곱이 1보다 큰 사이클 찾기
    """
    for cycle in find_negative_cycles(graph_of_pools):
        profit = compute_profit(cycle)
        if profit > gas_cost:
            execute_atomic_swap(cycle)
```

### MEV (Maximal Extractable Value)
- 트랜잭션 순서 결정 권한 활용
- Front-running, Sandwich attack
- Flashloan 활용

→ [[16_Crypto_Trading/07-mev-flashloans|MEV]]

---

## Yield Farming

### 단순 Yield
```
USDC를 Aave에 lending → 4% APY
USDT를 Compound에 → 3.5% APY
```

### Concentrated Liquidity (Uniswap V3)
```
가격 범위 지정 (예: ETH $3000~$4000)
→ 그 범위 내 거래만 수수료 받음
→ 자본 효율 100배+ 향상
→ 단, 범위 벗어나면 한쪽 토큰만 보유
```

### Auto-compounding Vaults
```
Yearn, Beefy, Convex
- 자동 reinvest
- Gas 비용 분담
- 5~50% APY (시장 따라)
```

---

## 도구

📄 [vfat — Yield Aggregator](https://vfat.io/)
📄 [DefiLlama Yield](https://defillama.com/yields)
📄 [APY.vision — LP Tracker](https://apy.vision/)

---

## 한국 1인 봇 가능성

```yaml
가능한 영역:
  - 단순 yield farming (안전, 5~15% APY)
  - LP 제공 (변동성 위험 있음)
  - Cross-chain bridge arbitrage
  
어려운 영역:
  - DEX 차익 (MEV bot 경쟁)
  - Concentrated liquidity 관리 (자동화 필요)
  - MEV (전문 영역)

규제:
  - 한국 가상자산 사업자 신고제
  - 22% 양도세 (2027~)
  - DeFi는 회색지대 (자기 책임)
```

---

#dex #liquidity-pool #yield-farming
