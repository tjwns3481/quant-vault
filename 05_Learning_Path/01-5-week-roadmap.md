---
tags: [learning-path, roadmap]
created: 2026-05-02
category: learning
status: published
---

# 5주 압축 로드맵 — 퀀트 0 → 본인 매매법 백테스트

> 이론 6개월 잠수 X. 실전만 X. **이론 + 실전 + 본인 자료 검증** 동시 진행.

---

## 📦 Day 0 (사전 준비, 1시간)

```bash
# 가상환경
python3 -m venv ~/quant && source ~/quant/bin/activate

# 핵심 라이브러리
pip install pykrx FinanceDataReader pandas numpy ta-lib-python \
            backtrader vectorbt jupyterlab matplotlib \
            lightgbm scikit-learn mlfinlab

# 작업 폴더
mkdir -p ~/workspace/quant/{data,notebooks,strategies,backtest,private_rules}

# 보안: private_rules는 git에 절대 안 들어감
cd ~/workspace/quant && git init
echo "private_rules/" >> .gitignore
echo "*.private.*" >> .gitignore
```

🔒 [[06_Personal_Strategy/00-README|보안 원칙 확인]]

---

## Week 1 — 데이터와 친해지기

> **목표**: 한국주식 데이터를 마음대로 다루기

### 매일 30분~1시간

- [ ] Day 1: pykrx로 삼성전자 5년 일봉 받기
- [ ] Day 2: 코스피200 전체 5년 일봉 → Parquet 저장
- [ ] Day 3: pandas로 이동평균(5/20/60/120) 계산
- [ ] Day 4: matplotlib 캔들+거래량 차트
- [ ] Day 5: TA-Lib으로 RSI, MACD, Bollinger Band

### 산출물
- `data/kospi200_daily.parquet` (~5MB)
- `notebooks/01_data_exploration.ipynb`

📖 참고: [[04_Tools/01-data-sources]]

---

## Week 2 — 본인 룰 → 의사코드 변환 🔒

> **목표**: 47p PDF의 매매 룰을 30~50개 명시적 조건문으로 정리
> **보안**: PDF는 종이 또는 로컬 파일로만 보면서 작업

### 작업
- [ ] PDF의 매수 룰 추출 (15~20개)
- [ ] 매도/손절 룰 추출 (10~15개)
- [ ] 필터 룰 (제외 종목 조건) 추출
- [ ] [[03_Methodology/01-triple-barrier-method|Triple-Barrier]] 라벨링 학습
- [ ] 각 룰을 Python 함수로 작성

### 산출물 (gitignore 폴더)
- `private_rules/rules_v1.py` — 본인 룰 카탈로그
- `private_rules/labeling.py` — Triple-Barrier 적용

→ 템플릿: [[06_Personal_Strategy/01-rules-template]]

---

## Week 3 — 백테스트 첫 결과

> **목표**: 룰 1개씩 vectorbt로 검증

### 작업
- [ ] vectorbt 튜토리얼 1회 완주
- [ ] 본인 룰 1개 단독 백테스트
- [ ] 살아남는 룰 / 죽는 룰 표 만들기
- [ ] 살아남은 룰 조합 테스트
- [ ] 본인 매매법 vs KOSPI 단순보유 비교

### 산출물
- `backtest/results_individual.csv` — 룰별 성과
- `backtest/combined_strategy.ipynb` — 조합 전략

📖 참고: [[04_Tools/02-backtest-engines]]

---

## Week 4 — 룰 정제 + 리스크 관리

> **목표**: 살아남은 룰에 손절/포지션사이징/메타라벨 추가

### 작업
- [ ] 손절 룰 추가 (-7% 또는 1.5σ)
- [ ] 포지션 사이징 (1R = 자본 1%)
- [ ] 동시 보유 종목 한도 (예: 5개)
- [ ] [[03_Methodology/02-meta-labeling|Meta-Labeling]] 적용
- [ ] [[03_Methodology/03-backtest-overfitting|PBO]] 측정
- [ ] [[03_Methodology/04-deflated-sharpe-ratio|DSR]] 측정

### 통과 기준
- PBO < 0.3
- DSR > 1.0
- MDD > -25%
- 5년 누적 > KOSPI

### 산출물
- 검증된 시스템 v1
- 백테스트 리포트 (PDF)

---

## Week 5 — 사업화 의사결정

> **이 시점에 본인 손에 있는 것**:
> 1. ✅ 검증된 룰 N개 (백테스트 수치 보유)
> 2. ✅ 안 통하는 룰 N개 (제외)
> 3. ✅ 한국시장 데이터 파이프라인
> 4. ✅ 본인 자료의 정량적 가치 = **숫자로 증명됨**

### 사업 옵션

| 옵션 | 설명 | 매출 |
|---|---|---|
| **A. 매매신호 SaaS** | 매일 아침 검증 룰로 신호 발송 | 월 9,900~ |
| **B. 백테스트 리포트 서비스** | "당신의 매매법 데이터 검증" | 1회 30~50만 |
| **C. 자동매매 데스크톱 앱** | 본인+소수 사용자용 | 1회 99,000 |
| **D. 페이퍼 트레이딩 6개월** | 실거래 결정 보류, 검증만 | 0 (인프라) |

### 의사결정 기준
- 검증 결과가 KOSPI 압도? → A 또는 C 가능
- 결과가 KOSPI보다 약간 높음? → B 추천
- 결과가 KOSPI 이하? → D (다시 룰 정제)

---

## 체크포인트

### Week 2 끝
- [ ] 본인 룰 30개 이상 코드화 완료

### Week 3 끝
- [ ] 룰 단독 백테스트 완료. 살아남은 룰 N개

### Week 4 끝
- [ ] 통합 시스템 v1. PBO/DSR 통과

### Week 5 끝
- [ ] 사업 방향 결정 + 다음 6개월 계획

---

## 관련

- [[05_Learning_Path/02-books|필독서]]
- [[05_Learning_Path/03-papers|필독 논문]]
- [[06_Personal_Strategy/00-README|개인 전략 + 보안]]

#roadmap #5-week
