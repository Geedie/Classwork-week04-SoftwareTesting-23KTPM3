# TC-PROFILE-006: Cập nhật thất bại do số điện thoại quá dài (Biên ngoài trên)

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Boundary Value Analysis (BVA)

## Preconditions
- User đã đăng nhập và đang ở trang Profile.

## Test data
| Trường | Lớp tương đương phủ / Biên | Giá trị kiểm thử |
| :--- | :--- | :--- |
| Họ Tên | LH_NAME_01 | Nguyễn Văn A |
| Số điện thoại | LKH_PHONE_03 (Biên độ dài = 11) | 98765432101 |
| Địa chỉ giao hàng | LH_ADD_01 | 123 Đường ABC, Quận 1, TP. HCM |

## Test steps
1. Nhập Họ Tên và Địa chỉ giao hàng hợp lệ.
2. Nhập số điện thoại gồm 11 chữ số: "98765432101".
3. Bấm nút "Cập nhật".

## Expected result
- Hiển thị thông báo lỗi: "Số điện thoại không hợp lệ. Vui lòng nhập đúng 9-10 chữ số."

## Status / Related bugs
Not Run / None
