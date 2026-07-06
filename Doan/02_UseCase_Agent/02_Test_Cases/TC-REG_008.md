# TC-FR01-08 - Xác thực Postcondition: Trạng thái tài khoản mới là "Hoạt động"

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-01 Đăng ký tài khoản |
| **Test Technique** | Use-case Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Đăng ký thành công bằng TC-FR01-01 hoặc dữ liệu hợp lệ tương tự.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Email | `status-check@gmail.com` |
| Mật khẩu | `Abcxyz@123` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Đăng ký tài khoản mới với Email `status-check@gmail.com`. | Tài khoản được tạo thành công, hệ thống hiển thị thông báo thành công và chuyển hướng sang trang **Đăng nhập**. | |
| 2 | Truy vấn Database hoặc dùng tài khoản Admin kiểm tra trạng thái tài khoản vừa tạo. | Trạng thái tài khoản là **Hoạt động (Active)**, không phải **Chờ xác thực** hoặc **Vô hiệu hóa**. | |
| 3 | Thử đăng nhập ngay bằng tài khoản vừa tạo. | Đăng nhập thành công ngay lập tức, xác nhận tài khoản không bị hạn chế truy cập. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web + Database |
| Trạng thái | Untested |
| Mã Bug liên kết |-|