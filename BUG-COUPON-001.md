Title: [BUG][Checkout] Tính sai lệch số tiền giảm và tổng thanh toán khi áp dụng mã loại percent (SAVE10)

## Found by Test Case
TC-COUPON-DTT-001

## Requirement liên quan
FR-09 (Công thức tính giảm giá loại percent: discount_amount = total × discount_value / 100)

## Severity / Priority
Critical / P1 (Lỗi tính toán sai số tiền gây thiệt hại nghiêm trọng)

## Environment
Browser: Chrome (Mặc định)
OS: Windows 11
URL: http://localhost:5173/checkout

## Steps to reproduce
1. Đăng nhập vào hệ thống với tài khoản hợp lệ.
2. Thêm sản phẩm vào giỏ hàng để tổng tiền đơn hàng là 6,000,000 ₫.
3. Chuyển đến trang Checkout.
4. Nhập mã giảm giá "SAVE10" vào ô mã giảm giá.
5. Bấm nút "Áp dụng".

## Expected result
- Số tiền giảm (Discount) được tính: 10% của 6,000,000 ₫ = **600,000 ₫**
- Tổng thanh toán cuối cùng (Final Amount) = 6,000,000 - 600,000 = **5,400,000 ₫**

## Actual result
Hệ thống tính toán hoàn toàn sai lệch:
- Số tiền giảm hiển thị là: **54,000,000 ₫**
- Tổng tiền hiển thị là: **60,000,000 ₫**
*(Lỗi có thể do tính toán nhầm phép nhân/chia, hoặc xử lý sai logic chuỗi/số thừa số 0)*

## Evidence
- (Thông tin do Tester báo cáo. Cần đính kèm Screenshot / Video khi upload lên hệ thống quản lý lỗi)
