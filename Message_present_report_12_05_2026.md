# Báo Cáo Kỹ Thuật — AuraChat Backend

**Dự án:** AuraChat — Nền tảng chat thời gian thực  
**Giờ tạo:** 09:00 — Ngày tạo: 12/05/2026  
**Module:** Backend (Spring Boot) — Message, Presence, Auth, Config

---

## 1. Tóm Tắt Thay Đổi (Summary)

- Triển khai toàn bộ module **Authentication** (đăng ký, đăng nhập, refresh token, Firebase OAuth, forgot/reset password qua OTP)
- Triển khai module **Message** (gửi tin nhắn REST + WebSocket, lịch sử, seen, soft delete)
- Triển khai module **Conversation** (tạo PRIVATE/GROUP, quản lý thành viên, rời nhóm)
- Triển khai module **Presence** (online/offline qua Redis TTL, heartbeat, lastSeen)
- Cấu hình **WebSocket STOMP** với JWT authentication qua `JwtChannelInterceptor`
- Cấu hình **Redis Pub/Sub** cho broadcast tin nhắn và presence đến nhiều instance
- Viết **Unit Tests** (Mockito) cho `MessageService`, `PresenceService`, `ConversationService`
- Viết **Property-Based Tests** (jqwik) cho Message và Presence module
- Viết **Integration Tests** (Testcontainers) với MongoDB và Redis thật
- Cấu hình `SecurityConfig` (JWT stateless, CORS, public endpoints)
- Cấu hình `RedisConfig` (template, listener container, ObjectMapper với JavaTimeModule)

---

## 2. Chi Tiết Từng Thay Đổi

### 2.1 Authentication Module

**Vấn đề / Mục tiêu:** Cần hệ thống xác thực người dùng an toàn, hỗ trợ cả email/password lẫn Firebase OAuth (Google/Facebook), kèm cơ chế đặt lại mật khẩu qua OTP.

**Files đã tạo/chỉnh sửa:**
- `AuraChat_Backend/src/main/java/com/aurachat/module/auth/controller/AuthController.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/auth/service/AuthService.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/auth/service/ForgotPasswordService.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/auth/service/FirebaseAuthService.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/auth/entity/User.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/auth/entity/RefreshToken.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/auth/dto/AuthResponse.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/auth/dto/ResetPasswordRequest.java`

**Giải thích kỹ thuật:**

```java
// AuthService.java — Refresh token rotation (bảo mật cao hơn)
public AuthResponse refresh(String rawToken) {
    RefreshToken rt = refreshTokenRepository.findByToken(rawToken)
        .orElseThrow(() -> new AuthenticationException(...));
    if (rt.isExpired()) {
        refreshTokenRepository.delete(rt);
        throw new AuthenticationException(ErrorCode.AUTH_TOKEN_EXPIRED, ...);
    }
    // Rotate: xóa token cũ, tạo token mới
    refreshTokenRepository.delete(rt);
    String newAccessToken = jwtUtil.generateAccessToken(user.getId());
    String newRefreshToken = createRefreshToken(user.getId());
    return AuthResponse.of(newAccessToken, newRefreshToken, user);
}
```

```java
// ForgotPasswordService.java — OTP 6 số, TTL 10 phút, chống email enumeration
public void sendOtp(String email) {
    userRepository.findByEmail(email).ifPresent(user -> {
        String otp = generateOtp();
        redisTemplate.opsForValue().set(OTP_PREFIX + email, otp, OTP_TTL);
        sendEmail(email, otp);
    });
    // Luôn trả về 200 dù email không tồn tại
}
```

Lý do chọn cách này:
- Refresh token rotation ngăn chặn token reuse attack
- OTP lưu Redis với TTL tự động hết hạn, không cần cron job dọn dẹp
- `ifPresent` pattern tránh tiết lộ email có tồn tại hay không (email enumeration)

---

### 2.2 JWT Configuration

**Vấn đề / Mục tiêu:** Cần xác thực JWT cho cả HTTP REST và WebSocket STOMP.

**Files đã tạo:**
- `AuraChat_Backend/src/main/java/com/aurachat/config/JwtUtil.java`
- `AuraChat_Backend/src/main/java/com/aurachat/config/JwtAuthFilter.java`
- `AuraChat_Backend/src/main/java/com/aurachat/config/JwtChannelInterceptor.java`

