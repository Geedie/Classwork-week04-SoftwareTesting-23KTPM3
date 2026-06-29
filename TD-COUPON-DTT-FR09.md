# Bảng Quyết Định (Decision Table) - FR-09: Mã Giảm Giá

## 1. Định nghĩa Điều kiện (Conditions) & Hành động (Actions)
*   **C1:** Mã tồn tại và active (`is_active = 1`)
*   **C2:** Còn hạn sử dụng (`expired_at > now`)
*   **C3:** Đủ ngưỡng đơn hàng (`>= min_order_amount`)
*   **C4:** Đã đăng nhập (JWT Token hợp lệ)
*   **C5:** Chưa dùng hết lượt (`uses < max_uses_per_user`)

*   **A1:** Áp dụng thành công
*   **A2:** Lỗi - Không tồn tại / Vô hiệu hóa
*   **A3:** Lỗi - Hết hạn
*   **A4:** Lỗi - Chưa đủ ngưỡng
*   **A5:** Lỗi - Chưa đăng nhập
*   **A6:** Lỗi - Đã dùng hết lượt

## 2. Bảng Quyết Định Thu Gọn (Collapsed Decision Table)

| Điều kiện (Conditions) | R1 | R2 | R3 | R4 | R5 | R6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **C1: Tồn tại & Active?** | Y | N | Y | Y | Y | Y |
| **C2: Còn hạn?**          | Y | - | N | Y | Y | Y |
| **C3: Đủ ngưỡng?**        | Y | - | - | N | Y | Y |
| **C4: Đã đăng nhập?**     | Y | - | - | - | N | Y |
| **C5: Chưa dùng hết?**    | Y | - | - | - | - | N |
| **Hành động (Actions)**   |   |   |   |   |   |   |
| **A1: Thành công**        | X |   |   |   |   |   |
| **A2: Lỗi không tồn tại** |   | X |   |   |   |   |
| **A3: Lỗi hết hạn**       |   |   | X |   |   |   |
| **A4: Lỗi chưa đủ ngưỡng**|   |   |   | X |   |   |
| **A5: Lỗi chưa đăng nhập**|   |   |   |   | X |   |
| **A6: Lỗi hết lượt**      |   |   |   |   |   | X |
