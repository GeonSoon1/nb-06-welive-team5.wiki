## 🛠️ 사전 요구사항

- **Node.js** 20 이상
- **PostgreSQL** 16 이상
- **AWS 계정** (S3 버킷 — 파일 업로드용)

### 1. 프로젝트 클론 및 의존성 설치

```bash
git clone https://github.com/GeonSoon1/nb-06-welive-team5.git
cd nb-06-welive-team5
npm install
```

### 2. 환경변수 설정

```bash
cp .env.example .env
```

`.env` 파일을 열고 아래 값들을 설정합니다:

```env
# Database
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/welive

# Server
NODE_ENV=development
PORT=8080

# JWT (임의의 긴 문자열)
JWT_ACCESS_TOKEN_SECRET=your-access-secret-key
JWT_REFRESH_TOKEN_SECRET=your-refresh-secret-key

# AWS S3
AWS_REGION=ap-northeast-2
S3_BUCKET_NAME=your-bucket-name
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key

# Sentry (선택)
SENTRY_DSN=your-sentry-dsn

# 관리자 연락처
SUPPORT_CONTACT=010-1234-5678
```

### 3. 데이터베이스 초기화

```bash
# Prisma Client 생성 + 마이그레이션 적용
npx prisma migrate dev

# 초기 데이터 시딩 (Super Admin 계정 등)
npm run db:seed
```

### 4. 서버 실행

```bash
# 백엔드 (포트 8080)
npm run dev

# 프론트엔드 (포트 3000) — 별도 터미널
cd front-end
npm install
npm run dev
```

### 5. 접속

- **프론트엔드**: http://localhost:3000
- **백엔드 API**: http://localhost:8080/api

### 테스트 실행

```bash
npm run test          # 전체 테스트 + 커버리지
npm run typecheck     # TypeScript 타입 검사
```