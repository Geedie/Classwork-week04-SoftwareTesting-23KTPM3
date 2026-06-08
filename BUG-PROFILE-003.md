# [BUG][Profile][Mobile] Cho phép cập nhật Họ Tên trống (thiếu kiểm tra dữ liệu đầu vào ở Mobile)

## Found by Test Case
TC-PROFILE-003

## Requirement liên quan
FR-PROFILE-04

## Severity / Priority
Medium / P3

## Environment
- OS: Android / iOS (Mobile App running on Expo)
- API URL: `http://<IP_LAN>:3000/api/users/me`
- Commit/Build: Development Build

## Steps to reproduce
1. Đăng nhập vào ứng dụng Mobile và đi tới màn hình **Profile**.
2. Xóa sạch ký tự trong trường **Họ Tên**.
3. Nhập số điện thoại và địa chỉ hợp lệ.
4. Bấm nút **Cập nhật**.

## Expected result
Ứng dụng chặn lại không gửi yêu cầu và thông báo yêu cầu điền Họ Tên (hoặc backend trả về lỗi do Họ Tên là trường bắt buộc).

## Actual result
- Ứng dụng vẫn gửi API PUT lên backend thành công.
- Hiện popup "Cập nhật thành công!" và Họ Tên của người dùng bị lưu thành chuỗi rỗng `""` trong cơ sở dữ liệu.

## Evidence
- Trong file `frontend-mobile/App.js` hàm `handleUpdateProfile` (dòng 286-310) chỉ validate định dạng số điện thoại mà hoàn toàn không kiểm tra xem trường `name` có bị trống hay không trước khi gọi API:
  ```javascript
  const handleUpdateProfile = async () => {
    if (!/^[1-9][0-9]{8,9}$/.test(phone)) {
      Alert.alert(
        "Lỗi",
        "Số điện thoại không hợp lệ. Vui lòng nhập đúng 9-10 chữ số.",
      );
      return;
    }
    // Thiếu check: if (!name.trim()) { ... }
  ```
