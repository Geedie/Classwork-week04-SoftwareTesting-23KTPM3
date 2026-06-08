# TC-PROFILE-011: Kiểm tra trường Email bị vô hiệu hóa (không cho phép sửa)

## Requirement ID
FR-PROFILE-04

## Module / Test type / Technique
Profile / Functional / Use Case Testing

## Domain Analysis (EP / BVA)
- **Variable**: Trạng thái thuộc tính của trường Email.
- **Coverage**: 
  - Trường Email là trường chỉ đọc (Read-only / Disabled). Phủ ràng buộc nghiệp vụ hệ thống (Email là định danh duy nhất không được phép thay đổi).

## Preconditions
- User đã đăng nhập và đang ở trang Profile.

## Test data
Không có

## Test steps
1. Nhấp chuột vào ô nhập Email.
2. Cố gắng xóa hoặc nhập thêm ký tự mới vào ô nhập Email.

## Expected result
- Con trỏ văn bản không xuất hiện trong ô nhập Email.
- Người dùng không thể thay đổi hay sửa đổi nội dung ô Email (trường có thuộc tính `disabled` hoặc `editable={false}`).

## Status / Related bugs
Not Run / None
