# TC-PROFILE-001: Xem thông tin cá nhân thành công

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Use Case Testing

## Domain Analysis (EP / BVA)
- **Variable**: Luồng cơ bản (Basic Flow) của chức năng Xem thông tin cá nhân.
- **Coverage**: 
  - Đăng nhập thành công và truy cập trang Profile.
  - Hiển thị đầy đủ các trường thông tin: `email`, `name`, `phone`, `shipping_address`, `orders` (Lịch sử đơn hàng).

## Preconditions
- User đã đăng nhập tài khoản thành công.
- User đang ở trang Home.

## Test data
Không có

## Test steps
1. Nhấp chọn liên kết hoặc nút điều hướng đến trang hồ sơ (Profile) trên thanh điều hướng.

## Expected result
- Giao diện chuyển sang trang Hồ sơ cá nhân thành công.
- Hiển thị đầy đủ thông tin cá nhân bao gồm: Email (bị vô hiệu hóa không cho sửa), Họ Tên, Số điện thoại và Địa chỉ giao hàng.
- Hiển thị danh sách Lịch sử đơn hàng của người dùng (nếu có).

## Status / Related bugs
Not Run / None
