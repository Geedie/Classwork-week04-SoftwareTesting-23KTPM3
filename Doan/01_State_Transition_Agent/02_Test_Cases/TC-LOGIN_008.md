# TC-FR02-08 - Xác thực Server tự validate định dạng Email khi bỏ qua Client (Edge Case / Không hợp lệ)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-02 Đăng nhập & Khóa tài khoản |
| **Test Technique** | State Transition Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Tài khoản `test@eshop.com` đang ở trạng thái **Active**.
- Tester gọi trực tiếp API `/login` bằng Postman hoặc cURL, bỏ qua validate HTML5 phía Client.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Request Body | `{"email":"test-eshop.com","password":"Correct123!"}` |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Gửi request `POST /login` với Email sai định dạng, bỏ qua UI. | **Cần xác nhận với BA/Dev.** Đặc tả hiện tại (BR-01) chỉ quy định validate ở Client, chưa nêu rõ Server có validate lại định dạng Email hay không. | |
| 2 | Quan sát HTTP Status Code và Response Body. | Nếu Server có validate: trả về **HTTP 400**, thông báo Email không đúng định dạng, không tăng bộ đếm đăng nhập sai, trạng thái tài khoản không đổi. Nếu Server không validate: ghi nhận đây là **Bug** cần báo cáo. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | API / Postman |
| Trạng thái | Untested |
| Mã Bug liên kết |-*(điền nếu Server không validate và cho phép request đi qua)* |