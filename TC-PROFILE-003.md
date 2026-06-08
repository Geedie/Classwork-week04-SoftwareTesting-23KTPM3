# TC-PROFILE-003: Cập nhật thất bại do để trống Họ Tên (Trường bắt buộc)

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Equivalence Partitioning & Boundary Value Analysis (BVA)

## Domain Analysis (EP / BVA)
- **Variable**: Trường Họ Tên (`name`).
- **Coverage**: 
  - **Họ Tên**: Phủ lớp không hợp lệ **LKH_NAME_01** (Chuỗi rỗng - Biên dưới ngoài với độ dài $L = 0$).
  - **Số điện thoại & Địa chỉ**: Giữ ở các lớp hợp lệ (**LH_PHONE_01**, **LH_ADD_01**) theo nguyên tắc đơn lỗi (Single-Fault Assumption).

## Preconditions
- User đã đăng nhập và đang ở trang Profile.

## Test data
| Trường | Lớp tương đương phủ | Giá trị kiểm thử |
| :--- | :--- | :--- |
| Họ Tên | LKH_NAME_01 (Biên L=0) | (Để trống) |
| Số điện thoại | LH_PHONE_01 | 987654321 |
| Địa chỉ giao hàng | LH_ADD_01 | 123 Đường ABC, Quận 1, TP. HCM |

## Test steps
1. Xóa toàn bộ ký tự trong ô Họ Tên.
2. Nhập Số điện thoại và Địa chỉ giao hàng hợp lệ.
3. Bấm nút "Cập nhật".

## Expected result
- Trình duyệt/Ứng dụng ngăn chặn việc gửi yêu cầu cập nhật lên server.
- Hiển thị cảnh báo yêu cầu người dùng điền thông tin vào trường Họ Tên (do thuộc tính HTML5 `required`).

## Status / Related bugs
Not Run / None
