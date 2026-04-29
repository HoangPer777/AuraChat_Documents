# Thiết kế Database - Aura Chat

## Công nghệ lưu trữ

| Hệ thống | Vai trò |
|---|---|
| **MongoDB** | Lưu trữ chính: users, messages, conversations, friends, calls |
| **Redis** | Trạng thái online, OTP, IP ban cache |

---

## MongoDB Collections

### 1. `users` — Người dùng

| Field | Kiểu | Mô tả |
|---|---|---|
| `_id` | ObjectId | Khóa chính |
| `email` | String | Email đăng nhập, unique |
| `passwordHash` | String / null | Null nếu đăng nhập OAuth2 |
| `displayName` | String | Tên hiển thị |
| `avatarUrl` | String / null | URL ảnh đại diện (ImageKit) |
| `bio` | String / null | Giới thiệu bản thân |
| `provider` | Enum | `LOCAL` / `GOOGLE` / `FACEBOOK` |
| `providerId` | String / null | ID từ Google hoặc Facebook |
| `role` | Enum | `USER` / `ADMIN` |
| `status` | Enum | `ACTIVE` / `DEACTIVATED` / `TERMINATED` |
| `lastSeen` | Date / null | Thời điểm hoạt động cuối |
| `createdAt` | Date | Ngày tạo tài khoản |
| `updatedAt` | Date | Ngày cập nhật gần nhất |

**Indexes:** `email` (unique), `{ provider, providerId }` (compound), `status`, `role`

---

### 2. `refresh_tokens` — Token làm mới JWT

| Field | Kiểu | Mô tả |
|---|---|---|
| `_id` | ObjectId | Khóa chính |
| `token` | String | Giá trị token, unique |
| `userId` | ObjectId | Ref → `users._id` |
| `expiresAt` | Date | Thời điểm hết hạn (7 ngày) |
| `createdAt` | Date | Ngày tạo |

**Indexes:** `token` (unique), `userId`, `expiresAt` (TTL — tự xóa khi hết hạn)

---

### 3. `friend_requests` — Lời mời kết bạn

| Field | Kiểu | Mô tả |
|---|---|---|
| `_id` | ObjectId | Khóa chính |
| `senderId` | ObjectId | Ref → `users._id` — người gửi |
| `receiverId` | ObjectId | Ref → `users._id` — người nhận |
| `status` | Enum | `PENDING` / `ACCEPTED` / `DECLINED` |
| `createdAt` | Date | Ngày gửi lời mời |
| `updatedAt` | Date | Ngày cập nhật trạng thái |

**Indexes:** `{ senderId, receiverId }` (compound unique), `{ receiverId, status }`

---

### 4. `friendships` — Quan hệ bạn bè

> Mỗi cặp bạn bè tạo ra **2 document** (A→B và B→A) để query nhanh theo `userId`.

| Field | Kiểu | Mô tả |
|---|---|---|
| `_id` | ObjectId | Khóa chính |
| `userId` | ObjectId | Ref → `users._id` |
| `friendId` | ObjectId | Ref → `users._id` |
| `createdAt` | Date | Ngày trở thành bạn bè |

**Indexes:** `{ userId, friendId }` (compound unique), `userId`

---

### 5. `conversations` — Cuộc hội thoại

| Field | Kiểu | Mô tả |
|---|---|---|
| `_id` | ObjectId | Khóa chính |
| `type` | Enum | `PRIVATE` / `GROUP` |
| `name` | String / null | Tên nhóm (null nếu PRIVATE) |
| `avatarUrl` | String / null | Ảnh nhóm |
| `members` | Array | Danh sách thành viên (xem bên dưới) |
| `lastMessage` | Object | Tin nhắn cuối (xem bên dưới) |
| `createdBy` | ObjectId | Ref → `users._id` |
| `createdAt` | Date | Ngày tạo |
| `updatedAt` | Date | Ngày có tin nhắn mới nhất |

**members[] — embedded object:**

