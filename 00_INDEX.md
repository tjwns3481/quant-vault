---
tags: [moc, quant, index]
created: 2026-05-02
category: general
status: published
---

# 🧠 Quant Knowledge Base — INDEX

> **목표**: 실리콘밸리 AI 퀀트 트레이더의 작동 원리를 이해하고, 한국 1인 퀀트로 사업화 가능한 형태로 압축한다.
> **원칙**: 모델보다 데이터, 데이터보다 통계적 엄밀성, 통계보다 리스크 관리.

---

## 📚 카테고리

### [[01_Foundations/01-quant-overview|1. Foundations — 큰 그림]]
- [[01_Foundations/01-quant-overview|퀀트란 무엇인가]]
- [[01_Foundations/02-quant-2.0-architecture|Quant 2.0 모듈형 아키텍처]]
- [[01_Foundations/03-silicon-valley-firms|실리콘밸리 주요 회사들]]

### [[02_Algorithms/00-algorithms-map|2. Algorithms — 상황별 알고리즘]]
- [[02_Algorithms/01-hft-market-making|A. HFT / 마켓메이킹 (μs~ms)]]
- [[02_Algorithms/02-statistical-arbitrage|B. 통계적 차익거래 (분~시간)]]
- [[02_Algorithms/03-alpha-factor-ml|C. 알파 팩터 ML (일~주) ⭐]]
- [[02_Algorithms/04-reinforcement-learning|D. 강화학습 트레이더]]
- [[02_Algorithms/05-alternative-data|E. 대안 데이터 / LLM]]

### [[03_Methodology/00-methodology-map|3. Methodology — 통계적 엄밀성]]
- [[03_Methodology/01-triple-barrier-method|Triple-Barrier Labeling]]
- [[03_Methodology/02-meta-labeling|Meta-Labeling]]
- [[03_Methodology/03-backtest-overfitting|백테스트 과적합 방지 (PBO)]]
- [[03_Methodology/04-deflated-sharpe-ratio|Deflated Sharpe Ratio]]
- [[03_Methodology/05-data-pitfalls|데이터의 5대 함정]]

### [[04_Tools/00-tools-map|4. Tools — 오픈소스 스택]]
- [[04_Tools/01-data-sources|데이터 소스 (pykrx, FDR, KIS API)]]
- [[04_Tools/02-backtest-engines|백테스트 엔진 (vectorbt, backtrader)]]
- [[04_Tools/03-qlib|Microsoft Qlib]]
- [[04_Tools/04-finrl|AI4Finance FinRL]]
- [[04_Tools/05-mlfinlab|Hudson & Thames mlfinlab]]

### [[05_Learning_Path/01-5-week-roadmap|5. Learning Path — 5주 압축 로드맵]]
- [[05_Learning_Path/01-5-week-roadmap|5주 로드맵]]
- [[05_Learning_Path/02-books|필독 도서]]
- [[05_Learning_Path/03-papers|필독 논문 5편]]

### 🎯 [[08_Backtesting_Deep/00-backtesting-deep-map|8. Backtesting Deep — 백테스팅 심화]]
- [[08_Backtesting_Deep/00-backtesting-deep-map|백테스팅 심화 맵]]
- [[08_Backtesting_Deep/01-walk-forward-analysis|Walk-Forward Analysis (Pardo)]]
- [[08_Backtesting_Deep/02-combinatorial-purged-cv|CPCV (López de Prado)]]
- [[08_Backtesting_Deep/03-monte-carlo-permutation|Monte Carlo Permutation]]
- [[08_Backtesting_Deep/04-whites-reality-check-spa|Reality Check & SPA]]
- [[08_Backtesting_Deep/05-execution-slippage-models|체결/슬리피지 모델]]
- [[08_Backtesting_Deep/06-seven-sins-of-backtesting|7대 죄악]]
- [[08_Backtesting_Deep/07-regime-aware-backtesting|레짐 인지 백테스팅]]
- [[08_Backtesting_Deep/08-pitfalls-deep-checklist|심화 체크리스트]]
- [[08_Backtesting_Deep/09-paper-to-live-validation|페이퍼→실거래 5단계]]

