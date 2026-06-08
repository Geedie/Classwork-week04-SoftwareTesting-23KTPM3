# TC-PROFILE-010: Cập nhật thành công khi để trống Địa chỉ giao hàng

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Equivalence Partitioning (EP)

## Domain Analysis (EP / BVA)
- **Variable**: Trường Địa chỉ giao hàng (`shipping_address`).
- **Coverage**:
  - **Địa chỉ giao hàng**: Phủ lớp tương đương hợp lệ **LH_ADD_02** (Chuỗi rỗng - do địa chỉ giao hàng là trường thông tin không bắt buộc).
  - **Họ Tên & Số điện thoại**: Giữ ở các lớp hợp lệ (**LH_NAME_01**, **LH_PHONE_01**).

## Preconditions
- User đã đăng nhập và đang ở trang Profile.

## Test data
| Trường | Lớp tương đương phủ | Giá trị kiểm thử |
| :--- | :--- | :--- |
| Họ Tên | LH_NAME_01 | Nguyễn Văn A |
| Số điện thoại | LH_PHONE_01 | 987654321 |
| Địa chỉ giao hàng | LH_ADD_02 | (Để trống) |

## Test steps
1. Nhập Họ Tên và Số điện thoại hợp lệ.
2. Xóa toàn bộ nội dung trong ô Địa chỉ giao hàng.
3. Bấm nút "Cập nhật".

## Expected result
- Hiển thị thông báo "Cập nhật thành công!".
- Thông tin địa chỉ được cập nhật thành rỗng và lưu thành công trên hệ thống.

## Status / Related bugs
Not Run / None
