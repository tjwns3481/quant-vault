# 🧠 Quant Knowledge Base

> 한국 1인 퀀트 봇 개발의 spec + 운영 메모리.
> **190+ notes / 27 folders / Living Documents**

---

## 🚀 빠른 시작

### 1. 옵시디언으로 vault 열기
```
Open folder as vault → ~/Documents/Obsidian/Quant
```

### 2. 필수 플러그인 설치 (Settings → Community plugins)

#### 🥇 Tier 1 (필수)
1. **Dataview** — 동적 쿼리 + 대시보드
2. **Templater** — 노트 템플릿 자동화
3. **Tasks** — TODO 관리
4. **Obsidian Git** — 자동 백업 + 버전 관리
5. **Periodic Notes** — 일일/주간 노트

#### 🥈 Tier 2 (권장)
6. **Excalidraw** — 다이어그램
7. **Kanban** — 칸반 보드
8. **Advanced Tables** — 표 편집
9. **Charts** — 시계열 차트
10. **Smart Connections** — AI 검색 (로컬)

#### 🥉 Tier 3 (선택)
11. Various Complements (자동완성)
12. Outliner (개요)
13. Style Settings (CSS 커스터마이징)

### 3. 활성화 후 첫 진입
1. **Cmd + O** → `00_BOT_DASHBOARD` 열기
2. 모든 플러그인 활성화 확인
3. CSS Snippets → `quant-vault-style` 활성화
4. Templater 폴더 → `_Templates` 지정 (자동 설정됨)

---

## 📁 폴더 맵

| 폴더 | 내용 | 노트 |
|---|---|---|
| `00_INDEX.md` | 전체 INDEX | 1 |
| `00_BOT_DASHBOARD.md` | 컨트롤 센터 | 1 |
| `01_Foundations` | 큰 그림 | 3 |
| `02_Algorithms` | 상황별 알고리즘 | 6 |
| `03_Methodology` | 방법론 | 6 |
| `04_Tools` | 도구 | 6 |
| `05_Learning_Path` | 학습 로드맵 | 3 |
| 🔒 `06_Personal_Strategy` | 본인 전략 (보안) | 3 |
| `07_References` | 모든 출처 | 1 |
| `08_Backtesting_Deep` | 백테스팅 심화 | 10 |
| `09_Advanced_Topics` | Portfolio, Risk, 한국 | 10 |
| `10_Trading_Bot` | 봇 엔지니어링 | 10 |
| `11_DevOps_Production` | DevOps | 7 |
| `12_Winning_Patterns` ⭐ | 승률 향상 패턴 | 9 |
| `13_Strategy_Library` | 검증 전략 코드 | 11 |
| `14_Microstructure` | 호가창/VPIN | 7 |
| `15_MLOps_for_Trading` | MLOps | 9 |
| `16_Crypto_Trading` | 크립토 | 9 |
| `17_Crisis_Alpha` | 위기 알파 | 7 |
| `18_Behavioral_Edges` | 행동 알파 | 7 |
| `19_Code_Examples` | 코드 예제 | 9 |
| `20_Case_Studies` | 사례 분석 | 9 |
| `21_Macro_Tax_Compliance` | 거시/세금 | 7 |
| `22_Advanced_ML_DRL` | ML/DRL | 9 |
| `23_Korean_Specific_Alphas` 🇰🇷 | 한국 특화 | 9 |
| `24_Performance_Risk_Analysis` | 성과 분석 | 8 |
| `25_International_Markets` | 해외 시장 | 7 |
| `26_HPC_Optimization` | 성능 최적화 | 7 |

### 작업 폴더
| 폴더 | 용도 |
|---|---|
| `_Templates` | Templater 템플릿 5개 |
| `_Daily` | 일일 노트 (자동) |
| `_Weekly` | 주간 리뷰 (자동) |
| `_Monthly` | 월간 노트 |
| `_Inbox` | 임시 저장 |
| `_attachments` | 첨부 파일 |

---

## 🎯 권장 워크플로우

### 매일 아침 (장 시작 전)
```
1. Cmd + Shift + D    → 오늘 일일 노트 자동 생성
2. Cmd + O            → 00_BOT_DASHBOARD 열기
3. Dataview 대시보드 확인
4. 봇 헬스체크
```

### 장 마감 후
```
1. 일일 노트에 PnL 기록
2. 이상한 결과 → Templater로 Incident 노트
3. 발견한 것 → Research Note
4. Cmd + Shift + P    → Git push
```

### 주간 (일요일)
```
1. Cmd + Shift + D    → 주간 리뷰 노트
2. Strategy Decay 검토
3. 새 학습 추가
```

---

## 🔒 보안 규칙 (절대 위반 금지)

```yaml
본인 PDF 자료:
  ❌ 외부 LLM (OpenAI, Anthropic API)
  ❌ Public Git
  ❌ Cloud Sync (Dropbox 등)
  ✅ 로컬 only + 암호화 외장
  ✅ 추상화된 룰만 vault에

Daily PnL / 운영 결과:
  ⚠️ Private repo만
  ⚠️ 사용자 식별 정보 X
```

상세: [[06_Personal_Strategy/00-README]]

---

## 🛠 Git 자동 백업

`Obsidian Git` 플러그인이 자동으로:
- 30분마다 commit
- 매일 push (설정 시)

**Private repo 만들기**:
```bash
cd ~/Documents/Obsidian/Quant
git init
gh repo create quant-vault --private --source=. --remote=origin
git add .
git commit -m "Initial commit"
git push -u origin main
```

---

## 📞 단축키

| 단축키 | 동작 |
|---|---|
| `Cmd + O` | 노트 빠른 검색 |
| `Cmd + P` | 명령어 팔레트 |
| `Cmd + Shift + G` | 그래프 뷰 |
| `Cmd + Shift + D` | 오늘 일일 노트 |
| `Cmd + Shift + T` | Templater 삽입 |
| `Cmd + Shift + P` | Git push |
| `Cmd + Shift + F` | 전체 검색 |
| `Cmd + E` | 편집/미리보기 토글 |

---

## 🤖 Claude Code 통합

봇 프로젝트에서 vault를 spec으로 사용:

```bash
# 봇 프로젝트
cd ~/workspace/trading-bot
ln -s ~/Documents/Obsidian/Quant docs/spec

# CLAUDE.md
echo "Spec: docs/spec/" > CLAUDE.md

# 사용
claude
> "PEAD 전략 구현해줘"
# Claude가 자동으로 docs/spec/13_Strategy_Library/02-pead-strategy.md 읽음
```

---

## 📊 vault 통계 (2026-05-03)

- **190+ notes**
- **27 folders**
- **1.0 MB**
- **6 cycles** of autoresearch
- **100+ external sources** (papers, repos, blogs)

---

## 🆘 문제 해결

### Dataview 쿼리 안 보임
- Settings → Dataview → Enable JavaScript Queries: **ON**

### Templater 작동 안 함
- Settings → Templater → Template folder: `_Templates`
- Settings → Templater → Enable folder templates: **ON**

### Git 동기화 안 됨
- 터미널에서 `cd ~/Documents/Obsidian/Quant && git status`
- 충돌 시 수동 해결

---

#vault #readme #moc
