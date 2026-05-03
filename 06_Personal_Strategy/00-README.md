---
tags: [personal, security, ⚠️]
created: 2026-05-02
category: personal
status: published
---

# 🔒 Personal Strategy — 보안 원칙 (반드시 준수)

> 이 폴더는 본인 자작 트레이딩 자료의 추상화 결과물을 보관함.
> **원본 PDF/스캔 이미지/직접 인용은 여기에도 들어가면 안 됨.**

---

## 절대 금지 (Hard Rules)

### ❌ 외부 LLM API에 자료 투입 금지
- OpenAI, Anthropic 호스티드 API에 PDF 내용 X
- 시스템 프롬프트에 룰 넣지 X
- ChatGPT 웹UI에 복붙 X

### ❌ Public Git/Cloud 동기화 금지
- GitHub public repo X
- Dropbox, Google Drive 무차별 동기화 X
- Notion 같은 SaaS에 저장 X

### ❌ 원본 데이터 보존 형태 금지
- PDF 추출 텍스트 그대로 저장 X
- 스캔 이미지 OCR 결과 그대로 저장 X
- 책 페이지 번호 + 직접 인용 조합 X

---

## 허용 (Safe)

### ✅ 본인이 추상화한 룰만
- 본인이 PDF를 읽고 → 머릿속에서 일반화 → 본인 언어로 다시 쓴 것

```python
# ✅ 안전 (본인이 추상화)
def buy_signal_ma_breakout(close, volume, ma_period=20):
    """이동평균 상향돌파 + 거래량 증가"""
    return (close > close.rolling(ma_period).mean()) & \
           (volume > volume.rolling(ma_period).mean() * 1.5)
```

```python
# ❌ 위험 (PDF 직접 인용 흔적)
# 출처: 47페이지 매매기법 PDF p.20 "바닥매수의 예외 (1)"
# "대팽거래 발생후 종토방을 검토한다"
```

### ✅ 로컬 처리
- 본인 Mac에서만 실행
- 외부 API 호출 없는 결정론적 코드
- 또는 로컬 LLM (Ollama, llama.cpp)

### ✅ Private Git (선택)
- GitHub private repo (본인만)
- BitBucket private
- 로컬 git only (push 안 함)

---

## 동기화 주의

### 옵시디언 동기화 옵션별
| 동기화 | 안전 |
|---|---|
| iCloud Drive | ⚠️ Apple 서버에 암호화되어 저장. 단, 원본 자료 X |
| Obsidian Sync (공식) | ✅ E2EE |
| Dropbox/Google Drive | ⚠️ 가능하면 비추천 |
| Git private | ✅ 안전 (본인만 접근) |

→ 이 vault는 **추상화된 룰만 들어가야** 동기화 무관하게 안전

---

## 매핑 원칙 (PDF → 코드)

```
[원본 PDF: 47p 매매기법]
        ↓ 본인 머리로만 처리 (외부 도구 X)
[추상적 룰: "이동평균 돌파 + 거래량 증가"]
        ↓ 본인 손으로 코드 작성
[Python 함수: buy_signal_ma_breakout()]
        ↓
[옵시디언/git: 함수 코드만]
```

---

## 파일들

- [[06_Personal_Strategy/01-rules-template|01-rules-template]] — 빈 템플릿 (본인이 채울 것)
- [[06_Personal_Strategy/02-private-rules|02-private-rules]] — 채운 결과 (gitignore 권장)

---

## 메모리 연동

이 원칙은 Claude 메모리에도 저장되어 있음:
`~/.claude/projects/-Users-jun-workspace/memory/feedback_confidential_assets.md`

향후 다른 세션에서도 동일하게 적용됨.

---

#security #personal #⚠️
