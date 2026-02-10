# Claude Code 프로젝트 템플릿 (단일 세션용)

> **목표**: Claude Code가 TASK.md 기반으로 자동으로 작업을 진행하게 만드는 템플릿

---

## 파일 구조

```
your-project/
├── CLAUDE.md                       # 프로젝트 규칙 + 행동 원칙 + 스킬 참조
├── TASK.md                         # 작업 큐 (상태 관리)
├── skills/                         # 재사용 가능한 워크플로우 (스킬)
│   ├── next/
│   │   ├── SKILL.md                # 다음 작업 진행 (순차적 워크플로우)
│   │   └── references/
│   │       └── ticket-quality-checklist.md  # 티켓 품질 검증 기준
│   ├── validate/
│   │   ├── SKILL.md                # 전체 검증 + 품질 게이트
│   │   └── references/
│   │       └── quality-checklist.md  # 코드 품질 체크리스트
│   ├── status/
│   │   └── SKILL.md                # 프로젝트 상태 요약
│   ├── pr/
│   │   └── SKILL.md                # PR 설명 자동 생성
│   └── debug/
│       └── SKILL.md                # 구조적 디버깅 워크플로우
├── tasks/
│   └── lessons.md                  # 자기 개선 기록 (카테고리별 분류)
└── .claude/
    └── settings.json               # 권한/자동화/훅 설정
```

---

## 사용법

### 1. 파일 복사
```bash
# 템플릿 파일들을 프로젝트 루트에 복사
cp CLAUDE.md TASK.md your-project/
cp -r tasks skills your-project/
cp -r .claude your-project/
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

## 명령어 / 스킬

| 명령어 | 설명 | 스킬 경로 |
|--------|------|-----------|
| `/next` | 다음 작업 진행 (티켓 검증 + lessons 참조 + 구현) | `skills/next/SKILL.md` |
| `/validate` | 전체 검증 (typecheck + lint + test + build + 품질 체크) | `skills/validate/SKILL.md` |
| `/status` | 현재 프로젝트 상태 요약 | `skills/status/SKILL.md` |
| `/pr` | PR 설명 자동 생성 | `skills/pr/SKILL.md` |
| `/debug` | 구조적 디버깅 (가설 수립 → 검증 → 근본 해결) | `skills/debug/SKILL.md` |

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

### `/next` 실행 시 순차적 워크플로우

```
Step 1: 컨텍스트 로드
  ├── TASK.md 읽기
  ├── tasks/lessons.md 읽기 (카테고리별 교훈 확인)
  └── CLAUDE.md 규칙 재확인
        ↓
Step 2: 작업 선택
  └── IN_PROGRESS 확인 → 없으면 QUEUE 최상단 이동
        ↓
Step 3: 티켓 품질 검증          ← [NEW] references/ 참조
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
3. **`/next` 실행 시** → Step 1에서 lessons.md 강제 로드, Step 4에서 Plan에 반영
4. **`/validate` 실행 시** → quality-checklist.md + lessons.md 교차 확인
5. **`/debug` 실행 시** → 해결 후 lessons.md에 교훈 자동 기록
6. **git commit 시** → lessons.md가 비어있으면 hook이 리마인더 출력

### lessons.md 카테고리 구조
```
## API         ← API 관련 교훈
## Style       ← 스타일/UI 관련 교훈
## Testing     ← 테스트 관련 교훈
## Architecture ← 아키텍처 관련 교훈
## Performance  ← 성능 관련 교훈
## Security    ← 보안 관련 교훈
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

## 커스터마이징

### 새 스킬 추가
`skills/새스킬명/SKILL.md` 파일 생성. 필요 시 `references/` 폴더를 추가하세요.

```
skills/
└── code-review/
    ├── SKILL.md           # 트리거, 실행 순서, 성공 기준 정의
    └── references/
        └── checklist.md   # 필요할 때만 로드되는 참조 자료
```

**SKILL.md 필수 섹션:**
- **트리거**: 언제 이 스킬이 실행되는가
- **실행 순서**: Step별 구체적 행동
- **성공 기준**: 완료 판단 기준

### 검증 명령어 변경
`CLAUDE.md`의 검증 명령 섹션 수정

### 권한/훅 수정
`.claude/settings.json`의 permissions 및 hooks 수정

---

## 언제 개입해야 하나?

| 상황 | 대응 |
|------|------|
| BLOCKED 발생 | 원인 확인 → AC 수정 또는 답변 |
| 배포/푸시 요청 | 승인 또는 거부 |
| 스펙 변경 | TASK.md 티켓 수정 |

**그 외에는 `/next` 또는 `/status`로 진행 상황만 확인하면 됩니다.**
