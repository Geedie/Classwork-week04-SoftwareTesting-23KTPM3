# TC-COUPON-PW-002: Pairwise - Mã không tồn tại VÀ Chưa đăng nhập

## Requirement ID
FR-09

## Module / Test type / Technique
Checkout / Functional / Pairwise Testing

## Preconditions
- User chưa đăng nhập (Không có JWT Token) -> C4 = N
- Giỏ hàng có tổng tiền: 500,000 ₫

## Test data
| Field | Value |
| --- | --- |
| Mã giảm giá | KHACHHANGMOI (Mã hoàn toàn không tồn tại) -> C1 = N |

## Test steps
1. Do FR-08 chặn người dùng chưa đăng nhập vào trang Checkout, Test Case này phải được thực thi qua API (ví dụ: dùng Postman).
2. Gọi API áp dụng mã giảm giá (POST `/api/coupons/apply` hoặc tương đương) với payload chứa mã "KHACHHANGMOI".
3. Không gửi kèm JWT Token trong Header (hoặc gửi token không hợp lệ).

## Expected result
- Thất bại.
- Hệ thống ưu tiên chặn xác thực trước: Báo lỗi "Vui lòng đăng nhập" (không throw exception 500 ở backend vì cố gắng truy vấn DB khi user chưa có token).

## Status / Related bugs
Passed / None
