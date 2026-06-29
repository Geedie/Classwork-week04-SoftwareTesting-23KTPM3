# TC-COUPON-DTT-002: Áp dụng thành công mã số tiền cố định (fixed)

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Decision Table

## Preconditions
- User đã đăng nhập hợp lệ (test@eshop.com)
- User đang ở trang Checkout (Giỏ hàng có tổng tiền: 600,000 ₫)
- Số lần đã sử dụng mã BIGBUY trước đó: 0

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | BIGBUY |

## Test steps
1. Tại trang Checkout, nhập mã "BIGBUY" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result
- Áp dụng thành công.
- Số tiền giảm hiển thị: 50,000 ₫.
- Tổng thanh toán tính lại: 550,000 ₫.

## Status / Related bugs
Passed / None
