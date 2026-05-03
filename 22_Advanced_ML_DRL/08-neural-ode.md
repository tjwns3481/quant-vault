---
tags: [advanced-ml, neural-ode, sde]
created: 2026-05-02
category: advanced-ml
status: published
---

# Neural ODE / SDE

> 미분방정식을 신경망으로 근사.

---

## 개념

```
Neural ODE:
  dh/dt = f_θ(h, t)
  
  f_θ가 신경망
  연속 시간 시스템 모델링
```

---

## 트레이딩 활용

### Stochastic Differential Equation (SDE)
```
dS_t = μ(S_t, t) dt + σ(S_t, t) dW_t

Black-Scholes 가정: μ, σ 상수
실제: 시간/상태 의존
→ Neural network로 학습
```

### 옵션 가격결정
```python
class NeuralSDE(nn.Module):
    def __init__(self):
        self.drift_net = MLP(in=2, out=1)   # mu(S, t)
        self.diffusion_net = MLP(in=2, out=1)  # sigma(S, t)
    
    def forward(self, S0, T):
        # Numerical SDE solver
        S = S0
        for t in time_steps:
            mu = self.drift_net(torch.cat([S, t]))
            sigma = self.diffusion_net(torch.cat([S, t]))
            dW = torch.randn(1) * sqrt_dt
            S = S + mu * dt + sigma * dW
        return S
```

---

## 1인 봇

```yaml
실용성: 낮음
이론적 가치: 높음
필요 조건: 깊은 수학 지식 + GPU

→ 학술 호기심 또는 옵션 트레이더만
```

---

#neural-ode #sde
