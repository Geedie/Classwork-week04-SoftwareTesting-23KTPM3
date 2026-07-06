# TC-FR02-04 - Tài khoản bị khóa sau 3 lần đăng nhập sai liên tiếp (EX-03)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-02 Đăng nhập & Khóa tài khoản |
| **Test Technique** | State Transition Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Tài khoản `test@eshop.com` đang ở trạng thái **Active**.
- Bộ đếm đăng nhập sai liên tiếp = **2** (đã đăng nhập sai 2 lần trước đó).

### Test Data

| Trường | Giá trị |
|--------|----------|
| Email | `test@eshop.com` |
| Password | `WrongPassword123!` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập Email `test@eshop.com` và Password sai lần thứ 3 liên tiếp. | Định dạng Email hợp lệ, không bị chặn ở Client. | |
| 2 | Bấm nút **"Đăng nhập"**. | Hệ thống xác thực thất bại, bộ đếm đăng nhập sai liên tiếp tăng lên **3**. Hệ thống phát hiện đạt ngưỡng, chuyển trạng thái tài khoản sang **Locked** và thiết lập thời gian khóa **30 giây** kể từ thời điểm hiện tại. | |
| 3 | Quan sát thông báo lỗi. | Hệ thống hiển thị thông báo: **"Tài khoản của bạn đã bị tạm khóa do nhập sai quá nhiều lần. Vui lòng thử lại sau 30 giây."** | |
| 4 | Kiểm tra dữ liệu hệ thống (DB/Cache). | Xác nhận trạng thái tài khoản = **Locked** và thời điểm hết hạn khóa = **Current Time + 30 giây**. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|