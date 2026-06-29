# TC-COUPON-PW-004: Pairwise - Mã hết hạn VÀ Đã dùng hết lượt

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Pairwise Testing

## Preconditions
- User đã đăng nhập hợp lệ (test@eshop.com)
- Giỏ hàng có tổng tiền: 600,000 ₫ (Đủ ngưỡng)
- User đã dùng mã EXPIRED 1 lần trước đó (Max lượt là 1) -> C5 = N

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | EXPIRED (Mã đã quá ngày hết hạn) -> C2 = N |

## Test steps
1. Tại trang Checkout, nhập mã "EXPIRED" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result
- Thất bại.
- Hệ thống báo lỗi hợp lý (Hết hạn hoặc Hết lượt). Quá trình xử lý DB không bị lỗi hoặc mâu thuẫn trạng thái.

## Status / Related bugs
Passed / None
