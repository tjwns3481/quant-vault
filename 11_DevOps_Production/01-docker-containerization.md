---
tags: [devops, docker, containers]
created: 2026-05-02
category: devops
status: published
---

# Docker 컨테이너화

> 트레이딩봇을 Docker로 패키징하면 환경 의존성 사라짐.

---

## Dockerfile 표준 (트레이딩봇)

```dockerfile
# 멀티스테이지: 빌드와 런타임 분리
FROM python:3.11-slim as builder

WORKDIR /build
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# 런타임 단계
FROM python:3.11-slim

# Non-root 사용자
RUN useradd -m -u 1000 trader
USER trader

WORKDIR /app
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PATH="/home/trader/.local/bin:$PATH"

COPY --from=builder --chown=trader:trader /root/.local /home/trader/.local
COPY --chown=trader:trader src/ ./src/

# 헬스체크
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD python -c "from src.health import check; check()" || exit 1

# Graceful shutdown 시그널 전달
STOPSIGNAL SIGTERM

CMD ["python", "-m", "src.main"]
```

---

## docker-compose.yml (1인 봇 표준)

```yaml
version: '3.8'

services:
  trading-bot:
    build: .
    container_name: trading-bot
    restart: unless-stopped
    env_file: .env
    volumes:
      - ./logs:/app/logs
      - ./data:/app/data
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks: [trading]
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '1.0'

  postgres:
    image: timescale/timescaledb:latest-pg15
    container_name: trading-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: trader
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
      POSTGRES_DB: trading
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init:/docker-entrypoint-initdb.d
    secrets: [db_password]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U trader"]
      interval: 10s
    networks: [trading]

  redis:
    image: redis:7-alpine
    container_name: trading-cache
    restart: unless-stopped
    command: redis-server --requirepass-file /run/secrets/redis_password
    secrets: [redis_password]
    networks: [trading]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s

  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - promdata:/prometheus
    ports: ["9090:9090"]
    networks: [trading]

  grafana:
    image: grafana/grafana:latest
    ports: ["3000:3000"]
    volumes:
      - grafanadata:/var/lib/grafana
      - ./monitoring/dashboards:/etc/grafana/provisioning/dashboards
    networks: [trading]

volumes:
  pgdata:
  promdata:
  grafanadata:

networks:
  trading:
    driver: bridge

secrets:
  db_password:
    file: ./secrets/db_password.txt
  redis_password:
    file: ./secrets/redis_password.txt
```

---

## 보안 베스트 프랙티스

```yaml
1. Non-root user (USER trader)
2. Multi-stage build (이미지 최소화)
3. Secrets via files, not env vars
4. .dockerignore (소스 외 제외)
5. 이미지 스캔 (Trivy, Snyk)
6. 불필요한 패키지 제거
7. Pinned versions (latest 금지)
```

`.dockerignore`:
```
.git/
.env
.env.*
*.pyc
__pycache__/
.pytest_cache/
.mypy_cache/
.coverage
htmlcov/
node_modules/
secrets/
private_rules/        # ⚠️ 본인 자료 절대 이미지 포함 금지
*.private.*
```

---

## 운영 명령어

```bash
# 빌드 + 실행
docker compose up -d --build

# 로그
docker compose logs -f trading-bot

# 헬스 상태
docker ps --format "table {{.Names}}\t{{.Status}}"

# 재시작 (graceful)
docker compose restart trading-bot

# 새 버전 배포 (무중단 흉내)
docker compose pull && docker compose up -d --no-deps trading-bot

# 백업
docker exec trading-db pg_dump -U trader trading > backup-$(date +%Y%m%d).sql
```

---

## 함정

- ❌ `latest` 태그 사용 → 불확실한 배포
- ❌ root 사용자 실행
- ❌ secrets를 env로 (`docker inspect`로 노출됨)
- ❌ DB volume 없이 배포 → 재시작 시 데이터 손실
- ❌ `docker run --rm` 프로덕션 (재시작 정책 없음)

---

## 출처

- [DEV — Docker for Trading Applications](https://dev.to/propfirmkey/docker-for-trading-applications-a-practical-setup-guide-1n41)
- [GitHub: MBATS](https://github.com/saeed349/Microservices-Based-Algorithmic-Trading-System)
- [Docker Hub: quantconnect/lean](https://hub.docker.com/r/quantconnect/lean)

#docker #containers
