# Bộ Prompt Thiết Kế Giao Diện AuraChat — Dành cho Stitch

> **Quy ước chung cho tất cả màn hình:**
> - Ứng dụng web desktop, layout 3 cột kiểu Messenger/Zalo PC
> - Màu chủ đạo: tím gradient (#7C3AED → #A855F7), nền trắng/xám nhạt
> - Font: Inter hoặc Be Vietnam Pro
> - Bo góc mềm (border-radius 12–16px), shadow nhẹ
> - Tất cả nhãn, placeholder, thông báo đều bằng **tiếng Việt có dấu**
> - Responsive tối thiểu 1280px width

---

## Màn hình 1 — Đăng nhập


```
Thiết kế màn hình Đăng nhập cho ứng dụng chat web tên "AuraChat".

Bố cục: chia đôi màn hình theo chiều ngang.
- Bên trái (40%): hình minh họa hoặc gradient tím (#7C3AED → #A855F7) kèm logo AuraChat và slogan "Kết nối mọi lúc, mọi nơi".
- Bên phải (60%): form đăng nhập căn giữa theo chiều dọc.

Form đăng nhập gồm:
- Tiêu đề lớn: "Chào mừng trở lại"
- Mô tả nhỏ: "Đăng nhập để tiếp tục trò chuyện"
- Ô nhập "Email" với icon phong bì bên trái
- Ô nhập "Mật khẩu" với icon khóa bên trái, nút hiện/ẩn mật khẩu bên phải
- Checkbox "Ghi nhớ đăng nhập" và link "Quên mật khẩu?" cùng hàng
- Nút "Đăng nhập" full-width, màu tím gradient, bo góc 12px
- Đường kẻ phân cách "hoặc"
- Nút "Đăng nhập với Google" (icon Google + text, viền xám, nền trắng)
- Nút "Đăng nhập với Facebook" (icon Facebook + text, nền xanh #1877F2)
- Dòng cuối: "Chưa có tài khoản? Đăng ký ngay" — link màu tím

Trạng thái lỗi: hiển thị thông báo đỏ dưới ô nhập khi sai thông tin.
Trạng thái loading: nút "Đăng nhập" hiển thị spinner khi đang xử lý.
```

---

## Màn hình 2 — Đăng ký tài khoản


```
Thiết kế màn hình Đăng ký tài khoản cho ứng dụng chat web "AuraChat".

Bố cục: chia đôi màn hình, giống màn hình Đăng nhập để đồng nhất.
- Bên trái (40%): gradient tím với logo và slogan "Tạo tài khoản, bắt đầu kết nối".
- Bên phải (60%): form đăng ký căn giữa.

Form đăng ký gồm:
- Tiêu đề: "Tạo tài khoản mới"
- Ô nhập "Tên hiển thị" với icon người dùng
- Ô nhập "Email" với icon phong bì
- Ô nhập "Mật khẩu" với icon khóa, nút hiện/ẩn, thanh độ mạnh mật khẩu bên dưới (yếu/trung bình/mạnh)
- Ô nhập "Xác nhận mật khẩu" với icon khóa
- Checkbox "Tôi đồng ý với Điều khoản sử dụng và Chính sách bảo mật" — link màu tím
- Nút "Đăng ký" full-width, màu tím gradient
- Đường kẻ "hoặc"
- Nút "Đăng ký với Google" và "Đăng ký với Facebook"
- Dòng cuối: "Đã có tài khoản? Đăng nhập"

Validation inline: hiển thị lỗi ngay dưới từng ô khi blur (email không hợp lệ, mật khẩu không khớp, v.v.).
```

---

## Màn hình 3 — Quên mật khẩu


```
Thiết kế màn hình Quên mật khẩu cho ứng dụng chat web "AuraChat".

Bố cục: trang đơn giản, căn giữa màn hình, card trắng nổi trên nền gradient tím nhạt.
Card rộng 480px, bo góc 16px, shadow vừa.

Nội dung card:
- Icon phong bì lớn màu tím ở trên cùng
- Tiêu đề: "Quên mật khẩu?"
- Mô tả: "Nhập email của bạn, chúng tôi sẽ gửi mã OTP để đặt lại mật khẩu."
- Ô nhập "Địa chỉ email" với icon phong bì
- Nút "Gửi mã OTP" full-width, màu tím gradient
- Link "Quay lại đăng nhập" với mũi tên trái

Trạng thái sau khi gửi thành công:
- Thay nội dung card bằng: icon check xanh lá, tiêu đề "Đã gửi mã OTP!", mô tả "Kiểm tra hộp thư của bạn tại [email]. Mã có hiệu lực trong 10 phút.", nút "Gửi lại mã" (disabled 60 giây, hiển thị đếm ngược).
```

---

## Màn hình 4 — Đặt lại mật khẩu (nhập OTP)


```
Thiết kế màn hình Đặt lại mật khẩu cho ứng dụng chat web "AuraChat".

Bố cục: card căn giữa màn hình, rộng 480px, nền gradient tím nhạt.

Nội dung card:
- Icon khóa lớn màu tím
- Tiêu đề: "Đặt lại mật khẩu"
- Mô tả: "Nhập mã OTP đã gửi đến email của bạn và mật khẩu mới."
- 6 ô nhập OTP ngang hàng (mỗi ô 1 chữ số), tự động focus ô tiếp theo khi nhập
- Ô nhập "Mật khẩu mới" với icon khóa, nút hiện/ẩn, thanh độ mạnh
- Ô nhập "Xác nhận mật khẩu mới"
- Nút "Đặt lại mật khẩu" full-width, màu tím gradient
- Link "Gửi lại mã OTP" (disabled 60 giây, hiển thị đếm ngược)

Trạng thái thành công: hiển thị modal/toast "Đặt lại mật khẩu thành công! Đang chuyển đến trang đăng nhập..." rồi redirect sau 2 giây.
```

---

## Màn hình 5 — Trang chủ (Danh sách cuộc trò chuyện)


```
Thiết kế màn hình Trang chủ — Danh sách cuộc trò chuyện cho ứng dụng chat web "AuraChat".
Bố cục 3 cột cố định, giống Messenger PC.

CỘT TRÁI — Thanh điều hướng dọc (64px):
- Logo AuraChat (icon tím) ở trên cùng
- Icon "Tin nhắn" (active, màu tím)
- Icon "Bạn bè"
- Icon "Thông báo" với badge số
- Icon "Cài đặt"
- Avatar người dùng hiện tại ở dưới cùng, click mở menu hồ sơ

CỘT GIỮA — Danh sách hội thoại (320px):
- Header: "Tin nhắn" + nút "Tạo nhóm mới" (icon bút)
- Ô tìm kiếm: "Tìm kiếm cuộc trò chuyện..."
- Danh sách cuộc trò chuyện, mỗi item gồm:
  - Avatar (tròn, 48px) — nhóm dùng avatar nhóm hoặc ghép ảnh thành viên
  - Chấm xanh online ở góc avatar nếu đang online
  - Tên cuộc trò chuyện (bold nếu có tin chưa đọc)
  - Tin nhắn cuối cùng (truncate 1 dòng, màu xám)
  - Thời gian gửi (góc phải)
  - Badge số tin chưa đọc (tròn tím) nếu có
- Item đang chọn: nền tím nhạt

CỘT PHẢI — Khu vực chào mừng (flex-1):
- Hiển thị khi chưa chọn cuộc trò chuyện nào
- Icon chat lớn màu tím, tiêu đề "Chọn một cuộc trò chuyện để bắt đầu", mô tả nhỏ
```

---

## Màn hình 6 — Cửa sổ nhắn tin


```
Thiết kế màn hình Cửa sổ nhắn tin cho ứng dụng chat web "AuraChat".
Bố cục 3 cột: thanh nav dọc (64px) + danh sách hội thoại (320px) + khu vực chat (flex-1).

KHU VỰC CHAT — Header:
- Avatar + tên người/nhóm (click mở thông tin)
- Chấm xanh + "Đang hoạt động" hoặc "Hoạt động X phút trước"
- Nút gọi audio (icon điện thoại)
- Nút gọi video (icon camera)
- Nút thông tin (icon i)

KHU VỰC CHAT — Vùng tin nhắn (scroll):
- Tin nhắn của mình: bong bóng tím, căn phải, không có avatar
- Tin nhắn của người khác: bong bóng xám nhạt, căn trái, có avatar nhỏ bên trái
- Nhóm tin nhắn liên tiếp: gộp lại, chỉ hiện avatar ở tin cuối
- Tin nhắn hình ảnh: hiển thị thumbnail, click phóng to
- Tin nhắn file: icon file + tên file + kích thước + nút tải xuống
- Tin nhắn cuộc gọi: icon điện thoại/camera + "Cuộc gọi video — 5 phút 30 giây" hoặc "Cuộc gọi nhỡ"
- Trạng thái Đã xem: avatar nhỏ của người xem ở góc phải dưới tin nhắn cuối
- Dấu phân cách ngày: "Hôm nay", "Hôm qua", "12 tháng 5"

KHU VỰC CHAT — Thanh nhập liệu:
- Nút đính kèm file (icon kẹp giấy)
- Nút gửi ảnh (icon hình ảnh)
- Ô nhập tin nhắn (auto-resize, placeholder "Nhập tin nhắn...")
- Nút gửi (icon mũi tên tím, chỉ active khi có nội dung)
- Hiển thị preview file/ảnh đính kèm phía trên thanh nhập khi chọn file

PANEL THÔNG TIN (tùy chọn, 280px, hiện khi click icon i):
- Avatar lớn + tên + trạng thái
- Nút "Xem hồ sơ", "Chặn", "Xóa cuộc trò chuyện"
- Danh sách ảnh/file đã chia sẻ (grid 3 cột)
```

---

## Màn hình 7 — Tạo nhóm chat


```
Thiết kế màn hình Tạo nhóm chat cho ứng dụng chat web "AuraChat".
Hiển thị dưới dạng modal overlay trên màn hình chính, rộng 520px.

Modal gồm:
- Header: "Tạo nhóm mới" + nút đóng (X)
- Khu vực avatar nhóm: hình tròn 80px có icon camera, click để tải ảnh lên
- Ô nhập "Tên nhóm" (bắt buộc)
- Ô tìm kiếm thành viên: "Tìm bạn bè để thêm vào nhóm..."
- Danh sách kết quả tìm kiếm: avatar + tên + nút "Thêm" (tím)
- Khu vực "Đã chọn (X người)": hiển thị chip avatar + tên + nút X để bỏ chọn, scroll ngang
- Nút "Tạo nhóm" (disabled khi chưa có tên hoặc ít hơn 2 thành viên)
- Nút "Hủy"

Lưu ý: thành viên tối thiểu là 2 người (không tính người tạo). Hiển thị thông báo lỗi nếu chưa đủ.
```

---

## Màn hình 8 — Danh sách bạn bè & Tìm kiếm người dùng


```
Thiết kế màn hình Bạn bè cho ứng dụng chat web "AuraChat".
Bố cục 3 cột: thanh nav dọc (64px) + sidebar bạn bè (320px) + khu vực nội dung (flex-1).

SIDEBAR BẠN BÈ:
- Header: "Bạn bè"
- Ô tìm kiếm: "Tìm kiếm người dùng..."
- Tab: "Bạn bè" | "Lời mời" (badge số nếu có)
- Tab "Bạn bè": danh sách bạn bè, mỗi item gồm avatar + tên + chấm online/offline + nút "Nhắn tin"
- Tab "Lời mời": danh sách lời mời đến, mỗi item gồm avatar + tên + nút "Chấp nhận" (xanh) + nút "Từ chối" (xám)

KHU VỰC NỘI DUNG — Kết quả tìm kiếm (khi đang tìm):
- Tiêu đề: "Kết quả tìm kiếm cho '[từ khóa]'"
- Grid 2 cột, mỗi card gồm:
  - Avatar lớn (64px) + tên + email
  - Trạng thái: "Bạn bè" (xanh) | "Đã gửi lời mời" (xám) | nút "Kết bạn" (tím)
- Trạng thái rỗng: "Không tìm thấy người dùng nào"

KHU VỰC NỘI DUNG — Mặc định (khi không tìm kiếm):
- Tiêu đề "Bạn bè của bạn" + số lượng
- Grid 3 cột các card bạn bè: avatar + tên + trạng thái online + nút "Nhắn tin" + nút "..." (menu: Xem hồ sơ, Hủy kết bạn)
```

---

## Màn hình 9 — Hồ sơ cá nhân


```
Thiết kế màn hình Hồ sơ cá nhân cho ứng dụng chat web "AuraChat".
Hiển thị dưới dạng modal hoặc panel trượt từ phải, rộng 400px.

Nội dung:
- Header: "Hồ sơ của tôi" + nút đóng
- Khu vực avatar: ảnh tròn 100px, nút camera overlay để đổi ảnh, click mở file picker
- Tên hiển thị (có thể chỉnh sửa inline, click vào để edit)
- Email (chỉ đọc, có icon khóa)
- Phần "Giới thiệu": textarea "Viết gì đó về bản thân..." (tối đa 200 ký tự, hiện đếm ký tự)
- Trạng thái tài khoản: badge "Đang hoạt động" màu xanh
- Phần "Đăng nhập qua": hiển thị icon Google/Facebook nếu là tài khoản OAuth2
- Nút "Lưu thay đổi" (tím, full-width, chỉ active khi có thay đổi)
- Nút "Đổi mật khẩu" (viền tím, full-width) — ẩn nếu là tài khoản OAuth2
- Nút "Đăng xuất" (đỏ nhạt, full-width)

Trạng thái loading khi lưu: spinner trên nút, disable form.
Toast thành công: "Cập nhật hồ sơ thành công!" màu xanh lá.
```

---

## Màn hình 10 — Cuộc gọi video/audio đang diễn ra


```
Thiết kế màn hình Cuộc gọi video/audio đang diễn ra cho ứng dụng chat web "AuraChat".
Hiển thị dạng cửa sổ nổi (floating window) có thể kéo thả, hoặc chiếm toàn màn hình.

CHẾ ĐỘ CUỘC GỌI VIDEO — Toàn màn hình:
- Nền tối (#1a1a2e)
- Video người kia: chiếm toàn màn hình
- Video của mình: góc dưới phải, 200x150px, bo góc 12px, có thể kéo thả
- Tên người đang gọi: hiển thị ở trên cùng, mờ dần sau 3 giây
- Thời gian cuộc gọi: "05:32" ở trên cùng giữa
- Thanh điều khiển ở dưới cùng (hiện khi hover, luôn hiện trên mobile):
  - Nút tắt/bật micro (icon mic, nền trắng mờ)
  - Nút tắt/bật camera (icon camera)
  - Nút kết thúc cuộc gọi (icon điện thoại đỏ, nền đỏ, lớn hơn)
  - Nút chia sẻ màn hình (icon màn hình)

CHẾ ĐỘ CUỘC GỌI AUDIO — Cửa sổ nhỏ (400x300px):
- Nền gradient tím
- Avatar lớn người kia (100px, tròn)
- Tên người đang gọi
- Thời gian cuộc gọi
- Sóng âm thanh animation khi đang nói
- Thanh điều khiển: nút tắt/bật micro + nút kết thúc (đỏ)

TRẠNG THÁI ĐANG ĐỔ CHUÔNG (trước khi kết nối):
- Hiển thị "Đang gọi..." với animation ba chấm
- Nút "Hủy cuộc gọi" màu đỏ
```

---

## Màn hình 11 — Thông báo cuộc gọi đến


```
Thiết kế thông báo Cuộc gọi đến (incoming call) cho ứng dụng chat web "AuraChat".
Hiển thị dạng toast/popup cố định ở góc trên phải màn hình, rộng 320px.

Nội dung popup:
- Nền tối (#1e1e2e), bo góc 16px, shadow mạnh
- Avatar người gọi (64px, tròn) với animation ring pulse màu tím
- Tên người gọi (bold, trắng)
- Loại cuộc gọi: "Cuộc gọi video đến" hoặc "Cuộc gọi thoại đến" (xám nhạt)
- Hai nút ngang hàng:
  - Nút "Từ chối" (icon điện thoại gạch chéo, nền đỏ, tròn 52px)
  - Nút "Chấp nhận" (icon điện thoại, nền xanh lá, tròn 52px)
- Animation: popup trượt vào từ phải, rung nhẹ

Âm thanh: mô tả rằng có âm thanh chuông khi popup xuất hiện.
Tự động từ chối sau 60 giây nếu không có phản hồi, hiển thị toast "Cuộc gọi nhỡ từ [tên]".
```

---

## Màn hình 12 — Thông báo hệ thống


```
Thiết kế màn hình Thông báo cho ứng dụng chat web "AuraChat".
Bố cục 3 cột: thanh nav dọc (64px) + sidebar thông báo (320px) + khu vực chi tiết (flex-1).

SIDEBAR THÔNG BÁO:
- Header: "Thông báo" + nút "Đánh dấu tất cả đã đọc"
- Bộ lọc: "Tất cả" | "Tin nhắn" | "Kết bạn" | "Cuộc gọi"
- Danh sách thông báo, mỗi item gồm:
  - Avatar người gửi (48px)
  - Nội dung: "[Tên] đã gửi tin nhắn cho bạn" / "[Tên] đã gửi lời mời kết bạn" / "Cuộc gọi nhỡ từ [Tên]"
  - Thời gian: "2 phút trước", "Hôm qua lúc 14:30"
  - Chấm tím bên phải nếu chưa đọc
  - Nền xanh nhạt cho thông báo chưa đọc

KHU VỰC CHI TIẾT:
- Khi click thông báo tin nhắn: chuyển thẳng đến cửa sổ chat
- Khi click thông báo kết bạn: hiển thị card người dùng với nút "Chấp nhận" / "Từ chối"
- Khi click thông báo cuộc gọi nhỡ: hiển thị thông tin cuộc gọi + nút "Gọi lại"
```

---

## Màn hình 13 — Quản trị: Quản lý người dùng (Admin)


```
Thiết kế màn hình Quản lý người dùng cho trang quản trị (Admin Dashboard) của "AuraChat".
Bố cục: sidebar admin dọc (240px) + khu vực nội dung chính (flex-1).

SIDEBAR ADMIN:
- Logo AuraChat + badge "Quản trị viên"
- Menu: "Tổng quan" | "Quản lý người dùng" (active) | "Thống kê" | "Cài đặt hệ thống"
- Avatar admin + tên ở dưới cùng

KHU VỰC CHÍNH — Quản lý người dùng:
- Breadcrumb: "Quản trị > Người dùng"
- Tiêu đề: "Quản lý người dùng" + tổng số
- Thanh công cụ:
  - Ô tìm kiếm: "Tìm theo tên, email..."
  - Bộ lọc trạng thái: "Tất cả" | "Đang hoạt động" | "Bị vô hiệu hóa" | "Bị chấm dứt"
  - Nút "Lọc nâng cao"
- Bảng người dùng (table):
  - Cột: Avatar + Tên | Email | Trạng thái | Vai trò | Ngày tạo | Hành động
  - Trạng thái dạng badge: "Đang hoạt động" (xanh) | "Bị vô hiệu hóa" (vàng) | "Bị chấm dứt" (đỏ)
  - Cột Hành động: nút "..." mở dropdown gồm "Xem chi tiết", "Vô hiệu hóa", "Kích hoạt", "Chấm dứt tài khoản", "Cấm IP"
- Phân trang ở dưới bảng

MODAL CHI TIẾT NGƯỜI DÙNG (khi click "Xem chi tiết"):
- Avatar lớn + thông tin đầy đủ
- Lịch sử hoạt động
- Nút hành động: "Vô hiệu hóa" / "Kích hoạt" / "Chấm dứt" / "Cấm IP"
- Xác nhận trước khi thực hiện hành động nguy hiểm (modal confirm)
```

---

## Màn hình 14 — Quản trị: Thống kê hệ thống (Admin)


```
Thiết kế màn hình Thống kê hệ thống cho trang quản trị (Admin Dashboard) của "AuraChat".
Bố cục: sidebar admin dọc (240px) + khu vực nội dung chính (flex-1).

KHU VỰC CHÍNH — Thống kê:
- Breadcrumb: "Quản trị > Thống kê"
- Tiêu đề: "Thống kê hệ thống"
- Bộ lọc thời gian: "Hôm nay" | "7 ngày" | "30 ngày" | "Tùy chỉnh" (date picker)

HÀNG 1 — 4 thẻ KPI (grid 4 cột):
- "Người dùng online": số lớn màu tím + icon người + so sánh với hôm qua (mũi tên lên/xuống)
- "Người dùng mới hôm nay": số + icon người thêm + % tăng trưởng
- "Tin nhắn hôm nay": số + icon chat + % so với hôm qua
- "Người dùng hoạt động (DAU)": số + icon biểu đồ

HÀNG 2 — Biểu đồ lớn (2 cột):
- Biểu đồ đường "Lưu lượng tin nhắn theo ngày" (line chart, màu tím)
- Biểu đồ cột "Người dùng mới theo ngày" (bar chart, màu xanh tím)

HÀNG 3 — Thống kê bổ sung (2 cột):
- Biểu đồ tròn "Phân bố loại đăng nhập" (Local / Google / Facebook)
- Bảng "Top 5 người dùng hoạt động nhất" (avatar + tên + số tin nhắn)

Tất cả biểu đồ dùng màu tím gradient, có tooltip khi hover, animation khi load.
```

---

## Ghi chú chung khi dùng các prompt trên

- Dán từng prompt riêng lẻ vào Stitch, **không** dán tất cả cùng lúc.
- Sau khi Stitch tạo xong một màn hình, dùng prompt tiếp theo và yêu cầu **"giữ nguyên design system (màu sắc, font, spacing) từ màn hình trước"** để đảm bảo đồng nhất.
- Nếu cần điều chỉnh, bổ sung vào cuối prompt: ví dụ "Dùng dark mode" hoặc "Thêm animation skeleton loading".
