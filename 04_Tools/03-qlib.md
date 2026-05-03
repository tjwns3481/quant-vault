---
tags: [tools, qlib, microsoft]
created: 2026-05-02
category: tool
status: published
---

# Microsoft Qlib

> AI 우선 퀀트 투자 플랫폼. 데이터→모델→백테스트 통합.

📄 Yang et al. (2020) — [arXiv 2009.11189](https://arxiv.org/abs/2009.11189)
💻 [microsoft/qlib (GitHub)](https://github.com/microsoft/qlib)

---

## 특징

- **풀 ML 파이프라인**: 데이터, 피처, 모델, 백테스트, 포트폴리오, 주문 실행
- **다중 ML 패러다임**: 지도학습, 시장 동적 모델링, RL
- **RD-Agent 통합**: R&D 자동화
- **알파 발굴**: 알파 360, 알파 158 같은 표준 피처셋

---

## 아키텍처

```
[Data Layer]
   ↓
[Alpha Mining]
   ↓
[Model Layer] ← LightGBM, GRU, Transformer, ...
   ↓
[Strategy Layer]
   ↓
[Backtest & Portfolio Optimization]
   ↓
[Execution]
```

---

## 빠른 시작

```bash
pip install pyqlib

# 중국 시장 데이터 받기 (기본)
python -m qlib.run.get_data qlib_data --target_dir ~/.qlib/qlib_data/cn_data --region cn

# 또는 미국
python -m qlib.run.get_data qlib_data --target_dir ~/.qlib/qlib_data/us_data --region us
```

```python
import qlib
from qlib.contrib.model.gbdt import LGBModel
from qlib.contrib.data.handler import Alpha158
from qlib.workflow import R

qlib.init(provider_uri="~/.qlib/qlib_data/cn_data")

# Alpha158 피처셋
handler = Alpha158(
    instruments="csi300",
    start_time="2008-01-01",
    end_time="2020-08-01"
)

model = LGBModel(...)
model.fit(...)
predictions = model.predict(...)
```

---

## 한국 데이터 어댑터

기본 지원 X. 다음 중 하나:

1. 자체 어댑터 작성 (Qlib 데이터 형식으로 변환)
2. 미국/중국으로 학습 후 한국으로 전이학습
3. Qlib 코어 로직만 사용 + 데이터는 직접

→ 학습용으로 시작 권장

---

## TRA (Temporal Routing Adaptor)

- KDD 2021 논문
- Qlib에 포함된 SOTA 모델
- 다중 패턴 자동 학습

---

## 장단점

### 장점
- 통합된 환경 (데이터→백테스트 한 곳에서)
- 학술 논문 구현체 다수
- Microsoft Research 백업

### 단점
- 학습 곡선 가파름
- 한국 데이터 별도 작업 필요
- 과도하게 복잡할 수 있음 (간단한 전략엔)

---

## 관련

- [[02_Algorithms/03-alpha-factor-ml|알파 팩터 ML]]
- [[04_Tools/04-finrl|FinRL]]

#qlib #microsoft
