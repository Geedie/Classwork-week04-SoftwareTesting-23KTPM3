# TC-COUPON-DTT-006: Tổng đơn hàng chưa đạt giá trị tối thiểu

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Decision Table

## Preconditions
- User đã đăng nhập hợp lệ (test@eshop.com)
- User đang ở trang Checkout
- Giỏ hàng có tổng tiền: 250,000 ₫ (Ngưỡng của mã là 300,000 ₫)

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | SAVE10 |

## Test steps
1. Tại trang Checkout, nhập mã "SAVE10" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result
- Thất bại.
- Hệ thống hiển thị thông báo lỗi: "Đơn hàng chưa đạt giá trị tối thiểu để áp dụng mã này."

## Status / Related bugs
Passed / None
