# TC-FR01-04 - Đăng ký với Email đã tồn tại trên hệ thống (EX-02)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-01 Đăng ký tài khoản |
| **Test Technique** | Use-case Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Người dùng chưa đăng nhập và đang ở trang **Đăng ký tài khoản**.
- Email `existing@gmail.com` đã tồn tại trên hệ thống.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Họ tên | Lê Văn C |
| Email | `existing@gmail.com` |
| Mật khẩu | `Abcxyz@123` |
| Xác nhận mật khẩu | `Abcxyz@123` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập Email `existing@gmail.com` (đã tồn tại) cùng các trường còn lại hợp lệ. | Hệ thống ghi nhận dữ liệu, chưa hiển thị lỗi. | |
| 2 | Bấm nút **"Đăng ký"**. | Hệ thống kiểm tra Database, phát hiện Email đã tồn tại và hiển thị lỗi **"Email này đã được sử dụng. Vui lòng chọn email khác hoặc Đăng nhập."** | |
| 3 | Quan sát trạng thái hệ thống. | Không có tài khoản mới nào được tạo. Tài khoản hiện có không bị ảnh hưởng. Người dùng quay lại Bước 1 Main Flow. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|