## API 명세

> 전체 API 목록입니다. 인증이 필요한 엔드포인트는 **Auth** 열에 표시했습니다.

### 인증 (Auth)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| POST | `/api/auth/signup` | - | - | 일반 사용자 회원가입 |
| POST | `/api/auth/signup/admin` | - | - | 관리자 + 아파트 등록 |
| POST | `/api/auth/signup/super-admin` | O | SUPER_ADMIN | 슈퍼관리자 등록 |
| POST | `/api/auth/login` | - | - | 로그인 |
| POST | `/api/auth/logout` | O | - | 로그아웃 |
| POST | `/api/auth/refresh` | - | - | 토큰 갱신 (쿠키 기반) |
| PATCH | `/api/auth/admins/status` | O | SUPER_ADMIN | 관리자 일괄 승인/거절 |
| PATCH | `/api/auth/admins/:adminId/status` | O | SUPER_ADMIN | 관리자 단건 승인/거절 |
| PATCH | `/api/auth/admins/:adminId` | O | SUPER_ADMIN | 관리자 정보 수정 |
| DELETE | `/api/auth/admins/:adminId` | O | SUPER_ADMIN | 관리자 + 아파트 삭제 |
| PATCH | `/api/auth/residents/:residentId/status` | O | ADMIN | 입주민 단건 승인 |
| PATCH | `/api/auth/residents/status` | O | ADMIN | 입주민 일괄 승인 |
| POST | `/api/auth/cleanup` | O | SUPER_ADMIN, ADMIN | 거절 계정 정리 |

### 사용자 (Users)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| PATCH | `/api/users/me` | O | - | 프로필 이미지 변경 |
| PATCH | `/api/users/password` | O | - | 비밀번호 변경 |

### 아파트 (Apartments)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| GET | `/api/apartments/public` | - | - | 아파트 목록 (공개) |
| GET | `/api/apartments/public/:id` | - | - | 아파트 상세 (공개) |
| GET | `/api/apartments` | O | Role별 분기 | 아파트 목록 (인증) |
| GET | `/api/apartments/:id` | O | Role별 분기 | 아파트 상세 (인증) |

### 입주민 (Residents)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| GET | `/api/residents` | O | ADMIN, SUPER_ADMIN | 입주민 목록 |
| POST | `/api/residents` | O | ADMIN, SUPER_ADMIN | 입주민 등록 |
| GET | `/api/residents/:residentId` | O | ADMIN, SUPER_ADMIN | 입주민 상세 |
| PATCH | `/api/residents/:residentId` | O | ADMIN, SUPER_ADMIN | 입주민 수정 |
| DELETE | `/api/residents/:residentId` | O | ADMIN, SUPER_ADMIN | 입주민 삭제 |
| POST | `/api/residents/from-file` | O | ADMIN, SUPER_ADMIN | CSV 일괄 등록 |
| POST | `/api/residents/from-users/:userId` | O | ADMIN, SUPER_ADMIN | 유저 연동 등록 |
| GET | `/api/residents/file/template` | O | ADMIN, SUPER_ADMIN | CSV 템플릿 다운로드 |
| GET | `/api/residents/file` | O | ADMIN, SUPER_ADMIN | 입주민 CSV 내보내기 |

### 공지사항 (Notices)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| GET | `/api/notices` | O | - | 공지 목록 |
| POST | `/api/notices` | O | ADMIN, SUPER_ADMIN | 공지 작성 |
| GET | `/api/notices/:noticeId` | O | - | 공지 상세 |
| PATCH | `/api/notices/:noticeId` | O | ADMIN, SUPER_ADMIN | 공지 수정 |
| DELETE | `/api/notices/:noticeId` | O | ADMIN, SUPER_ADMIN | 공지 삭제 |

### 투표 (Polls)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| GET | `/api/polls` | O | - | 투표 목록 |
| POST | `/api/polls` | O | ADMIN, SUPER_ADMIN | 투표 생성 |
| GET | `/api/polls/:pollId` | O | - | 투표 상세 |
| PATCH | `/api/polls/:pollId` | O | ADMIN, SUPER_ADMIN | 투표 수정 |
| DELETE | `/api/polls/:pollId` | O | ADMIN, SUPER_ADMIN | 투표 삭제 |

### 투표 참여 (Votes)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| POST | `/api/options/:optionId/vote` | O | - | 투표하기 |
| DELETE | `/api/options/:optionId/vote` | O | - | 투표 취소 |

### 민원 (Complaints)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| GET | `/api/complaints` | O | - | 민원 목록 |
| POST | `/api/complaints` | O | - | 민원 등록 |
| GET | `/api/complaints/:complaintId` | O | - | 민원 상세 |
| PATCH | `/api/complaints/:complaintId` | O | 작성자 | 민원 수정 |
| DELETE | `/api/complaints/:complaintId` | O | 작성자 | 민원 삭제 |
| PATCH | `/api/complaints/:complaintId/status` | O | ADMIN, SUPER_ADMIN | 민원 상태 변경 |

### 댓글 (Comments)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| POST | `/api/comments` | O | - | 댓글 작성 |
| PATCH | `/api/comments/:commentId` | O | 작성자, ADMIN | 댓글 수정 |
| DELETE | `/api/comments/:commentId` | O | 작성자, ADMIN | 댓글 삭제 |

### 알림 (Notifications)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| GET | `/api/notifications/sse` | O | - | 실시간 알림 구독 (SSE) |
| PATCH | `/api/notifications/:notificationId/read` | O | - | 알림 읽음 처리 |

### 이벤트 (Events)

| Method | Endpoint | Auth | 권한 | 설명 |
|--------|----------|:----:|------|------|
| GET | `/api/event` | O | - | 캘린더 이벤트 조회 |
| PUT | `/api/event` | O | ADMIN, SUPER_ADMIN | 이벤트 생성 |
| DELETE | `/api/event/:eventId` | O | ADMIN, SUPER_ADMIN | 이벤트 삭제 |
