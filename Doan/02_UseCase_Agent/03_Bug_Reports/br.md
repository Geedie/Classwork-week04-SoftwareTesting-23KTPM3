# FR-02 — Đăng nhập & Khóa tài khoản

## Backend (`/api/login`)

### 8. Bộ đếm đăng nhập sai tăng 2 thay vì 1 (Vi phạm BR-03)

```js
const newAttempts = user.login_attempts + 2;
```

- Mỗi lần đăng nhập sai, bộ đếm tăng **2** thay vì **1**.
- Theo đặc tả (BR-03), tài khoản chỉ bị khóa sau **3 lần** đăng nhập sai liên tiếp.
- Với cách cài đặt hiện tại:
  - Lần sai thứ nhất: `0 → 2`
  - Lần sai thứ hai: `2 → 4`
- Tài khoản sẽ bị khóa chỉ sau **2 lần** đăng nhập sai thay vì **3 lần**.

---

### 9. Thời gian khóa tài khoản không đúng (Vi phạm BR-03)

```js
lockedUntil = new Date(Date.now() + 180000);
```

- `180000 ms` tương đương **3 phút**.
- Đặc tả yêu cầu thời gian khóa là **30 giây** (`30000 ms`).
- Hệ thống khóa tài khoản lâu hơn **6 lần** so với yêu cầu.

---

### 10. Không hash và so sánh mật khẩu an toàn

Hệ thống xác thực bằng cách so sánh trực tiếp:

```js
user.password === password
```

- Mật khẩu được so sánh dưới dạng **plain text**.
- Đây là hệ quả trực tiếp của lỗi **FR-01 Bug #3** (mật khẩu được lưu không mã hóa).
- Không sử dụng thuật toán hash như `bcrypt` hoặc tương đương.

---

### 11. Secret Key của JWT được hardcode trong mã nguồn

Ví dụ:

```js
const SECRET_KEY = "super_secret_key...";
```

- Secret Key được ghi trực tiếp trong source code.
- Không sử dụng biến môi trường (`.env`).
- Đây không phải lỗi nghiệp vụ của Use Case nhưng là một rủi ro bảo mật đáng chú ý liên quan đến cơ chế JWT (BR-04).

---

## Frontend (`Login.jsx`)

### 12. Trường Mật khẩu sử dụng `type="text"`

- Input mật khẩu được khai báo là:

```html
<input type="text">
```

- Đúng theo chuẩn bảo mật phải là:

```html
<input type="password">
```

Hệ quả:

- Mật khẩu hiển thị rõ trên màn hình khi người dùng nhập.
- Không đáp ứng chuẩn UX và bảo mật thông thường.

---

### 13. Trường Email sử dụng `type="text"` thay vì `type="email"`

- Input Email được khai báo:

```html
<input type="text">
```

- Đặc tả BR-01 yêu cầu:

```html
<input type="email">
```

Hệ quả:

- Browser không thực hiện HTML5 Email Validation.
- Trường hợp **EX-01** (Email sai định dạng được Browser tự động chặn submit) sẽ **không bao giờ xảy ra**.
- Người dùng có thể gửi Email sai định dạng lên Backend.

---

### 14. Frontend làm mất thông báo lỗi cụ thể từ Backend

```js
catch (err) {
    setError('Đăng nhập thất bại. Vui lòng kiểm tra lại.');
}
```

Mặc dù Backend trả về các thông báo khác nhau cho từng trường hợp:

- EX-02: Sai Email hoặc Mật khẩu.
- EX-03: Tài khoản vừa bị khóa.
- EX-04: Tài khoản vẫn đang trong thời gian khóa.

Frontend luôn hiển thị cùng một thông báo:

> "Đăng nhập thất bại. Vui lòng kiểm tra lại."

Hệ quả:

- Người dùng không biết:
  - Đăng nhập sai thông tin.
  - Tài khoản đã bị khóa.
  - Cần chờ bao lâu trước khi đăng nhập lại.

---

### 15. Tiêu đề trang sai

Trang đăng nhập hiển thị:

```html
<h2>Đăng Ký</h2>
```

Trong khi đúng phải là:

```html
<h2>Đăng Nhập</h2>
```

Đây là lỗi copy-paste từ trang Register.

---

### 16. Label trường Email ghi là "Username"

- Giao diện hiển thị:

```text
Username
```

- Tuy nhiên:
  - Dữ liệu được bind vào biến `email`.
  - Request gửi lên Backend cũng sử dụng trường `email`.

Hệ quả:

- Gây nhầm lẫn cho người dùng.
- Không ảnh hưởng đến luồng chức năng nhưng làm giảm tính nhất quán của giao diện.