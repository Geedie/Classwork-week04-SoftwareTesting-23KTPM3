# TC-FR02-07 - Đăng nhập sai ngay sau khi hết thời gian khóa → bị khóa lại ngay lập tức

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-02 Đăng nhập & Khóa tài khoản |
| **Test Technique** | State Transition Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Tài khoản `test@eshop.com` đã hết thời gian khóa 30 giây.
- Bộ đếm đăng nhập sai liên tiếp vẫn = **3** (chưa được reset vì chưa có lần đăng nhập thành công nào).

### Test Data

| Trường | Giá trị |
|--------|----------|
| Email | `test@eshop.com` |
| Password | `WrongPassword123!` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Chờ đến khi thời gian khóa 30 giây kết thúc. | Hệ thống cho phép tài khoản nhận yêu cầu đăng nhập mới. | |
| 2 | Nhập sai Password rồi bấm **"Đăng nhập"**. | Hệ thống xác thực thất bại, tăng bộ đếm đăng nhập sai lên **4** (vẫn ≥ 3), ngay lập tức khóa lại tài khoản và thiết lập thời gian khóa mới là **30 giây**. | |
| 3 | Quan sát thông báo lỗi. | Hệ thống hiển thị: **"Tài khoản của bạn đã bị tạm khóa do nhập sai quá nhiều lần. Vui lòng thử lại sau 30 giây."** | |
| 4 | Kiểm tra dữ liệu hệ thống (DB/Cache). | Trạng thái tài khoản = **Locked**; thời điểm hết hạn khóa được cập nhật thành **Current Time + 30 giây** (không phải thời điểm khóa cũ). | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|