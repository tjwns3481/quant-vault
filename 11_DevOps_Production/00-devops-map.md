---
tags: [devops, production, moc]
created: 2026-05-02
category: devops
status: published
---

# 🚢 DevOps & Production — MOC

> 봇을 24/7 안정적으로 돌리는 인프라 엔지니어링.

---

## 학습 순서

1. [[11_DevOps_Production/01-docker-containerization|Docker 컨테이너화]]
2. [[11_DevOps_Production/02-kubernetes-orchestration|Kubernetes 오케스트레이션]]
3. [[11_DevOps_Production/03-cicd-pipeline|CI/CD 파이프라인]]
4. [[11_DevOps_Production/04-secrets-management|비밀키 관리]]
5. [[11_DevOps_Production/05-monitoring-stack|모니터링 스택 (Prometheus + Grafana)]]
6. [[11_DevOps_Production/06-sre-runbooks|SRE Runbook + Incident Response]]

---

## 1인 봇 vs 회사 인프라

| 단계 | 도구 | 비용/월 |
|---|---|---|
| 입문 (자본 < 1억) | systemd + cron | $20 (EC2 t3.small) |
| 중급 | Docker + docker-compose | $30 |
| 표준 | K8s (k3s, lightweight) + Helm | $50 |
| 회사 | Full K8s + GitOps + Service Mesh | $1000+ |

→ 1인 봇은 **Docker + systemd** 가 최적. K8s는 다전략/다지역 시 도입.

---

## 핵심 원칙

> **1. 환경 동일성**: 로컬 = 스테이징 = 프로덕션 (Docker 이미지)
> **2. Immutable Infrastructure**: 서버 패치 금지. 새 이미지로 교체.
> **3. Infrastructure as Code (IaC)**: 모든 인프라는 git에 코드로.
> **4. Observability First**: 모니터링 없이 매매 시작 금지.
> **5. Disaster Recovery**: 매일 백업, 복구 시뮬 분기 1회.

---

## 관련

- [[10_Trading_Bot/00-trading-bot-map|Trading Bot 맵]]
- [[09_Advanced_Topics/04-live-trading-architecture|아키텍처 개괄]]

#devops #moc
