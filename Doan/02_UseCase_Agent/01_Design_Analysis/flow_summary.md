# FR-01 Đăng ký tài khoản

## Tóm tắt cấu trúc Luồng

### Actor

- **Khách vãng lai (Guest)**

### Preconditions

- Người dùng đã truy cập trang **Đăng ký**.
- Người dùng chưa đăng nhập bất kỳ tài khoản nào.

### Postconditions

- Tài khoản mới được tạo với trạng thái **Hoạt động (Active)**.
- Hệ thống chuyển hướng người dùng về trang **Đăng nhập**.

---

## Main Flow (Luồng chính)

1. Người dùng nhập đầy đủ:
   - Họ tên
   - Email
   - Mật khẩu
   - Xác nhận mật khẩu
2. Nhấn nút **"Đăng ký"**.
3. Hệ thống thực hiện các bước kiểm tra:
   - Validate định dạng Email.
   - Kiểm tra Email chưa tồn tại.
   - Kiểm tra độ mạnh của Mật khẩu.
   - Kiểm tra Mật khẩu và Xác nhận mật khẩu khớp nhau.
4. Lưu thông tin người dùng vào Database.
5. Hiển thị thông báo đăng ký thành công.
6. Chuyển hướng sang trang **Đăng nhập**.

---

## Alternative Flow

- Không có (theo đặc tả).

---

## Exception Flow

### EX-01

- Trường bắt buộc bị bỏ trống.
- Hoặc Email sai định dạng.
- Liên quan: **BR-01**, **BR-02**.

### EX-02

- Email đã tồn tại trên hệ thống.

### EX-03

- Mật khẩu không đạt yêu cầu về độ mạnh.
- Liên quan: **BR-03**.

### EX-04

- Mật khẩu xác nhận không khớp.

---

## Các Postcondition cần xác minh thêm

- Mật khẩu phải được **mã hóa (hash)** trước khi lưu vào Database (**BR-04**).
- Trạng thái mặc định của tài khoản mới phải là **Hoạt động (Active)**.

---

## Các Precondition cần xác minh thêm

- Xác nhận hành vi của hệ thống khi người dùng **đã đăng nhập nhưng vẫn truy cập trang Đăng ký**.
