---
tags: [crypto, mev, flash-loan]
created: 2026-05-02
category: crypto
status: published
---

# MEV / Flash Loans

> 블록체인 특유의 알파. 1인 봇은 진입 어려움 (전문 영역).

---

## MEV (Maximal Extractable Value)

### 정의
```
한 블록 내 트랜잭션 순서 결정 권한 활용 수익
바리데이터(또는 빌더)가 추출
```

### 종류

#### 1. Sandwich Attack
```
[피해자]: ETH 매수 주문 mempool 진입
[MEV bot]:
  1. Front-run: 같은 ETH 매수 (가격 ↑ 전)
  2. 피해자 거래 체결 (가격 ↑)
  3. Back-run: ETH 매도 (이익)
```

#### 2. Arbitrage
```
DEX1 ETH = $3,500
DEX2 ETH = $3,510
→ 한 블록에 동시 매매 (atomic)
```

#### 3. Liquidation
```
DeFi loan 청산 가격 도달 시
→ MEV bot이 가장 빠르게 청산 → 보상 5~10%
```

#### 4. JIT (Just-In-Time) Liquidity
```
큰 거래 감지 → 같은 블록에 LP 추가 → 수수료 받고 즉시 회수
```

---

## Flash Loans

### 작동
```
1. 한 블록 내에 거대 자본 빌림 (보장금 X)
2. 차익 거래 / arbitrage / 청산 실행
3. 같은 블록에 갚음 + 수수료 (0.09% Aave)
4. 갚지 못하면 트랜잭션 전체 revert (위험 X)
```

### 사용
```solidity
contract FlashLoanArb {
    function executeArb() external {
        // 1. Aave에서 1M USDC borrow
        ILendingPool(aave).flashLoan(
            address(this), 1_000_000e6, ""
        );
    }
    
    function executeOperation(
        uint256 amount, uint256 fee, ...
    ) external {
        // 2. Uniswap에서 USDC → ETH
        // 3. SushiSwap에서 ETH → USDC (높은 가격)
        // 4. Aave에 amount + fee 갚음
        // 5. 차액이 이익
    }
}
```

---

## 1인 봇 진입 가능성

```yaml
일반 1인 봇: ❌
  - MEV는 인프라 게임 (private mempool, validator 관계)
  - Flashbots 관계자만 빠른 inclusion
  - 100M+ 투자한 회사들과 경쟁

가능한 영역:
  - Public mempool 차익 (낮은 경쟁)
  - 작은 DEX 청산 (큰 곳은 경쟁 심함)
  - Cross-chain bridge arbitrage (느려도 가능)
```

---

## 학습 자료

- [Flashbots](https://www.flashbots.net/)
- [MEV-Boost](https://boost.flashbots.net/)
- [Cyclic Arbitrage 논문](https://arxiv.org/pdf/2105.02784)

---

#mev #flash-loan
