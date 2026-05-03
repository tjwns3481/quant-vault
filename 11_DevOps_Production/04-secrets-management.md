---
tags: [devops, secrets, security]
created: 2026-05-02
category: devops
status: published
---

# 비밀키 관리 (Secrets Management)

> API 키 노출 = 자본 사라짐.
> Github에 한 번이라도 push되면 끝. (rotation 즉시).

---

## 절대 금지

```python
# ❌ 코드에 하드코딩
API_KEY = "abc123def456"

# ❌ .env를 git commit
# ❌ docker run -e API_KEY=...   (docker inspect로 노출)
# ❌ Slack/Discord에 키 공유
# ❌ Public repo에 production 설정
```

---

## 계층별 보안

### Layer 1: 로컬 개발
```bash
# ~/.config/trading-bot/.env (git 외부)
KIS_API_KEY=...
KIS_API_SECRET=...

# .gitignore
.env
.env.*
!.env.example
secrets/
private_rules/
```

### Layer 2: 컨테이너
```yaml
# Docker Secrets (스웜) 또는 마운트 파일
secrets:
  kis_api_key:
    file: ./secrets/kis_api_key.txt

services:
  bot:
    secrets: [kis_api_key]
    # 컨테이너 내부: /run/secrets/kis_api_key
```

### Layer 3: K8s
```yaml
apiVersion: v1
kind: Secret
metadata: { name: kis-credentials }
type: Opaque
stringData:
  api_key: ...
  api_secret: ...
```

→ `kubectl create secret generic kis-credentials --from-literal=api_key=...`

### Layer 4: 클라우드 시크릿 매니저 (권장)
- **AWS Secrets Manager** (자동 rotation)
- **GCP Secret Manager**
- **HashiCorp Vault** (오픈소스)
- **1Password Connect**

```python
import boto3

def get_kis_credentials():
    sm = boto3.client('secretsmanager')
    response = sm.get_secret_value(SecretId='trading/kis')
    return json.loads(response['SecretString'])
```

---

## API Key Rotation (정기 교체)

```yaml
정기 rotation 일정:
  - 거래소 API: 6개월
  - DB 패스워드: 3개월
  - Telegram 봇 토큰: 1년
  - SSH 키: 1년

rotation 절차:
  1. 새 키 발급
  2. Secret Manager에 등록 (versioning)
  3. 봇 재시작 (graceful)
  4. 새 키로 정상 동작 확인 (5분)
  5. 구 키 폐기
```

---

## 누설 감지

### 1. detect-secrets (pre-commit)
```bash
pip install detect-secrets
detect-secrets scan > .secrets.baseline
```

### 2. Github Secret Scanning
- 자동 활성 (public repo)
- private repo는 GHAS 구독 필요

### 3. TruffleHog
```bash
trufflehog --regex --entropy=False .
```

### 4. 정기 audit
```bash
# git history에서 비밀 검색
git log -p | grep -iE "api_key|secret|password" | head -20
```

---

## 누설 발생 시 즉시 대응

```
1. 즉시 키 비활성화 (거래소 API 콘솔)
2. 자본 손실 확인 (잔고, 거래 내역)
3. 새 키 발급
4. git history 정리:
   - BFG Repo-Cleaner 또는
   - git-filter-branch
5. force push (협업자에게 통지)
6. 사후 분석 (어떻게 누설되었나)
```

---

## 본인 PDF 자료 보안 ⚠️

> [[06_Personal_Strategy/00-README|메모리 저장됨]]

```yaml
PDF 보관:
  - 로컬 ~/Documents/private_trading/ (절대 git 외부)
  - .gitignore: private_rules/, *.private.*
  - 옵시디언 vault: 추상화된 룰만 (원문 X)

처리 시:
  - LLM 분석: Ollama 로컬만 (OpenAI/Anthropic API X)
  - OCR: 로컬 도구 (tesseract, pypdf)
  - 백업: 외부 클라우드 X (또는 E2EE 암호화 후만)
```

---

## .env.example (안전한 템플릿)

```bash
# .env.example (git에 커밋, 실제 값은 X)
KIS_API_KEY=your_kis_api_key_here
KIS_API_SECRET=your_kis_api_secret_here
KIS_ACCOUNT_NO=your_account_number_here

DB_HOST=localhost
DB_PORT=5432
DB_NAME=trading
DB_USER=trader
DB_PASSWORD=change_me

TELEGRAM_BOT_TOKEN=your_bot_token_here
TELEGRAM_CHAT_ID=your_chat_id_here

# Production secrets via cloud manager:
USE_SECRET_MANAGER=true
SECRET_MANAGER_REGION=ap-northeast-2
```

---

#secrets #security #api-keys
