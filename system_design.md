# Design Document: Documentation and Roadmap

## Overview

Tài liệu này cung cấp báo cáo toàn diện về trạng thái hiện tại của hệ thống AuraChat Backend và lộ trình phát triển tương lai. Mục tiêu chính là: (1) Liệt kê đầy đủ các entity và repository đã được triển khai, (2) Xác định các tính năng còn thiếu cần phát triển, (3) Tạo roadmap chi tiết với task breakdown có thể thực thi được.

Hệ thống AuraChat là nền tảng chat real-time được xây dựng trên Spring Boot 3.2.4, Java 21, MongoDB, Redis, và WebSocket. Hiện tại, module Auth đã hoàn thiện, trong khi các module khác (Message, Friend, Call, Presence, Media) chỉ có cấu trúc cơ bản.

## Architecture

### System Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Frontend<br/>React + Vite]
        MOBILE[Mobile App<br/>Future]
    end

    subgraph "API Gateway Layer"
        NGINX[Nginx Reverse Proxy]
    end

    subgraph "Application Layer"
        AUTH[Auth Module<br/>✅ Implemented]
        MSG[Message Module<br/>⚠️ Partial]
        FRIEND[Friend Module<br/>⚠️ Partial]
        CALL[Call Module<br/>⚠️ Partial]
        PRESENCE[Presence Module<br/>⚠️ Partial]
        MEDIA[Media Module<br/>⚠️ Partial]
    end

    subgraph "Infrastructure Layer"
        MONGO[(MongoDB<br/>Primary DB)]
        REDIS[(Redis<br/>Cache + PubSub)]
        IMAGEKIT[ImageKit.io<br/>Media Storage]
    end

    WEB --> NGINX
    MOBILE -.-> NGINX
    NGINX --> AUTH
    NGINX --> MSG
    NGINX --> FRIEND
    NGINX --> CALL
    NGINX --> PRESENCE
    NGINX --> MEDIA

    AUTH --> MONGO
    AUTH --> REDIS
    MSG --> MONGO
    MSG --> REDIS
    FRIEND --> MONGO
    CALL --> MONGO
    PRESENCE --> REDIS
    MEDIA --> IMAGEKIT
```

### Module Dependency Graph

```mermaid
graph LR
    AUTH[Auth Module]
    MSG[Message Module]
    FRIEND[Friend Module]
    CALL[Call Module]
    PRESENCE[Presence Module]
    MEDIA[Media Module]

    MSG --> AUTH
    MSG --> FRIEND
    MSG --> MEDIA
    FRIEND --> AUTH
    FRIEND --> PRESENCE
    CALL --> AUTH
    CALL --> MSG
    CALL --> PRESENCE
    MEDIA --> AUTH
    PRESENCE --> AUTH
```

## Components and Interfaces

### 1. Auth Module (✅ Fully Implemented)

**Purpose**: Quản lý xác thực, phân quyền, và hồ sơ người dùng

**Entities**:
- `User`: Thông tin người dùng (email, password, OAuth2, role, status)
- `RefreshToken`: JWT refresh token với TTL 7 ngày
- `BannedIp`: Danh sách IP bị chặn

**Repositories**:
- `UserRepository`: CRUD user, tìm theo email/provider
- `RefreshTokenRepository`: Quản lý refresh token
- `BannedIpRepository`: Kiểm tra IP ban

**Services**:
- `AuthService`: Register, login, refresh token, profile update
- `ForgotPasswordService`: Gửi OTP qua email, reset password

**Endpoints**:
```java
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/refresh
GET    /api/auth/me
PATCH  /api/auth/me
POST   /api/auth/logout
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
GET    /oauth2/authorization/google
GET    /oauth2/authorization/facebook
```


### 2. Message Module (⚠️ Partially Implemented)

**Purpose**: Nhắn tin real-time cá nhân và nhóm

**Entities**:
- `Conversation`: Cuộc hội thoại (PRIVATE/GROUP) với members và lastMessage
- `Message`: Tin nhắn (TEXT/IMAGE/FILE/CALL_LOG) với seenBy tracking

**Repositories**:
- `ConversationRepository`: Tìm conversation theo userId, tìm private chat
- `MessageRepository`: Phân trang tin nhắn theo conversationId

**Missing Components**:
- ❌ Service layer (ConversationService, MessageService)
- ❌ WebSocket handlers (STOMP message broker)
- ❌ DTOs (SendMessageRequest, MessageResponse, ConversationResponse)
- ❌ Real-time message delivery logic
- ❌ Seen status update logic

**Planned Endpoints**:
```java
GET    /api/conversations                    // List user's conversations
GET    /api/conversations/{id}               // Get conversation details
POST   /api/conversations                    // Create new conversation
POST   /api/conversations/{id}/members       // Add member to group
DELETE /api/conversations/{id}/members/{uid} // Remove member
GET    /api/conversations/{id}/messages      // Get message history
WebSocket /app/chat                          // Send message
WebSocket /app/seen                          // Mark as seen
```

### 3. Friend Module (⚠️ Partially Implemented)

**Purpose**: Tìm kiếm, kết bạn, quản lý danh sách bạn bè

**Entities**:
- `FriendRequest`: Lời mời kết bạn (PENDING/ACCEPTED/DECLINED)
- `Friendship`: Quan hệ bạn bè (bidirectional: A→B và B→A)

**Repositories**:
- `FriendRequestRepository`: Tìm request theo sender/receiver, check status
- `FriendshipRepository`: Tìm bạn bè theo userId

**Missing Components**:
- ❌ Service layer (FriendService)
- ❌ DTOs (SendFriendRequestDto, FriendDto, FriendRequestDto)
- ❌ User search logic
- ❌ Notification integration

**Planned Endpoints**:
```java
GET    /api/friends/search?q={query}         // Search users
POST   /api/friends/request                  // Send friend request
GET    /api/friends/requests/pending         // Get pending requests
PUT    /api/friends/requests/{id}/accept     // Accept request
PUT    /api/friends/requests/{id}/decline    // Decline request
GET    /api/friends                          // List friends
DELETE /api/friends/{friendId}               // Unfriend
```

### 4. Call Module (⚠️ Partially Implemented)

**Purpose**: Cuộc gọi video/audio 1-1 qua WebRTC

**Entities**:
- `CallLog`: Lịch sử cuộc gọi (VIDEO/AUDIO, MISSED/DECLINED/COMPLETED)

**Repositories**:
- `CallLogRepository`: Lấy lịch sử cuộc gọi theo userId

**Missing Components**:
- ❌ Service layer (CallService)
- ❌ WebRTC signaling handlers (offer, answer, ICE candidates)
- ❌ DTOs (CallOfferDto, CallAnswerDto, IceCandidateDto)
- ❌ Call state management (Redis)
- ❌ Notification for incoming calls

**Planned Endpoints**:
```java
GET       /api/calls/history                 // Get call history
WebSocket /app/call/offer                    // Initiate call
WebSocket /app/call/answer                   // Answer call
WebSocket /app/call/ice-candidate            // Exchange ICE candidates
WebSocket /app/call/end                      // End call
```

### 5. Presence Module (⚠️ Partially Implemented)

**Purpose**: Theo dõi trạng thái online/offline real-time

**Missing Components**:
- ❌ Service layer (PresenceService)
- ❌ Redis integration (presence:{userId} keys with TTL)
- ❌ WebSocket event listeners (connect/disconnect)
- ❌ Heartbeat mechanism (client sends ping every 20s)
- ❌ DTOs (PresenceStatusDto)

**Planned Endpoints**:
```java
GET       /api/presence/status/{userId}      // Get user status
WebSocket /app/presence/heartbeat            // Client heartbeat
WebSocket /topic/presence/{userId}           // Subscribe to status changes
```

### 6. Media Module (⚠️ Partially Implemented)

**Purpose**: Upload và quản lý file/ảnh qua ImageKit.io

**Missing Components**:
- ❌ Service layer (MediaService)
- ❌ ImageKit SDK integration
- ❌ DTOs (UploadImageRequest, UploadFileRequest, MediaResponse)
- ❌ File validation (size, type)
- ❌ Thumbnail generation for images

**Planned Endpoints**:
```java
POST /api/media/upload/image                 // Upload image
POST /api/media/upload/file                  // Upload file
GET  /api/media/{fileId}                     // Get file metadata
```

## Data Models

### Entity Summary Report

| Module | Entity | Collection | Status | Fields Count |
|--------|--------|-----------|--------|--------------|
| Auth | User | users | ✅ Complete | 13 |
| Auth | RefreshToken | refresh_tokens | ✅ Complete | 5 |
| Auth | BannedIp | banned_ips | ✅ Complete | 5 |
| Friend | FriendRequest | friend_requests | ✅ Complete | 6 |
| Friend | Friendship | friendships | ✅ Complete | 4 |
| Message | Conversation | conversations | ✅ Complete | 9 + embedded |
| Message | Message | messages | ✅ Complete | 11 + embedded |
| Call | CallLog | call_logs | ✅ Complete | 10 |

**Total**: 8 entities, 8 MongoDB collections

### Repository Summary Report

| Module | Repository | Entity | Custom Queries | Status |
|--------|-----------|--------|----------------|--------|
| Auth | UserRepository | User | 3 | ✅ Complete |
| Auth | RefreshTokenRepository | RefreshToken | 2 | ✅ Complete |
| Auth | BannedIpRepository | BannedIp | 2 | ✅ Complete |
| Friend | FriendRequestRepository | FriendRequest | 3 | ✅ Complete |
| Friend | FriendshipRepository | Friendship | 4 | ✅ Complete |
| Message | ConversationRepository | Conversation | 2 | ✅ Complete |
| Message | MessageRepository | Message | 1 | ✅ Complete |
| Call | CallLogRepository | CallLog | 1 | ✅ Complete |

**Total**: 8 repositories, 18 custom query methods

### Detailed Entity Specifications

#### 1. User Entity

```java
@Document(collection = "users")
@CompoundIndex(name = "provider_providerId_idx", def = "{'provider': 1, 'providerId': 1}")
public class User {
    @Id private String id;
    @Indexed(unique = true) private String email;
    private String passwordHash;
    private String displayName;
    private String avatarUrl;
    private String bio;
    private String provider;        // LOCAL | GOOGLE | FACEBOOK
    private String providerId;
    private String role;            // USER | ADMIN
    private String status;          // ACTIVE | DEACTIVATED | TERMINATED
    private Instant lastSeen;
    private Instant createdAt;
    private Instant updatedAt;
}
```

#### 2. RefreshToken Entity

```java
@Document(collection = "refresh_tokens")
public class RefreshToken {
    @Id private String id;
    @Indexed(unique = true) private String token;
    private String userId;
    private Instant expiresAt;
    private Instant createdAt;
    
