# DB 스키마 현황 (Single Source of Truth)

> **이 파일은 실제 DB 스키마와 항상 동기화 상태를 유지해야 합니다.**
> 스키마 변경 시 반드시 이 파일과 `CHANGELOG_SCHEMA.md`를 동시에 업데이트하세요.

---

## 현재 버전: v0.0.0 (YYYY-MM-DD)

---

## 실제 스키마 확인 명령어

```bash
# Prisma: 실제 DB에서 스키마 pull (드리프트 확인)
npx prisma db pull

# Prisma: 코드 vs 실제 DB 차이 확인
npx prisma migrate diff \
  --from-schema-datamodel prisma/schema.prisma \
  --to-schema-datasource prisma/schema.prisma

# PostgreSQL 직접 확인
psql $DATABASE_URL -c "\d+ 테이블명"

# 전체 테이블 목록
psql $DATABASE_URL -c "\dt"
```

---

## 테이블 명세

<!--
아래 형식으로 테이블을 추가하세요.

### 테이블명

**설명:** 한 줄 설명

| 컬럼 | 타입 | 제약 | 기본값 | 비고 |
|------|------|------|--------|------|
| id | UUID | PK | gen_random_uuid() | |

**관계:**
- (1) 테이블명 → (*) 다른테이블명

**⚠️ 주의사항:**
- 변경된 컬럼명, 삭제된 컬럼, 자주 혼동되는 것들 기록
-->

### (테이블명)

**설명:**

| 컬럼 | 타입 | 제약 | 기본값 | 비고 |
|------|------|------|--------|------|
| id | UUID | PK | gen_random_uuid() | |
| created_at | TIMESTAMPTZ | NOT NULL | NOW() | |
| updated_at | TIMESTAMPTZ | NOT NULL | NOW() | |

**관계:**
-

**⚠️ 주의사항:**
-

---

## 인덱스 현황

| 인덱스명 | 테이블 | 컬럼 | 타입 |
|---------|--------|------|------|
| | | | |

---

## Enum 타입

```sql
-- CREATE TYPE enum_name AS ENUM ('value1', 'value2');
```

---

## Claude에게 주는 지시

1. **컬럼명 추측 금지** → 이 파일 또는 `prisma/schema.prisma` 확인 후 사용
2. **관계 추측 금지** → 실제 FK 확인 후 JOIN
3. **스키마 변경 시** → 이 파일 + `CHANGELOG_SCHEMA.md` 동시 업데이트
4. **불일치 발견 시** → 코드 수정 전 사용자에게 먼저 보고
5. **의심스러우면** → `/sync-check` 스킬 실행
