# TC-COUPON-PW-003: Pairwise - Đơn chưa đủ ngưỡng VÀ Đã dùng hết lượt

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Pairwise Testing

## Preconditions
- User đã đăng nhập hợp lệ (test@eshop.com)
- Giỏ hàng có tổng tiền: 200,000 ₫ (Ngưỡng mã là 300,000 ₫) -> C3 = N
- User đã dùng mã VIP100 2 lần trước đó (Max lượt là 2) -> C5 = N

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | VIP100 |

## Test steps
1. Tại trang Checkout, nhập mã "VIP100" vào ô mã giảm giá
2. Bấm nút "Áp dụng"

## Expected result
- Thất bại.
- Hệ thống kiểm tra an toàn và báo lỗi "Đơn hàng chưa đạt tối thiểu" hoặc "Bạn đã sử dụng hết lượt". Việc kiểm tra chéo không được phép cho mã vượt qua.

## Status / Related bugs
Passed / None
