# Test Design - Pairwise Testing cho FR-09 (Mã Giảm Giá)

## 1. Mục đích
Mặc dù Bảng quyết định thu gọn (Collapsed Decision Table) đã phủ các nhánh logic chính, nhưng nó bỏ qua một số tổ hợp điều kiện "Negative" (nhiều lỗi cùng xảy ra). Kỹ thuật **Pairwise Testing** (Kiểm thử theo cặp) được áp dụng bổ sung để đảm bảo bất kỳ cặp lỗi nào cũng xuất hiện cùng nhau ít nhất 1 lần, giúp phát hiện các lỗi do kiểm tra sai thứ tự hoặc crash hệ thống.

## 2. Xác định các Biến số và Giá trị
Dựa vào 5 điều kiện của FR-09:
*   **C1 (Mã tồn tại & Active):** Y (Có), N (Không)
*   **C2 (Còn hạn sử dụng):** Y (Có), N (Không)
*   **C3 (Đủ ngưỡng đơn hàng):** Y (Có), N (Không)
*   **C4 (Đã đăng nhập):** Y (Có), N (Không)
*   **C5 (Chưa dùng hết lượt):** Y (Có), N (Không)

## 3. Tổ hợp Pairwise (Tập trung vào nhánh Negative)
Áp dụng Pairwise cho các trường hợp mang nguy cơ cao, chúng ta lọc ra 4 tổ hợp đặc thù (các cặp điều kiện N - N) để bổ sung vào bộ Test Case:

| Mã TC | C1 | C2 | C3 | C4 | C5 | Ghi chú (Các cặp lỗi được cover) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **TC-COUPON-PW-001** | Y | N | N | Y | Y | Mã hết hạn (C2=N) VÀ Chưa đủ ngưỡng (C3=N) |
| **TC-COUPON-PW-002** | N | Y | Y | N | Y | Mã không tồn tại (C1=N) VÀ Chưa đăng nhập (C4=N) |
| **TC-COUPON-PW-003** | Y | Y | N | Y | N | Chưa đủ ngưỡng (C3=N) VÀ Hết lượt (C5=N) |
| **TC-COUPON-PW-004** | Y | N | Y | Y | N | Mã hết hạn (C2=N) VÀ Hết lượt (C5=N) |

## 4. Dữ liệu Test Data tương ứng
*   **TC-PW-001:** Dùng mã `EXPIRED`, đơn hàng `< 100,000 ₫`.
*   **TC-PW-002:** Dùng mã `KHACHHANGMOI` (không có thật), truy cập qua API (không JWT).
*   **TC-PW-003:** Dùng mã `VIP100`, đơn hàng `< 300,000 ₫`, user đã dùng 2 lần.
*   **TC-PW-004:** Dùng mã `EXPIRED`, đơn hàng `>= 100,000 ₫`, user đã dùng 1 lần.
