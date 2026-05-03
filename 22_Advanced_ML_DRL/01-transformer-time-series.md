---
tags: [advanced-ml, transformer]
created: 2026-05-02
category: advanced-ml
status: published
---

# Transformer 시계열

> 2024~2026 SOTA. 자연어 → 시계열 적용 성공.

---

## 주요 모델

### 1. PatchTST (2023)
```
Time series → Patches (16~32 시점)
Each patch → Transformer
```
- 단순, 효과적
- 일반 LSTM 대비 우수

### 2. TimesNet (2023)
```
주기성 자동 추출 (FFT)
2D 변환 후 CNN
```

### 3. iTransformer (2024)
```
시점이 아닌 변수에 attention
다변수 시계열에 강함
```

### 4. Informer (2021)
```
Sparse attention (O(L log L))
긴 시계열에 효율적
```

---

## 트레이딩 적용

```python
import torch
import torch.nn as nn

class StockTransformer(nn.Module):
    def __init__(self, n_features=50, d_model=128, nhead=8, num_layers=4):
        super().__init__()
        self.input_proj = nn.Linear(n_features, d_model)
        encoder_layer = nn.TransformerEncoderLayer(
            d_model=d_model, nhead=nhead, batch_first=True
        )
        self.transformer = nn.TransformerEncoder(encoder_layer, num_layers=num_layers)
        self.head = nn.Linear(d_model, 3)  # buy/hold/sell
    
    def forward(self, x):
        # x: (batch, seq_len, n_features)
        h = self.input_proj(x)
        h = self.transformer(h)
        h = h.mean(dim=1)  # global pooling
        return self.head(h)
```

---

## 한국 적용

```yaml
PatchTST + LightGBM 앙상블:
  연 13~17%
  Sharpe 1.2

단점:
  - 학습 데이터 많이 필요
  - GPU 필수
  - 해석 어려움
```

---

## 출처

- [arXiv 2503.22192 — VAE+Transformer+LSTM 앙상블](https://arxiv.org/abs/2503.22192)

#transformer
