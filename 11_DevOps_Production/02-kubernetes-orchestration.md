---
tags: [devops, kubernetes, k8s]
created: 2026-05-02
category: devops
status: published
---

# Kubernetes 오케스트레이션

> 1인 봇엔 오버킬. 다전략/다거래소/팀 운영 시 도입.

---

## 언제 도입?

| 신호 | K8s 가치 |
|---|---|
| 전략 5개+ | ✅ 큼 |
| 자동 스케일링 필요 | ✅ |
| 다지역 배포 | ✅ |
| 팀 멤버 2명+ | ✅ |
| **1인 + 1전략** | ❌ Docker로 충분 |

→ 의심되면 Docker로 시작, 필요할 때 마이그레이션.

---

## 1인 봇용 경량 K8s: **k3s**

```bash
# 단일 노드 K8s (Raspberry Pi 가능)
curl -sfL https://get.k3s.io | sh -

# 사용 메모리: 512MB (vs 표준 K8s 2GB+)
# 단일 바이너리, 외부 의존성 없음
```

---

## Helm Chart 구조 (트레이딩봇)

```
trading-bot-chart/
├── Chart.yaml
├── values.yaml              # 환경별 변수
├── values-prod.yaml
├── templates/
│   ├── deployment.yaml      # 봇 자체
│   ├── statefulset.yaml     # DB
│   ├── service.yaml
│   ├── ingress.yaml         # 외부 노출 (대시보드)
│   ├── configmap.yaml       # 설정
│   ├── secret.yaml          # 비밀키
│   ├── hpa.yaml             # 오토스케일링
│   ├── pdb.yaml             # PodDisruptionBudget
│   └── networkpolicy.yaml
└── charts/                  # 의존 chart (postgres, redis)
```

---

## Deployment 핵심 (Trading Bot)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: trading-bot
spec:
  replicas: 1                # 트레이딩봇은 단일 인스턴스 (race condition 방지)
  strategy:
    type: Recreate            # RollingUpdate 금지 (동시 2개 위험)
  selector:
    matchLabels:
      app: trading-bot
  template:
    metadata:
      labels: { app: trading-bot }
    spec:
      serviceAccountName: trading-bot
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      containers:
      - name: bot
        image: registry.example.com/trading-bot:1.2.3   # pinned!
        env:
        - name: ENV
          value: production
        envFrom:
        - secretRef: { name: kis-api-credentials }
        resources:
          requests: { memory: "512Mi", cpu: "250m" }
          limits:   { memory: "2Gi",   cpu: "1000m" }
        livenessProbe:
          httpGet: { path: /health/live, port: 8080 }
          initialDelaySeconds: 30
          periodSeconds: 30
        readinessProbe:
          httpGet: { path: /health/ready, port: 8080 }
          periodSeconds: 10
        lifecycle:
          preStop:
            exec:
              command: ["/app/scripts/graceful-shutdown.sh"]
        volumeMounts:
        - name: logs
          mountPath: /app/logs
      terminationGracePeriodSeconds: 60        # 안전한 청산 시간
      volumes:
      - name: logs
        persistentVolumeClaim: { claimName: bot-logs }
```

### 핵심 설정 이유

- `replicas: 1` — 동일 client_order_id로 여러 봇이 주문하면 안 됨
- `strategy: Recreate` — 새 봇이 뜨기 전에 기존 봇 정지 (idempotency 위험)
- `terminationGracePeriodSeconds: 60` — graceful shutdown 시간 보장
- `livenessProbe` — 봇이 hang 시 자동 재시작
- `readinessProbe` — 시작 직후 트래픽 막기

---

## CronJob (배치 작업)

```yaml
# 매일 16:00 데이터 수집
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-data-collect
spec:
  schedule: "0 16 * * 1-5"      # 평일 16시
  concurrencyPolicy: Forbid     # 동시 실행 금지
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 7
  jobTemplate:
    spec:
      backoffLimit: 3            # 최대 3회 재시도
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: collector
            image: registry.example.com/data-collector:1.0
            envFrom:
            - secretRef: { name: kis-credentials }
```

---

## Network Policy (보안)

```yaml
# 봇은 거래소 API + DB만 접근, 그 외 차단
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: trading-bot-egress
spec:
  podSelector: { matchLabels: { app: trading-bot } }
  egress:
  - to:
    - podSelector: { matchLabels: { app: postgres } }
    ports: [{ port: 5432 }]
  - to:
    - podSelector: { matchLabels: { app: redis } }
    ports: [{ port: 6379 }]
  - to:                                    # 거래소 API
    - ipBlock: { cidr: 0.0.0.0/0, except: [10.0.0.0/8] }
    ports: [{ port: 443 }]
```

---

## 모니터링 통합

- Prometheus Operator로 자동 스크래핑
- Grafana 대시보드 자동 provisioning
- Loki로 로그 집계

→ [[11_DevOps_Production/05-monitoring-stack|모니터링 스택]]

---

## 함정

- ❌ Pod replicas > 1 → 중복 주문 위험
- ❌ RollingUpdate → 신/구 봇 동시 가동
- ❌ HPA로 오토스케일 → 상태 있는 봇엔 위험
- ❌ Ephemeral 스토리지에 DB
- ❌ NetworkPolicy 없음 → 광범위 egress

---

## 관련

- [[11_DevOps_Production/01-docker-containerization|Docker]]
- [[11_DevOps_Production/03-cicd-pipeline|CI/CD]]

#kubernetes #k8s
