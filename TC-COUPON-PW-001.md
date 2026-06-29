# TC-COUPON-PW-001: Pairwise - Mã hết hạn VÀ Đơn hàng chưa đủ ngưỡng

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Pairwise Testing

## Preconditions
- User đã đăng nhập hợp lệ (test@eshop.com)
- Giỏ hàng có tổng tiền: 50,000 ₫ (Ngưỡng của mã EXPIRED là 100,000 ₫) -> C3 = N

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | EXPIRED (Mã này đã hết hạn từ 2020) -> C2 = N |

## Test steps
1. Tại trang Checkout, nhập mã "EXPIRED" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result
- Thất bại.
- Backend xử lý đúng thứ tự ưu tiên lỗi mà không bị crash. (Hiển thị lỗi "Mã giảm giá đã hết hạn" hoặc "Đơn hàng chưa đạt giá trị tối thiểu" tùy vào logic chặn đầu tiên).

## Status / Related bugs
Passed / None
