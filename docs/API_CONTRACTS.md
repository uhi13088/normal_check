# API 계약 문서 (API Contracts)

> **이 파일은 실제 구현된 API의 계약서입니다.**
> API 추가/변경 시 반드시 이 파일을 동시에 업데이트하세요.

---

## 공통 응답 형식

모든 API 응답은 아래 형식을 준수합니다. (`CLAUDE.md` 코드 규칙)

```typescript
// 성공
{ success: true, data: T }

// 실패
{ success: false, error: { code: string, message: string } }
```

### 공통 에러 코드

| code | HTTP | 설명 |
|------|------|------|
| `UNAUTHORIZED` | 401 | 인증 없음 |
| `FORBIDDEN` | 403 | 권한 없음 |
| `NOT_FOUND` | 404 | 리소스 없음 |
| `VALIDATION_ERROR` | 422 | 입력값 오류 |
| `INTERNAL_ERROR` | 500 | 서버 오류 |

---

## 엔드포인트 목록

<!--
아래 형식으로 엔드포인트를 추가하세요.

### METHOD /api/resource

**설명:**
**인증 필요:** Yes / No

**Request Body:**
```typescript
{}
```

**Query Params:**
| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|

**Response (200):**
```typescript
{ success: true; data: {} }
```

**에러 케이스:**
| 상황 | code | HTTP |
|------|------|------|

**⚠️ 주의:**
- 응답에 포함되면 안 되는 필드 명시
- 자주 혼동되는 필드명 명시
-->

### POST /api/auth/login

**설명:** 로그인
**인증 필요:** No

**Request Body:**
```typescript
{
  email: string;
  password: string;
}
```

**Response (200):**
```typescript
{
  success: true;
  data: {
    token: string;
    user: {
      id: string;    // UUID
      email: string;
      // ⚠️ 실제 필드명 확인 후 채워넣기
    };
  };
}
```

**⚠️ 주의:**
- 응답에 `password`, `password_hash` 절대 포함 금지

---

## 실제 라우터 확인 명령어

```bash
# Next.js API Routes 전체 목록
find src/app/api -name "route.ts" | sort

# 엔드포인트 핸들러 목록
grep -r "export.*GET\|export.*POST\|export.*PUT\|export.*DELETE" src/app/api/

# 특정 엔드포인트 상세
cat src/app/api/[경로]/route.ts
```

---

## Claude에게 주는 지시

1. **엔드포인트 추측 금지** → 이 파일 확인 후 호출
2. **필드명 추측 금지** → 위 명세 그대로 사용
3. **API 추가/변경 시** → 이 파일 동시 업데이트 필수
4. **응답 타입 작성 시** → 이 파일의 명세를 TypeScript 타입으로 사용
5. **불일치 발견 시** → 코드 수정 전 사용자에게 먼저 보고
