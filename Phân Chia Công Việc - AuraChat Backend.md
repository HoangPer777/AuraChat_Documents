# Phân Chia Công Việc - AuraChat Backend

**Nhóm**: 2 thành viên | **Tổng thời gian**: 8 tuần

  

---

  

## Phân Chia Module

  

| Thành Viên | Modules Phụ Trách | Ưu Tiên |

|---|---|---|

| **Hoàng** | Message Module, Presence Module, Admin Module | HIGH → MEDIUM → LOW |

| **Hoài** | Friend Module, Media Module, Call Module | HIGH → MEDIUM → LOW |

  

> **Nguyên tắc**: Mỗi người chịu trách nhiệm end-to-end (Service → Controller → DTO → Tests). Modules ít phụ thuộc nhau được phân cho 2 người khác nhau để làm song song.

  

---

  

## Interface Contracts (Điểm giao giữa 2 người)

  

| Contract | Member cung cấp | Member sử dụng |

|---|---|---|

| `FriendshipRepository.findByUserId()` | Hoài | Hoàng (Presence notifications) |

| `PresenceService.isOnline()` | Hoàng | Hoài (FriendDto online status) |

| `MediaService.uploadImage/uploadFile` | Hoài | Hoàng (IMAGE/FILE messages) |

| `ConversationRepository` | Hoàng | Hoài (Call logs link to conversation) |

  

---

  
  

## Hoàng — Chi Tiết Tasks

  

### 🗓️ Tuần 1-2: Message Module (Foundation)

  

**Tuần 1**

- [ ] Tạo DTOs: `SendMessageRequest`, `MessageResponse`, `CreateConversationRequest`, `ConversationResponse`, `AddMemberRequest`

- [ ] Implement `ConversationService`:

  - `createConversation(userId, request)` — PRIVATE & GROUP

  - `getConversationById(conversationId)`

  - `getUserConversations(userId)`

  - `addMemberToGroup(conversationId, userId, newMemberId)`

  - `removeMemberFromGroup(conversationId, userId, memberId)`

  - `leaveGroup(conversationId, userId)`

- [ ] Implement `MessageService`:

  - `sendMessage(userId, request)`

  - `getMessageHistory(conversationId, pageable)`

  - `markAsSeen(messageId, userId)`

  - `deleteMessage(messageId, userId)`

  

**Tuần 2**

- [ ] Cấu hình WebSocket STOMP:

  - Cập nhật `WebSocketConfig` (message broker `/topic`, `/queue`)

  - Thêm JWT authentication interceptor cho WebSocket

  - Cấu hình CORS cho WebSocket

- [ ] Implement `MessageWebSocketController`:

  - `@MessageMapping("/chat")` — gửi tin nhắn

  - `@MessageMapping("/seen")` — đánh dấu đã xem

- [ ] Implement Redis Pub/Sub:

  - `RedisMessageListenerContainer`

  - `MessagePublisher` service

  - `MessageSubscriber` listener

- [ ] Cập nhật `MessageController` REST endpoints:

  - `GET /api/conversations`

  - `GET /api/conversations/{id}`

  - `POST /api/conversations`

  - `POST /api/conversations/{id}/members`

  - `DELETE /api/conversations/{id}/members/{userId}`

  - `GET /api/conversations/{id}/messages` (có phân trang)

  

---

  

### 🗓️ Tuần 3: Message Module (Tests)

  

- [ ] Unit tests `MessageService`:

  - `sendMessage` với input hợp lệ

  - `sendMessage` với conversation không tồn tại (expect 404)

  - `sendMessage` khi user không phải member (expect 403)

  - `markAsSeen` logic

  - Pagination logic

- [ ] Unit tests `ConversationService`:

  - `createConversation` PRIVATE type

  - `createConversation` GROUP type

  - `addMemberToGroup` logic

  - Validate private conversation uniqueness

- [ ] Integration tests (Testcontainers MongoDB + Redis):

  - End-to-end WebSocket message sending

  - Message persistence to MongoDB

  - Message delivery to recipient via WebSocket

  - Seen status update flow

  - Redis pub/sub propagation

  

---

  

### 🗓️ Tuần 4: Presence Module

  

- [ ] Implement `PresenceService`:

  - `updatePresence(userId)` — set Redis key TTL 30s

  - `isOnline(userId)` — check Redis key

  - `getOnlineFriends(userId)` — query Redis cho từng friend

  - `updateLastSeen(userId)` — async update MongoDB

- [ ] Tạo `WebSocketEventListener`:

  - `SessionConnectedEvent` → gọi `updatePresence`

  - `SessionDisconnectEvent` → xử lý offline

