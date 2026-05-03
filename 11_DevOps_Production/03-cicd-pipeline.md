---
tags: [devops, cicd, github-actions]
created: 2026-05-02
category: devops
status: published
---

# CI/CD 파이프라인

> 코드 push → 자동 빌드 → 자동 테스트 → 자동 배포.

---

## 5-Stage 파이프라인

```
[Push]
   ↓
1. Lint + Format        — ruff, black, mypy (10초)
   ↓
2. Unit Tests           — pytest (1분)
   ↓
3. Integration Tests    — Mock 거래소 (5분)
   ↓
4. Build Docker Image   — Multi-stage build, 이미지 스캔 (3분)
   ↓
5. Deploy
   ├─ Auto: develop → staging (페이퍼)
   └─ Manual approval: main → production
```

---

## GitHub Actions 예시

`.github/workflows/ci.yml`:
```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - run: pip install ruff black mypy
      - run: ruff check .
      - run: black --check .
      - run: mypy src/

  test-unit:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.11', cache: 'pip' }
      - run: pip install -e ".[dev]"
      - run: pytest tests/unit/ --cov=src --cov-report=xml
      - uses: codecov/codecov-action@v3

  test-integration:
    runs-on: ubuntu-latest
    needs: test-unit
    services:
      postgres:
        image: timescale/timescaledb:latest-pg15
        env:
          POSTGRES_PASSWORD: test
        options: --health-cmd pg_isready
      redis:
        image: redis:7-alpine
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
      - run: pip install -e ".[dev]"
      - run: pytest tests/integration/

  determinism-check:
    runs-on: ubuntu-latest
    needs: test-integration
    steps:
      - uses: actions/checkout@v4
      - run: pytest tests/determinism/ -v
        # 같은 데이터 + 같은 seed → 같은 결과 검증

  build:
    runs-on: ubuntu-latest
    needs: determinism-check
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
      - uses: aquasecurity/trivy-action@master
        with:
          image-ref: ghcr.io/${{ github.repository }}:${{ github.sha }}
          exit-code: '1'
          severity: 'HIGH,CRITICAL'

  deploy-staging:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/develop'
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - run: |
          # k3s/k8s 배포
          helm upgrade --install trading-bot ./charts/trading-bot \
            -f values-staging.yaml \
            --set image.tag=${{ github.sha }} \
            -n trading-staging

  deploy-production:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://dashboard.example.com
    steps:
      - uses: actions/checkout@v4
      - name: Confirm market closed
        run: |
          # 프로덕션 배포는 장 마감 후만
          HOUR=$(TZ=Asia/Seoul date +%H)
          if [ $HOUR -ge 9 ] && [ $HOUR -lt 16 ]; then
            echo "❌ 장중 배포 금지 (현재 한국시간 ${HOUR}시)"
            exit 1
          fi
      - run: |
          helm upgrade --install trading-bot ./charts/trading-bot \
            -f values-prod.yaml \
            --set image.tag=${{ github.sha }} \
            -n trading-prod
```

---

## 배포 안전장치

### 1. 장중 배포 금지
```bash
# 한국 장 시간엔 배포 차단
KOREAN_HOUR=$(TZ=Asia/Seoul date +%H%M)
if [ $KOREAN_HOUR -ge 0830 ] && [ $KOREAN_HOUR -le 1600 ]; then
    echo "Trading hours, deploy rejected"
    exit 1
fi
```

### 2. Manual Approval
GitHub Environments → Required Reviewers 설정.

### 3. Canary / 점진 배포
```yaml
# 새 버전 5%만 트래픽 받음 (트레이딩엔 부적합 — 단일 인스턴스 권장)
# 대신 staging 페이퍼 트레이딩에서 1주일 검증
```

### 4. 자동 롤백
```bash
# 배포 후 5분 헬스체크. 실패 시 자동 롤백
helm upgrade ... --atomic --timeout 5m
```

---

## 브랜치 전략 (트레이딩봇 권장)

```
main         ← 프로덕션 (실거래)
  ↑ PR + 리뷰 + 페이퍼 1주 검증
develop      ← 스테이징 (페이퍼 트레이딩)
  ↑ PR
feature/*    ← 개발
exp/*        ← 자율 실험 (autoresearch branch isolation)
```

**규칙**:
- main 직접 push 금지
- PR은 최소 24시간 + 페이퍼 1주
- exp/* 브랜치는 자유롭게 실험, 통과 시 develop으로

---

## Pre-commit Hooks

`.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.5.0
    hooks: [{ id: ruff }]
  - repo: https://github.com/psf/black
    rev: 24.4.0
    hooks: [{ id: black }]
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.10.0
    hooks: [{ id: mypy, additional_dependencies: [types-requests] }]
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.5.0
    hooks: [{ id: detect-secrets }]
```

→ 커밋 단계에서 lint, secret 누설 차단.

---

## 비밀 (절대 git에 들어가면 안 되는 것)

- API keys (KIS, OpenAI 등)
- DB 비밀번호
- Telegram 봇 토큰
- 본인 PDF 자료 ([[06_Personal_Strategy/00-README|보안 원칙]])
- Private rules

→ [[11_DevOps_Production/04-secrets-management|Secrets 관리]]

---

#cicd #github-actions #deployment
