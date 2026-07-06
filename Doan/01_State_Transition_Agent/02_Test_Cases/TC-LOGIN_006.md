# TC-FR02-06 - Đăng nhập thành công ngay sau khi hết thời gian khóa

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-02 Đăng nhập & Khóa tài khoản |
| **Test Technique** | State Transition Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Tài khoản `test@eshop.com` đã hết thời gian khóa 30 giây.
- Bộ đếm đăng nhập sai liên tiếp vẫn = **3**.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Email | `test@eshop.com` |
| Password | `Correct123!` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Chờ đến khi thời gian khóa 30 giây kết thúc. | Hệ thống không còn coi tài khoản là **Locked** khi có yêu cầu đăng nhập mới. | |
| 2 | Nhập đúng Email và Password, sau đó bấm **"Đăng nhập"**. | Hệ thống xác thực thành công, chuyển trạng thái tài khoản về **Active**, đồng thời reset bộ đếm đăng nhập sai liên tiếp về **0** (BR-03). | |
| 3 | Quan sát kết quả. | Hệ thống trả về JWT Token hợp lệ và chuyển hướng người dùng vào Dashboard. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|