- [ ] Implement `PresenceWebSocketController`:

  - `@MessageMapping("/presence/heartbeat")` với rate limiting

- [ ] Implement `PresencePublisher` + `PresenceSubscriber` (Redis pub/sub)

  - Gửi notifications đến `/user/queue/presence`

- [ ] Tạo DTOs: `PresenceStatusDto`, `HeartbeatRequest`

- [ ] Cập nhật `PresenceController`:

  - `GET /api/presence/status/{userId}` (có caching)

- [ ] Unit tests + Integration tests (Testcontainers Redis)

  

---

  

### 🗓️ Tuần 5-6: Admin Module

  

**Tuần 5**

- [ ] Implement `AdminService`:

  - `getAllUsers(pageable)`

  - `getUserById(userId)`

  - `updateUser(userId, request)`

  - `deactivateUser(userId, adminId)`

  - `activateUser(userId, adminId)`

  - `terminateUser(userId, adminId)`

  - `banIp(ipAddress, reason, adminId)`

  - `unbanIp(ipAddress, adminId)`

- [ ] Implement `StatisticsService`:

  - `getDailyActiveUsers(date)` — MongoDB aggregation

  - `getMessageVolume(startDate, endDate)`

  - `getNewUsersCount(startDate, endDate)`

  - `getOnlineUsersCount()` — từ Redis

  - Cache kết quả trong Redis (TTL 5 phút)

- [ ] Tạo DTOs: `AdminUserDto`, `UpdateUserRequest`, `BanIpRequest`, `StatisticsResponse`

  

**Tuần 6**

- [ ] Tạo `AdminController` với tất cả endpoints:

  - `GET /api/admin/users`

  - `GET /api/admin/users/{id}`

  - `PATCH /api/admin/users/{id}`

  - `POST /api/admin/users/{id}/deactivate`

  - `POST /api/admin/users/{id}/activate`

  - `POST /api/admin/users/{id}/terminate`

  - `POST /api/admin/ban-ip`

  - `DELETE /api/admin/ban-ip/{ipAddress}`

  - `GET /api/admin/statistics`

- [ ] Thêm `@PreAuthorize("hasRole('ADMIN')")` cho tất cả endpoints

- [ ] Unit tests + Integration tests

  

---

  

### 🗓️ Tuần 7-8: Performance Optimization (Shared với Hoài)

  

- [ ] Implement `CacheService`:

  - User profile caching (TTL 5 phút)

  - Conversation list caching (TTL 1 phút)

  - Cache invalidation khi data thay đổi

- [ ] Thêm Micrometer + Prometheus metrics:

  - Custom metric: message delivery latency

  - Custom metric: WebSocket connections count

- [ ] Review MongoDB queries, thêm compound indexes nếu cần

- [ ] Tạo JMeter test plan cho REST endpoints (1,000 concurrent users)

  

---

  

## Hoài — Chi Tiết Tasks

  

### 🗓️ Tuần 1-2: Friend Module

  

**Tuần 1**

- [ ] Tạo DTOs: `SendFriendRequestDto`, `FriendRequestDto`, `FriendDto`, `UserSearchResultDto`

- [ ] Implement `FriendService`:

  - `sendFriendRequest(senderId, receiverId)` — validate không tự gửi, không duplicate

  - `acceptFriendRequest(userId, requestId)` — tạo 2 Friendship documents (bidirectional)

  - `declineFriendRequest(userId, requestId)`

  - `getPendingRequests(userId)`

  - `getFriendList(userId)`

  - `unfriend(userId, friendId)` — xóa cả 2 chiều

- [ ] Implement user search:

  - `searchUsers(query, currentUserId)`

  - Thêm text index trên `displayName` và `email`

  - Loại trừ current user và existing friends

  - Giới hạn 50 kết quả

  

**Tuần 2**

- [ ] Cập nhật `FriendController` REST endpoints:

  - `GET /api/friends/search?q={query}`

  - `POST /api/friends/request`

  - `GET /api/friends/requests/pending`

  - `PUT /api/friends/requests/{id}/accept`

  - `PUT /api/friends/requests/{id}/decline`

  - `GET /api/friends`

  - `DELETE /api/friends/{friendId}`

- [ ] Implement `FriendWebSocketController`:

  - Notification khi có friend request mới

  - Notification khi request được accept

  - Notification khi request bị decline

  - Gửi đến `/user/queue/friend-requests`

- [ ] Unit tests + Integration tests (Testcontainers)

  

---

  

### 🗓️ Tuần 3-4: Media Module

  

