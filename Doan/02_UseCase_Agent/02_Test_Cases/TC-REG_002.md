# TC-FR01-02 - Bỏ trống trường bắt buộc khi đăng ký (EX-01a)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-01 Đăng ký tài khoản |
| **Test Technique** | Use-case Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Người dùng chưa đăng nhập và đang ở trang **Đăng ký tài khoản**.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Họ tên | *(để trống)* |
| Email | `test@gmail.com` |
| Mật khẩu | `Abcxyz@123` |
| Xác nhận mật khẩu | `Abcxyz@123` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Để trống trường **Họ tên**, nhập đầy đủ các trường còn lại hợp lệ. | Hệ thống ghi nhận dữ liệu nhập, chưa hiển thị lỗi (chờ submit). | |
| 2 | Bấm nút **"Đăng ký"**. | Hệ thống phát hiện trường **Họ tên** bị bỏ trống (BR-01), hiển thị lỗi **"Vui lòng nhập Họ Tên"** tại đúng trường. Giữ nguyên dữ liệu ở các trường còn lại. | |
| 3 | Quan sát trạng thái hệ thống. | Không có tài khoản nào được tạo trong Database. Người dùng vẫn ở lại trang Đăng ký (quay lại Bước 1 Main Flow). | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|