# TC-FR01-09 - [Edge case] Truy cập trang Đăng ký khi đã đăng nhập (Precondition Failure)

## 1. Thông tin chung (Metadata)

| Thuộc tính | Giá trị |
|------------|----------|
| **Feature / Module** | FR-01 Đăng ký tài khoản |
| **Test Technique** | Use-case Testing |
| **Author** | *Minh Đoàn* |

### Pre-conditions

- Người dùng đã đăng nhập thành công và có JWT Token hợp lệ.

### Test Data

| Trường | Giá trị |
|--------|----------|
| Test Data | Không cần dữ liệu form, chỉ cần trạng thái phiên đăng nhập hiện có. |

---

## 2. Các bước thực hiện

| Bước | Hành động | Kết quả mong đợi | Trạng thái thực tế |
|------|-----------|------------------|--------------------|
| 1 | Trong khi đang đăng nhập, truy cập trực tiếp URL của trang **Đăng ký tài khoản**. | **[Cần xác nhận với BA/Dev]** Đặc tả chỉ yêu cầu precondition là người dùng chưa đăng nhập, chưa mô tả hành vi khi vi phạm điều kiện này. | |
| 2 | Quan sát phản hồi của hệ thống. | Kỳ vọng hợp lý: hệ thống tự động chuyển hướng người dùng khỏi trang Đăng ký (ví dụ về Dashboard), không cho phép tạo tài khoản mới khi đang có phiên đăng nhập. Nếu vẫn cho phép truy cập và đăng ký bình thường thì cần báo cáo để BA xác nhận đây là hành vi mong muốn hay lỗ hổng nghiệp vụ. | |

---

## 3. Nhật ký thực thi & Lịch sử

| Thuộc tính | Giá trị |
|------------|----------|
| Ngày thực thi | `[YYYY-MM-DD]` |
| Người thực thi | *Minh Đoàn* |
| Môi trường | Frontend Web |
| Trạng thái | Untested |
| Mã Bug liên kết |-|