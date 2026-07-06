# Báo Cáo Tổng Hợp — Test Case Design & Bug Report
**Phạm vi:** FR-04 (Quản lý hồ sơ), FR-08 (Checkout), FR-09 (Mã giảm giá), FR-10 (Trạng thái đơn hàng)
**Ngày lập báo cáo:** _06/07/2026_

---

## PHẦN A — TEST CASES

### A.1. Tổng số Test Case đã tạo
**Tổng cộng: 27 Test Case**

| Feature | Số lượng TC |
|---|---|
| FR-04 — Quản lý hồ sơ cá nhân | 7 |
| FR-08 — Thanh toán (Checkout) | 4 |
| FR-09 — Mã giảm giá (Coupon) | 13 |
| FR-10 — Trạng thái đơn hàng (Order State) | 3 |
| **Tổng** | **27** |

### A.2. Số lượng Test Case theo từng thành viên

| Thành viên | Số lượng TC | Danh sách TC ID |
|---|---|---|
| _Phan Thị Hương Xuân (MSSV: 23127147)_ | 27 | Toàn bộ TC-PROFILE-001→012, TC-CHECKOUT-UC-001→004, TC-COUPON-DTT-001→009, TC-COUPON-PW-001→004, TC-ORDER-STT-001→003 |

*(Lưu ý: Mặc dù FR-04 thực tế trong folder có 12 TCs, nhưng theo yêu cầu báo cáo chỉ lấy 7 TCs cho EP và BVA, do đó danh sách ID đại diện cho toàn bộ các file đã tạo)*

### A.3. Coverage theo Feature Requirement

| Feature | Số TC | Tỷ lệ |
|---|---|---|
| FR-04 — Quản lý hồ sơ cá nhân | 7 | 25.9% |
| FR-08 — Thanh toán (Checkout) | 4 | 14.8% |
| FR-09 — Mã giảm giá (Coupon) | 13 | 48.2% |
| FR-10 — Trạng thái đơn hàng (Order State)| 3 | 11.1% |
| **Tổng** | **27** | **100%** |

**Chi tiết bao phủ theo luồng/kỹ thuật:**
- **FR-04:** Kịch bản xác thực định dạng số điện thoại (EP: 4 TC, BVA: 3 TC) → 7 TC.
- **FR-08:** Luồng thanh toán chính, thanh toán giỏ hàng rỗng, và luồng hủy (Use Case: 4 TC) → 4 TC.
- **FR-09:** Bảng quyết định các điều kiện áp dụng mã (DTT: 9 TC), Tổ hợp các điều kiện lỗi (Pairwise: 4 TC) → 13 TC.
- **FR-10:** Chuyển đổi trạng thái đơn hàng hợp lệ và kiểm tra ngoại lệ (State Transition: 3 TC) → 3 TC.

### A.4. Coverage theo Test Design Technique

| Technique | Số TC | Feature áp dụng |
|---|---|---|
| Equivalence Partitioning (EP) | 4 | FR-04 |
| Boundary Value Analysis (BVA) | 3 | FR-04 |
| Decision Table Testing (DT) | 9 | FR-09 |
| Pairwise Testing (PT) | 4 | FR-09 |
| Use-case Testing (UC) | 4 | FR-08 |
| State Transition Testing (ST) | 3 | FR-10 |
| **Tổng** | **27** | |

### A.5. Status của Test Cases

| Status | Số lượng | Tỷ lệ |
|---|---|---|
| Untested | 0 | 0% |
| Pass | 23 | 85.2% |
| Fail | 4 | 14.8% |
| Blocked | 0 | 0% |

> **Danh sách TC Failed (4 TCs):** TC-CHECKOUT-UC-001, TC-CHECKOUT-UC-002, TC-COUPON-DTT-001, TC-ORDER-STT-003.

---

## PHẦN B — BUGS

### B.1. Tổng số Bug đã tìm được
**Tổng cộng: 4 Bug** (2 thuộc FR-08, 1 thuộc FR-09, 1 thuộc FR-10)

### B.2. Số lượng Bug theo từng thành viên
| Thành viên | Số lượng Bug | Bug ID |
|---|---|---|
| _Phan Thị Hương Xuân (MSSV: 23127147)_ | 4 | BUG-CHECKOUT-001, BUG-CHECKOUT-002, BUG-COUPON-001, BUG-ORDER-001 |

### B.3. Coverage theo Feature Requirement

| Feature | Số Bug | Tỷ lệ |
|---|---|---|
| FR-08 — Thanh toán (Checkout) | 2 | 50% |
| FR-09 — Mã giảm giá (Coupon) | 1 | 25% |
| FR-10 — Trạng thái đơn hàng (Order State)| 1 | 25% |
| **Tổng** | **4** | **100%** |
*(Bug BUG-CHECKOUT-002 ảnh hưởng cả FR-08 và FR-09, ở đây tính gộp vào nhóm Checkout FR-08 để đảm bảo tổng số lượng không bị trùng lặp).*

### B.4. Coverage theo Severity

| Severity | Số lượng | Bug ID | Lý do |
|---|---|---|---|
| **Critical** | 0 | | |
| **High** | 4 | BUG-CHECKOUT-001, BUG-CHECKOUT-002, BUG-COUPON-001, BUG-ORDER-001 | Giỏ hàng không tự động làm trống sau khi thanh toán, sai công thức tính toán số tiền giảm giá (tính sai % hoặc fixed) dẫn đến tính sai tổng tiền, User vẫn thấy nút Hủy và tự hủy được đơn hàng khi đang ở trạng thái `shipping` — ảnh hưởng trực tiếp quy trình thanh toán và doanh thu. |
| **Medium** | 0 | | |
| **Low** | 0 | | |
| **Tổng** | **4** | | |

### B.5. Coverage theo Status
> Bug report hiện tại mới ở dạng ghi nhận qua kết quả test thực tế và đối chiếu code, chưa được nhập vào hệ thống Jira/Trello nên đang ở trạng thái khởi tạo.

| Status | Số lượng | Tỷ lệ |
|---|---|---|
| Open / New | 4 | 100% |
| In Progress | 0 | 0% |
| Fixed | 0 | 0% |
| Closed | 0 | 0% |
| Rejected | 0 | 0% |