| Field | Kiểu | Mô tả |
|---|---|---|
| `userId` | ObjectId | Ref → `users._id` |
| `role` | Enum | `MEMBER` / `ADMIN` |
| `joinedAt` | Date | Ngày tham gia nhóm |

**lastMessage — embedded object:**

| Field | Kiểu | Mô tả |
|---|---|---|
| `content` | String | Nội dung tóm tắt |
| `senderId` | ObjectId | Người gửi |
| `sentAt` | Date | Thời điểm gửi |
| `type` | Enum | `TEXT` / `IMAGE` / `FILE` / `CALL` |

**Indexes:** `members.userId`, `updatedAt` (desc)

---

### 6. `messages` — Tin nhắn

| Field | Kiểu | Mô tả |
|---|---|---|
| `_id` | ObjectId | Khóa chính |
| `conversationId` | ObjectId | Ref → `conversations._id` |
| `senderId` | ObjectId | Ref → `users._id` |
| `type` | Enum | `TEXT` / `IMAGE` / `FILE` / `CALL_LOG` |
| `content` | String / null | Nội dung text |
| `fileUrl` | String / null | URL file/ảnh (ImageKit) |
| `fileName` | String / null | Tên file gốc |
| `fileSize` | Number / null | Kích thước file (bytes) |
| `seenBy` | Array | Danh sách người đã xem (xem bên dưới) |
| `isDeleted` | Boolean | Đã xóa hay chưa |
| `createdAt` | Date | Thời điểm gửi |

**seenBy[] — embedded object:**

| Field | Kiểu | Mô tả |
|---|---|---|
| `userId` | ObjectId | Ref → `users._id` |
| `seenAt` | Date | Thời điểm xem |

**Indexes:** `{ conversationId, createdAt }` (compound — phân trang), `senderId`

---

### 7. `call_logs` — Lịch sử cuộc gọi

| Field | Kiểu | Mô tả |
|---|---|---|
| `_id` | ObjectId | Khóa chính |
| `conversationId` | ObjectId | Ref → `conversations._id` |
| `callerId` | ObjectId | Ref → `users._id` — người gọi |
| `receiverId` | ObjectId | Ref → `users._id` — người nhận |
| `type` | Enum | `VIDEO` / `AUDIO` |
| `status` | Enum | `MISSED` / `DECLINED` / `COMPLETED` |
| `startedAt` | Date / null | Thời điểm bắt đầu |
| `endedAt` | Date / null | Thời điểm kết thúc |
| `durationSeconds` | Number / null | Thời lượng cuộc gọi |
| `createdAt` | Date | Thời điểm tạo bản ghi |

**Indexes:** `callerId`, `receiverId`, `createdAt` (desc)

---

### 8. `banned_ips` — IP bị chặn

| Field | Kiểu | Mô tả |
|---|---|---|
| `_id` | ObjectId | Khóa chính |
| `ipAddress` | String | Địa chỉ IP, unique |
| `reason` | String / null | Lý do chặn |
| `bannedBy` | ObjectId | Ref → `users._id` (Admin) |
| `createdAt` | Date | Ngày chặn |

**Indexes:** `ipAddress` (unique)

---

## Redis Keys

| Key | Kiểu | TTL | Mô tả |
|---|---|---|---|
| `presence:{userId}` | String (`online`) | 30 giây | Trạng thái online, heartbeat mỗi 20s |
| `otp:forgot:{email}` | String (6 chữ số) | 10 phút | OTP đặt lại mật khẩu |
| `ban:ip:{ipAddress}` | String | Không hết hạn | Cache IP bị chặn từ MongoDB |

---

## Sơ đồ quan hệ

```
users ──────────────── refresh_tokens      (1 : N)
users ──────────────── friend_requests     (1 : N) [sender / receiver]
users ──────────────── friendships         (N : N)
users ──────────────── conversations       (N : N) [qua members[]]
conversations ───────── messages           (1 : N)
conversations ───────── call_logs          (1 : N)
users ──────────────── call_logs           (1 : N) [caller / receiver]
```
