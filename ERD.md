## 🧬 전체 ERD
<div align="center">
<img width="100%" alt="erd_origin" src="https://github.com/user-attachments/assets/2f6bf435-201e-4b85-bcd7-fdbd481ea954" />
</div>
<br />

### 세부 ERD 1
<div align="center">
<img width="100%" alt="erd1" src="https://github.com/user-attachments/assets/a66384dc-a44d-4b82-887d-f834840688c4" />
</div>
<br />

### 세부 ERD 2
<div align="center">
<img width="100%" alt="erd2" src="https://github.com/user-attachments/assets/2c5db4a9-4819-443f-8ba5-dd64d0c46a2c" />
</div>
<br />

### 세부 ERD 3
<div align="center">
<img width="100%" alt="erd3" src="https://github.com/user-attachments/assets/b2f531f3-130d-40c9-b224-a75bc03812c0" />
</div>


## 🔗 주요 엔티티 관계

```
User ──┬── 1:1 ──── Apartment (관리자)
       ├── 1:N ──── Resident (입주민 등록)
       ├── 1:N ──── Notice / Complaint / Vote (작성)
       ├── 1:N ──── Comment (댓글)
       ├── 1:N ──── VoteRecord (투표 기록)
       └── 1:N ──── Notification (알림 수신)

Apartment ──┬── 1:N ──── ApartmentUnit (동/층/호)
            └── 1:1 ──── ApartmentBoard (게시판 네임스페이스)

ApartmentBoard ──┬── 1:N ──── Notice (공지사항)
                 ├── 1:N ──── Complaint (민원)
                 └── 1:N ──── Vote (투표)

Vote ──┬── 1:N ──── VoteOption (투표 선택지)
       └── 1:N ──── VoteRecord (투표 기록)
```

## 📌 핵심 Enum

| Enum | 값 | 설명 |
|------|-----|------|
| `Role` | USER, ADMIN, SUPER_ADMIN | 사용자 권한 등급 |
| `JoinStatus` | PENDING, APPROVED, REJECTED, NEED_UPDATE | 가입 승인 상태 |
| `ComplaintStatus` | PENDING, IN_PROGRESS, RESOLVED, REJECTED | 민원 처리 상태 |
| `VoteStatus` | SCHEDULED, IN_PROGRESS, CLOSED | 투표 진행 상태 |
| `NoticeCategory` | GENERAL, ANNOUNCEMENT, MAINTENANCE, COMMUNITY, EMERGENCY, ... | 공지 분류 |