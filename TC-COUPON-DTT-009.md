# TC-COUPON-DTT-009: Áp dụng mã lần thứ 2 hợp lệ (nếu mã cho phép >1 lần)

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Decision Table

## Preconditions
- User đã đăng nhập hợp lệ (test@eshop.com)
- User đang ở trang Checkout (Giỏ hàng có tổng tiền: 400,000 ₫)
- User đã sử dụng mã VIP100 trước đó 1 lần (ngưỡng max là 2)

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | VIP100 |

## Test steps
1. Tại trang Checkout, nhập mã "VIP100" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result
- Áp dụng thành công.
- Số tiền giảm hiển thị: 100,000 ₫.
- Tổng thanh toán tính lại: 300,000 ₫.

## Status / Related bugs
Passed / None