    public boolean isExpired() {
        return Instant.now().isAfter(expiresAt);
    }
}
```

#### 3. BannedIp Entity

```java
@Document(collection = "banned_ips")
public class BannedIp {
    @Id private String id;
    @Indexed(unique = true) private String ipAddress;
    private String reason;
    private String bannedBy;
    private Instant createdAt;
}
```

#### 4. FriendRequest Entity

```java
@Document(collection = "friend_requests")
@CompoundIndex(name = "sender_receiver_idx", def = "{'senderId': 1, 'receiverId': 1}", unique = true)
public class FriendRequest {
    @Id private String id;
    private String senderId;
    private String receiverId;
    private String status;          // PENDING | ACCEPTED | DECLINED
    private Instant createdAt;
    private Instant updatedAt;
}
```

#### 5. Friendship Entity

```java
@Document(collection = "friendships")
@CompoundIndex(name = "user_friend_idx", def = "{'userId': 1, 'friendId': 1}", unique = true)
public class Friendship {
    @Id private String id;
    @Indexed private String userId;
    private String friendId;
    private Instant createdAt;
}
```

#### 6. Conversation Entity

```java
@Document(collection = "conversations")
public class Conversation {
    @Id private String id;
    private String type;            // PRIVATE | GROUP
    private String name;
    private String avatarUrl;
    private List<Member> members;
    private LastMessage lastMessage;
    private String createdBy;
    private Instant createdAt;
    @Indexed private Instant updatedAt;
    
    public static class Member {
        private String userId;
        private String role;        // MEMBER | ADMIN
        private Instant joinedAt;
    }
    
    public static class LastMessage {
        private String content;
        private String senderId;
        private Instant sentAt;
        private String type;        // TEXT | IMAGE | FILE | CALL
    }
}
```

#### 7. Message Entity

```java
@Document(collection = "messages")
@CompoundIndex(name = "conv_time_idx", def = "{'conversationId': 1, 'createdAt': -1}")
public class Message {
    @Id private String id;
    private String conversationId;
    @Indexed private String senderId;
    private String type;            // TEXT | IMAGE | FILE | CALL_LOG
    private String content;
    private String fileUrl;
    private String fileName;
    private Long fileSize;
    private List<SeenEntry> seenBy;
    private boolean isDeleted;
    private Instant createdAt;
    
