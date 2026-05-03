---
tags: [advanced, nlp, korean, finbert]
created: 2026-05-02
category: advanced
status: published
---

# 한국어 NLP for Finance

> 뉴스/공시/SNS에서 알파 추출. 사업화 영역.

---

## FinBERT (영어, 표준)

📄 Yang, Uy, Huang (2019) — [FinBERT: Pre-trained Model on Financial Communications](https://arxiv.org/abs/1908.10063)
📄 Araci (2019) — *FinBERT: Financial Sentiment Analysis*
💻 [ProsusAI/finBERT](https://github.com/ProsusAI/finBERT)
🌐 [Hugging Face](https://huggingface.co/ProsusAI/finbert)

### 사용
```python
from transformers import pipeline

finbert = pipeline("sentiment-analysis", 
                   model="ProsusAI/finbert")
result = finbert("Apple beats earnings expectations")
# [{'label': 'positive', 'score': 0.98}]
```

### 한계
- **영어만** 학습
- 한국 뉴스에 직접 사용 불가

---

## 한국어 FinBERT 옵션

### 1. KoFinBERT (커뮤니티)
- HuggingFace에 일부 모델 있음 (snunlp 등)
- 학술 검증 적음
- 직접 한국 금융 데이터로 fine-tune 권장

### 2. KoBERT/KoBigBird → 한국어 base 모델
```python
from transformers import AutoTokenizer, AutoModel

tokenizer = AutoTokenizer.from_pretrained("klue/bert-base")
model = AutoModel.from_pretrained("klue/bert-base")
```

### 3. KoELECTRA / KoBigBird
- 효율적, 긴 문서 처리

### 4. **Llama 3.x Korean / Polyglot-Ko (오픈소스 LLM)**
- 로컬 실행 가능 (Ollama)
- 외부 유출 없음
- → [[06_Personal_Strategy/00-README|보안 원칙]] 만족

---

## 워크플로우 (한국 적용)

### Step 1: 데이터 수집
```python
# 네이버 뉴스 API
import requests

def fetch_naver_news(query, display=100):
    url = "https://openapi.naver.com/v1/search/news.json"
    headers = {
        "X-Naver-Client-Id": NAVER_CLIENT_ID,
        "X-Naver-Client-Secret": NAVER_CLIENT_SECRET
    }
    params = {"query": query, "display": display, "sort": "date"}
    return requests.get(url, headers=headers, params=params).json()
```

### Step 2: 종목 매칭 (NER)
```python
# 종목명 → 종목코드 매핑
def extract_tickers(text, ticker_map):
    matched = []
    for name, ticker in ticker_map.items():
        if name in text:
            matched.append(ticker)
    return matched
```

### Step 3: 감성 분석 (로컬 LLM 추천)
```python
# Ollama 로컬 (외부 유출 X)
import ollama

def analyze_sentiment_local(text):
    response = ollama.chat(
        model='llama3.1',
        messages=[{
            'role': 'user',
            'content': f"""다음 한국어 금융 뉴스의 감성을 분석하라.
            출력 형식: positive / neutral / negative + 신뢰도(0~1)
            
            뉴스: {text}
            """
        }]
    )
    return parse_response(response['message']['content'])
```

### Step 4: 피처화
```python
def daily_news_sentiment(date, ticker):
    news = fetch_news_for_ticker(ticker, date)
    sentiments = [analyze_sentiment_local(n.title) for n in news]
    return {
        'avg_score': np.mean([s.score for s in sentiments]),
        'pos_ratio': sum(s.label == 'positive' for s in sentiments) / len(sentiments),
        'volume': len(news),  # 뉴스 양 자체도 시그널
    }
```

---

## DART 공시 NLP

> 한국에서 가장 알파가 많은 비정형 데이터

### DART OpenAPI
```python
import dart_fss as dart
dart.set_api_key('YOUR_KEY')

# 사업보고서 1년치
report = dart.api.get_report(
    corp_code='00126380',  # 삼성전자
    bsns_year='2025',
    reprt_code='11011'  # 사업보고서
)

# MD&A 섹션 추출
mna = extract_section(report, "이사의 경영진단 및 분석의견")
```

### 알파 시그널
```python
def yoy_disclosure_diff(ticker, this_year, last_year):
    """전년 대비 공시 변화 측정"""
    this_text = fetch_disclosure(ticker, this_year)
    last_text = fetch_disclosure(ticker, last_year)
    
    # 1. 단어 빈도 변화
    diff_words = compute_word_diff(this_text, last_text)
    
    # 2. 감성 변화
    this_sentiment = analyze_sentiment_local(this_text)
    last_sentiment = analyze_sentiment_local(last_text)
    
    # 3. 위험 표현 빈도 ("불확실", "어려움", "감소")
    risk_words = count_risk_words(this_text) - count_risk_words(last_text)
    
    return {
        'sentiment_change': this_sentiment.score - last_sentiment.score,
        'risk_word_change': risk_words,
        'top_diff_words': diff_words[:10],
    }
```

---

## 종토방 / SNS 감성

### 데이터 소스
- 네이버 종목토론
- 다음 증권 게시판
- 카카오톡 종목방 (수집 어려움)
- 디시인사이드 주식갤러리
- Twitter/X (한국 영향 적음)

### 주의
- **법적 이슈**: 크롤링 시 robots.txt + 이용약관 확인
- **노이즈 큼**: 거짓 정보, 작전 의심
- **역지표 가능성**: 개인 매수 집중 = 단기 약세 가능

---

## LLM 기반 트레이딩 에이전트 (2024~)

### FinAgent (2024)
- 멀티모달 금융 LLM 에이전트
- 뉴스 + 차트 + 공시 통합 분석

### TradingGPT
- GPT-4 기반 트레이딩 시뮬레이션

### FinGPT (AI4Finance)
💻 [GitHub: FinGPT](https://github.com/AI4Finance-Foundation/FinGPT)
- 오픈소스 금융 LLM
- 한국어 지원 약함 → 추가 fine-tune 필요

⚠️ **실전 검증 약함**. 학술 단계.

---

## 사업화 가능성 (한국)

| 영역 | 난이도 | 가치 |
|---|---|---|
| 뉴스 감성 SaaS | ★★ | 중 |
| **DART 공시 변화 알림** | ★★★ | **높음** ⭐ |
| 종토방 감성 (개인 역지표) | ★★ | 중 |
| 카톡방 정보 수집 | ★★★★★ | 법적 리스크 |
| LLM 트레이딩 에이전트 | ★★★★★ | 미검증 |

→ **DART 공시 변화 알림**이 ROI 가장 좋음

---

## 보안 주의 ⚠️

> 본인 PDF 트레이딩 자료를 LLM 분석 도구로 처리할 때:
> - OpenAI/Anthropic 호스티드 API ❌
> - **Ollama 로컬 / llama.cpp** ✅
> - GPU 필요: M-series Mac 또는 RTX 3060+
> - 모델 추천: Llama 3.3 70B (로컬), Qwen 2.5 32B

→ [[06_Personal_Strategy/00-README|보안 원칙]]

---

## 출처

📄 [FinBERT — Yang, Uy, Huang (arXiv 1908.10063)](https://arxiv.org/abs/1908.10063)
📄 [FinBERT for Stock Movement (arXiv 2306.02136)](https://arxiv.org/abs/2306.02136)
💻 [ProsusAI/finBERT](https://github.com/ProsusAI/finBERT)
💻 [AI4Finance/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT)
🌐 [QuantConnect — FinBERT 사용](https://www.quantconnect.com/docs/v2/writing-algorithms/machine-learning/hugging-face/popular-models/finbert)
🌐 [DART Open API](https://opendart.fss.or.kr/)

---

## 관련

- [[02_Algorithms/05-alternative-data|대안 데이터]]
- [[06_Personal_Strategy/00-README|보안]]

#nlp #finbert #korean #dart
