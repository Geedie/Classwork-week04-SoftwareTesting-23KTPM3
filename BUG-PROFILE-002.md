# [BUG][Profile][Mobile] Cập nhật thông tin từ Mobile App làm mất/xóa Địa chỉ giao hàng của người dùng

## Found by Test Case
TC-PROFILE-002, TC-PROFILE-007, TC-PROFILE-008

## Requirement liên quan
FR-PROFILE-04

## Severity / Priority
Critical / P1

## Environment
- OS: Android / iOS (Mobile App running on Expo)
- API URL: `http://<IP_LAN>:3000/api/users/me`
- Commit/Build: Development Build

## Steps to reproduce
1. Đăng nhập tài khoản trên ứng dụng Mobile.
2. Điều hướng tới màn hình **Profile** (Hồ sơ).
3. Nhập đầy đủ thông tin: Họ Tên, Số điện thoại hợp lệ (ví dụ: `987654321`) và Địa chỉ giao hàng (ví dụ: `123 Đường ABC, Quận 1`).
4. Nhấn nút **Cập nhật**.
5. Quay lại trang Home rồi vào lại trang Profile, hoặc kiểm tra cơ sở dữ liệu.

## Expected result
Hồ sơ được cập nhật thành công và Địa chỉ giao hàng được hiển thị đúng là `"123 Đường ABC, Quận 1"`.

## Actual result
- Hệ thống báo cập nhật thành công, tuy nhiên Địa chỉ giao hàng bị cập nhật thành giá trị rỗng hoặc `NULL` trong cơ sở dữ liệu.
- Trên giao diện sau khi tải lại, trường địa chỉ giao hàng bị trống.

## Evidence
- Tại file `frontend-mobile/App.js` dòng 302, payload gửi lên backend sử dụng khóa camelCase `shippingAddress`:
  ```javascript
  body: JSON.stringify({ name, phone, shippingAddress }),
  ```
- Tuy nhiên tại file `backend/server.js` dòng 119, API backend chỉ bóc tách biến snake_case `shipping_address` từ `req.body`:
  ```javascript
  const { name, shipping_address, phone, role } = req.body;
  ```
  Do lệch tên biến, `shipping_address` nhận giá trị `undefined` và truy vấn SQL ghi đè giá trị này thành `NULL` vào DB.