### 🚀 [[09_Advanced_Topics/00-advanced-map|9. Advanced Topics — 심화/특화]]
- [[09_Advanced_Topics/00-advanced-map|Advanced 맵]]
- [[09_Advanced_Topics/01-portfolio-optimization|Portfolio Optimization (HRP/MVO/BL)]]
- [[09_Advanced_Topics/02-risk-management|Risk Management (Kelly/VaR/CVaR)]]
- [[09_Advanced_Topics/03-korean-market-specifics|🇰🇷 한국시장 특이성]]
- [[09_Advanced_Topics/04-live-trading-architecture|1인 자동매매 아키텍처]]
- [[09_Advanced_Topics/05-factor-investing-deep|팩터 투자 깊이]]
- [[09_Advanced_Topics/06-order-execution-algorithms|VWAP/TWAP/IS]]
- [[09_Advanced_Topics/07-nlp-for-finance-korean|한국어 NLP for Finance]]
- [[09_Advanced_Topics/08-glossary-terminology|퀀트 용어집]]
- [[09_Advanced_Topics/09-options-basics|옵션 매매 기본]]

### 🤖 [[10_Trading_Bot/00-trading-bot-map|10. Trading Bot — 봇 엔지니어링]]
- [[10_Trading_Bot/00-trading-bot-map|Trading Bot 맵]]
- [[10_Trading_Bot/01-architecture-patterns|아키텍처 패턴 (Event-Driven/Pipeline)]]
- [[10_Trading_Bot/02-order-management-system|OMS + Order FSM]]
- [[10_Trading_Bot/03-execution-engine|체결 엔진 + Idempotency]]
- [[10_Trading_Bot/04-risk-engine|Risk Engine + Kill Switch]]
- [[10_Trading_Bot/05-database-schema|DB 스키마 (8 테이블)]]
- [[10_Trading_Bot/06-error-handling-resilience|에러 처리 (Retry/CB)]]
- [[10_Trading_Bot/07-observability|Observability + Alerting]]
- [[10_Trading_Bot/08-testing-strategy|Testing 5-Layer 피라미드]]
- [[10_Trading_Bot/09-failure-modes|Failure Modes 12가지]]

### 🚢 [[11_DevOps_Production/00-devops-map|11. DevOps & Production]]
- [[11_DevOps_Production/00-devops-map|DevOps 맵]]
- [[11_DevOps_Production/01-docker-containerization|Docker]]
- [[11_DevOps_Production/02-kubernetes-orchestration|Kubernetes (k3s)]]
- [[11_DevOps_Production/03-cicd-pipeline|CI/CD]]
- [[11_DevOps_Production/04-secrets-management|Secrets 관리]]
- [[11_DevOps_Production/05-monitoring-stack|Prometheus + Grafana]]
- [[11_DevOps_Production/06-sre-runbooks|SRE Runbook]]

### 🏆 [[12_Winning_Patterns/00-winning-patterns-map|12. Winning Patterns ⭐]]
- [[12_Winning_Patterns/00-winning-patterns-map|승률 패턴 맵]]
- [[12_Winning_Patterns/01-meta-labeling-precision|Meta-Labeling 정밀도]]
- [[12_Winning_Patterns/02-regime-filter-trading|레짐 필터]]
- [[12_Winning_Patterns/03-multi-factor-ensemble|다중 팩터 앙상블]]
- [[12_Winning_Patterns/04-asymmetric-payoff|비대칭 손익비 R:R 3:1+]]
- [[12_Winning_Patterns/05-information-edge|정보 우위 (DART/PEAD)]]
- [[12_Winning_Patterns/06-microstructure-edge|미시구조 우위]]
- [[12_Winning_Patterns/07-time-of-day-edge|시간대 효과]]
- [[12_Winning_Patterns/08-correlation-breakdown|상관 붕괴 매매]]

