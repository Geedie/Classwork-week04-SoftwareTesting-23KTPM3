# TC-COUPON-DTT-007: Áp dụng mã khi chưa đăng nhập

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Decision Table

## Preconditions
- User chưa đăng nhập (không có JWT Token)
- User đang ở trang Checkout (Giỏ hàng có tổng tiền: 400,000 ₫)

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | SAVE10 |

## Test steps
1. Do FR-08 chặn người dùng chưa đăng nhập vào trang Checkout, Test Case này phải được thực thi qua API (ví dụ: dùng Postman).
2. Gọi API áp dụng mã giảm giá (POST `/api/coupons/apply` hoặc tương đương) với payload chứa mã "SAVE10".
3. Không gửi kèm JWT Token trong Header (hoặc gửi token không hợp lệ).

## Expected result
- Thất bại.
- Hệ thống hiển thị thông báo lỗi: "Vui lòng đăng nhập để áp dụng mã giảm giá." hoặc chuyển hướng tới trang Đăng nhập.

## Status / Related bugs
Passed / None
