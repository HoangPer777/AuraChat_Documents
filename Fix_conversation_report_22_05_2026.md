# Báo Cáo Kỹ Thuật — AuraChat Bugfix: 422 Unprocessable Content khi tạo Conversation

**Dự án:** AuraChat — Nền tảng chat thời gian thực  
**Giờ tạo:** 15:30 — Ngày tạo: 22/05/2026  
**Module:** Frontend (React/Vite) — `friendService.js` + Docker rebuild

---

## 2. Tóm Tắt Thay Đổi (Summary)

- Phát hiện và fix lỗi **422 Unprocessable Content** khi frontend gọi `POST /api/conversations` để tạo PRIVATE conversation
- Root cause: field name mismatch — frontend gửi `receiverId`, backend expect `targetUserId`
- Sửa 1 dòng trong `AuraChat_Frontend/src/services/friendService.js`
- Chạy toàn bộ unit tests (26 tests) và property-based tests (7 properties) để xác nhận backend không bị ảnh hưởng
---

## 3. Chi Tiết Từng Thay Đổi

### 3.1 Fix field name mismatch trong `createPrivateConversation`

**Vấn đề / Mục tiêu:**

Frontend gọi `POST /api/conversations` với body `{ receiverId: "...", type: "PRIVATE" }`, nhưng backend DTO `CreateConversationRequest` chỉ nhận field `targetUserId`. Khi `targetUserId` là `null`, `ConversationService` ném `BusinessLogicException(VALIDATION_REQUIRED_FIELD)` → Spring trả về 422.

Backend log xác nhận:
```
WARN GlobalExceptionHandler - URI: POST /api/conversations, Message: Required field is missing
```

**File đã chỉnh sửa:**

`AuraChat_Frontend/src/services/friendService.js`

**Code trước và sau:**

```diff
 export async function createPrivateConversation(receiverId) {
-  const response = await api.post('/conversations', { receiverId, type: 'PRIVATE' })
+  const response = await api.post('/conversations', { targetUserId: receiverId, type: 'PRIVATE' })
   return response.data
 }
```

**Giải thích kỹ thuật:**

Backend sử dụng Java Record:
```java
// CreateConversationRequest.java
public record CreateConversationRequest(
    @NotNull @Pattern(regexp = "PRIVATE|GROUP") String type,
    String targetUserId,   // ← tên field chính xác
    String name,
    List<String> memberIds
) {}
```

Service kiểm tra:
```java
if (req.targetUserId() == null || req.targetUserId().isBlank()) {
    throw new BusinessLogicException(ErrorCode.VALIDATION_REQUIRED_FIELD,
        "targetUserId is required for PRIVATE conversation");
}
```

Jackson deserialize JSON body theo tên field của Record. Khi frontend gửi `receiverId`, Jackson không map được vào `targetUserId` → field nhận `null` → validation fail → 422.

---

### 3.2 Rebuild Docker image frontend

**Vấn đề / Mục tiêu:**

Sau khi sửa source `friendService.js`, frontend vẫn báo lỗi 422 vì container đang chạy **bundle cũ** được build trước khi fix. Frontend deploy qua Docker + nginx (không phải Vite dev server), nên cần rebuild image để Vite compile lại bundle mới.

**Lệnh đã chạy:**

```bash
# Trong thư mục AuraChat_Frontend/
docker compose build --no-cache frontend
docker compose up -d frontend
```

**Kết quả:**

- Image mới được build với bundle `index-Be3ZadO3.js` (hash thay đổi do nội dung thay đổi)
- Container `aurachat-frontend` recreated và up trong ~10 giây
- Verify bundle mới có `targetUserId`:
  ```bash
  docker exec aurachat-frontend sh -c \
    "grep -r 'targetUserId' /usr/share/nginx/html/assets/"
  # Output: ...{targetUserId:e,type:"PRIVATE"}...  ✅
  ```

---

### 3.3 Xác nhận backend tests (không thay đổi code backend)

**Mục tiêu:** Đảm bảo backend logic đúng và không bị regression.

**Kết quả test:**

| Test Class | Tests | Kết quả |
|---|---|---|
| `ConversationServiceTest` | 11 | ✅ PASS |
| `MessageServiceTest` | 7 | ✅ PASS |
| `PresenceServiceTest` | 8 | ✅ PASS |
| `MessagePropertyTest` | 3 (×1000 tries) | ✅ PASS |
| `PresencePropertyTest` | 4 (×1000 tries) | ✅ PASS |
| **Tổng** | **33** | **✅ 0 failures** |

**Lệnh chạy test (qua Docker Maven):**

```bash
docker run --rm \
  -v "d:/aaa/.../AuraChat_Backend:/app" \
  -w /app \
  maven:3.9.6-eclipse-temurin-21 \
  mvn test \
  -Dtest="MessageServiceTest,ConversationServiceTest,PresenceServiceTest,MessagePropertyTest,PresencePropertyTest" \
  -DfailIfNoTests=false \
  --no-transfer-progress
```

---

## 4. Cấu Hình & Biến Môi Trường

Không có thay đổi cấu hình. Các biến môi trường hiện tại vẫn giữ nguyên:

```env
# AuraChat_Backend/.env
MONGODB_URI=...                          # MongoDB connection URI
REDIS_HOST=...                           # Redis hostname
REDIS_PORT=6379                          # Redis port
JWT_SECRET=...                           # Secret key >= 32 ký tự
MAIL_HOST=smtp.gmail.com                 # SMTP host
MAIL_PORT=587                            # SMTP port
MAIL_USERNAME=...                        # Gmail address
MAIL_PASSWORD=...                        # Gmail App Password
IMAGEKIT_URL_ENDPOINT=...               # ImageKit URL endpoint
IMAGEKIT_PUBLIC_KEY=...                  # ImageKit public key
IMAGEKIT_PRIVATE_KEY=...                 # ImageKit private key
FIREBASE_SERVICE_ACCOUNT_KEY_PATH=...   # Path to serviceAccountKey.json

# AuraChat_Frontend/.env (docker-compose environment)
VITE_API_URL=...                         # Backend API URL
VITE_WS_URL=...                          # WebSocket URL
BACKEND_URL=...                          # Nginx proxy target
```

---

## 5. API Endpoints

Không có endpoint mới. Endpoint liên quan đến bug:

| Method | Endpoint | Auth? | Request Body | Response | Mô tả |
|--------|----------|-------|-------------|----------|-------|
| POST | `/api/conversations` | Yes (JWT) | `{ type: "PRIVATE", targetUserId: "..." }` | `ConversationResponse` | Tạo PRIVATE conversation |

**Lưu ý quan trọng:** Field phải là `targetUserId`, KHÔNG phải `receiverId`.

---

## 6. Cấu Trúc Database

Không có thay đổi schema.

---

## 7. Data Flow / Sequence Diagram

### Luồng tạo PRIVATE conversation (sau fix)

```
User click vào bạn bè
        │
        ▼
ChatWindowPage.jsx
  useEffect → createConversation()
        │
        ▼
friendService.js: createPrivateConversation(friendId)
  POST /api/conversations
  Body: { targetUserId: friendId, type: "PRIVATE" }   ← ĐÃ FIX
        │
        ▼ (qua nginx proxy)
ConversationController.java
  @PostMapping /api/conversations
  @Valid @RequestBody CreateConversationRequest
        │
        ▼
ConversationService.java
  createConversation(requesterId, req)
  → findPrivateConversation(requesterId, targetUserId)
  → nếu tồn tại: trả về existing
  → nếu chưa có: tạo mới, save MongoDB
        │
        ▼
Response: { success: true, data: ConversationResponse }
        │
        ▼
setActiveConversation(response.data)
→ Load messages → Hiển thị chat window
```

### Luồng lỗi cũ (trước fix)

```
friendService.js gửi: { receiverId: friendId, type: "PRIVATE" }
        │
        ▼
Jackson deserialize → targetUserId = null
        │
        ▼
ConversationService: targetUserId == null
  → throw BusinessLogicException(VALIDATION_REQUIRED_FIELD)
        │
        ▼
GlobalExceptionHandler → HTTP 422 Unprocessable Content
        │
        ▼
Frontend catch → "Creating mock conversation for friendId: ..."
→ Tạo mock object tạm, không persist → gửi tin nhắn fail
```

---

## 8. Hướng Dẫn Cài Đặt / Chạy Lại

### Áp dụng fix (nếu cần reproduce)

