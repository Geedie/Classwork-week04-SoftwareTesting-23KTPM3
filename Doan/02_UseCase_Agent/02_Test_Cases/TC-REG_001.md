# TC-FR01-01 - Đăng ký tài khoản thành công với dữ liệu hợp lệ (Happy Path)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-01 Đăng ký tài khoản |
| **Test Technique** | Use-case Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Người dùng chưa đăng nhập và đang ở trang **Đăng ký tài khoản**.
- Email `nguyenvana@gmail.com` chưa tồn tại trên hệ thống.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Họ tên | Nguyễn Văn A |
| Email | `nguyenvana@gmail.com` |
| Mật khẩu | `Abcxyz@123` |
| Xác nhận mật khẩu | `Abcxyz@123` |

---

## 2. Các bước thực hiện (Execution Steps)

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập đầy đủ Họ tên, Email, Mật khẩu và Xác nhận mật khẩu theo Test Data. | Hệ thống ghi nhận dữ liệu nhập theo thời gian thực, không hiển thị lỗi. | |
| 2 | Bấm nút **"Đăng ký"**. | Hệ thống validate: Email đúng định dạng, Email chưa tồn tại, Mật khẩu đạt yêu cầu độ mạnh (BR-03), Mật khẩu xác nhận khớp. | |
| 3 | Chờ phản hồi từ hệ thống. | Hệ thống lưu tài khoản mới vào Database với trạng thái **Hoạt động**, hiển thị thông báo **"Đăng ký tài khoản thành công"**. | |
| 4 | Quan sát điều hướng. | Hệ thống tự động chuyển hướng người dùng sang trang **Đăng nhập**. | |

---

## 3. Nhật ký thực thi & Lịch sử (Execution Log)

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi (Tester) | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|