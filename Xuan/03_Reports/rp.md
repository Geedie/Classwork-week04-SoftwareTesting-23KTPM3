# Báo cáo tổng hợp nhóm 

## 1. Tổng quan Test Cases (TCs)

- **Tổng số TCs nhóm đã tạo:** **27 TCs**
- **Phân bổ theo thành viên:** Toàn bộ 27 TCs hiện tại được thực hiện bởi AI Assistant đại diện cho nhóm. (Có thể phân bổ lại tên thành viên thực tế tùy theo công việc của nhóm).

## 2. Độ bao phủ của Test Cases (TC Coverage)

**Theo Yêu cầu chức năng (Feature Requirement):**

- **FR-04** (Quản lý hồ sơ cá nhân): 7 TCs
- **FR-08** (Checkout / Thanh toán): 4 TCs
- **FR-09** (Coupon / Mã giảm giá): 13 TCs
- **FR-10** (Order State / Trạng thái đơn hàng): 3 TCs

**Theo Kỹ thuật thiết kế kiểm thử (Test Design Techniques):**

- **EP (Equivalence Partitioning):** 4 TCs *(Áp dụng cho validate dữ liệu hồ sơ FR-04)*
- **BVA (Boundary Value Analysis):** 3 TCs *(Áp dụng cho giới hạn số điện thoại FR-04)*
- **DT (Decision Table):** 9 TCs *(Áp dụng cho logic mã giảm giá FR-09)*
- **PT/PW (Pairwise Testing):** 4 TCs *(Áp dụng cho tổ hợp lỗi mã giảm giá FR-09)*
- **ST (State Transition):** 3 TCs *(Áp dụng cho vòng đời đơn hàng FR-10)*
- **UC (Use Case):** 4 TCs *(Áp dụng cho luồng thanh toán Checkout FR-08)*

## 3. Trạng thái thực thi Test Cases (Status)

- **Tổng số TCs Passed (Thành công):** **23**
- **Tổng số TCs Failed (Thất bại / Có lỗi):** **4**
  - *Danh sách TC Failed:* TC-CHECKOUT-UC-001, TC-CHECKOUT-UC-002, TC-COUPON-DTT-001, TC-ORDER-STT-003.

---

## 4. Báo cáo Lỗi (Bug Reports)

- **Tổng số Bugs nhóm đã tìm được:** **4 Bugs**
- **Phân bổ theo thành viên:** Toàn bộ 4 Bugs được tìm thấy thông qua kịch bản kiểm thử của AI Assistant (Có thể phân bổ lại cho các thành viên thực hiện chạy test).

## 5. Độ bao phủ của Bugs (Bug Coverage)

**Theo Yêu cầu chức năng (Feature Requirement):**

- **FR-08 (Thanh toán):** 2 Bugs
  - *Mô tả lỗi chính:* Giỏ hàng không tự động làm trống sau khi thanh toán thành công.
- **FR-09 (Mã giảm giá):** 2 Bugs
  - *Mô tả lỗi chính:* Sai công thức tính toán số tiền giảm giá (tính sai % hoặc fixed) dẫn đến tính sai tổng tiền.
- **FR-10 (Trạng thái đơn hàng):** 1 Bug
  - *Mô tả lỗi chính:* User vẫn thấy nút Hủy và tự hủy được đơn hàng khi đang ở trạng thái `shipping`

**Theo Mức độ nghiêm trọng (Severity):**

- **High (Nghiêm trọng cao):** **4/4 Bugs**
  - *Lý do:* Tất cả các lỗi đều liên quan trực tiếp tới luồng thanh toán (tính sai tiền), quản lý giỏ hàng, và sai lệch quy trình vòng đời của hệ thống. Đây là các lỗi chặn (blocker) hoặc có nguy cơ gây thiệt hại nghiêm trọng nếu phát hành thực tế.