**Tuần 3**

- [ ] Thêm ImageKit SDK dependency vào `pom.xml`

- [ ] Cấu hình ImageKit với credentials từ `.env`

- [ ] Implement `MediaService`:

  - `uploadImage(file, userId)` — upload lên ImageKit

  - `uploadFile(file, userId)` — upload lên ImageKit

  - File validation:

    - Size max 10MB

    - Image types: jpg, png, gif, webp

    - File types: pdf, docx, xlsx, txt

    - Reject executables: .exe, .sh, .bat

    - Validate content type (không chỉ extension)

- [ ] Tạo DTOs: `UploadImageRequest`, `UploadFileRequest`, `MediaResponse`

  

**Tuần 4**

- [ ] Cập nhật `MediaController`:

  - `POST /api/media/upload/image` (multipart/form-data)

  - `POST /api/media/upload/file` (multipart/form-data)

  - Rate limiting: 10 uploads/giờ/user

- [ ] Tích hợp với Message Module (Hoàng):

  - Cập nhật `SendMessageRequest` để hỗ trợ `fileUrl`

  - Phối hợp với Hoàng để `MessageService` xử lý IMAGE/FILE types

- [ ] Unit tests + Integration tests (mock ImageKit API)

  

---

  

### 🗓️ Tuần 5-7: Call Module

  

**Tuần 5**

- [ ] Implement `CallService`:

  - `initiateCall(callerId, receiverId, type)` — VIDEO/AUDIO

  - `acceptCall(callId, userId)`

  - `declineCall(callId, userId)`

  - `endCall(callId, userId)` — tính `durationSeconds`

  - `getCallHistory(userId)`

- [ ] Call state management trong Redis:

  - Key: `call:{callId}` với call metadata

  - TTL: 1 giờ

  - Cleanup khi end/decline

  - Timeout sau 60s không có answer

- [ ] Tạo DTOs: `InitiateCallRequest`, `CallOfferDto`, `CallAnswerDto`, `IceCandidateDto`, `CallResponse`, `CallLogDto`

  

**Tuần 6**

- [ ] Implement `CallWebSocketController`:

  - `@MessageMapping("/call/offer")` — bắt đầu cuộc gọi

  - `@MessageMapping("/call/answer")` — chấp nhận cuộc gọi

  - `@MessageMapping("/call/ice-candidate")` — trao đổi ICE candidates

  - `@MessageMapping("/call/end")` — kết thúc cuộc gọi

- [ ] Implement call notifications:

  - Incoming call → receiver: `/user/queue/call`

  - Accepted/Declined → caller: `/user/queue/call`

  - Ended → cả 2: `/user/queue/call`

- [ ] Cập nhật `CallController`:

  - `GET /api/calls/history` (có phân trang)

  

**Tuần 7**

- [ ] Unit tests:

  - `initiateCall` logic

  - `acceptCall` cập nhật state

  - `declineCall` tạo DECLINED log

  - `endCall` tính duration chính xác

  - Call timeout logic

- [ ] Integration tests (Testcontainers):

  - End-to-end call initiation

  - WebRTC signaling exchange

  - Call acceptance/decline

  - Call history retrieval

  

---

  

### 🗓️ Tuần 7-8: Performance Optimization (Shared với Hoàng)

  

- [ ] Implement friend list caching (TTL 1 phút)

- [ ] Implement call state caching optimizations

- [ ] Thêm custom metrics: cache hit/miss rates, call signaling latency

- [ ] Cấu hình MongoDB + Redis connection pool sizes

- [ ] Cấu hình Tomcat thread pool

- [ ] Tạo JMeter test plan cho WebSocket (10,000 concurrent connections)

  

---

  

## Tiêu Chuẩn Chất Lượng Code

  

| Tiêu chí | Yêu cầu |

|---|---|

| Test coverage | ≥ 80% line coverage, ≥ 90% service layer |

| Unit tests | JUnit 5 + Mockito |

| Integration tests | Spring Boot Test + Testcontainers |

| Property-based tests | jqwik (friendship bidirectionality, message ordering, presence TTL) |

| Code style | Lombok, @Document, @Indexed, @CompoundIndex theo convention hiện tại |

| PR policy | Phải pass tất cả tests trước khi merge |

  

---

  

## Performance Targets (Tuần 8)

  

| Metric | Target |

|---|---|

| Message delivery latency | < 100ms (p95) |

| Friend list retrieval | < 50ms (p95) |

| Conversation list retrieval | < 100ms (p95) |

| WebSocket connection setup | < 200ms (p95) |

| Presence update propagation | < 500ms (p95) |