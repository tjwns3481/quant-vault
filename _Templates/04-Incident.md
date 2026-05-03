<%*
const title = await tp.system.prompt("Incident 제목");
const severity = await tp.system.suggester(["SEV-1", "SEV-2", "SEV-3", "SEV-4"], ["SEV-1", "SEV-2", "SEV-3", "SEV-4"]);
-%>
---
tags: [incident, postmortem, <% severity.toLowerCase() %>]
date: <% tp.date.now("YYYY-MM-DD") %>
severity: <% severity %>
status: open
---

# Incident: <% title %>

## 📊 요약
- **Severity**: <% severity %>
- **시작**: 
- **종료**: 
- **영향**: 

## 📅 타임라인
- HH:MM — 알림 수신
- HH:MM — 인지/확인
- HH:MM — 임시 조치
- HH:MM — 복구

## 🔍 근본 원인
> 5 Whys 적용:
> Why 1: ?
> Why 2: ?
> Why 3: ?

## 🛠 해결 방법
- 

## 📝 임시 조치 vs 영구 해결
- [ ] 임시: 
- [ ] 영구 (해야 할 것): 

## 🚨 재발 방지
- [ ] 모니터링 추가
- [ ] 알림 룰 강화
- [ ] 코드 수정
- [ ] 문서 업데이트

## 🎓 Lessons Learned
- 

## 🔗 관련
- [[10_Trading_Bot/09-failure-modes]]
- [[11_DevOps_Production/06-sre-runbooks]]