```java
// JwtChannelInterceptor.java — Xác thực JWT trong STOMP CONNECT frame
@Override
public Message<?> preSend(Message<?> message, MessageChannel channel) {
    if (StompCommand.CONNECT.equals(accessor.getCommand())) {
        String token = authHeader.substring(7);
        if (jwtUtil.isValid(token)) {
            String userId = jwtUtil.extractUserId(token);
            var auth = new UsernamePasswordAuthenticationToken(userId, null, List.of());
            accessor.setUser(auth); // Set Principal cho WebSocket session
        } else {
            return null; // Từ chối kết nối
        }
    }
    return message;
}
```

Lý do: WebSocket không dùng HTTP filter chain, cần interceptor riêng ở tầng STOMP.

---

### 2.3 Message Module

**Vấn đề / Mục tiêu:** Hỗ trợ gửi tin nhắn qua cả REST (reliable) và WebSocket (real-time), với lịch sử phân trang, seen receipt, và soft delete.

**Files đã tạo:**
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/service/MessageService.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/controller/MessageController.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/controller/MessageWebSocketController.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/entity/Message.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/dto/MessageResponse.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/pubsub/MessageSubscriber.java`

```java
// MessageService.java — Gửi tin nhắn + publish Redis (best-effort)
public MessageResponse sendMessage(String senderId, SendMessageRequest req) {
    Conversation conv = conversationService.findAndValidateMember(req.conversationId(), senderId);
    Message saved = messageRepository.save(msg);
    // Cập nhật lastMessage của conversation
    conv.setLastMessage(...);
    conversationRepository.save(conv);
    // Publish Redis — không fail nếu Redis down
    try {
        messagePublisher.publish(req.conversationId(), response);
    } catch (Exception e) {
        log.warn("Redis pub/sub unavailable, message saved but not broadcast");
    }
    return response;
}
```

```java
// Message.java — Compound index cho query hiệu quả
@CompoundIndex(name = "conv_time_idx", def = "{'conversationId': 1, 'createdAt': -1}")
```

Lý do: Index compound `(conversationId, createdAt DESC)` tối ưu query lịch sử tin nhắn theo conversation.

---

### 2.4 Conversation Module

**Vấn đề / Mục tiêu:** Quản lý conversation PRIVATE và GROUP với kiểm soát quyền (ADMIN/MEMBER).

**Files đã tạo:**
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/service/ConversationService.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/controller/ConversationController.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/entity/Conversation.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/dto/ConversationResponse.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/dto/CreateConversationRequest.java`

```java
// ConversationService.java — Idempotent tạo PRIVATE conversation
if ("PRIVATE".equals(req.type())) {
    return conversationRepository.findPrivateConversation(requesterId, req.targetUserId())
        .map(ConversationResponse::from)
        .orElseGet(() -> {
            // Tạo mới nếu chưa tồn tại
            Conversation c = Conversation.builder()...build();
            return ConversationResponse.from(conversationRepository.save(c));
        });
}
```

Lý do: Idempotent đảm bảo không tạo duplicate conversation khi client retry.

---

### 2.5 Presence Module

**Vấn đề / Mục tiêu:** Theo dõi trạng thái online/offline real-time, tự động expire khi mất kết nối.

**Files đã tạo:**
- `AuraChat_Backend/src/main/java/com/aurachat/module/presence/service/PresenceService.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/presence/controller/PresenceController.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/presence/listener/WebSocketEventListener.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/presence/pubsub/PresencePublisher.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/presence/pubsub/PresenceSubscriber.java`

```java
// PresenceService.java — TTL-based presence
private static final Duration PRESENCE_TTL = Duration.ofSeconds(30);

public void updatePresence(String userId, String status) {
    String key = PRESENCE_KEY_PREFIX + userId;
    if ("online".equals(status)) {
        redisTemplate.opsForValue().set(key, "online", PRESENCE_TTL);
    } else {
        redisTemplate.delete(key);
    }
}
```