```bash
# 1. Sửa file source (đã được apply)
# File: AuraChat_Frontend/src/services/friendService.js
# Dòng cuối: đổi { receiverId, type: 'PRIVATE' } → { targetUserId: receiverId, type: 'PRIVATE' }

# 2. Rebuild Docker image frontend
cd AuraChat_Frontend
docker compose build --no-cache frontend

# 3. Restart container
docker compose up -d frontend

# 4. Verify container đang chạy
docker ps --filter "name=aurachat-frontend"

# 5. Verify bundle mới có fix
docker exec aurachat-frontend sh -c \
  "grep -r 'targetUserId' /usr/share/nginx/html/assets/ | head -1"
```

### Chạy tests backend

```bash
# Unit tests (không cần Docker/MongoDB/Redis)
docker run --rm \
  -v "$(pwd):/app" \
  -w /app \
  maven:3.9.6-eclipse-temurin-21 \
  mvn test \
  -Dtest="MessageServiceTest,ConversationServiceTest,PresenceServiceTest" \
  -DfailIfNoTests=false

# Property-based tests
docker run --rm \
  -v "$(pwd):/app" \
  -w /app \
  maven:3.9.6-eclipse-temurin-21 \
  mvn test \
  -Dtest="MessagePropertyTest,PresencePropertyTest" \
  -DfailIfNoTests=false
```

---

## 9. Các Vấn Đề Đã Gặp & Cách Khắc Phục

### 9.1 Fix source nhưng lỗi vẫn còn

**Vấn đề:** Sau khi sửa `friendService.js`, frontend vẫn báo 422.

**Nguyên nhân:** Frontend chạy qua Docker container với nginx serving **pre-built bundle**. Sửa source không tự động rebuild bundle. Bundle cũ `index-Ck-0b5-1.js` vẫn đang được serve.

**Giải pháp:** Phải `docker compose build --no-cache frontend` để Vite compile lại toàn bộ, sau đó `docker compose up -d frontend` để restart container với image mới.

**Dấu hiệu nhận biết:** Tên file bundle trong Network tab của DevTools không thay đổi sau khi sửa source → đang dùng cached build.

---

### 9.2 `mvnw.cmd` không tìm thấy

**Vấn đề:** Project không có Maven Wrapper (`mvnw`), chỉ có `build.bat` dùng Docker Maven.

**Giải pháp:** Chạy Maven qua Docker:
```bash
docker run --rm -v "<path>:/app" -w /app maven:3.9.6-eclipse-temurin-21 mvn <command>
```

---

### 9.3 PowerShell không hỗ trợ `&&`

**Vấn đề:** `docker compose build ... && docker compose up ...` báo lỗi parse trong PowerShell.

**Giải pháp:** Dùng `;` thay vì `&&` trong PowerShell:
```powershell
docker compose build --no-cache frontend; docker compose up -d frontend
```

---

### 9.4 Volume mount path với khoảng trắng trong Docker

**Vấn đề:** Path `d:/aaa/aa_study_document/a_year 4 semester 2/...` có khoảng trắng gây lỗi khi mount volume Docker.

**Giải pháp:** Bọc path trong dấu ngoặc kép:
```bash
docker run --rm -v "d:/path with spaces:/app" ...
```

---

## 10. Các Bước Tiếp Theo (Next Steps)

- **Thêm `@JsonAlias`:** Để backend chấp nhận cả `receiverId` lẫn `targetUserId` nhằm tăng tính backward-compatible:
  ```java
  public record CreateConversationRequest(
      @NotNull @Pattern(regexp = "PRIVATE|GROUP") String type,
      @JsonAlias("receiverId") String targetUserId,  // chấp nhận cả hai tên
      String name,
      List<String> memberIds
  ) {}
  ```
- **API Contract documentation:** Viết OpenAPI/Swagger spec để tránh mismatch giữa frontend và backend trong tương lai
- **Integration test cho conversation creation flow:** Hiện chỉ có unit test, cần thêm test end-to-end cho flow tạo conversation từ frontend
- **CI/CD pipeline:** Tự động rebuild Docker image khi có thay đổi trong `src/` để tránh tình trạng serve bundle cũ
- **Thêm Maven Wrapper:** Chạy `mvn wrapper:wrapper` để tạo `mvnw` giúp chạy test không cần Docker Maven