    public static class SeenEntry {
        private String userId;
        private Instant seenAt;
    }
}
```

#### 8. CallLog Entity

```java
@Document(collection = "call_logs")
public class CallLog {
    @Id private String id;
    private String conversationId;
    @Indexed private String callerId;
    @Indexed private String receiverId;
    private String type;            // VIDEO | AUDIO
    private String status;          // MISSED | DECLINED | COMPLETED
    private Instant startedAt;
    private Instant endedAt;
    private Long durationSeconds;
    private Instant createdAt;
}
```

## Key Functions with Formal Specifications

### Function 1: Message Delivery Algorithm

```java
public MessageResponse sendMessage(String userId, SendMessageRequest request)
```

**Preconditions:**
- `userId` is authenticated and valid
- `request.conversationId` exists in database
- User is a member of the conversation
- `request.content` is non-empty for TEXT type
- `request.fileUrl` is valid URL for IMAGE/FILE type

**Postconditions:**
- Message is persisted to MongoDB
- Message is published to Redis pub/sub channel
- Conversation's `lastMessage` and `updatedAt` are updated
- All online members receive message via WebSocket
- Returns `MessageResponse` with message ID and timestamp

**Loop Invariants:** N/A (no loops in main logic)

### Function 2: Friend Request Processing

```java
public FriendRequestResponse sendFriendRequest(String senderId, String receiverId)
```

**Preconditions:**
- `senderId` and `receiverId` are valid user IDs
- `senderId` ≠ `receiverId`
- No existing friendship between sender and receiver
- No pending friend request from sender to receiver
- Receiver's account status is ACTIVE

**Postconditions:**
- FriendRequest document created with status PENDING
- Notification sent to receiver via WebSocket
- Returns `FriendRequestResponse` with request ID
- If request is accepted later, two Friendship documents are created (bidirectional)

**Loop Invariants:** N/A

### Function 3: Presence Heartbeat Update

```java
public void updatePresence(String userId)
```

**Preconditions:**
- `userId` is authenticated
- User has active WebSocket connection

**Postconditions:**
- Redis key `presence:{userId}` is set to "online" with TTL 30 seconds
- User's `lastSeen` in MongoDB is updated
- Presence change event published to Redis pub/sub
- All friends subscribed to user's presence receive update

**Loop Invariants:** N/A

### Function 4: Conversation Creation

```java
public ConversationResponse createConversation(String userId, CreateConversationRequest request)
```

**Preconditions:**
- `userId` is authenticated
- For PRIVATE type: exactly 2 members (userId + one other)
- For GROUP type: at least 2 members (including userId)
- All member IDs are valid users
- For PRIVATE: no existing private conversation between the two users

**Postconditions:**
- Conversation document created with type, members, createdBy
- Creator is assigned ADMIN role for GROUP type
- All members receive notification via WebSocket
- Returns `ConversationResponse` with conversation ID

**Loop Invariants:**
- When validating members: all previously validated members remain valid

## Algorithmic Pseudocode

### Main Message Delivery Workflow

```java
ALGORITHM sendMessageWorkflow(userId, request)
INPUT: userId (String), request (SendMessageRequest)
OUTPUT: MessageResponse

BEGIN
  // Step 1: Validate conversation membership
  conversation ← conversationRepository.findById(request.conversationId)
  ASSERT conversation ≠ null
  ASSERT conversation.members.contains(userId)
  
  // Step 2: Create message entity
  message ← Message.builder()
    .conversationId(request.conversationId)
    .senderId(userId)
    .type(request.type)
    .content(request.content)
    .fileUrl(request.fileUrl)
    .createdAt(Instant.now())
    .build()
  
  // Step 3: Persist to MongoDB
  savedMessage ← messageRepository.save(message)
  
  // Step 4: Update conversation's lastMessage
  conversation.lastMessage ← LastMessage.builder()
    .content(truncate(message.content, 100))
    .senderId(userId)
    .sentAt(message.createdAt)
    .type(message.type)
    .build()
  conversation.updatedAt ← Instant.now()
  conversationRepository.save(conversation)
  
  // Step 5: Publish to Redis pub/sub
  redisTemplate.convertAndSend("chat:" + conversation.id, savedMessage)
  
  // Step 6: Send via WebSocket to online members
  FOR each member IN conversation.members DO
    IF member.userId ≠ userId THEN
      messagingTemplate.convertAndSendToUser(
        member.userId,
        "/queue/messages",
        MessageResponse.from(savedMessage)
      )
    END IF
  END FOR
  
  RETURN MessageResponse.from(savedMessage)
END
```

**Preconditions:**
- userId is authenticated
- request.conversationId exists
- User is member of conversation

**Postconditions:**
- Message persisted to MongoDB
- Conversation updated with lastMessage
- Message delivered to all online members

**Loop Invariants:**
- All members processed so far have received the message
- Sender (userId) is excluded from receiving their own message

### Friend Request Acceptance Workflow

```java
ALGORITHM acceptFriendRequestWorkflow(userId, requestId)
INPUT: userId (String), requestId (String)
OUTPUT: FriendshipResponse

BEGIN
  // Step 1: Validate friend request
  request ← friendRequestRepository.findById(requestId)
  ASSERT request ≠ null
  ASSERT request.receiverId = userId
  ASSERT request.status = "PENDING"
  
  // Step 2: Update request status
  request.status ← "ACCEPTED"
  request.updatedAt ← Instant.now()
  friendRequestRepository.save(request)
  
  // Step 3: Create bidirectional friendship
  friendship1 ← Friendship.builder()
    .userId(request.senderId)
    .friendId(request.receiverId)
    .createdAt(Instant.now())
    .build()
  
  friendship2 ← Friendship.builder()
    .userId(request.receiverId)
    .friendId(request.senderId)
    .createdAt(Instant.now())
    .build()
  
  friendshipRepository.save(friendship1)
  friendshipRepository.save(friendship2)
  
  // Step 4: Notify sender
  messagingTemplate.convertAndSendToUser(
    request.senderId,
    "/queue/friend-accepted",
    FriendshipResponse.from(friendship1)
  )
  
  RETURN FriendshipResponse.from(friendship2)
END
```

**Preconditions:**
- userId is the receiver of the friend request
- requestId exists and status is PENDING

**Postconditions:**
- Friend request status updated to ACCEPTED
- Two Friendship documents created (bidirectional)
- Sender receives notification

**Loop Invariants:** N/A

### Presence Heartbeat Management

```java
ALGORITHM handlePresenceHeartbeat(userId)
INPUT: userId (String)
OUTPUT: void

BEGIN
  // Step 1: Update Redis presence key with TTL
  redisTemplate.opsForValue().set(
    "presence:" + userId,
    "online",
    Duration.ofSeconds(30)
  )
  
  // Step 2: Update lastSeen in MongoDB (async)
  CompletableFuture.runAsync(() -> {
    user ← userRepository.findById(userId)
    IF user ≠ null THEN
      user.lastSeen ← Instant.now()
      userRepository.save(user)
    END IF
  })
  
  // Step 3: Publish presence change to friends
  friends ← friendshipRepository.findByUserId(userId)
  FOR each friendship IN friends DO
    messagingTemplate.convertAndSendToUser(
      friendship.friendId,
      "/queue/presence",
      PresenceStatusDto.builder()
        .userId(userId)
        .status("online")
        .timestamp(Instant.now())
        .build()
    )
  END FOR
END
```

**Preconditions:**
- userId is authenticated
- User has active WebSocket connection

**Postconditions:**
- Redis key updated with 30s TTL
- User's lastSeen updated in MongoDB
- All friends notified of online status

**Loop Invariants:**
- All friends processed so far have received presence update

## Example Usage

### Example 1: Sending a Text Message

```java
// Client sends message via WebSocket
SendMessageRequest request = SendMessageRequest.builder()
    .conversationId("conv123")
    .type("TEXT")
    .content("Hello, how are you?")
    .build();

// Server processes
MessageResponse response = messageService.sendMessage(userId, request);

// Response
{
  "id": "msg456",
  "conversationId": "conv123",
  "senderId": "user789",
  "type": "TEXT",
  "content": "Hello, how are you?",
  "createdAt": "2024-01-15T10:30:00Z",
  "seenBy": []
}
```

### Example 2: Accepting Friend Request

```java
// Client calls REST API
PUT /api/friends/requests/req123/accept

// Server processes
FriendshipResponse response = friendService.acceptFriendRequest(userId, "req123");

// Response
{
  "userId": "user789",
  "friendId": "user456",
  "friendDisplayName": "Alice",
  "friendAvatarUrl": "https://...",
  "createdAt": "2024-01-15T10:35:00Z"
}
```

### Example 3: Presence Heartbeat

```java
// Client sends heartbeat every 20 seconds via WebSocket
SEND /app/presence/heartbeat
{
  "userId": "user789"
}

