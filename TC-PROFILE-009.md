# TC-PROFILE-009: Cập nhật thất bại do số điện thoại chứa chữ cái hoặc ký tự đặc biệt

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Equivalence Partitioning (EP)

## Domain Analysis (EP / BVA)
- **Variable**: Kiểu ký tự của trường Số điện thoại (`phone`).
- **Coverage**:
  - **Số điện thoại**: Phủ lớp không hợp lệ **LKH_PHONE_04** (Chứa chữ cái và ký tự đặc biệt, vi phạm điều kiện chỉ gồm các chữ số từ 0-9 của Regex `[0-9]`).
  - **Họ Tên & Địa chỉ**: Giữ ở các lớp hợp lệ (**LH_NAME_01**, **LH_ADD_01**) theo nguyên tắc đơn lỗi (Single-Fault Assumption).

## Preconditions
- User đã đăng nhập và đang ở trang Profile.

## Test data
| Trường | Lớp tương đương phủ | Giá trị kiểm thử |
| :--- | :--- | :--- |
| Họ Tên | LH_NAME_01 | Nguyễn Văn A |
| Số điện thoại | LKH_PHONE_04 | 9876543abc |
| Địa chỉ giao hàng | LH_ADD_01 | 123 Đường ABC, Quận 1, TP. HCM |

## Test steps
1. Nhập Họ Tên và Địa chỉ giao hàng hợp lệ.
2. Nhập số điện thoại chứa chữ cái: "9876543abc".
3. Bấm nút "Cập nhật".

## Expected result
- Hiển thị thông báo lỗi: "Số điện thoại không hợp lệ. Vui lòng nhập đúng 9-10 chữ số."

## Status / Related bugs
Not Run / None