```java
// WebSocketEventListener.java — Tự động set presence khi connect/disconnect
@EventListener
public void handleSessionConnected(SessionConnectedEvent event) {
    presenceService.updatePresence(userId, "online");
    presencePublisher.publish(new PresenceStatusDto(userId, "online", null));
}

@EventListener
public void handleSessionDisconnect(SessionDisconnectEvent event) {
    presenceService.updatePresence(userId, "offline");
    presenceService.updateLastSeen(userId); // @Async — không block
    presencePublisher.publish(new PresenceStatusDto(userId, "offline", null));
}
```

Lý do: TTL 30s tự động expire nếu client crash mà không disconnect gracefully. Heartbeat gia hạn TTL định kỳ.

---

### 2.6 Redis Pub/Sub Architecture

**Vấn đề / Mục tiêu:** Broadcast tin nhắn và presence đến tất cả instance backend (horizontal scaling).

**Files đã tạo:**
- `AuraChat_Backend/src/main/java/com/aurachat/config/RedisConfig.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/message/pubsub/MessageSubscriber.java`
- `AuraChat_Backend/src/main/java/com/aurachat/module/presence/pubsub/PresenceSubscriber.java`

```
Luồng tin nhắn:
Client A → WebSocket /app/chat → MessageService.sendMessage()
    → MongoDB (persist)
    → Redis PUBLISH chat:{conversationId}
    → MessageSubscriber.onMessage()
    → SimpMessagingTemplate → /user/{userId}/queue/messages
    → Client B (WebSocket)
```

Lý do: Subscriber đăng ký listener trong `@PostConstruct` thay vì trong `RedisConfig` để tránh circular dependency.

---

### 2.7 Test Suite

**Vấn đề / Mục tiêu:** Đảm bảo tính đúng đắn của business logic với unit test, property-based test, và integration test.

**Files đã tạo:**
- `MessageServiceTest.java` — 6 unit tests (Mockito)
- `ConversationServiceTest.java` — unit tests
- `PresenceServiceTest.java` — 7 unit tests (Mockito)
- `MessagePropertyTest.java` — 3 properties (jqwik)
- `PresencePropertyTest.java` — 4 properties (jqwik)
- `MessageIntegrationTest.java` — 3 integration tests (Testcontainers + MongoDB)
- `PresenceIntegrationTest.java` — 3 integration tests (Testcontainers + Redis)
- `RedisPublishSubscribeTest.java` — integration test pub/sub

**Correctness Properties được kiểm tra:**
1. Tin nhắn luôn trả về theo thứ tự `createdAt DESC`
2. Người không phải thành viên không thể gửi tin nhắn
3. `markAsSeen` là idempotent (gọi nhiều lần không tạo duplicate)
4. Presence offline khi Redis key hết TTL
5. Presence online sau `updatePresence("online")`
6. `updatePresence("offline")` luôn xóa key
7. `refreshTTL` luôn set TTL = 30 giây

---

## 3. Cấu Hình & Biến Môi Trường

```env
# Database
MONGODB_URI=mongodb://mongo:27017/aurachat       # MongoDB connection URI
REDIS_HOST=redis                                  # Redis hostname
REDIS_PORT=6379                                   # Redis port

# JWT
JWT_SECRET=...                                    # Secret key >= 32 ký tự (HMAC-SHA256)

# Email (Forgot Password OTP)
MAIL_HOST=smtp.gmail.com                          # SMTP host
MAIL_PORT=587                                     # SMTP port (STARTTLS)
MAIL_USERNAME=...                                 # Gmail address
MAIL_PASSWORD=...                                 # Gmail App Password (không phải password thường)

# ImageKit (Avatar Upload)
IMAGEKIT_URL_ENDPOINT=...                         # https://ik.imagekit.io/{id}
IMAGEKIT_PUBLIC_KEY=...                           # ImageKit public key
IMAGEKIT_PRIVATE_KEY=...                          # ImageKit private key

# Firebase (OAuth Login)
FIREBASE_SERVICE_ACCOUNT_KEY_PATH=...            # Đường dẫn đến serviceAccountKey.json
```

---

## 4. API Endpoints

### Authentication

