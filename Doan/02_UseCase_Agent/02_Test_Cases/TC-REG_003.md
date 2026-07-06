# TC-FR01-03 - Email sai định dạng khi đăng ký (EX-01b)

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
| Họ tên | Trần Thị B |
| Email | `tranthib-gmail.com` *(thiếu ký tự @)* |
| Mật khẩu | `Abcxyz@123` |
| Xác nhận mật khẩu | `Abcxyz@123` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập Email sai định dạng `tranthib-gmail.com`, các trường còn lại hợp lệ. | Hệ thống ghi nhận dữ liệu nhập, chưa hiển thị lỗi. | |
| 2 | Bấm nút **"Đăng ký"**. | Hệ thống phát hiện Email không đúng cấu trúc `[User]@[Domain].[TLD]` (BR-02), hiển thị lỗi **"Email không đúng định dạng"** tại trường Email. | |
| 3 | Quan sát trạng thái hệ thống. | Không có tài khoản nào được tạo. Dữ liệu các trường khác được giữ nguyên, quay lại Bước 1 Main Flow. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|