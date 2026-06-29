# TC-COUPON-DTT-001: Áp dụng thành công mã phần trăm (percent)

## Requirement ID

FR-09

## Module / Test type / Technique

Checkout / Functional / Decision Table

## Preconditions

- User đã đăng nhập hợp lệ (test@eshop.com)
- User đang ở trang Checkout (Giỏ hàng có tổng tiền: 6,000,000 ₫)
- Số lần đã sử dụng mã SAVE10 trước đó: 0

## Test data

| Field          | Value  |
| -------------- | ------ |
| Mã giảm giá | SAVE10 |

## Test steps

1. Tại trang Checkout, nhập mã "SAVE10" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result

- Áp dụng thành công.
- Số tiền giảm hiển thị: 600,000 ₫.
- Tổng thanh toán tính lại: 5,400,000 ₫.

## Status / Related bugs

Failed / [BUG-COUPON-001](../bug_reports/BUG-COUPON-001.md)