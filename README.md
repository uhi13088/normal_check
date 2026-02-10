# Claude Code 프로젝트 템플릿 (단일 세션용)

> **목표**: Claude Code가 TASK.md 기반으로 자동으로 작업을 진행하게 만드는 템플릿

---

## 파일 구조

```
your-project/
├── CLAUDE.md                       # 프로젝트 규칙 + 행동 원칙
├── TASK.md                         # 작업 큐 (상태 관리)
├── tasks/
│   └── lessons.md                  # 자기 개선 기록 (카테고리별 분류)
├── .claude/
│   ├── settings.json               # 권한/자동화 설정
│   └── commands/                   # 슬래시 명령어
│       ├── next.md                 # /next - 다음 작업 진행
│       ├── status.md               # /status - 상태 확인
│       ├── validate.md             # /validate - 전체 검증
│       └── pr.md                   # /pr - PR 작성
└── skills/                         # [확장] 스킬 워크플로우
    ├── next/
    │   ├── SKILL.md                # lessons.md 자동 참조 + 티켓 품질 검증
    │   └── references/
    │       └── ticket-quality-checklist.md
    ├── validate/
    │   ├── SKILL.md                # 검증 + 품질 체크리스트
    │   └── references/
    │       └── quality-checklist.md
    ├── status/
    │   └── SKILL.md
    ├── pr/
    │   └── SKILL.md
    └── debug/
        └── SKILL.md                # 구조적 디버깅 워크플로우
```

### `.claude/commands/` vs `skills/`

| 항목 | `.claude/commands/` | `skills/` |
|------|---------------------|-----------|
| 역할 | 기본 슬래시 명령어 | 확장 워크플로우 (명령어 강화) |
| 구조 | 단일 `.md` 파일 | 폴더 단위 (`SKILL.md` + `references/`) |
| 특징 | 간결, 바로 사용 가능 | lessons.md 연동, 품질 체크리스트 포함 |

`.claude/commands/`만으로도 동작합니다. `skills/`는 추가 자동화가 필요할 때 도입하세요.

---

## 사용법

### 1. 파일 복사
```bash
# 기본 (commands만)
cp CLAUDE.md TASK.md your-project/
cp -r tasks your-project/
cp -r .claude your-project/

# 확장 (skills 포함)
cp -r skills your-project/
```

### 2. 프로젝트에 맞게 수정

**CLAUDE.md**
```markdown
## 목적
- 여기에 프로젝트 1줄 설명

## 기술 스택
- 실제 사용하는 기술로 수정
```

**TASK.md**
```markdown
## QUEUE
- [ ] **T1: 실제 첫 번째 작업**
  - AC: 완료 기준 1
  - AC: 완료 기준 2
```

### 3. Claude Code 실행
```bash
cd your-project
claude  # 또는 본인 환경의 실행 명령어
```

### 4. 세션 시작 프롬프트 (1회만)
```
이 프로젝트의 개발자야.
CLAUDE.md 규칙을 따르고, TASK.md 기준으로 작업해.
작업 시작 전 항상 TASK.md와 tasks/lessons.md 확인하고, 완료 시 업데이트해.
지금 TASK.md 확인하고 다음 작업 시작해.
```

---

## 명령어

| 명령어 | 설명 |
|--------|------|
| `/next` | 다음 작업 진행 (QUEUE → IN_PROGRESS → DONE) |
| `/status` | 현재 프로젝트 상태 요약 |
| `/validate` | 전체 검증 (typecheck + lint + test + build) |
| `/pr` | PR 설명 자동 생성 |
| `/debug` | 구조적 디버깅 (skills/ 전용) |

---

## 작업 흐름

```
┌─────────┐     ┌──────────────┐     ┌──────┐
│  QUEUE  │ ──► │ IN_PROGRESS  │ ──► │ DONE │
└─────────┘     └──────────────┘     └──────┘
                       │
                       ▼ (실패/불명확)
                ┌─────────┐
                │ BLOCKED │ ← 사람 개입 필요
                └─────────┘
```

### 자동 진행 조건
- AC 명확
- 테스트 PASS
- 빌드 성공

### 멈추는 조건 (BLOCKED)
- 테스트 FAIL
- AC 불명확
- 권한 필요 (배포 등)

---

## 자기 개선 시스템 (lessons.md)

Claude Code가 세션을 거듭할수록 프로젝트에 최적화됩니다:

