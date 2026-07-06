# TC-FR02-05 - Cố gắng đăng nhập khi tài khoản đang trong thời gian khóa (EX-04)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-02 Đăng nhập & Khóa tài khoản |
| **Test Technique** | State Transition Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Tài khoản `test@eshop.com` đang ở trạng thái **Locked**.
- Tài khoản vẫn còn trong thời gian khóa 30 giây (ví dụ: mới khóa được 10 giây).

### Test Data

| Trường | Giá trị |
|--------|----------|
| Email | `test@eshop.com` |
| Password | `Correct123!` *(đúng mật khẩu)* |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập đúng Email và Password. | Định dạng hợp lệ, không bị chặn ở Client. | |
| 2 | Bấm nút **"Đăng nhập"** khi tài khoản vẫn còn bị khóa (< 30 giây). | Hệ thống kiểm tra trạng thái tài khoản trước, phát hiện đang **Locked** nên từ chối xử lý xác thực mật khẩu (không đối chiếu DB). Trạng thái tài khoản giữ nguyên **Locked**, thời gian khóa không thay đổi. | |
| 3 | Quan sát thông báo lỗi. | Hệ thống hiển thị: **"Tài khoản vẫn đang bị tạm khóa. Vui lòng đợi hết thời gian chờ."** | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|