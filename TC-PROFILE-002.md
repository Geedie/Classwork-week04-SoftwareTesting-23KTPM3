# TC-PROFILE-002: Cập nhật thông tin cá nhân thành công với dữ liệu hợp lệ

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Equivalence Partitioning (EP)

## Domain Analysis (EP / BVA)
- **Variable**: Tất cả các trường đầu vào (`name`, `phone`, `shipping_address`).
- **Coverage**:
  - **Họ Tên**: Phủ lớp tương đương hợp lệ **LH_NAME_01** (Chuỗi ký tự chữ có dấu/khoảng trắng, độ dài $1 \le L \le 100$).
  - **Số điện thoại**: Phủ lớp tương đương hợp lệ **LH_PHONE_01** (Số gồm 9 chữ số, bắt đầu bằng số từ 1-9).
  - **Địa chỉ giao hàng**: Phủ lớp tương đương hợp lệ **LH_ADD_01** (Chuỗi ký tự địa chỉ hợp lệ).

## Preconditions
- User đã đăng nhập và đang ở trang Profile.

## Test data
| Trường | Lớp tương đương phủ | Giá trị kiểm thử |
| :--- | :--- | :--- |
| Họ Tên | LH_NAME_01 | Nguyễn Văn A |
| Số điện thoại | LH_PHONE_01 | 987654321 |
| Địa chỉ giao hàng | LH_ADD_01 | 123 Đường ABC, Quận 1, TP. HCM |

## Test steps
1. Nhập Họ Tên: "Nguyễn Văn A".
2. Nhập Số điện thoại: "987654321".
3. Nhập Địa chỉ giao hàng: "123 Đường ABC, Quận 1, TP. HCM".
4. Bấm nút "Cập nhật".

## Expected result
- Hệ thống cập nhật thành công thông tin trên cơ sở dữ liệu.
- Hiển thị thông báo popup/alert: "Cập nhật thành công!".
- Thông tin mới hiển thị chính xác trên trang Profile.

## Status / Related bugs
Not Run / None
