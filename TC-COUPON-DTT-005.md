# TC-COUPON-DTT-005: Nhập mã coupon đã hết hạn sử dụng

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Decision Table

## Preconditions
- User đã đăng nhập hợp lệ (test@eshop.com)
- User đang ở trang Checkout (Giỏ hàng có tổng tiền: 200,000 ₫)

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | EXPIRED |

## Test steps
1. Tại trang Checkout, nhập mã "EXPIRED" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result
- Thất bại.
- Hệ thống hiển thị thông báo lỗi: "Mã giảm giá đã hết hạn sử dụng."

## Status / Related bugs
Passed / None
