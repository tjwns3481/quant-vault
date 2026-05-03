---
tags: [advanced-ml, gnn]
created: 2026-05-02
category: advanced-ml
status: published
---

# GNN for Finance

> 종목 간 관계를 그래프로 모델링.

---

## 그래프 정의

```yaml
Nodes: 종목
Edges:
  - 산업 동일성
  - Supply chain (공급망)
  - 상관관계
  - 공동 이사회 멤버
  - 같은 ETF 포함
```

---

## 모델

### Graph Convolutional Network (GCN)
```python
import torch
from torch_geometric.nn import GCNConv

class StockGNN(nn.Module):
    def __init__(self, in_dim, hidden, out):
        super().__init__()
        self.conv1 = GCNConv(in_dim, hidden)
        self.conv2 = GCNConv(hidden, out)
    
    def forward(self, x, edge_index):
        h = self.conv1(x, edge_index).relu()
        h = self.conv2(h, edge_index)
        return h
```

---

## 활용

### 1. 종목 임베딩
- 비슷한 종목끼리 임베딩 가까움
- 검색, 클러스터링

### 2. 영향력 전파
- 한 종목 호재 → 같은 산업 종목 영향
- M&A → 동종 회사 영향

### 3. Cross-Sectional 예측
- 주변 종목 정보로 본 종목 예측

---

## 한국 적용

```python
# 코스피200 그래프
nodes = kospi200_features  # (200, n_features)
edges = compute_industry_edges()  # 같은 GICS 코드

model = StockGNN(...)
predictions = model(nodes, edges)
```

---

#gnn
