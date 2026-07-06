# Báo Cáo Tổng Hợp — Test Case Design & Bug Report
**Phạm vi:** FR-01 (Đăng ký tài khoản) & FR-02 (Đăng nhập & Khóa tài khoản)
**Ngày lập báo cáo:** _/06/07/2025_

---

## PHẦN A — TEST CASES

### A.1. Tổng số Test Case đã tạo
**Tổng cộng: 17 Test Case**

| Feature | Số lượng TC |
|---|---|
| FR-01 — Đăng ký tài khoản | 9 |
| FR-02 — Đăng nhập & Khóa tài khoản | 8 |
| **Tổng** | **17** |

### A.2. Số lượng Test Case theo từng thành viên

| Thành viên | Số lượng TC | Danh sách TC ID |
|---|---|---|
| _Minh Đoàn_ | 17 | Toàn bộ TC-FR01-01→09, TC-FR02-01→08 |

### A.3. Coverage theo Feature Requirement

| Feature | Số TC | Tỷ lệ |
|---|---|---|
| FR-01 — Đăng ký tài khoản | 9 | 52.9% |
| FR-02 — Đăng nhập & Khóa tài khoản | 8 | 47.1% |
| **Tổng** | **17** | **100%** |

**Chi tiết bao phủ theo luồng/exception:**
- FR-01: Main Flow (1 TC), EX-01 (2 TC — tách trường trống & sai định dạng), EX-02 (1 TC), EX-03 (1 TC), EX-04 (1 TC), Postcondition verify (2 TC), Precondition-failure edge case (1 TC) → 9 TC.
- FR-02: Main Flow (1 TC), EX-01→EX-04 (4 TC), 2 tình huống suy luận thêm sau khi hết khóa (2 TC), 1 edge case validate Server (1 TC) → 8 TC.

### A.4. Coverage theo Test Design Technique

| Technique | Số TC | Feature áp dụng |
|---|---|---|
| Use-case Testing | 9 | FR-01 |
| State Transition Testing | 8 | FR-02 |
| **Tổng** | **17** | |

### A.5. Status của Test Cases

| Status | Số lượng | Tỷ lệ |
|---|---|---|
| Untested | 17 | 100% |
| Pass | 0 | 0% |
| Fail | 0 | 0% |
| Blocked | 0 | 0% |

> Toàn bộ 17 TC hiện đều ở trạng thái **Untested** — chưa có lượt thực thi/ghi log Actual Result nào được thực hiện trong các tài liệu đã tạo.

---

## PHẦN B — BUGS

### B.1. Tổng số Bug đã tìm được
**Tổng cộng: 16 Bug** (7 thuộc FR-01, 9 thuộc FR-02)

### B.2. Số lượng Bug theo từng thành viên
| Thành viên | Số lượng Bug | Bug ID |
|---|---|---|
| _Minh Đoàn_ | 16 | #1–#16 |

### B.3. Coverage theo Feature Requirement

| Feature | Số Bug | Tỷ lệ |
|---|---|---|
| FR-01 — Đăng ký tài khoản | 7 | 43.75% |
| FR-02 — Đăng nhập & Khóa tài khoản | 9 | 56.25% |
| **Tổng** | **16** | **100%** |

### B.4. Coverage theo Severity

| Severity | Số lượng | Bug ID | Lý do |
|---|---|---|---|
| **Critical** | 3 | #3, #10, #11 | Mật khẩu lưu plain text (#3), so sánh mật khẩu plain text khi login (#10), JWT secret key hardcode trong source (#11) — rủi ro bảo mật nghiêm trọng nhất, ảnh hưởng toàn hệ thống. |
| **High** | 4 | #1, #2, #8, #9 | Thiếu validate server-side hoàn toàn (#1), không chặn email trùng (#2), cơ chế khóa tài khoản sai ngưỡng (#8) và sai thời gian (#9) — vô hiệu hóa cơ chế bảo vệ chống Brute-force theo đúng thiết kế. |
| **Medium** | 6 | #4, #5, #6, #12, #13, #14 | Thiếu field Xác nhận mật khẩu (#4), regex mật khẩu sai logic (#5), input email client không validate (#6, #13), password hiển thị rõ trên input (#12), nuốt message lỗi cụ thể (#14) — ảnh hưởng đến tính đúng đắn chức năng và trải nghiệm nhưng có thể có lớp bảo vệ khác (server) bù đắp một phần. |
| **Low** | 3 | #7, #15, #16 | Thiếu thông báo thành công trước khi redirect (#7), sai tiêu đề trang (#15), label sai tên field (#16) — lỗi thẩm mỹ/UX, không ảnh hưởng luồng nghiệp vụ chính. |
| **Tổng** | **16** | | |

### B.5. Coverage theo Status
> Bug report hiện tại chỉ ở dạng phát hiện qua đối chiếu code, chưa được nhập vào hệ thống quản lý bug (Jira/Trello...) nên toàn bộ đang ở trạng thái khởi tạo.

| Status | Số lượng | Tỷ lệ |
|---|---|---|
| Open / New | 16 | 100% |
| In Progress | 0 | 0% |
| Fixed | 0 | 0% |
| Closed | 0 | 0% |
| Rejected | 0 | 0% |