# sync-check - DB/API 불일치 감지

DB 스키마와 API 계약 문서가 실제 코드와 일치하는지 확인합니다.

## 트리거
- 사용자가 "sync-check", "스키마 확인", "불일치 확인" 등을 요청할 때
- DB/API 관련 작업 시작 전 의심스러울 때
- 스키마 변경 후 영향 범위 파악이 필요할 때

---

## 실행 순서

### Step 1: 문서 로드
1. `docs/SCHEMA.md` 읽기 → 현재 문서상 스키마 파악
2. `docs/API_CONTRACTS.md` 읽기 → 현재 문서상 API 계약 파악
3. `docs/CHANGELOG_SCHEMA.md` 읽기 → 최근 변경 이력 확인

### Step 2: DB 스키마 대조

```bash
# 실제 Prisma 스키마 확인
cat prisma/schema.prisma

# DB 드리프트 감지 (코드 vs 실제 DB)
npx prisma migrate diff \
  --from-schema-datamodel prisma/schema.prisma \
  --to-schema-datasource prisma/schema.prisma
```

**대조 항목:**
- [ ] `SCHEMA.md`의 테이블/컬럼이 `prisma/schema.prisma`와 일치하는가?
- [ ] `prisma/schema.prisma`에 있는데 `SCHEMA.md`에 없는 항목은?
- [ ] `SCHEMA.md`에 있는데 `prisma/schema.prisma`에 없는 항목은?
- [ ] 컬럼 타입, 제약 조건 일치하는가?

### Step 3: API 계약 대조

```bash
# 실제 라우터 전체 목록
find src/app/api -name "route.ts" | sort

# 각 엔드포인트 핸들러 확인
grep -r "export.*GET\|export.*POST\|export.*PUT\|export.*DELETE" src/app/api/
```

**대조 항목:**
- [ ] `API_CONTRACTS.md`의 엔드포인트가 실제 라우터에 존재하는가?
- [ ] 실제 라우터에 있는데 `API_CONTRACTS.md`에 없는 엔드포인트는?
- [ ] 응답 필드명이 문서와 일치하는가?
- [ ] 공통 응답 형식(`{ success, data, error }`)을 준수하는가?

### Step 4: 결과 보고

불일치 없음:
```
✅ 스키마 동기화 확인 완료
- DB 스키마: 일치
- API 계약: 일치
- 작업 진행 가능
```

불일치 발견:
```
⚠️ 불일치 발견 - 작업 중단
[DB 스키마 불일치]
- SCHEMA.md: users.username
- prisma.schema: users.name
→ 어느 쪽이 최신인지 사용자 확인 필요

[API 불일치]
- API_CONTRACTS.md에 없는 라우터: POST /api/notifications
→ 문서 업데이트 or 라우터 제거 여부 사용자 확인 필요
```

### Step 5: 불일치 해소 (사용자 확인 후)

1. 사용자가 "실제 코드가 맞다" → 문서 업데이트 후 `CHANGELOG_SCHEMA.md`에 기록
2. 사용자가 "문서가 맞다" → 코드 수정 티켓을 `TASK.md`에 추가
3. 불명확 → BLOCKED 처리, 사용자 결정 대기

---

## 주의사항

- **불일치 발견 시 임의로 수정 금지** → 반드시 사용자 확인 후 진행
- **추측으로 "아마 이게 맞겠지" 금지** → 모르면 물어보기
- DB가 없는 환경(CI 등)에서는 Step 2의 migrate diff 생략

---

## Full 단계: Contract Test 연동

프로젝트가 성숙하면 `tests/contracts/` 의 Contract Test를 함께 실행하세요.

```bash
# Contract Test만 실행
pnpm test tests/contracts/
```

Contract Test가 있으면 API 응답 형식 불일치를 자동으로 감지합니다.
`tests/contracts/example.contract.test.ts` 를 참고해 실제 엔드포인트에 맞게 작성하세요.
