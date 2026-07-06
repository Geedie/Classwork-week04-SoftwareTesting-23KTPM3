# TC-FR02-03 - Đăng nhập sai thông tin lần 1 (đếm sai < 3) (EX-02)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-02 Đăng nhập & Khóa tài khoản |
| **Test Technique** | State Transition Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Tài khoản `test@eshop.com` đang ở trạng thái **Active**.
- Bộ đếm đăng nhập sai liên tiếp = **0**.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Email | `test@eshop.com` |
| Password | `WrongPassword123!` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập Email `test@eshop.com` và Password sai `WrongPassword123!`. | Định dạng Email hợp lệ, không bị chặn ở Client. | |
| 2 | Bấm nút **"Đăng nhập"**. | Hệ thống xác thực thất bại, tăng bộ đếm đăng nhập sai liên tiếp lên **1**. Tài khoản vẫn ở trạng thái **Active** (chưa khóa vì số lần sai < 3). | |
| 3 | Quan sát thông báo lỗi. | Hệ thống hiển thị thông báo chung: **"Email hoặc Mật khẩu không chính xác. Vui lòng thử lại."** Không tiết lộ Email hay Password sai (BR-02). | |
| 4 | Quan sát điều hướng. | Người dùng được quay lại **Bước 1** của luồng chính (form đăng nhập) và có thể thử đăng nhập lại ngay. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|