### 📚 [[13_Strategy_Library/00-strategy-library-map|13. Strategy Library — 검증된 전략]]
- [[13_Strategy_Library/00-strategy-library-map|전략 라이브러리 맵]]
- [[13_Strategy_Library/01-momentum-cross-sectional|1. Cross-Sectional Momentum]]
- [[13_Strategy_Library/02-pead-strategy|2. PEAD ⭐⭐⭐]]
- [[13_Strategy_Library/03-volatility-breakout|3. Volatility Breakout]]
- [[13_Strategy_Library/04-pairs-trading-code|4. Pairs Trading]]
- [[13_Strategy_Library/05-statistical-arbitrage-code|5. Stat Arb]]
- [[13_Strategy_Library/06-bollinger-mean-reversion|6. Bollinger MR]]
- [[13_Strategy_Library/07-dart-disclosure-strategy|7. DART 공시 ⭐⭐⭐⭐]]
- [[13_Strategy_Library/08-insider-buying|8. 임원 매수]]
- [[13_Strategy_Library/09-order-imbalance|9. Order Imbalance]]
- [[13_Strategy_Library/10-market-making-as|10. Market Making]]

### 🔬 [[14_Microstructure/00-microstructure-map|14. Market Microstructure]]
- [[14_Microstructure/00-microstructure-map|미시구조 맵]]
- [[14_Microstructure/01-limit-order-book-anatomy|LOB 해부]]
- [[14_Microstructure/02-order-flow-imbalance|OFI]]
- [[14_Microstructure/03-vpin-toxicity|VPIN]]
- [[14_Microstructure/04-kyles-lambda-impact|Kyle's Lambda]]
- [[14_Microstructure/05-trade-classification|Trade Classification]]
- [[14_Microstructure/06-information-asymmetry|정보 비대칭]]

### 🤖 [[15_MLOps_for_Trading/00-mlops-map|15. MLOps for Trading]]
- [[15_MLOps_for_Trading/00-mlops-map|MLOps 맵]]
- [[15_MLOps_for_Trading/01-model-lifecycle|모델 생애주기]]
- [[15_MLOps_for_Trading/02-feature-store|Feature Store]]
- [[15_MLOps_for_Trading/03-drift-detection|Drift 감지]]
- [[15_MLOps_for_Trading/04-automated-retraining|자동 재학습]]
- [[15_MLOps_for_Trading/05-model-registry-versioning|Model Registry]]
- [[15_MLOps_for_Trading/06-experiment-tracking|MLflow]]
- [[15_MLOps_for_Trading/07-shadow-mode-deployment|Shadow Mode]]
- [[15_MLOps_for_Trading/08-monitoring-quality-pnl|성능 vs PnL]]

### 🪙 [[16_Crypto_Trading/00-crypto-trading-map|16. Crypto Trading]]
- [[16_Crypto_Trading/00-crypto-trading-map|크립토 맵]]
- [[16_Crypto_Trading/01-crypto-vs-stocks|크립토 vs 주식]]
- [[16_Crypto_Trading/02-funding-rate-arbitrage|Funding Arbitrage ⭐]]
- [[16_Crypto_Trading/03-cross-exchange-arbitrage|거래소 간 차익]]
- [[16_Crypto_Trading/04-perpetual-futures-strategies|Perpetual 전략]]
- [[16_Crypto_Trading/05-on-chain-analytics|On-Chain]]
- [[16_Crypto_Trading/06-dex-liquidity-pools|DEX/LP]]
- [[16_Crypto_Trading/07-mev-flashloans|MEV/Flash Loans]]
- [[16_Crypto_Trading/08-market-making-crypto|크립토 MM]]

### 🛡️ [[17_Crisis_Alpha/00-crisis-alpha-map|17. Crisis Alpha]]
- [[17_Crisis_Alpha/00-crisis-alpha-map|위기 알파 맵]]
- [[17_Crisis_Alpha/01-trend-following-cta|Trend Following]]
- [[17_Crisis_Alpha/02-tail-risk-hedging|Tail Risk Hedging]]
- [[17_Crisis_Alpha/03-defensive-portfolio|Defensive Portfolio]]
- [[17_Crisis_Alpha/04-volatility-targeting|Vol Targeting]]
- [[17_Crisis_Alpha/05-crisis-correlation|위기 상관]]
- [[17_Crisis_Alpha/06-portable-alpha|Portable Alpha]]

### 🧠 [[18_Behavioral_Edges/00-behavioral-edges-map|18. Behavioral Edges]]
- [[18_Behavioral_Edges/00-behavioral-edges-map|행동 알파 맵]]
- [[18_Behavioral_Edges/01-cognitive-biases-list|9 인지 편향]]
- [[18_Behavioral_Edges/02-sentiment-contrarian|Contrarian 감성]]
- [[18_Behavioral_Edges/03-retail-flow-positioning|개미 흐름]]
- [[18_Behavioral_Edges/04-overreaction-mean-reversion|과반응 반전]]
- [[18_Behavioral_Edges/05-disposition-effect|Disposition]]
- [[18_Behavioral_Edges/06-anchoring-trading|Anchoring]]

### 💻 [[19_Code_Examples/00-code-examples-map|19. Code Examples]]
- [[19_Code_Examples/00-code-examples-map|코드 예제 맵]]
- [[19_Code_Examples/01-bot-skeleton|봇 골격]]
- [[19_Code_Examples/02-pead-implementation|PEAD 구현]]
- [[19_Code_Examples/03-pairs-trading-implementation|Pairs Trading]]
- [[19_Code_Examples/04-meta-labeling-implementation|Meta-Labeling]]
- [[19_Code_Examples/05-vectorbt-backtest|vectorbt 백테스트]]
- [[19_Code_Examples/06-kis-api-wrapper|KIS API]]
- [[19_Code_Examples/07-dart-monitor|DART 모니터]]
- [[19_Code_Examples/08-telegram-alerter|Telegram]]

### 📖 [[20_Case_Studies/00-case-studies-map|20. Case Studies]]
- [[20_Case_Studies/00-case-studies-map|사례 맵]]
- [[20_Case_Studies/01-ltcm-collapse|LTCM 붕괴]]
- [[20_Case_Studies/02-knight-capital-disaster|Knight Capital]]
- [[20_Case_Studies/03-flash-crash-2010|Flash Crash 2010]]
- [[20_Case_Studies/04-archegos-2021|Archegos 2021]]
- [[20_Case_Studies/05-renaissance-medallion|Renaissance]]
- [[20_Case_Studies/06-two-sigma-evolution|Two Sigma]]
- [[20_Case_Studies/07-korea-naked-short-2020|한국 공매도]]
- [[20_Case_Studies/08-mirae-asset-quant|한국 퀀트 운용사]]

### 🌐 [[21_Macro_Tax_Compliance/00-macro-tax-map|21. Macro & Tax & Compliance]]
- [[21_Macro_Tax_Compliance/00-macro-tax-map|Macro/Tax 맵]]
- [[21_Macro_Tax_Compliance/01-global-macro-trading|Global Macro]]
- [[21_Macro_Tax_Compliance/02-fx-carry-trade|FX Carry]]
- [[21_Macro_Tax_Compliance/03-commodity-trading|Commodity]]
- [[21_Macro_Tax_Compliance/04-korean-tax-stocks|한국 주식세]]
- [[21_Macro_Tax_Compliance/05-korean-tax-crypto|한국 크립토세]]
- [[21_Macro_Tax_Compliance/06-business-license-compliance|사업화 컴플라이언스]]

### 🧠 [[22_Advanced_ML_DRL/00-advanced-ml-map|22. Advanced ML & DRL]]
- [[22_Advanced_ML_DRL/00-advanced-ml-map|Advanced ML 맵]]
- [[22_Advanced_ML_DRL/01-transformer-time-series|Transformer 시계열]]
- [[22_Advanced_ML_DRL/02-graph-neural-networks|GNN]]
- [[22_Advanced_ML_DRL/03-deep-rl-trading|Deep RL]]
- [[22_Advanced_ML_DRL/04-llm-agents|LLM Agents]]
- [[22_Advanced_ML_DRL/05-bayesian-methods|Bayesian]]
- [[22_Advanced_ML_DRL/06-causal-inference|Causal Inference]]
- [[22_Advanced_ML_DRL/07-meta-learning|Meta-Learning]]
- [[22_Advanced_ML_DRL/08-neural-ode|Neural ODE]]

### 🇰🇷 [[23_Korean_Specific_Alphas/00-korean-alphas-map|23. Korean-Specific Alphas]]
- [[23_Korean_Specific_Alphas/00-korean-alphas-map|한국 알파 맵]]
- [[23_Korean_Specific_Alphas/01-foreign-flow-tracking|외국인 매매]]
- [[23_Korean_Specific_Alphas/02-institution-flow|기관 매매]]
- [[23_Korean_Specific_Alphas/03-retail-contrarian|개인 역지표 ⭐]]
- [[23_Korean_Specific_Alphas/04-preferred-vs-common|우선주/보통주 ⭐⭐⭐]]
- [[23_Korean_Specific_Alphas/05-korean-mispricing-anomaly|한국 mispricing]]
- [[23_Korean_Specific_Alphas/06-kospi-kosdaq-rotation|코스피-코스닥 회전]]
- [[23_Korean_Specific_Alphas/07-korean-event-trading|한국 이벤트]]
- [[23_Korean_Specific_Alphas/08-chaebol-conglomerate|재벌 그룹]]

### 📊 [[24_Performance_Risk_Analysis/00-performance-risk-map|24. Performance & Risk Analysis]]
- [[24_Performance_Risk_Analysis/00-performance-risk-map|성과/위험 맵]]
- [[24_Performance_Risk_Analysis/01-attribution-brinson|Brinson Attribution]]
- [[24_Performance_Risk_Analysis/02-factor-attribution|팩터 Attribution]]
- [[24_Performance_Risk_Analysis/03-risk-decomposition|위험 분해]]
- [[24_Performance_Risk_Analysis/04-rolling-metrics|Rolling Metrics]]
- [[24_Performance_Risk_Analysis/05-stress-testing|Stress Testing]]
- [[24_Performance_Risk_Analysis/06-strategy-decay|Strategy Decay]]
- [[24_Performance_Risk_Analysis/07-multi-strategy-eval|다중 전략]]

### 🌏 [[25_International_Markets/00-international-map|25. International Markets]]
- [[25_International_Markets/00-international-map|글로벌 시장 맵]]
- [[25_International_Markets/01-us-market-access|미국 시장]]
- [[25_International_Markets/02-japan-market|일본 시장]]
- [[25_International_Markets/03-europe-market|유럽 시장]]
- [[25_International_Markets/04-emerging-markets|신흥국]]
- [[25_International_Markets/05-broker-comparison|Broker 비교]]
- [[25_International_Markets/06-fx-hedging|환율 헤지]]

### ⚡ [[26_HPC_Optimization/00-hpc-map|26. HPC & Performance]]
- [[26_HPC_Optimization/00-hpc-map|HPC 맵]]
- [[26_HPC_Optimization/01-vectorization-numpy|Vectorization (numpy)]]
- [[26_HPC_Optimization/02-numba-jit|Numba JIT]]
- [[26_HPC_Optimization/03-cython|Cython]]
- [[26_HPC_Optimization/04-parallel-processing|병렬 처리]]
- [[26_HPC_Optimization/05-async-io|Async I/O]]
- [[26_HPC_Optimization/06-memory-optimization|메모리 최적화]]

### 🔒 [[06_Personal_Strategy/00-README|6. Personal Strategy — 본인 전략]]
- [[06_Personal_Strategy/01-rules-template|룰 템플릿 (본인 채울 것)]]
- [[06_Personal_Strategy/02-private-rules|Private Rules (외부 유출 금지)]]

### [[07_References/01-sources|7. References — 출처]]
- [[07_References/01-sources|모든 출처 모음]]

---

## 🚨 보안 원칙 (절대 위반 금지)

> 본인 작성 47p 매매기법 PDF의 원문/추출 텍스트/직접 인용은 어떠한 외부 서비스(LLM API, 클라우드, 동기화 서비스, public git)에도 들어가면 안 됨.
> [[06_Personal_Strategy/00-README|상세]]

---

## 🏷 Tags
#quant #ml-trading #moc

## 📅 Last updated
2026-05-02
