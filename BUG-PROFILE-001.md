# [BUG][Profile] Không thể cập nhật số điện thoại Việt Nam bắt đầu bằng số 0

## Found by Test Case
TC-PROFILE-002, TC-PROFILE-007, TC-PROFILE-008

## Requirement liên quan
FR-PROFILE-04

## Severity / Priority
Major / P2

## Environment
- Browser: Google Chrome v120+
- Mobile OS: Android / iOS
- URL: `http://localhost:5173/profile` (Web) / App mobile
- Commit/Build: Development Build

## Steps to reproduce
1. Đăng nhập vào hệ thống và truy cập trang **Profile** (Hồ sơ).
2. Tại trường **Số điện thoại**, nhập một số điện thoại Việt Nam hợp lệ bắt đầu bằng số 0 (ví dụ: `0987654321`).
3. Điền các thông tin khác hợp lệ (Họ Tên, Địa chỉ).
4. Bấm nút **Cập nhật**.

## Expected result
Hệ thống cho phép cập nhật thông tin thành công và lưu số điện thoại `0987654321` vào cơ sở dữ liệu.

## Actual result
Hệ thống chặn không cho cập nhật và hiển thị alert thông báo lỗi:  
`"Số điện thoại không hợp lệ. Vui lòng nhập đúng 9-10 chữ số."`

## Evidence
- Đoạn mã kiểm tra ở frontend:
  ```javascript
  if (!/^[1-9][0-9]{8,9}$/.test(phone)) {
    alert("Số điện thoại không hợp lệ. Vui lòng nhập đúng 9-10 chữ số.");
    return;
  }
  ```
  Biểu thức chính quy `^[1-9]` bắt buộc ký tự đầu tiên phải từ 1 đến 9, do đó tự động loại bỏ tất cả số điện thoại bắt đầu bằng số `0` (vốn là đầu số mặc định của Việt Nam).
