# Test Run - Sprint 1

**Ngày chạy:** 08/06/2026  
**Tester:** Phan Thị Hương Xuân (ID: 23127147)  
**Sprint/Release:** Sprint 1

## Kết quả thực thi cho Module Personal Profile Management (FR04)

| Test Case ID | Module | Tester | Result | Related Bug | Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC-PROFILE-001 | Profile | Hương Xuân | Pass | | Hiển thị đầy đủ thông tin cá nhân và lịch sử đơn hàng. |
| TC-PROFILE-002 | Profile | Hương Xuân | Fail | #BUG-PROFILE-001, #BUG-PROFILE-002 | Không nhập được số điện thoại VN bắt đầu bằng 0. Trên mobile bị xóa địa chỉ giao hàng khi cập nhật. |
| TC-PROFILE-003 | Profile | Hương Xuân | Fail | #BUG-PROFILE-003 | Trên Mobile app vẫn cho phép cập nhật Họ Tên trống mà không chặn lại. |
| TC-PROFILE-004 | Profile | Hương Xuân | Pass | | Hệ thống chặn và báo lỗi khi nhập SĐT bắt đầu bằng 0 đúng như mong muốn. |
| TC-PROFILE-005 | Profile | Hương Xuân | Pass | | Hệ thống báo lỗi SĐT không hợp lệ khi nhập 8 chữ số đúng như mong muốn. |
| TC-PROFILE-006 | Profile | Hương Xuân | Pass | | Hệ thống báo lỗi SĐT không hợp lệ khi nhập 11 chữ số đúng như mong muốn. |
| TC-PROFILE-007 | Profile | Hương Xuân | Fail | #BUG-PROFILE-002 | Web hoạt động tốt. Mobile bị lỗi xóa địa chỉ giao hàng. |
| TC-PROFILE-008 | Profile | Hương Xuân | Fail | #BUG-PROFILE-002 | Web hoạt động tốt. Mobile bị lỗi xóa địa chỉ giao hàng. |
| TC-PROFILE-009 | Profile | Hương Xuân | Pass | | Hệ thống chặn và báo lỗi SĐT không hợp lệ khi chứa ký tự chữ cái. |
| TC-PROFILE-010 | Profile | Hương Xuân | Fail | #BUG-PROFILE-002 | Web hoạt động tốt. Mobile bị lỗi xóa địa chỉ giao hàng. |
| TC-PROFILE-011 | Profile | Hương Xuân | Pass | | Ô nhập Email bị khóa (disabled) trên cả Web và Mobile. |
| TC-PROFILE-012 | Profile | Hương Xuân | Pass | | Hủy đơn hàng ở trạng thái Chờ xác nhận/Đã xác nhận hoạt động tốt. |

## Trạng thái tổng quan:
- **Tổng số test cases:** 12
- **Pass:** 7/12 (58.3%)
- **Fail:** 5/12 (41.7%)
- **Blocked:** 0/12 (0%)
- **Not Run:** 0/12 (0%)