// Server updates Redis and notifies friends
// Friends receive via WebSocket subscription
SUBSCRIBE /user/queue/presence
{
  "userId": "user789",
  "status": "online",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Example 4: Creating Group Conversation

```java
// Client calls REST API
POST /api/conversations
{
  "type": "GROUP",
  "name": "Project Team",
  "memberIds": ["user456", "user789", "user101"]
}

// Server processes
ConversationResponse response = conversationService.createConversation(userId, request);

// Response
{
  "id": "conv789",
  "type": "GROUP",
  "name": "Project Team",
  "avatarUrl": null,
  "members": [
    {"userId": "user123", "role": "ADMIN", "joinedAt": "2024-01-15T10:40:00Z"},
    {"userId": "user456", "role": "MEMBER", "joinedAt": "2024-01-15T10:40:00Z"},
    {"userId": "user789", "role": "MEMBER", "joinedAt": "2024-01-15T10:40:00Z"},
    {"userId": "user101", "role": "MEMBER", "joinedAt": "2024-01-15T10:40:00Z"}
  ],
  "createdAt": "2024-01-15T10:40:00Z"
}
```

## Correctness Properties

### Universal Quantification Statements

1. **Message Delivery Consistency**
   - ∀ message m, ∀ conversation c: if m.conversationId = c.id, then c.lastMessage reflects m after m is saved
   - ∀ message m: m.seenBy contains only userIds that are members of m.conversation

2. **Friendship Bidirectionality**
   - ∀ friendship f1 where f1.userId = A and f1.friendId = B, ∃ friendship f2 where f2.userId = B and f2.friendId = A
   - ∀ friend request r: if r.status = "ACCEPTED", then ∃ exactly 2 Friendship documents (bidirectional)

3. **Presence Consistency**
   - ∀ user u: if Redis key "presence:{u.id}" exists, then u is considered online
   - ∀ user u: if Redis key "presence:{u.id}" expires, then u.lastSeen is updated to last heartbeat time

4. **Conversation Membership**
   - ∀ message m, ∀ user u: if u sends m, then u must be a member of m.conversation
   - ∀ conversation c of type PRIVATE: |c.members| = 2
   - ∀ conversation c of type GROUP: |c.members| ≥ 2

5. **Authentication Invariants**
   - ∀ refresh token t: if t.expiresAt < now(), then t cannot be used to generate new access token
   - ∀ user u: if u.status = "TERMINATED", then u cannot authenticate
   - ∀ IP address ip: if ip ∈ banned_ips, then authentication from ip is rejected

6. **Call Log Integrity**
   - ∀ call log c: if c.status = "COMPLETED", then c.startedAt ≠ null and c.endedAt ≠ null
   - ∀ call log c: if c.status = "COMPLETED", then c.durationSeconds = (c.endedAt - c.startedAt)

## Error Handling

### Error Scenario 1: Message to Non-Existent Conversation

**Condition**: User attempts to send message to conversationId that doesn't exist

**Response**: 
- HTTP 404 Not Found
- Error message: "Conversation not found"
- No message is persisted

**Recovery**: Client should refresh conversation list

### Error Scenario 2: Friend Request to Already-Friend User

**Condition**: User sends friend request to someone who is already their friend

**Response**:
- HTTP 409 Conflict
- Error message: "Already friends with this user"
- No friend request is created

**Recovery**: Client should refresh friend list

### Error Scenario 3: WebSocket Connection Lost During Message Send

**Condition**: Network interruption while sending message

**Response**:
- Message is persisted to MongoDB (if request reached server)
- Client receives error on WebSocket reconnection
- Client should query message history to check if message was delivered

**Recovery**: 
- Client implements exponential backoff reconnection
- Client queries GET /api/conversations/{id}/messages to verify delivery

### Error Scenario 4: Presence Heartbeat Timeout

**Condition**: Client fails to send heartbeat for >30 seconds

**Response**:
- Redis key "presence:{userId}" expires
- User is marked as offline
- Friends receive offline notification

**Recovery**:
- Client reconnects WebSocket
- Client sends heartbeat immediately
- User is marked online again

### Error Scenario 5: File Upload Failure to ImageKit

**Condition**: ImageKit API returns error during file upload

**Response**:
- HTTP 500 Internal Server Error
- Error message: "Failed to upload file"
- No message is created with fileUrl

**Recovery**:
- Client retries upload with exponential backoff
- Client shows error to user after 3 failed attempts

## Testing Strategy

### Unit Testing Approach

**Framework**: JUnit 5 + Mockito

**Coverage Goals**: 80% line coverage, 90% for service layer

**Key Test Cases**:

1. **AuthService Tests**
   - Register with valid email/password
   - Register with duplicate email (should fail)
   - Login with correct credentials
   - Login with incorrect password (should fail)
   - Refresh token with valid token
   - Refresh token with expired token (should fail)

2. **MessageService Tests**
   - Send text message to existing conversation
   - Send message to non-existent conversation (should fail)
   - Send message as non-member (should fail)
   - Update seen status for message
   - Pagination of message history

3. **FriendService Tests**
   - Send friend request to valid user
   - Send friend request to self (should fail)
   - Accept pending friend request
   - Accept already-accepted request (should fail)
   - Decline friend request
   - Unfriend existing friend

4. **PresenceService Tests**
   - Update presence with valid userId
   - Check online status from Redis
   - Handle expired presence key (offline)

### Property-Based Testing Approach

**Property Test Library**: jqwik (Java property-based testing)

**Properties to Test**:

1. **Friendship Bidirectionality Property**
   ```java
   @Property
   void friendshipIsBidirectional(@ForAll String userId1, @ForAll String userId2) {
       // Given: Two users become friends
       friendService.acceptFriendRequest(userId1, createRequest(userId2, userId1));
       
       // Then: Both directions exist
       assertTrue(friendshipRepository.existsByUserIdAndFriendId(userId1, userId2));
       assertTrue(friendshipRepository.existsByUserIdAndFriendId(userId2, userId1));
   }
   ```

2. **Message Ordering Property**
   ```java
   @Property
   void messagesAreOrderedByTimestamp(@ForAll List<String> messageContents) {
       // Given: Multiple messages sent to same conversation
       List<Message> messages = messageContents.stream()
           .map(content -> messageService.sendMessage(userId, conversationId, content))
           .collect(Collectors.toList());
       
       // Then: Messages are retrieved in chronological order
       List<Message> retrieved = messageRepository
           .findByConversationIdOrderByCreatedAtDesc(conversationId);
       
       for (int i = 0; i < retrieved.size() - 1; i++) {
           assertTrue(retrieved.get(i).getCreatedAt()
               .isAfter(retrieved.get(i + 1).getCreatedAt()));
       }
   }
   ```

3. **Presence TTL Property**
   ```java
   @Property
   void presenceExpiresAfter30Seconds(@ForAll String userId) {
       // Given: User sends heartbeat
       presenceService.updatePresence(userId);
       
       // Then: Presence exists immediately
       assertTrue(presenceService.isOnline(userId));
       
       // And: Presence expires after 30 seconds
       Thread.sleep(31000);
       assertFalse(presenceService.isOnline(userId));
   }
   ```

### Integration Testing Approach

**Framework**: Spring Boot Test + Testcontainers (MongoDB + Redis)

**Test Scenarios**:

1. **End-to-End Message Flow**
   - User A sends message to User B
   - Verify message persisted to MongoDB
   - Verify message published to Redis
   - Verify User B receives message via WebSocket
   - Verify conversation's lastMessage updated

2. **Friend Request Workflow**
   - User A sends friend request to User B
   - Verify request persisted with PENDING status
   - User B accepts request
   - Verify two Friendship documents created
   - Verify both users can see each other in friend list

3. **WebSocket Connection Lifecycle**
   - User connects to WebSocket
   - Verify presence updated to online
   - User disconnects
   - Verify presence expires after 30 seconds
   - Verify lastSeen updated in MongoDB

## Performance Considerations

### Database Indexing Strategy

**MongoDB Indexes**:
- `users.email` (unique): Fast user lookup during authentication
- `users.{provider, providerId}` (compound): OAuth2 user lookup
- `refresh_tokens.token` (unique): Fast token validation
- `friend_requests.{senderId, receiverId}` (compound unique): Prevent duplicate requests
- `friendships.userId` (single): Fast friend list retrieval
- `conversations.updatedAt` (single, desc): Sort conversations by recent activity
- `messages.{conversationId, createdAt}` (compound, desc): Efficient message pagination
- `call_logs.callerId`, `call_logs.receiverId`: Fast call history lookup

**Redis Key Design**:
- `presence:{userId}` with TTL 30s: Minimize memory usage
- `otp:forgot:{email}` with TTL 10min: Auto-cleanup expired OTPs
- `ban:ip:{ipAddress}`: Cache banned IPs to avoid MongoDB queries

### Caching Strategy

1. **User Profile Cache**: Cache frequently accessed user profiles in Redis (TTL 5 minutes)
2. **Friend List Cache**: Cache friend lists in Redis, invalidate on friendship changes
3. **Conversation List Cache**: Cache user's conversation list (TTL 1 minute)

### Scalability Considerations

1. **Horizontal Scaling**: Stateless application servers behind load balancer
2. **WebSocket Sticky Sessions**: Use Redis pub/sub for cross-server message delivery
3. **Database Sharding**: Shard MongoDB by userId for conversations and messages
4. **CDN for Media**: ImageKit.io provides global CDN for images/files

### Performance Targets

- Message delivery latency: <100ms (p95)
- Friend list retrieval: <50ms (p95)
- Conversation list retrieval: <100ms (p95)
- WebSocket connection establishment: <200ms (p95)
- Presence update propagation: <500ms (p95)

## Security Considerations

### Authentication & Authorization

1. **JWT Token Security**
   - Access token: 15-minute expiry
   - Refresh token: 7-day expiry, stored in MongoDB
   - Token rotation on refresh
   - Secure HTTP-only cookies for web clients

2. **Password Security**
   - BCrypt hashing with cost factor 12
   - Minimum 8 characters, must include uppercase, lowercase, number
   - Rate limiting on login attempts (5 attempts per 15 minutes)

3. **OAuth2 Security**
   - State parameter validation to prevent CSRF
   - Redirect URI whitelist
   - Token exchange over HTTPS only

### Input Validation

1. **Message Content**: Max 5000 characters, sanitize HTML/scripts
2. **File Upload**: Max 10MB, whitelist file types (images: jpg/png/gif, files: pdf/docx/xlsx)
3. **User Search**: Prevent SQL/NoSQL injection, limit results to 50

### Rate Limiting

1. **Authentication Endpoints**: 5 requests per 15 minutes per IP
2. **Message Sending**: 100 messages per minute per user
3. **Friend Requests**: 20 requests per hour per user
4. **File Upload**: 10 uploads per hour per user

### WebSocket Security

1. **Authentication**: Require valid JWT token in WebSocket handshake
2. **Authorization**: Verify user is member of conversation before delivering messages
3. **Connection Limits**: Max 5 concurrent connections per user

## Dependencies

### Backend Dependencies (pom.xml)

| Dependency | Version | Purpose |
|------------|---------|---------|
| Spring Boot | 3.2.4 | Core framework |
| Spring Security | 3.2.4 | Authentication & authorization |
| Spring Data MongoDB | 3.2.4 | MongoDB integration |
| Spring Data Redis | 3.2.4 | Redis integration |
| Spring WebSocket | 3.2.4 | WebSocket support |
| Spring OAuth2 Client | 3.2.4 | Google/Facebook login |
| Spring Mail | 3.2.4 | Email OTP |
| JJWT | 0.12.5 | JWT token generation/validation |
| Lombok | Latest | Reduce boilerplate code |
| Validation API | 3.0.2 | Request validation |

### Infrastructure Dependencies

| Service | Version | Purpose |
|---------|---------|---------|
| MongoDB | 7.0 | Primary database |
| Redis | 7.0 | Cache + pub/sub |
| ImageKit.io | Cloud | Media storage & CDN |
| Docker | 24+ | Containerization |
| Docker Compose | 2.20+ | Multi-container orchestration |

### Frontend Dependencies (package.json)

| Dependency | Version | Purpose |
|------------|---------|---------|
| React | 18.2.0 | UI framework |
| Vite | 5.0.0 | Build tool |
| Zustand | 4.4.7 | State management |
| Axios | 1.6.2 | HTTP client |
| SockJS Client | 1.6.1 | WebSocket fallback |
| STOMP.js | 2.3.3 | WebSocket protocol |
| React Router | 6.20.1 | Routing |
| TailwindCSS | 3.3.6 | Styling |

## Development Roadmap

### Phase 1: Core Messaging (Priority: HIGH)

**Goal**: Implement real-time messaging functionality

**Duration**: 2-3 weeks

**Tasks**:
1. Implement MessageService with send/receive logic
2. Implement ConversationService with CRUD operations
3. Create WebSocket STOMP configuration
4. Implement message delivery via WebSocket
5. Implement seen status tracking
6. Create REST endpoints for message history
7. Implement Redis pub/sub for cross-server messaging
8. Write unit tests for MessageService
9. Write integration tests for WebSocket flow

**Deliverables**:
- Users can send/receive text messages in real-time
- Users can create private and group conversations
- Users can see message history with pagination
- Users can see "seen" status for messages

### Phase 2: Friend Management (Priority: HIGH)

**Goal**: Implement friend request and friend list functionality

**Duration**: 1-2 weeks

**Tasks**:
1. Implement FriendService with request/accept/decline logic
2. Implement user search functionality
3. Create REST endpoints for friend operations
4. Implement WebSocket notifications for friend requests
5. Implement friend list retrieval with online status
6. Write unit tests for FriendService
7. Write integration tests for friend workflow

**Deliverables**:
- Users can search for other users
- Users can send/accept/decline friend requests
- Users can view their friend list
- Users receive real-time notifications for friend requests

### Phase 3: Presence System (Priority: MEDIUM)

**Goal**: Implement online/offline status tracking

**Duration**: 1 week

**Tasks**:
1. Implement PresenceService with Redis integration
2. Implement WebSocket event listeners for connect/disconnect
3. Implement heartbeat mechanism (client sends every 20s)
4. Implement presence change notifications to friends
5. Create REST endpoint for checking user status
6. Write unit tests for PresenceService
7. Write integration tests for presence lifecycle

**Deliverables**:
- Users can see online/offline status of friends
- Status updates in real-time when friends come online/offline
- Automatic offline detection after 30 seconds of inactivity

### Phase 4: Media Upload (Priority: MEDIUM)

**Goal**: Implement image and file upload functionality

**Duration**: 1 week

**Tasks**:
1. Implement MediaService with ImageKit SDK integration
2. Implement file validation (size, type)
3. Create REST endpoints for upload
4. Implement thumbnail generation for images
5. Integrate media upload with message sending
6. Write unit tests for MediaService
7. Write integration tests for upload flow

**Deliverables**:
- Users can upload images (max 10MB)
- Users can upload files (max 10MB)
- Images are automatically optimized and thumbnailed
- Media URLs are stored in messages

### Phase 5: Video/Audio Calls (Priority: LOW)

**Goal**: Implement WebRTC signaling for 1-1 calls

**Duration**: 2-3 weeks

**Tasks**:
1. Implement CallService with signaling logic
2. Implement WebSocket handlers for offer/answer/ICE
3. Implement call state management in Redis
4. Implement call notifications
5. Implement call log recording
6. Create REST endpoint for call history
7. Write unit tests for CallService
8. Write integration tests for call signaling

**Deliverables**:
- Users can initiate video/audio calls
- Users can accept/decline incoming calls
- Call signaling works via WebSocket
- Call history is recorded

### Phase 6: Admin Dashboard (Priority: LOW)

**Goal**: Implement admin functionality for user management

**Duration**: 2 weeks

**Tasks**:
1. Create AdminService with user management logic
2. Implement user list/search/detail endpoints
3. Implement user deactivate/activate/terminate
4. Implement IP ban functionality
5. Implement statistics dashboard (DAU, message volume)
6. Create admin-only REST endpoints
7. Write unit tests for AdminService

**Deliverables**:
- Admins can view all users
- Admins can deactivate/activate/terminate users
- Admins can ban IPs
- Admins can view system statistics

### Phase 7: Performance Optimization (Priority: MEDIUM)

**Goal**: Optimize system performance and scalability

**Duration**: 1-2 weeks

**Tasks**:
1. Implement user profile caching in Redis
2. Implement friend list caching
3. Implement conversation list caching
4. Add database query optimization
5. Implement connection pooling tuning
6. Add performance monitoring (Micrometer + Prometheus)
7. Load testing with JMeter
8. Optimize WebSocket connection handling

**Deliverables**:
- Message delivery latency <100ms (p95)
- Friend list retrieval <50ms (p95)
- System can handle 10,000 concurrent WebSocket connections
- Monitoring dashboard available

## Task Breakdown

### Phase 1: Core Messaging - Detailed Tasks

#### 1.1 Implement MessageService
- [ ] Create `MessageService` interface and implementation
- [ ] Implement `sendMessage(userId, request)` method
- [ ] Implement `getMessageHistory(conversationId, pageable)` method
- [ ] Implement `markAsSeen(messageId, userId)` method
- [ ] Implement `deleteMessage(messageId, userId)` method
- [ ] Add validation logic for message content
- [ ] Add error handling for non-existent conversations

#### 1.2 Implement ConversationService
- [ ] Create `ConversationService` interface and implementation
- [ ] Implement `createConversation(userId, request)` method
- [ ] Implement `getConversationById(conversationId)` method
- [ ] Implement `getUserConversations(userId)` method
- [ ] Implement `addMemberToGroup(conversationId, userId, newMemberId)` method
- [ ] Implement `removeMemberFromGroup(conversationId, userId, memberId)` method
- [ ] Implement `leaveGroup(conversationId, userId)` method
- [ ] Add validation for private conversation uniqueness

#### 1.3 Create DTOs
- [ ] Create `SendMessageRequest` DTO
- [ ] Create `MessageResponse` DTO
- [ ] Create `CreateConversationRequest` DTO
- [ ] Create `ConversationResponse` DTO
- [ ] Create `AddMemberRequest` DTO
- [ ] Add validation annotations (@NotNull, @Size, etc.)

#### 1.4 Configure WebSocket STOMP
- [ ] Update `WebSocketConfig` with STOMP endpoints
- [ ] Configure message broker (/topic, /queue)
- [ ] Configure application destination prefix (/app)
- [ ] Add JWT authentication interceptor for WebSocket
- [ ] Configure CORS for WebSocket connections

#### 1.5 Implement WebSocket Message Handlers
- [ ] Create `MessageWebSocketController`
- [ ] Implement `@MessageMapping("/chat")` for sending messages
- [ ] Implement `@MessageMapping("/seen")` for seen status
- [ ] Add user authentication validation in handlers
- [ ] Implement error handling for WebSocket messages

#### 1.6 Implement Redis Pub/Sub
- [ ] Configure `RedisMessageListenerContainer`
- [ ] Create `MessagePublisher` service
- [ ] Create `MessageSubscriber` listener
- [ ] Implement cross-server message delivery
- [ ] Add error handling for Redis connection failures

#### 1.7 Create REST Endpoints
- [ ] Update `MessageController` with endpoints
- [ ] Implement `GET /api/conversations`
- [ ] Implement `GET /api/conversations/{id}`
- [ ] Implement `POST /api/conversations`
- [ ] Implement `POST /api/conversations/{id}/members`
- [ ] Implement `DELETE /api/conversations/{id}/members/{userId}`
- [ ] Implement `GET /api/conversations/{id}/messages`
- [ ] Add pagination support for message history
- [ ] Add request/response validation

#### 1.8 Write Unit Tests
- [ ] Test `MessageService.sendMessage()` with valid input
- [ ] Test `MessageService.sendMessage()` with non-existent conversation
- [ ] Test `MessageService.sendMessage()` with non-member user
- [ ] Test `MessageService.markAsSeen()` logic
- [ ] Test `ConversationService.createConversation()` for PRIVATE type
- [ ] Test `ConversationService.createConversation()` for GROUP type
- [ ] Test `ConversationService.addMemberToGroup()` logic
- [ ] Test pagination logic for message history

#### 1.9 Write Integration Tests
- [ ] Test end-to-end message sending via WebSocket
- [ ] Test message persistence to MongoDB
- [ ] Test message delivery to recipient via WebSocket
- [ ] Test conversation creation and member management
- [ ] Test seen status update flow
- [ ] Test Redis pub/sub message propagation
- [ ] Use Testcontainers for MongoDB and Redis

### Phase 2: Friend Management - Detailed Tasks

#### 2.1 Implement FriendService
- [ ] Create `FriendService` interface and implementation
- [ ] Implement `sendFriendRequest(senderId, receiverId)` method
- [ ] Implement `acceptFriendRequest(userId, requestId)` method
- [ ] Implement `declineFriendRequest(userId, requestId)` method
- [ ] Implement `getPendingRequests(userId)` method
- [ ] Implement `getFriendList(userId)` method
- [ ] Implement `unfriend(userId, friendId)` method
- [ ] Add validation to prevent self-friend requests
- [ ] Add validation to prevent duplicate requests

#### 2.2 Implement User Search
- [ ] Implement `searchUsers(query, currentUserId)` method
- [ ] Add text index on `users.displayName` and `users.email`
- [ ] Exclude current user from search results
- [ ] Exclude already-friends from search results
- [ ] Limit search results to 50 users
- [ ] Add pagination support for search results

#### 2.3 Create DTOs
- [ ] Create `SendFriendRequestDto` DTO
- [ ] Create `FriendRequestDto` DTO
- [ ] Create `FriendDto` DTO with online status
- [ ] Create `UserSearchResultDto` DTO
- [ ] Add validation annotations

#### 2.4 Create REST Endpoints
- [ ] Update `FriendController` with endpoints
- [ ] Implement `GET /api/friends/search?q={query}`
- [ ] Implement `POST /api/friends/request`
- [ ] Implement `GET /api/friends/requests/pending`
- [ ] Implement `PUT /api/friends/requests/{id}/accept`
- [ ] Implement `PUT /api/friends/requests/{id}/decline`
- [ ] Implement `GET /api/friends`
- [ ] Implement `DELETE /api/friends/{friendId}`
- [ ] Add request/response validation

#### 2.5 Implement WebSocket Notifications
- [ ] Create `FriendWebSocketController`
- [ ] Implement notification for new friend request
- [ ] Implement notification for accepted request
- [ ] Implement notification for declined request
- [ ] Send notifications to `/user/queue/friend-requests`

#### 2.6 Integrate with Presence
- [ ] Add online status to `FriendDto`
- [ ] Query Redis for friend online status
- [ ] Subscribe to friend presence changes

#### 2.7 Write Unit Tests
- [ ] Test `FriendService.sendFriendRequest()` with valid users
- [ ] Test `FriendService.sendFriendRequest()` to self (should fail)
- [ ] Test `FriendService.sendFriendRequest()` to already-friend (should fail)
- [ ] Test `FriendService.acceptFriendRequest()` creates bidirectional friendship
- [ ] Test `FriendService.declineFriendRequest()` logic
- [ ] Test `FriendService.unfriend()` removes both directions
- [ ] Test user search excludes current user and friends

#### 2.8 Write Integration Tests
- [ ] Test end-to-end friend request workflow
- [ ] Test friend request notification delivery
- [ ] Test friend list retrieval with online status
- [ ] Test unfriend removes both Friendship documents
- [ ] Use Testcontainers for MongoDB and Redis

### Phase 3: Presence System - Detailed Tasks

#### 3.1 Implement PresenceService
- [ ] Create `PresenceService` interface and implementation
- [ ] Implement `updatePresence(userId)` method with Redis TTL
- [ ] Implement `isOnline(userId)` method
- [ ] Implement `getOnlineFriends(userId)` method
- [ ] Implement `updateLastSeen(userId)` async method
- [ ] Add error handling for Redis connection failures

#### 3.2 Configure WebSocket Event Listeners
- [ ] Create `WebSocketEventListener` class
- [ ] Implement `@EventListener(SessionConnectedEvent)` handler
- [ ] Implement `@EventListener(SessionDisconnectEvent)` handler
- [ ] Extract userId from WebSocket session
- [ ] Call `PresenceService.updatePresence()` on connect
- [ ] Handle disconnect and mark user offline

#### 3.3 Implement Heartbeat Mechanism
- [ ] Create `PresenceWebSocketController`
- [ ] Implement `@MessageMapping("/presence/heartbeat")` handler
- [ ] Update Redis key with 30-second TTL on each heartbeat
- [ ] Add rate limiting to prevent heartbeat spam

#### 3.4 Implement Presence Notifications
- [ ] Create `PresencePublisher` service
- [ ] Publish presence changes to Redis pub/sub
- [ ] Create `PresenceSubscriber` listener
- [ ] Send notifications to friends via WebSocket
- [ ] Send to `/user/queue/presence` destination

#### 3.5 Create DTOs
- [ ] Create `PresenceStatusDto` DTO
- [ ] Create `HeartbeatRequest` DTO
- [ ] Add validation annotations

#### 3.6 Create REST Endpoints
- [ ] Update `PresenceController` with endpoints
- [ ] Implement `GET /api/presence/status/{userId}`
- [ ] Add caching for presence status queries

#### 3.7 Write Unit Tests
- [ ] Test `PresenceService.updatePresence()` sets Redis key
- [ ] Test `PresenceService.isOnline()` returns true for active key
- [ ] Test `PresenceService.isOnline()` returns false for expired key
- [ ] Test `PresenceService.getOnlineFriends()` logic
- [ ] Test WebSocket event listeners

#### 3.8 Write Integration Tests
- [ ] Test WebSocket connect updates presence
- [ ] Test WebSocket disconnect expires presence after 30s
- [ ] Test heartbeat extends presence TTL
- [ ] Test presence notifications to friends
- [ ] Use Testcontainers for Redis

### Phase 4: Media Upload - Detailed Tasks

#### 4.1 Implement MediaService
- [ ] Create `MediaService` interface and implementation
- [ ] Add ImageKit SDK dependency to pom.xml
- [ ] Configure ImageKit with credentials from .env
- [ ] Implement `uploadImage(file, userId)` method
- [ ] Implement `uploadFile(file, userId)` method
- [ ] Implement file validation (size, type)
- [ ] Implement thumbnail generation for images
- [ ] Add error handling for ImageKit API failures

#### 4.2 File Validation
- [ ] Validate file size (max 10MB)
- [ ] Validate image types (jpg, png, gif, webp)
- [ ] Validate file types (pdf, docx, xlsx, txt)
- [ ] Reject executable files (.exe, .sh, .bat)
- [ ] Validate file content type (not just extension)

#### 4.3 Create DTOs
- [ ] Create `UploadImageRequest` DTO
- [ ] Create `UploadFileRequest` DTO
- [ ] Create `MediaResponse` DTO with URL and metadata
- [ ] Add validation annotations

#### 4.4 Create REST Endpoints
- [ ] Update `MediaController` with endpoints
- [ ] Implement `POST /api/media/upload/image`
- [ ] Implement `POST /api/media/upload/file`
- [ ] Add multipart/form-data support
- [ ] Add rate limiting (10 uploads per hour per user)

#### 4.5 Integrate with Message Module
- [ ] Update `SendMessageRequest` to support fileUrl
- [ ] Update `MessageService.sendMessage()` to handle IMAGE/FILE types
- [ ] Store file metadata in Message entity
- [ ] Add file preview support in message response

#### 4.6 Write Unit Tests
- [ ] Test `MediaService.uploadImage()` with valid image
- [ ] Test `MediaService.uploadImage()` with oversized file (should fail)
- [ ] Test `MediaService.uploadImage()` with invalid type (should fail)
- [ ] Test `MediaService.uploadFile()` with valid file
- [ ] Test file validation logic

#### 4.7 Write Integration Tests
- [ ] Test end-to-end image upload flow
- [ ] Test end-to-end file upload flow
- [ ] Test sending message with uploaded image
- [ ] Test ImageKit API integration
- [ ] Mock ImageKit API for tests

### Phase 5: Video/Audio Calls - Detailed Tasks

#### 5.1 Implement CallService
- [ ] Create `CallService` interface and implementation
- [ ] Implement `initiateCall(callerId, receiverId, type)` method
- [ ] Implement `acceptCall(callId, userId)` method
- [ ] Implement `declineCall(callId, userId)` method
- [ ] Implement `endCall(callId, userId)` method
- [ ] Implement `getCallHistory(userId)` method
- [ ] Store call state in Redis (active calls)
- [ ] Record call logs to MongoDB

#### 5.2 Implement WebRTC Signaling
- [ ] Create `CallWebSocketController`
- [ ] Implement `@MessageMapping("/call/offer")` handler
- [ ] Implement `@MessageMapping("/call/answer")` handler
- [ ] Implement `@MessageMapping("/call/ice-candidate")` handler
- [ ] Implement `@MessageMapping("/call/end")` handler
- [ ] Forward signaling messages to recipient via WebSocket

#### 5.3 Implement Call State Management
- [ ] Store active call state in Redis
- [ ] Redis key: `call:{callId}` with call metadata
- [ ] Set TTL for call state (1 hour)
- [ ] Clean up call state on end/decline
- [ ] Handle call timeout (no answer after 60 seconds)

#### 5.4 Implement Call Notifications
- [ ] Send incoming call notification to receiver
- [ ] Send call accepted notification to caller
- [ ] Send call declined notification to caller
- [ ] Send call ended notification to both parties
- [ ] Use `/user/queue/call` destination

#### 5.5 Create DTOs
- [ ] Create `InitiateCallRequest` DTO
- [ ] Create `CallOfferDto` DTO
- [ ] Create `CallAnswerDto` DTO
- [ ] Create `IceCandidateDto` DTO
- [ ] Create `CallResponse` DTO
- [ ] Create `CallLogDto` DTO
- [ ] Add validation annotations

#### 5.6 Create REST Endpoints
- [ ] Update `CallController` with endpoints
- [ ] Implement `GET /api/calls/history`
- [ ] Add pagination for call history

#### 5.7 Write Unit Tests
- [ ] Test `CallService.initiateCall()` logic
- [ ] Test `CallService.acceptCall()` updates call state
- [ ] Test `CallService.declineCall()` creates DECLINED log
- [ ] Test `CallService.endCall()` calculates duration
- [ ] Test call timeout logic

#### 5.8 Write Integration Tests
- [ ] Test end-to-end call initiation flow
- [ ] Test WebRTC signaling message exchange
- [ ] Test call acceptance and state updates
- [ ] Test call decline and cleanup
- [ ] Test call history retrieval
- [ ] Use Testcontainers for MongoDB and Redis

### Phase 6: Admin Dashboard - Detailed Tasks

#### 6.1 Implement AdminService
- [ ] Create `AdminService` interface and implementation
- [ ] Implement `getAllUsers(pageable)` method
- [ ] Implement `getUserById(userId)` method
- [ ] Implement `updateUser(userId, request)` method
- [ ] Implement `deactivateUser(userId, adminId)` method
- [ ] Implement `activateUser(userId, adminId)` method
- [ ] Implement `terminateUser(userId, adminId)` method
- [ ] Implement `banIp(ipAddress, reason, adminId)` method
- [ ] Implement `unbanIp(ipAddress, adminId)` method
- [ ] Add authorization checks (admin role required)

#### 6.2 Implement Statistics Service
- [ ] Create `StatisticsService` interface and implementation
- [ ] Implement `getDailyActiveUsers(date)` method
- [ ] Implement `getMessageVolume(startDate, endDate)` method
- [ ] Implement `getNewUsersCount(startDate, endDate)` method
- [ ] Implement `getOnlineUsersCount()` method
- [ ] Use MongoDB aggregation for statistics
- [ ] Cache statistics in Redis (TTL 5 minutes)

#### 6.3 Create DTOs
- [ ] Create `AdminUserDto` DTO
- [ ] Create `UpdateUserRequest` DTO
- [ ] Create `BanIpRequest` DTO
- [ ] Create `StatisticsResponse` DTO
- [ ] Add validation annotations

#### 6.4 Create Admin REST Endpoints
- [ ] Create `AdminController`
- [ ] Implement `GET /api/admin/users`
- [ ] Implement `GET /api/admin/users/{id}`
- [ ] Implement `PATCH /api/admin/users/{id}`
- [ ] Implement `POST /api/admin/users/{id}/deactivate`
- [ ] Implement `POST /api/admin/users/{id}/activate`
- [ ] Implement `POST /api/admin/users/{id}/terminate`
- [ ] Implement `POST /api/admin/ban-ip`
- [ ] Implement `DELETE /api/admin/ban-ip/{ipAddress}`
- [ ] Implement `GET /api/admin/statistics`
- [ ] Add `@PreAuthorize("hasRole('ADMIN')")` to all endpoints

#### 6.5 Write Unit Tests
- [ ] Test `AdminService.deactivateUser()` logic
- [ ] Test `AdminService.terminateUser()` prevents login
- [ ] Test `AdminService.banIp()` logic
- [ ] Test `StatisticsService.getDailyActiveUsers()` aggregation
- [ ] Test authorization checks for admin endpoints

#### 6.6 Write Integration Tests
- [ ] Test admin user management workflow
- [ ] Test IP ban prevents authentication
- [ ] Test statistics calculation accuracy
- [ ] Use Testcontainers for MongoDB and Redis

### Phase 7: Performance Optimization - Detailed Tasks

#### 7.1 Implement Caching Layer
- [ ] Create `CacheService` interface and implementation
- [ ] Implement user profile caching (TTL 5 minutes)
- [ ] Implement friend list caching (TTL 1 minute)
- [ ] Implement conversation list caching (TTL 1 minute)
- [ ] Add cache invalidation on data updates
- [ ] Use Redis for all caching

#### 7.2 Database Query Optimization
- [ ] Review all MongoDB queries for index usage
- [ ] Add compound indexes where needed
- [ ] Optimize aggregation pipelines
- [ ] Use projection to limit returned fields
- [ ] Implement cursor-based pagination for large datasets

#### 7.3 Connection Pooling Tuning
- [ ] Configure MongoDB connection pool size
- [ ] Configure Redis connection pool size
- [ ] Configure Tomcat thread pool size
- [ ] Add connection pool monitoring

#### 7.4 Implement Monitoring
- [ ] Add Micrometer dependency to pom.xml
- [ ] Configure Prometheus metrics endpoint
- [ ] Add custom metrics for message delivery latency
- [ ] Add custom metrics for WebSocket connections
- [ ] Add custom metrics for cache hit/miss rates
- [ ] Set up Grafana dashboard

#### 7.5 Load Testing
- [ ] Create JMeter test plan for REST endpoints
- [ ] Create JMeter test plan for WebSocket connections
- [ ] Test with 1,000 concurrent users
- [ ] Test with 10,000 concurrent WebSocket connections
- [ ] Identify bottlenecks and optimize

#### 7.6 WebSocket Optimization
- [ ] Configure WebSocket message size limits
- [ ] Implement message compression
- [ ] Add connection throttling
- [ ] Optimize STOMP broker configuration

#### 7.7 Write Performance Tests
- [ ] Test message delivery latency (target <100ms p95)
- [ ] Test friend list retrieval (target <50ms p95)
- [ ] Test conversation list retrieval (target <100ms p95)
- [ ] Test WebSocket connection establishment (target <200ms p95)

## Summary

This design document provides a comprehensive overview of the AuraChat system's current state and future development roadmap. The system has a solid foundation with 8 entities and 8 repositories fully implemented, and the Auth module is production-ready. The roadmap is divided into 7 phases, prioritizing core messaging and friend management features first, followed by presence, media, calls, admin, and performance optimization.

The detailed task breakdown ensures that each phase can be executed systematically with clear deliverables and testing requirements. The estimated total development time is 10-14 weeks for all phases, with the highest priority features (messaging and friends) deliverable in 3-5 weeks.
