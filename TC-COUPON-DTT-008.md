# TC-COUPON-DTT-008: Đã dùng hết lượt sử dụng mã

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Decision Table

## Preconditions
- User đã đăng nhập hợp lệ (test@eshop.com)
- User đang ở trang Checkout (Giỏ hàng có tổng tiền: 400,000 ₫)
- User đã sử dụng mã VIP100 trước đó 2 lần (ngưỡng max là 2)

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | VIP100 |

## Test steps
1. Tại trang Checkout, nhập mã "VIP100" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result
- Thất bại.
- Hệ thống hiển thị thông báo lỗi: "Bạn đã sử dụng hết số lần cho phép đối với mã giảm giá này."

## Status / Related bugs
Passed / None
