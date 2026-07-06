# TC-FR02-01 - Đăng nhập thành công với thông tin hợp lệ (Happy Path)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-02 Đăng nhập & Khóa tài khoản |
| **Test Technique** | State Transition Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Tài khoản `test@eshop.com` đã tồn tại.
- Trạng thái tài khoản là **Active**.
- Bộ đếm đăng nhập sai liên tiếp = **0**.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Email | `test@eshop.com` |
| Password | `Correct123!` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập Email `test@eshop.com` và Password `Correct123!` vào form đăng nhập. | Hệ thống validate định dạng email hợp lệ (HTML5), không hiển thị lỗi. | |
| 2 | Bấm nút **"Đăng nhập"**. | Hệ thống đối chiếu thông tin với DB, xác nhận chính xác. Đếm sai liên tiếp được reset về **0**. | |
| 3 | Chờ phản hồi từ hệ thống. | Hệ thống trả về JWT Token hợp lệ. Client lưu Token vào LocalStorage hoặc SessionStorage. | |
| 4 | Quan sát điều hướng. | Hệ thống chuyển hướng người dùng tới trang Dashboard (hoặc trang trước đó yêu cầu xác thực). | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết | - |