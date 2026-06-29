# TC-COUPON-DTT-003: Nhập mã coupon không tồn tại

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Decision Table

## Preconditions
- User đã đăng nhập hợp lệ (test@eshop.com)
- User đang ở trang Checkout (Giỏ hàng có tổng tiền: 400,000 ₫)

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | KHACHHANGMOI |

## Test steps
1. Tại trang Checkout, nhập mã "KHACHHANGMOI" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result
- Thất bại.
- Hệ thống hiển thị thông báo lỗi: "Mã giảm giá không tồn tại hoặc đã bị vô hiệu hóa."

## Status / Related bugs
Passed / None
