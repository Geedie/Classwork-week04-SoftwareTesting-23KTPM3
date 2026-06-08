# TC-PROFILE-005: Cập nhật thất bại do số điện thoại quá ngắn (Biên ngoài dưới)

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Boundary Value Analysis (BVA)

## Domain Analysis (EP / BVA)
- **Variable**: Độ dài trường Số điện thoại (`phone`).
- **Coverage**:
  - **Số điện thoại**: Phủ lớp không hợp lệ **LKH_PHONE_02** - Biên ngoài dưới với độ dài gồm 8 chữ số (Bắt đầu bằng số từ 1-9, thiếu 1 số so với biên tối thiểu là 9 số).
  - **Họ Tên & Địa chỉ**: Giữ ở các lớp hợp lệ (**LH_NAME_01**, **LH_ADD_01**) theo nguyên tắc đơn lỗi (Single-Fault Assumption).

## Preconditions
- User đã đăng nhập và đang ở trang Profile.

## Test data
| Trường | Lớp tương đương phủ / Biên | Giá trị kiểm thử |
| :--- | :--- | :--- |
| Họ Tên | LH_NAME_01 | Nguyễn Văn A |
| Số điện thoại | LKH_PHONE_02 (Biên độ dài = 8) | 98765432 |
| Địa chỉ giao hàng | LH_ADD_01 | 123 Đường ABC, Quận 1, TP. HCM |

## Test steps
1. Nhập Họ Tên và Địa chỉ giao hàng hợp lệ.
2. Nhập số điện thoại gồm 8 chữ số: "98765432".
3. Bấm nút "Cập nhật".

## Expected result
- Hiển thị thông báo lỗi: "Số điện thoại không hợp lệ. Vui lòng nhập đúng 9-10 chữ số."

## Status / Related bugs
Not Run / None
