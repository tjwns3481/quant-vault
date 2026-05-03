---
tags: [foundations, firms]
created: 2026-05-02
category: foundation
status: published
---

# 실리콘밸리/월스트리트 주요 퀀트 회사

> 회사별 강점/스타일을 알면 → 어떤 알고리즘이 어디서 쓰이는지 매핑 가능

---

## 🏛 카테고리별 정리

### HFT / Market Making
| 회사 | 특징 |
|---|---|
| **Citadel Securities** | 미국 주식 거래량 25%+. 옵션 마켓메이커. Google Cloud 마이그레이션 |
| **Jane Street** | OCaml로 코어 시스템. 트레이더=프로그래머 문화 |
| **Jump Trading** | 시카고. FPGA 하드웨어 가속 |
| **Hudson River Trading (HRT)** | NY. ML 기반 마켓메이킹 |
| **Virtu Financial** | 상장사. 글로벌 마켓메이킹 |

→ 알고리즘: [[02_Algorithms/01-hft-market-making|Avellaneda-Stoikov, RL on LOB]]

### Statistical Arbitrage / Multi-Strategy
| 회사 | 특징 |
|---|---|
| **Renaissance Technologies** | Medallion Fund. 30년간 연 39%. 외부에 운용 안 함 |
| **D.E. Shaw** | NY. 통계적 차익. ML 적극 활용 |
| **Two Sigma** | NY. 1.5K+ 직원. 데이터 사이언스 강점 |
| **PDT Partners** | 모건스탠리에서 분사. 비밀주의 |

→ 알고리즘: [[02_Algorithms/02-statistical-arbitrage|Pairs Trading, Stat Arb]]

### Systematic / Factor Investing
| 회사 | 특징 |
|---|---|
| **AQR Capital** | Cliff Asness. 가치/모멘텀 팩터 투자 대중화 |
| **BlackRock Systematic** | 세계 최대. iShares ETF 운용 |
| **Man AHL** | 영국. 추세추종 강점 |

→ 알고리즘: [[02_Algorithms/03-alpha-factor-ml|Factor ML]]

### AI 우선 / 차세대
| 회사 | 특징 |
|---|---|
| **Numerai** | 크라우드소싱 ML. 토너먼트 모델 |
| **WorldQuant** | 알파 팩터 마켓플레이스 (수만 개) |
| **Voleon** | 머신러닝 전문 헤지펀드 |

---

## 인재 풀

- 박사 학위 비율: Renaissance 90%+, Two Sigma 60%+
- 백그라운드: 수학·물리·CS·통계
- 연봉: PhD 신입 $300~500K, 시니어 $1M+

---

## 한국 입장에서 시사점

1. **단일 천재 모델 X. 1,000+ 시그널 앙상블이 표준.**
2. **인프라 격차는 큰데 원리 격차는 작음** → 원리 학습이 핵심
3. **회사 비밀 = 데이터 + 실험 인프라 + 인재**, 알고리즘은 대부분 공개됨

---

## 관련

- [[01_Foundations/02-quant-2.0-architecture|Quant 2.0]]
- [[02_Algorithms/00-algorithms-map|알고리즘 맵]]

#quant #firms
