# TC-FR02-02 - Chặn submit khi Email sai định dạng (EX-01)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-02 Đăng nhập & Khóa tài khoản |
| **Test Technique** | State Transition Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Người dùng đang ở trang đăng nhập.
- Người dùng chưa được xác thực.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Email | `test-eshop.com` *(thiếu ký tự @)* |
| Password | Bất kỳ |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Nhập `test-eshop.com` vào ô **Email**. | Trường input chưa hiển thị lỗi ngay (chờ đến khi submit). | |
| 2 | Bấm nút **"Đăng nhập"**. | Trình duyệt (HTML5 Validation - BR-01) tự động chặn sự kiện submit, hiển thị cảnh báo lỗi định dạng ngay tại trường Email. Không có request nào được gửi lên Server. | |
| 3 | Kiểm tra **Network** tab trong DevTools. | Xác nhận không có API call `/login` nào được gửi đi. Trạng thái tài khoản và bộ đếm đăng nhập sai liên tiếp không thay đổi. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|