| Method | Endpoint | Auth? | Request Body | Response | Mô tả |
|--------|----------|-------|-------------|----------|-------|
| POST | `/api/auth/register` | No | `{email, displayName, password}` | `{accessToken, refreshToken, user}` | Đăng ký tài khoản |
| POST | `/api/auth/login` | No | `{email, password}` | `{accessToken, refreshToken, user}` | Đăng nhập |
| POST | `/api/auth/refresh` | No | `{refreshToken}` | `{accessToken, refreshToken, user}` | Làm mới token |
| GET | `/api/auth/me` | Yes (JWT) | — | `{id, email, displayName, avatarUrl, bio}` | Lấy thông tin user |
| PATCH | `/api/auth/me` | Yes (JWT) | `{displayName?, bio?}` | `UserInfo` | Cập nhật profile |
| POST | `/api/auth/logout` | Yes (JWT) | — | `{}` | Đăng xuất (xóa refresh token) |
| POST | `/api/auth/me/avatar` | Yes (JWT) | `multipart/form-data file` | `{avatarUrl}` | Upload avatar |
| POST | `/api/auth/firebase/login` | No | `{idToken}` | `{accessToken, refreshToken, user}` | Đăng nhập Firebase |
| POST | `/api/auth/forgot-password` | No | `{email}` | `{}` | Gửi OTP qua email |
| POST | `/api/auth/reset-password` | No | `{email, otp, newPassword}` | `{}` | Đặt lại mật khẩu |

### Conversations

| Method | Endpoint | Auth? | Request Body | Response | Mô tả |
|--------|----------|-------|-------------|----------|-------|
| GET | `/api/conversations` | Yes | — | `[ConversationResponse]` | Danh sách conversation |
| POST | `/api/conversations` | Yes | `{type, targetUserId?, name?, memberIds?}` | `ConversationResponse` | Tạo conversation |
| GET | `/api/conversations/{id}` | Yes | — | `ConversationResponse` | Chi tiết conversation |
| POST | `/api/conversations/{id}/members` | Yes (ADMIN) | `{userId}` | `ConversationResponse` | Thêm thành viên |
| DELETE | `/api/conversations/{id}/members/{targetUserId}` | Yes | — | `ConversationResponse` | Xóa/rời nhóm |

### Messages

| Method | Endpoint | Auth? | Request Body | Response | Mô tả |
|--------|----------|-------|-------------|----------|-------|
| GET | `/api/conversations/{id}/messages` | Yes | `?page=0&size=50` | `[MessageResponse]` | Lịch sử tin nhắn |
| POST | `/api/conversations/{id}/messages` | Yes | `{content, type, fileUrl?, fileName?, fileSize?}` | `MessageResponse` | Gửi tin nhắn (REST) |
| DELETE | `/api/conversations/{id}/messages/{messageId}` | Yes (Owner) | — | `MessageResponse` | Soft delete tin nhắn |

### Presence

| Method | Endpoint | Auth? | Request Body | Response | Mô tả |
|--------|----------|-------|-------------|----------|-------|
| GET | `/api/presence/status/{userId}` | Yes | — | `{userId, status, lastSeen?}` | Trạng thái online/offline |

### WebSocket STOMP Endpoints

| Destination | Direction | Payload | Mô tả |
|-------------|-----------|---------|-------|
| `/app/chat` | Client → Server | `SendMessageRequest` | Gửi tin nhắn |
| `/app/seen` | Client → Server | `{messageId, conversationId}` | Đánh dấu đã xem |
| `/user/{userId}/queue/messages` | Server → Client | `MessageResponse` | Nhận tin nhắn mới |
| `/user/{userId}/queue/presence` | Server → Client | `PresenceStatusDto` | Cập nhật presence bạn bè |

---

## 5. Cấu Trúc Database

### MongoDB Collections

```
users
├── _id: ObjectId
├── email: String (unique index)
├── passwordHash: String
├── displayName: String
├── avatarUrl: String
├── bio: String
├── provider: String (LOCAL | GOOGLE | FACEBOOK)
├── providerId: String
├── role: String (USER | ADMIN)
├── status: String (ACTIVE | DEACTIVATED | TERMINATED)
├── lastSeen: ISODate
├── createdAt: ISODate
└── updatedAt: ISODate
Index: {provider: 1, providerId: 1}

refresh_tokens
├── _id: ObjectId
├── token: String (unique index)
├── userId: String
├── expiresAt: ISODate
└── createdAt: ISODate

conversations
├── _id: ObjectId
├── type: String (PRIVATE | GROUP)
├── name: String
├── avatarUrl: String
├── members: [{userId, role, joinedAt}]
├── lastMessage: {content, senderId, sentAt, type}
├── createdBy: String
├── createdAt: ISODate
└── updatedAt: ISODate (index)

messages
├── _id: ObjectId
├── conversationId: String
├── senderId: String (index)
├── type: String (TEXT | IMAGE | FILE | CALL_LOG)
├── content: String
├── fileUrl: String
├── fileName: String
├── fileSize: Long
├── seenBy: [{userId, seenAt}]
├── isDeleted: Boolean
└── createdAt: ISODate
Index: {conversationId: 1, createdAt: -1}

friend_requests
├── _id: ObjectId
├── senderId: String
├── receiverId: String
├── status: String (PENDING | ACCEPTED | DECLINED)
├── createdAt: ISODate
└── updatedAt: ISODate
Index: {senderId: 1, receiverId: 1} (unique)

friendships
├── _id: ObjectId
├── userId: String (index)
├── friendId: String
└── createdAt: ISODate
Index: {userId: 1, friendId: 1} (unique)
```

### Redis Keys

```
presence:{userId}     → "online"  (TTL: 30s)
otp:forgot:{email}    → "123456"  (TTL: 10 phút)
```

---

## 6. Data Flow / Sequence Diagram

### Luồng Gửi Tin Nhắn (WebSocket)

```
Client A                Backend                  Redis              Client B
   |                       |                       |                    |
   |-- STOMP CONNECT ----→ |                       |                    |
   |   (JWT header)        |-- validate JWT ----→  |                    |
   |                       |← set Principal        |                    |
   |                       |                       |                    |
   |-- /app/chat --------→ |                       |                    |
   |   {conversationId,    |-- validate member     |                    |
   |    content, type}     |-- save MongoDB        |                    |
   |                       |-- PUBLISH chat:{id} → |                    |
   |                       |                       |-- onMessage() ---→ |
   |                       |                       |   /queue/messages  |
   |                       |                       |                    |
```

### Luồng Presence

```
Client                  Backend                  Redis           Friends
   |                       |                       |                |
   |-- WS Connect -------→ |                       |                |
   |                       |-- SET presence:{id}   |                |
   |                       |   TTL=30s ----------→ |                |
   |                       |-- PUBLISH presence → |                |
   |                       |                       |-- onMessage()→ |
   |                       |                       |  /queue/presence|
   |                       |                       |                |
   |-- WS Disconnect ----→ |                       |                |
   |                       |-- DEL presence:{id} → |                |
   |                       |-- updateLastSeen()    |                |
   |                       |   (async MongoDB)     |                |
```

### Luồng Forgot Password

```
Client                  Backend                  Redis           Email
   |                       |                       |                |
   |-- POST /forgot-pwd → |                       |                |
   |   {email}             |-- findByEmail()       |                |
   |                       |-- generateOTP()       |                |
   |                       |-- SET otp:{email} → |                |
   |                       |   TTL=10min           |                |
   |                       |-- sendEmail() -----→ |                |
   |← 200 OK               |                       |                |
   |                       |                       |                |
   |-- POST /reset-pwd --→ |                       |                |
   |   {email, otp, pwd}   |-- GET otp:{email} --→ |                |
   |                       |← "123456"             |                |
   |                       |-- verify OTP          |                |
   |                       |-- update passwordHash |                |
   |                       |-- DEL otp:{email} --→ |                |
   |← 200 OK               |                       |                |
```

---

## 7. Hướng Dẫn Cài Đặt / Chạy Lại

