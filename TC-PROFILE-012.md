# TC-PROFILE-012: Hủy đơn hàng thành công trong Lịch sử đơn hàng

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Use Case Testing

## Domain Analysis (EP / BVA)
- **Variable**: Trạng thái đơn hàng (Order Status) được phép hủy trong lịch sử mua hàng.
- **Coverage**:
  - Hủy đơn hàng đang ở trạng thái hợp lệ: **pending** (Chờ xác nhận) hoặc **confirmed** (Đã xác nhận).

## Preconditions
- User đã đăng nhập và đang ở trang Profile.
- User có ít nhất một đơn hàng ở trạng thái Chờ xác nhận (pending) hoặc Đã xác nhận (confirmed) hiển thị trên màn hình.

## Test data
Không có

## Test steps
1. Quan sát phần "Lịch sử đơn hàng".
2. Tìm đơn hàng ở trạng thái "Chờ xác nhận" (pending) hoặc "Đã xác nhận" (confirmed).
3. Bấm nút "Hủy đơn" tương ứng trên dòng đơn hàng đó.

## Expected result
- Hiển thị thông báo alert: "Hủy đơn thành công!".
- Trạng thái của đơn hàng đó chuyển thành "Đã hủy" (canceled).
- Nút "Hủy đơn" của đơn hàng đó biến mất khỏi màn hình giao diện.

## Status / Related bugs
Not Run / None