1. **사용자가 수정 지시** → Claude가 `tasks/lessons.md`의 해당 카테고리에 교훈 기록
2. **다음 세션 시작** → `tasks/lessons.md` 읽고 시작
3. **세션이 쌓일수록** → 같은 실수 반복하지 않음 (복리 효과)

### lessons.md 카테고리 구조
```
## API          ← API 관련 교훈
## Style        ← 스타일/UI 관련 교훈
## Testing      ← 테스트 관련 교훈
## Architecture ← 아키텍처 관련 교훈
## Performance  ← 성능 관련 교훈
## Security     ← 보안 관련 교훈
```

---

## 스킬 (Skills) - 확장 워크플로우

> `skills/`는 기본 명령어(`.claude/commands/`)를 **강화**하는 확장 계층입니다.
> lessons.md 자동 참조, 품질 체크리스트, 구조적 디버깅 등을 추가합니다.

### skills가 commands 대비 추가하는 것

| 기능 | commands | skills |
|------|----------|--------|
| 작업 진행 | 5단계 워크플로우 | + lessons.md 강제 로드 + 티켓 품질 검증 |
| 검증 | typecheck/lint/test/build | + quality-checklist.md 교차 확인 |
| 디버깅 | 없음 | 가설 수립 → 검증 → 근본 해결 → lessons 기록 |

### `/next` 실행 시 순차적 워크플로우 (skills 버전)

```
Step 1: 컨텍스트 로드
  ├── TASK.md 읽기
  ├── tasks/lessons.md 읽기 (카테고리별 교훈 확인)
  └── CLAUDE.md 규칙 재확인
        ↓
Step 2: 작업 선택
  └── IN_PROGRESS 확인 → 없으면 QUEUE 최상단 이동
        ↓
Step 3: 티켓 품질 검증 (references/ 참조)
  └── ticket-quality-checklist.md 기준으로 AC 검증
        ↓
Step 4: Plan 수립
  └── AC 확인 + lessons.md 교훈 반영
        ↓
Step 5: 구현
  └── 단계별 구현 + 테스트
        ↓
Step 6~7: 완료/막힘 처리
  └── DONE 또는 BLOCKED로 이동
```

---

## 권한 설정 (.claude/settings.json)

| 구분 | 내용 |
|------|------|
| **deny** | `.env` 읽기, `rm -rf`, `curl`, `wget` |
| **ask** | `git push`, `deploy` (확인 필요) |
| **allow** | 테스트, 빌드, git 기본 명령어 |

### 자동 훅
- **PostToolUse (Edit/Write)** → 자동 포맷팅 실행
- **PreToolUse (git commit)** → lessons.md 비어있으면 리마인더 출력

---

## 티켓 작성 팁

### 좋은 티켓
```markdown
- [ ] **T1: 사용자 로그인 API**
  - AC: POST /api/auth/login 엔드포인트 구현
  - AC: 이메일/비밀번호 검증, JWT 반환
  - AC: 유닛 테스트 3개 이상
```

### 나쁜 티켓
```markdown
- [ ] **T1: 로그인 만들기**
  - AC: 로그인 되게
```

### AC 작성 규칙
- **구체적**: "로그인 구현" (X) → "POST /api/auth/login 엔드포인트" (O)
- **검증 가능**: "잘 동작" (X) → "테스트 PASS" (O)
- **작게**: 2시간 내 완료 가능한 크기

---

## 언제 개입해야 하나?

| 상황 | 대응 |
|------|------|
| BLOCKED 발생 | 원인 확인 → AC 수정 또는 답변 |
| 배포/푸시 요청 | 승인 또는 거부 |
| 스펙 변경 | TASK.md 티켓 수정 |

**그 외에는 `/next` 또는 `/status`로 진행 상황만 확인하면 됩니다.**

---

## 커스터마이징

### 검증 명령어 변경
`CLAUDE.md`의 검증 명령 섹션 수정:
```markdown
## 검증 명령
pnpm validate   # 또는 yarn, npm
```

### 새 명령어 추가
`.claude/commands/새명령어.md` 파일 생성

### 새 스킬 추가
`skills/스킬명/SKILL.md` 파일 생성. `references/` 폴더로 참조 자료 분리 가능.

### 권한/훅 수정
`.claude/settings.json`의 permissions 및 hooks 수정