```bash
# 1. Clone và cấu hình môi trường
cp AuraChat_Backend/.env.example AuraChat_Backend/.env
# Chỉnh sửa .env với các giá trị thật

# 2. Đặt Firebase service account key
# Tải serviceAccountKey.json từ Firebase Console
# → Project Settings → Service Accounts → Generate New Private Key
cp serviceAccountKey.json AuraChat_Backend/src/main/resources/serviceAccountKey.json

# 3. Chạy với Docker Compose (bao gồm MongoDB + Redis)
cd AuraChat_Backend
docker-compose up -d

# 4. Build và chạy backend
./mvnw spring-boot:run

# 5. Chạy tests
./mvnw test

# 6. Chạy chỉ unit tests (không cần Docker)
./mvnw test -Dtest="MessageServiceTest,PresenceServiceTest,ConversationServiceTest"

# 7. Chạy property-based tests
./mvnw test -Dtest="MessagePropertyTest,PresencePropertyTest"

# 8. Chạy integration tests (cần Docker cho Testcontainers)
./mvnw test -Dtest="MessageIntegrationTest,PresenceIntegrationTest"
```

---

## 8. Các Vấn Đề Đã Gặp & Cách Khắc Phục

### 8.1 Circular Dependency trong RedisConfig

**Vấn đề:** `RedisConfig` tạo `RedisMessageListenerContainer`, nhưng `MessageSubscriber` và `PresenceSubscriber` cần inject container để đăng ký listener → circular dependency.

**Giải pháp:** Không đăng ký listener trong `RedisConfig`. Thay vào đó, mỗi subscriber tự đăng ký trong `@PostConstruct`:

```java
@PostConstruct
public void registerListener() {
    listenerContainer.addMessageListener(this, new PatternTopic("chat:*"));
}
```

---

### 8.2 WebSocket Authentication không dùng HTTP Filter

**Vấn đề:** `JwtAuthFilter` (extends `OncePerRequestFilter`) không chạy cho WebSocket STOMP connections.

**Giải pháp:** Tạo `JwtChannelInterceptor` implements `ChannelInterceptor`, xác thực JWT trong STOMP `CONNECT` frame và set `Principal` vào session.

---

### 8.3 ObjectMapper không serialize `Instant` đúng

**Vấn đề:** Jackson mặc định không biết serialize `java.time.Instant` → lỗi khi publish/subscribe Redis.

**Giải pháp:** Tạo `ObjectMapper` bean riêng cho Redis với `JavaTimeModule`:

```java
@Bean
public ObjectMapper redisObjectMapper() {
    ObjectMapper mapper = new ObjectMapper();
    mapper.registerModule(new JavaTimeModule());
    return mapper;
}
```

---

### 8.4 CORS với WebSocket SockJS

**Vấn đề:** SockJS cần `setAllowedOriginPatterns("*")` thay vì `setAllowedOrigins("*")` trong Spring Boot 3.x.

**Giải pháp:**
```java
registry.addEndpoint("/ws")
    .setAllowedOriginPatterns("*")  // Không dùng setAllowedOrigins("*")
    .withSockJS();
```

---

### 8.5 Testcontainers Redis dependency

**Vấn đề:** `org.testcontainers:redis` không tồn tại, cần dùng `com.redis:testcontainers-redis`.

**Giải pháp:**
```xml
<dependency>
    <groupId>com.redis</groupId>
    <artifactId>testcontainers-redis</artifactId>
    <version>2.2.2</version>
    <scope>test</scope>
</dependency>
```

---

## 9. Các Bước Tiếp Theo (Next Steps)

- **Friend Module:** Triển khai API gửi/chấp nhận/từ chối lời mời kết bạn, danh sách bạn bè
- **Call Module:** Hoàn thiện `CallController` — signaling WebRTC qua WebSocket
- **Notification Module:** Push notification khi có tin nhắn mới (FCM)
- **File Upload:** Tích hợp ImageKit cho upload ảnh/file trong tin nhắn
- **Message Search:** Full-text search tin nhắn (MongoDB Atlas Search hoặc Elasticsearch)
- **Rate Limiting:** Giới hạn số lần gửi OTP, đăng nhập sai để chống brute force
- **Pagination Cursor-based:** Thay `page/size` bằng cursor (`before`/`after` messageId) cho lịch sử tin nhắn
- **CORS Production:** Thay `allowedOrigins("*")` bằng danh sách domain cụ thể
- **Monitoring:** Tích hợp Actuator + Prometheus + Grafana
- **Frontend Integration:** Kết nối `AuraChat_Frontend` với các API đã triển khai
