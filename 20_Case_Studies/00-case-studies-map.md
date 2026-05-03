---
tags: [case-studies, moc]
created: 2026-05-02
category: case-study
status: published
---

# 📖 Case Studies — MOC

> 실제 사례에서 배우는 것이 이론보다 강하다.

---

## 노트

### 실패 사례
1. [[20_Case_Studies/01-ltcm-collapse|LTCM 붕괴 (1998)]]
2. [[20_Case_Studies/02-knight-capital-disaster|Knight Capital 재앙 (2012)]]
3. [[20_Case_Studies/03-flash-crash-2010|Flash Crash (2010)]]
4. [[20_Case_Studies/04-archegos-2021|Archegos 붕괴 (2021)]]

### 성공 사례
5. [[20_Case_Studies/05-renaissance-medallion|Renaissance Medallion]]
6. [[20_Case_Studies/06-two-sigma-evolution|Two Sigma 진화]]

### 한국 사례
7. [[20_Case_Studies/07-korea-naked-short-2020|코로나 공매도 사건]]
8. [[20_Case_Studies/08-mirae-asset-quant|미래에셋 퀀트]]

---

## 핵심 교훈 (요약)

```yaml
LTCM:
  → 위기 시 상관 = 1
  → VaR 5년 데이터로 부족
  → Leverage 250:1 = 자살

Knight:
  → 코드 배포 검증 부족
  → 1대 서버 누락
  → 45분 = $440M

Flash Crash:
  → HFT가 유동성 사라짐
  → Cascade 청산
  → 시장 인프라 취약성

Renaissance:
  → 1000+ 약한 시그널 앙상블
  → 인간 개입 차단
  → 50.75% 정확도 → 연 66%

→ 1인 봇 교훈:
  1. Leverage 작게 (1~2배)
  2. 코드 배포 철저 검증
  3. Kill Switch 필수
  4. 분산 + 다중 시그널
```

#case-studies #moc
