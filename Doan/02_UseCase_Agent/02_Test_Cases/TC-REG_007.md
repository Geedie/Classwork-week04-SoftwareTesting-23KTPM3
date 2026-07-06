# TC-FR01-07 - Xác thực Postcondition: Mật khẩu được mã hóa trước khi lưu DB (BR-04)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-01 Đăng ký tài khoản |
| **Test Technique** | Use-case Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Đăng ký thành công bằng TC-FR01-01 hoặc dữ liệu hợp lệ tương tự.
- Tester có quyền truy cập trực tiếp Database của môi trường kiểm thử.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Email | `security-check@gmail.com` |
| Mật khẩu | `SecurePass@99` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Đăng ký tài khoản mới với mật khẩu `SecurePass@99`. | Tài khoản được tạo thành công và hệ thống hiển thị thông báo đăng ký thành công. | |
| 2 | Truy vấn bảng **Users** trong Database, kiểm tra giá trị cột lưu mật khẩu. | Giá trị lưu trong Database **không phải** chuỗi `SecurePass@99` gốc mà là chuỗi đã được băm (hash) một chiều theo BR-04, không thể suy ngược về mật khẩu ban đầu. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Backend / Database |
| Trạng thái | Untested |
| Mã Bug liên kết |-|