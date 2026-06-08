# TC-PROFILE-004: Cập nhật thất bại do số điện thoại bắt đầu bằng chữ số 0

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Equivalence Partitioning (EP)

## Domain Analysis (EP / BVA)
- **Variable**: Trường Số điện thoại (`phone`).
- **Coverage**: 
  - **Số điện thoại**: Phủ lớp không hợp lệ **LKH_PHONE_01** (Số điện thoại bắt đầu bằng chữ số 0, vi phạm ký tự bắt đầu của Regex `/^[1-9]/`).
  - **Họ Tên & Địa chỉ**: Giữ ở các lớp hợp lệ (**LH_NAME_01**, **LH_ADD_01**) theo nguyên tắc đơn lỗi (Single-Fault Assumption).

## Preconditions
- User đã đăng nhập và đang ở trang Profile.

## Test data
| Trường | Lớp tương đương phủ | Giá trị kiểm thử |
| :--- | :--- | :--- |
| Họ Tên | LH_NAME_01 | Nguyễn Văn A |
| Số điện thoại | LKH_PHONE_01 | 0987654321 |
| Địa chỉ giao hàng | LH_ADD_01 | 123 Đường ABC, Quận 1, TP. HCM |

## Test steps
1. Nhập Họ Tên và Địa chỉ giao hàng hợp lệ.
2. Nhập số điện thoại bắt đầu bằng chữ số 0: "0987654321".
3. Bấm nút "Cập nhật".

## Expected result
- Hệ thống không gửi yêu cầu cập nhật và hiển thị thông báo lỗi: "Số điện thoại không hợp lệ. Vui lòng nhập đúng 9-10 chữ số."
*(Lưu ý: Do quy định regex của SUT là `/^[1-9][0-9]{8,9}$/` nên không chấp nhận chữ số 0 ở đầu).*

## Status / Related bugs
Not Run / None
