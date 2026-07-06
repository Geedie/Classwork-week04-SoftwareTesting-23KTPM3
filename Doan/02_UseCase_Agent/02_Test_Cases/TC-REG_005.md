# TC-FR01-05 - Mật khẩu không đạt yêu cầu độ mạnh (EX-03)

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
| Họ tên | Phạm Thị D |
| Email | `phamthid@gmail.com` |
| Mật khẩu | `abc123` *(thiếu chữ hoa, thiếu ký tự đặc biệt, chỉ 6 ký tự)* |
| Xác nhận mật khẩu | `abc123` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập mật khẩu yếu `abc123` vào cả hai trường **Mật khẩu** và **Xác nhận mật khẩu**, các trường còn lại hợp lệ. | Hệ thống ghi nhận dữ liệu, chưa hiển thị lỗi. | |
| 2 | Bấm nút **"Đăng ký"**. | Hệ thống phát hiện mật khẩu không thỏa BR-03 (thiếu tối thiểu 8 ký tự, thiếu chữ hoa, thiếu ký tự đặc biệt), hiển thị lỗi **"Mật khẩu phải tối thiểu 8 ký tự, bao gồm ít nhất 1 chữ hoa, 1 chữ thường, 1 chữ số và 1 ký tự đặc biệt."** | |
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