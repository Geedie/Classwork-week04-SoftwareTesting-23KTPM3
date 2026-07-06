# FR-01 — Đăng ký tài khoản

## Backend (`/api/register`)

### 1. Không có validate phía Server

- Không thực hiện bất kỳ kiểm tra dữ liệu nào ở Backend.
- Các trường hợp sau đều được insert trực tiếp vào Database:
  - Dữ liệu bắt buộc bị bỏ trống.
  - Email sai định dạng.
  - Mật khẩu yếu.
- Toàn bộ các trường hợp **EX-01** và **EX-03** chỉ được kiểm tra ở Client nên có thể dễ dàng bị bypass bằng **Postman** hoặc **DevTools**.

---

### 2. Không kiểm tra Email trùng (EX-02)

- Cột `email` trong bảng `users` không có ràng buộc **UNIQUE**.
- API không thực hiện truy vấn kiểm tra Email trước khi `INSERT`.
- Người dùng có thể đăng ký cùng một Email nhiều lần mà không bị từ chối.

---

### 3. Không hash mật khẩu (Vi phạm BR-04)

- Mật khẩu được lưu trực tiếp từ `req.body`.
- Password được lưu dưới dạng **plain text** trong Database.
- Đây là lỗ hổng bảo mật nghiêm trọng nhất của toàn bộ luồng đăng ký.

---

## Frontend (`Register.jsx`)

### 4. Thiếu trường "Xác nhận mật khẩu"

- Đặc tả yêu cầu:
  - Trường **Mật khẩu**
  - Trường **Xác nhận mật khẩu**
- Có luồng ngoại lệ **EX-04** khi hai trường không khớp.

Tuy nhiên:

- Form chỉ có **một** trường `password`.
- Không tồn tại trường **Confirm Password**.
- Do đó **EX-04 không thể xảy ra**, vì tính năng chưa được triển khai.

---

### 5. Regex kiểm tra mật khẩu bị sai (`flawedStrongPasswordRegex`)

```js
/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*\s)[A-Za-z\d\s]{8,}$/
```

#### Vấn đề 1

- Lookahead:

```regex
(?=.*\s)
```

- Regex yêu cầu mật khẩu **bắt buộc chứa khoảng trắng**.
- Trong khi đặc tả (**BR-03**) yêu cầu **ít nhất một ký tự đặc biệt** (`@$!%*?&`).

---

#### Vấn đề 2

Character class:

```regex
[A-Za-z\d\s]
```

- Chỉ cho phép:
  - Chữ cái
  - Chữ số
  - Khoảng trắng
- Không cho phép bất kỳ ký tự đặc biệt nào.

Do đó:

- Mật khẩu hợp lệ theo đặc tả như:

```text
Abcxyz@123
```

→ Bị từ chối.

Trong khi:

```text
Abcxyz 123
```

(có khoảng trắng nhưng không có ký tự đặc biệt)

→ Lại được chấp nhận.

Kết quả:

- Regex không đúng với BR-03.
- Thông báo lỗi ghi yêu cầu "ký tự đặc biệt" nhưng chính regex lại cấm mọi ký tự đặc biệt.

---

### 6. Không validate định dạng Email ở Client

- Trường Email sử dụng:

```html
type="text"
```

- Không sử dụng:
  - `type="email"`
  - Regex kiểm tra Email
  - HTML5 Email Validation

Hệ quả:

- Trường hợp **EX-01 (Email sai định dạng)** hoàn toàn không được xử lý ở Client.
- Toàn bộ việc kiểm tra phải phụ thuộc Backend.
- Tuy nhiên Backend cũng không validate (xem Bug #1), vì vậy Email sai định dạng vẫn được lưu vào Database.

---

### 7. Không hiển thị thông báo đăng ký thành công

Theo đặc tả:

1. Hiển thị thông báo **"Đăng ký thành công"**.
2. Sau đó mới chuyển sang trang **Đăng nhập**.

Thực tế trong code:

```js
navigate('/login')
```

- Hệ thống chuyển hướng ngay lập tức.
- Không hiển thị bất kỳ thông báo thành công nào trước khi redirect.
- Hành vi không đúng với yêu cầu của đặc tả.