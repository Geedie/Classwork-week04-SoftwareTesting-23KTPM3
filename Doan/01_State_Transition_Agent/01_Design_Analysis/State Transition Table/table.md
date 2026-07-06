# Bảng Chuyển Đổi Trạng Thái (State Transition Table)

| Trạng thái hiện tại | Sự kiện / Hành động | Trạng thái tiếp theo dự kiến | Phân loại |
|---------------------|---------------------|------------------------------|-----------|
| Active (đếm sai = 0/1) | Nhập sai định dạng email, submit | Active (không đổi — chặn ở client, không gửi server) | Hợp lệ |
| Active (đếm sai bất kỳ <3) | Đăng nhập đúng thông tin | Active (đếm sai reset về 0), nhận JWT | Hợp lệ |
| Active (đếm sai = 0 hoặc 1) | Đăng nhập sai thông tin | Active (đếm sai +1, vẫn <3) | Hợp lệ |
| Active (đếm sai = 2) | Đăng nhập sai thông tin (lần thứ 3) | Locked (đếm sai = 3, khóa 30s) | Hợp lệ |
| Locked (còn trong 30s) | Đăng nhập đúng thông tin | Locked (không đổi — hệ thống từ chối xử lý) | Không hợp lệ |
| Locked (còn trong 30s) | Đăng nhập sai thông tin | Locked (không đổi) | Không hợp lệ |
| Locked (còn trong 30s) | Nhập sai định dạng email | Locked (không đổi — chặn ở client trước) | Hợp lệ |
| Locked | Hết 30 giây (transition tự động, không phải action người dùng) | Locked-Expired (đếm sai giữ nguyên ≥3) | Hợp lệ |
| Locked-Expired | Đăng nhập đúng thông tin | Active (đếm sai reset về 0), nhận JWT | Hợp lệ |
| Locked-Expired | Đăng nhập sai thông tin | Locked (đếm sai +1, khóa lại 30s mới) | Hợp lệ (theo Giả định 2) |
| Locked-Expired | Nhập sai định dạng email | Locked-Expired (không đổi — chặn ở client) | Hợp lệ |
| Active | Nhập email tồn tại + sai password / email không tồn tại + password bất kỳ | Active (đếm sai +1, cùng một thông báo lỗi chung) | Hợp lệ (BR-02) |