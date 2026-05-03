---
tags: [performance, brinson]
created: 2026-05-03
category: performance
status: published
---

# Brinson Attribution

> Brinson, Hood, Beebower (1986). 산업별 / 자산배분별 기여도 분해.

📄 [CFA — Performance Attribution](https://rpc.cfainstitute.org/sites/default/files/-/media/documents/book/rf-lit-review/2019/rflr-performance-attribution.pdf)

---

## 핵심

```
Active Return = Σ (Allocation Effect + Selection Effect + Interaction)

Allocation: 어느 섹터에 더 / 덜 투자했나?
Selection:   각 섹터 안에서 어떤 종목 골랐나?
```

---

## 공식

```python
def brinson_attribution(portfolio_weights, benchmark_weights, 
                       portfolio_returns, benchmark_returns,
                       sectors):
    """
    portfolio_weights: dict[sector] = weight (포트폴리오)
    benchmark_weights: dict[sector] = weight (벤치마크)
    portfolio_returns: dict[sector] = return (포트폴리오의 그 섹터)
    benchmark_returns: dict[sector] = return (벤치마크의 그 섹터)
    """
    allocation = {}
    selection = {}
    interaction = {}
    
    for sector in sectors:
        wp = portfolio_weights.get(sector, 0)
        wb = benchmark_weights.get(sector, 0)
        rp = portfolio_returns.get(sector, 0)
        rb = benchmark_returns.get(sector, 0)
        
        # Allocation: (wp - wb) * rb
        allocation[sector] = (wp - wb) * rb
        
        # Selection: wb * (rp - rb)
        selection[sector] = wb * (rp - rb)
        
        # Interaction: (wp - wb) * (rp - rb)
        interaction[sector] = (wp - wb) * (rp - rb)
    
    return {
        'allocation': allocation,
        'selection': selection,
        'interaction': interaction,
        'total_active': sum(allocation.values()) + 
                       sum(selection.values()) + 
                       sum(interaction.values()),
    }
```

---

## 해석

```yaml
이번 달 +3% (벤치마크 +1%)
Active = +2%

분해:
  Allocation: +0.5%   (반도체 비중 늘린 게 도움)
  Selection: +1.4%    (반도체 안에서 좋은 종목)
  Interaction: +0.1%

→ 다음 달 전략:
  - 종목 선택 잘됨 (selection)
  - 그러나 자산배분도 우연히 좋았음
  - Selection 신뢰 + Allocation 조심
```

---

## Brinson-Fachler (변형)

> Brinson-Hood-Beebower의 interaction을 selection에 합침

```python
def brinson_fachler(...):
    # Selection_BF = wp * (rp - rb)  (interaction 흡수)
    selection_bf = wp * (rp - rb)
```

→ 더 단순, 일반적으로 더 자주 사용.

📄 [Brinson-Fachler 해설](https://www.neoxam.com/datahub/performance-attribution-brinson-fachler-method-explained/)

---

## 다중 기간 (Multi-Period)

```python
# 단순 합산은 부정확 (compounding)
# Carino, Frongello, Menchero linking
def multi_period_attribution(monthly_attributions):
    # ... 합성 가능한 형태로 변환
```

---

## 1인 봇 적용

```yaml
간단:
  매월 어느 종목/섹터에서 수익났나
  
인사이트:
  - Selection > Allocation: 종목 분석 잘됨
  - Allocation > Selection: 섹터 회전 잘됨
  - Both negative: 전략 재검토
```

---

#brinson #attribution
