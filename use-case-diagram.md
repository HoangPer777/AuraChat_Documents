# Use Case Diagram - Aura Chat

```mermaid
flowchart LR
    Guest(["Khách\nchưa đăng nhập"])
    User(["Người dùng"])
    Admin(["Quản trị viên"])

    subgraph LEFT["Chức năng người dùng"]
        direction TB

        subgraph G1["1. Xác thực"]
            direction TB
            A1["Đăng ký tài khoản"]
            A2["Đăng nhập email/password"]
            A3["Đăng nhập Google"]
            A4["Đăng nhập Facebook"]
            A5["Quên mật khẩu"]
            A6["Đặt lại mật khẩu"]
            A7["Đăng xuất"]
        end

        subgraph G2["2. Hồ sơ cá nhân"]
            direction TB
            B1["Xem hồ sơ cá nhân"]
            B2["Cập nhật tên và bio"]
            B3["Cập nhật ảnh đại diện"]
        end

        subgraph G3["3. Kết bạn"]
            direction TB
            C1["Tìm kiếm người dùng"]
            C2["Gửi lời mời kết bạn"]
            C3["Chấp nhận lời mời"]
            C4["Từ chối lời mời"]
            C5["Xem danh sách bạn bè"]
            C6["Xem trạng thái online/offline"]
        end

        subgraph G4["4. Nhắn tin"]
            direction TB
            D1["Nhắn tin cá nhân real-time"]
            D2["Tạo nhóm chat"]
            D3["Nhắn tin nhóm real-time"]
            D4["Thêm thành viên nhóm"]
            D5["Xóa thành viên nhóm"]
            D6["Rời nhóm"]
            D7["Gửi hình ảnh"]
            D8["Gửi file đính kèm"]
            D9["Xem trạng thái Seen"]
            D10["Tải lịch sử tin nhắn"]
        end

        subgraph G5["5. Cuộc gọi"]
            direction TB
            E1["Gọi video 1-1"]
            E2["Gọi audio 1-1"]
            E3["Chấp nhận cuộc gọi"]
            E4["Từ chối cuộc gọi"]
            E5["Bật/tắt camera"]
            E6["Bật/tắt micro"]
            E7["Kết thúc cuộc gọi"]
        end

        subgraph G6["6. Thông báo"]
            direction TB
            F1["Thông báo tin nhắn mới"]
            F2["Thông báo lời mời kết bạn"]
            F3["Thông báo cuộc gọi đến"]
        end

        G1 ~~~ G2 ~~~ G3 ~~~ G4 ~~~ G5 ~~~ G6
    end

    subgraph RIGHT["Chức năng quản trị"]
        direction TB

        subgraph G7["7.1 Quản lý tài khoản"]
            direction TB
            H1["Xem danh sách người dùng"]
            H2["Xem chi tiết người dùng"]
            H3["Chỉnh sửa thông tin người dùng"]
            H4["Deactivate tài khoản"]
            H5["Activate tài khoản"]
            H6["Terminate tài khoản"]
            H7["Ban theo User ID"]
            H8["Ban theo địa chỉ IP"]
        end

        subgraph G8["7.2 Thống kê và Báo cáo"]
            direction TB
            I1["Biểu đồ lưu lượng tin nhắn"]
            I2["Số người dùng mới"]
            I3["Tỷ lệ người dùng hoạt động DAU"]
            I4["Số người dùng online real-time"]
        end

        G7 ~~~ G8
    end

    Guest --> G1
    User --> G1
    User --> G2
    User --> G3
    User --> G4
    User --> G5
    User --> G6
    Admin --> G7
    Admin --> G8

    A5 -.->|include| A6
    D1 -.->|include| D9
    D3 -.->|include| D9
    D7 -.->|extend| D1
    D8 -.->|extend| D1
    E1 -.->|include| E5
    E1 -.->|include| E6
    E2 -.->|include| E6
    H1 -.->|include| H2
    H4 -.->|extend| H5
```
