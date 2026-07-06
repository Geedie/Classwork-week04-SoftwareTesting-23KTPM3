# TC-FR01-06 - Xác nhận mật khẩu không trùng khớp (EX-04)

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
| Họ tên | Hoàng Văn E |
| Email | `hoangvane@gmail.com` |
| Mật khẩu | `Abcxyz@123` |
| Xác nhận mật khẩu | `Abcxyz@124` *(khác 1 ký tự cuối)* |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập Mật khẩu và Xác nhận mật khẩu theo Test Data (không trùng nhau). | Hệ thống ghi nhận dữ liệu, chưa hiển thị lỗi. | |
| 2 | Bấm nút **"Đăng ký"**. | Hệ thống phát hiện hai trường mật khẩu không khớp, hiển thị lỗi **"Mật khẩu xác nhận không khớp. Vui lòng nhập lại."** | |
| 3 | Quan sát trạng thái hệ thống. | Không có tài khoản nào được tạo. Người dùng quay lại Bước 1 Main Flow. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|