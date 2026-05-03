---
tags: [advanced-ml, llm, agents]
created: 2026-05-02
category: advanced-ml
status: published
---

# LLM 트레이딩 에이전트 (2024~)

---

## 사례

### FinAgent (2024)
- 멀티모달 (가격 + 뉴스 + 차트 이미지)
- LLM이 전체 의사결정
- 학술 검증, 실전 약함

### TradingGPT
- GPT-4 기반
- 시뮬레이션 환경
- 실거래 미적용

### FinGPT (오픈소스)
💻 [GitHub](https://github.com/AI4Finance-Foundation/FinGPT)
- AI4Finance 프로젝트
- 한국어 지원 약함

---

## 1인 봇 활용

### 1. 뉴스 감성 분석
```python
# 로컬 LLM (외부 유출 없음)
import ollama

def analyze_news(headline):
    response = ollama.chat(
        model='llama3.1',
        messages=[{
            'role': 'user',
            'content': f"이 한국 금융 뉴스의 감성: {headline}\n출력: positive/neutral/negative"
        }]
    )
    return response['message']['content']
```

### 2. 공시 요약
```python
def summarize_disclosure(text):
    """50페이지 분기보고서 → 핵심 5줄"""
    response = ollama.chat(
        model='llama3.3:70b',
        messages=[{
            'role': 'user',
            'content': f"다음 공시 요약 (긍정 신호/중립/부정 신호 포함):\n{text}"
        }]
    )
```

### 3. 멀티 데이터 통합
```python
# 가격 + 뉴스 + 공시 → LLM이 종합 판단
context = f"""
종목: 005930
어제 종가: 82,500
거래량: 평균 대비 +50%
오늘 뉴스: "AI 반도체 호조"
공시: 자사주 매입 결정

→ 매수 신호 (강도 0~10):
"""
```

---

## 위험

```yaml
1. Hallucination:
   사실 아닌 결과 생성
   
2. 일관성 부족:
   같은 입력 → 다른 출력
   
3. 외부 유출 위험:
   API 사용 시 본인 정보 외부로
   → Ollama 로컬 권장

4. 검증 어려움:
   왜 그런 판단했는지 불명확
```

---

## 권고

```yaml
1인 봇 활용:
  ✅ 보조 도구 (감성 분석, 요약)
  ❌ 단독 매매 의사결정 X
  
조합:
  - 룰 기반 모델 (메인) + LLM (피처 추출)
  - LightGBM (예측) + LLM (해석)
```

---

#llm #agents
