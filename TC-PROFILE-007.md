# TC-PROFILE-007: Cập nhật thành công với số điện thoại có độ dài 9 chữ số và bắt đầu bằng số từ 1-9 (Biên trong dưới)

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Boundary Value Analysis (BVA)

## Domain Analysis (EP / BVA)
- **Variable**: Độ dài và ký tự bắt đầu của trường Số điện thoại (`phone`).
- **Coverage**:
  - **Số điện thoại**: Phủ lớp tương đương hợp lệ **LH_PHONE_01** - Biên trong dưới với độ dài gồm đúng 9 chữ số và bắt đầu bằng số nhỏ nhất trong tập hợp hợp lệ (số 1).
  - **Họ Tên & Địa chỉ**: Giữ ở các lớp hợp lệ (**LH_NAME_01**, **LH_ADD_01**).

## Preconditions
- User đã đăng nhập và đang ở trang Profile.

## Test data
| Trường | Lớp tương đương phủ / Biên | Giá trị kiểm thử |
| :--- | :--- | :--- |
| Họ Tên | LH_NAME_01 | Nguyễn Văn A |
| Số điện thoại | LH_PHONE_01 (Biên độ dài = 9, bắt đầu bằng 1) | 123456789 |
| Địa chỉ giao hàng | LH_ADD_01 | 123 Đường ABC, Quận 1, TP. HCM |

## Test steps
1. Nhập Họ Tên và Địa chỉ giao hàng hợp lệ.
2. Nhập số điện thoại gồm 9 chữ số, ký tự đầu tiên là 1: "123456789".
3. Bấm nút "Cập nhật".

## Expected result
- Hiển thị thông báo "Cập nhật thành công!".
- Thông tin mới được cập nhật chính xác trên hệ thống.

## Status / Related bugs
Not Run / None
