# FR-06: Product Detail View - BƯỚC 2: Phân hoạch Tương đương & Xác định Miền Giá trị

---

## PHẦN 1: BẢNG MA TRẬN PHÂN HOẠCH TƯƠNG ĐƯƠNG (EQUIVALENCE PARTITIONING MATRIX)

### **I. BIẾN: product_id (Integer, Input Parameter)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| product_id | Valid | VP1_PID | Số nguyên dương tồn tại (1 ≤ id ≤ 10000) | Trả về chi tiết sản phẩm, HTTP 200 OK | id = 1, 50, 10000 |
| product_id | Invalid | IP1_PID | Số 0 (biên dưới không hợp lệ) | Lỗi 400 Bad Request, "Invalid product ID" | id = 0 |
| product_id | Invalid | IP2_PID | Số âm (< 0) | Lỗi 400 Bad Request | id = -1, -100 |
| product_id | Invalid | IP3_PID | Số vượt quá max (> 10000) | Lỗi 404 Not Found, "Product not found" | id = 10001, 99999 |
| product_id | Invalid | IP4_PID | Kiểu dữ liệu sai (chuỗi, ký tự đặc biệt) | Lỗi 400 Bad Request, "Invalid parameter type" | id = "abc", "!@#", "" |
| product_id | Invalid | IP5_PID | NULL / Missing | Lỗi 400 Bad Request, "Missing product_id" | id = null, (không truyền) |

---

### **II. BIẾN: visibility_status (String Enum, Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| visibility_status | Valid | VP2_VS | Trạng thái "Active" | Sản phẩm hiển thị cho Guest/Member/Admin | status = "Active" |
| visibility_status | Valid | VP3_VS | Trạng thái "Inactive" | Chỉ Admin xem được, Guest/Member → 403/404 | status = "Inactive" |
| visibility_status | Valid | VP4_VS | Trạng thái "Draft" | Chỉ Admin xem được, Guest/Member → 403/404 | status = "Draft" |
| visibility_status | Invalid | IP6_VS | Case sensitive sai (e.g., "ACTIVE", "active") | Lỗi 500 Internal Server Error, hoặc xử lý như NULL | status = "ACTIVE", "active" |
| visibility_status | Invalid | IP7_VS | Giá trị enum không tồn tại (e.g., "Unknown", "Deleted") | Lỗi 500, hoặc ẩn sản phẩm (mặc định như Inactive) | status = "Unknown", "Deleted" |
| visibility_status | Invalid | IP8_VS | NULL / Missing | Lỗi dữ liệu DB, xử lý ngoại lệ, HTTP 500 | status = null |

---

### **III. BIẾN: stock_quantity (Integer, Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| stock_quantity | Valid | VP5_SQ | Số dương, tồn kho > 0 (1 ≤ stock ≤ 50) | Cho phép thêm vào giỏ, hiển thị "Còn hàng" | stock = 1, 25, 50 |
| stock_quantity | Valid | VP6_SQ | Tồn kho = 0 (Hết hàng) | Vô hiệu hóa nút "Thêm vào giỏ", hiển thị "Hết hàng" | stock = 0 |
| stock_quantity | Invalid | IP9_SQ | Số âm (stock < 0) | Lỗi dữ liệu DB, cảnh báo hoặc exception handling | stock = -1, -50 |
| stock_quantity | Invalid | IP10_SQ | Số vượt quá max (stock > 50) | Tuỳ thiết kế: cấp phép hoặc cắt tối đa về 50 | stock = 51, 1000 |
| stock_quantity | Invalid | IP11_SQ | NULL / Missing | Lỗi dữ liệu DB, xử lý ngoại lệ, HTTP 500 | stock = null |
| stock_quantity | Invalid | IP12_SQ | Kiểu dữ liệu sai (chuỗi, float) | Lỗi casting, HTTP 500, hoặc parse thất bại | stock = "25", "25.5" |

---

### **IV. BIẾN: user_role (String Enum, Session/JWT)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| user_role | Valid | VP7_UR | Vai trò "Guest" (chưa đăng nhập) | Xem sản phẩm Active, giỏ hàng local, không checkout | role = "Guest" |
| user_role | Valid | VP8_UR | Vai trò "Member" (đã đăng nhập) | Xem sản phẩm Active, thêm vào DB giỏ, checkout được | role = "Member" |
| user_role | Valid | VP9_UR | Vai trò "Admin" (quản trị viên) | Xem tất cả sản phẩm (Active/Inactive/Draft) | role = "Admin" |
| user_role | Invalid | IP13_UR | Case sensitive sai (e.g., "GUEST", "guest") | Lỗi 401 Unauthorized hoặc xử lý như Guest (no access) | role = "GUEST", "guest" |
| user_role | Invalid | IP14_UR | Giá trị enum không tồn tại (e.g., "SuperAdmin", "User") | Lỗi 401 Unauthorized, từ chối access | role = "SuperAdmin", "User" |
| user_role | Invalid | IP15_UR | NULL / Missing | Lỗi 401 Unauthorized, "Authentication required" | role = null, (missing JWT) |

---

### **V. BIẾN: product_price (Float/Decimal, Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| product_price | Valid | VP10_P | Giá dương, hợp lệ (0 ≤ price ≤ 1B VNĐ) | Hiển thị giá với format tiền tệ hợp lệ | price = 0, 100000, 1000000000 |
| product_price | Invalid | IP16_P | Giá âm (price < 0) | Lỗi dữ liệu DB, không hiển thị giá âm, cảnh báo | price = -1, -100000 |
| product_price | Invalid | IP17_P | Giá vượt quá max (price > 1B) | Cảnh báo hoặc tự động cắt max, HTTP 400 | price = 1000000001 |
| product_price | Invalid | IP18_P | NULL / Missing | Lỗi dữ liệu DB bắt buộc, HTTP 500 | price = null |
| product_price | Invalid | IP19_P | Kiểu dữ liệu sai (chuỗi) | Lỗi casting, HTTP 500 | price = "abc", "100K" |

---

### **VI. BIẾN: category_id (Integer, Foreign Key)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| category_id | Valid | VP11_CID | ID danh mục hợp lệ, tồn tại (1 ≤ id ≤ 100) | Hiển thị danh mục sản phẩm, HTTP 200 OK | category_id = 1, 50, 100 |
| category_id | Invalid | IP20_CID | ID danh mục không tồn tại (> 100) | Lỗi referential integrity, cảnh báo hoặc NULL display | category_id = 101, 999 |
| category_id | Invalid | IP21_CID | ID ≤ 0 | Lỗi dữ liệu, HTTP 400 | category_id = 0, -1 |
| category_id | Invalid | IP22_CID | NULL / Missing | Lỗi NOT NULL constraint, HTTP 500 | category_id = null |

---

### **VII. BIẾN: discount_percentage (Integer/Float, Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| discount_percentage | Valid | VP12_DP | Giảm giá hợp lệ (0% ≤ discount ≤ 100%) | Tính toán giá sau giảm = price × (1 - discount/100) | discount = 0%, 10%, 50%, 100% |
| discount_percentage | Invalid | IP23_DP | Giảm giá âm (discount < 0%) | Lỗi, từ chối hoặc đặt = 0%, không tăng giá | discount = -1%, -50% |
| discount_percentage | Invalid | IP24_DP | Giảm giá > 100% (e.g., 101%, 150%) | Lỗi, từ chối hoặc tự động đặt = 100% | discount = 101%, 150% |
| discount_percentage | Invalid | IP25_DP | NULL / Missing | Mặc định = 0% hoặc lỗi tuỳ schema | discount = null |

---

### **VIII. BIẾN: product_name (String/VARCHAR(255), Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| product_name | Valid | VP13_PN | Tên hợp lệ (1 ≤ length ≤ 255) | Hiển thị tên sản phẩm đầy đủ, không cắt | name = "A", "iPhone 15", "A"×255 |
| product_name | Invalid | IP26_PN | Tên rỗng ("") | Lỗi NOT NULL constraint, HTTP 500 hoặc lỗi form validation | name = "" |
| product_name | Invalid | IP27_PN | Tên vượt quá 255 ký tự | Cắt ngắn về 255 hoặc từ chối, HTTP 400 | name = "A"×256 |
| product_name | Invalid | IP28_PN | NULL / Missing | Lỗi NOT NULL constraint | name = null |

---

### **IX. BIẾN: product_description (String/TEXT, Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| product_description | Valid | VP14_PD | Mô tả hợp lệ (0 ≤ length ≤ 5000) | Hiển thị mô tả đầy đủ, escape HTML/JS | desc = "", "Good product", "A"×5000 |
| product_description | Invalid | IP29_PD | Mô tả vượt 5000 ký tự | Cắt ngắn hoặc từ chối, HTTP 400 | desc = "A"×5001 |
| product_description | Invalid | IP30_PD | Mô tả chứa XSS payload | Escape/sanitize, không thực thi JS | desc = "<script>alert('XSS')</script>" |
| product_description | Invalid | IP31_PD | NULL | Mặc định hiển thị rỗng hoặc lỗi | desc = null |

---

### **X. BIẾN: product_image_url (String/VARCHAR, Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| product_image_url | Valid | VP15_IU | URL hợp lệ (HTTPS, HTTP, relative path) | Tải ảnh thành công, hiển thị trên UI | url = "https://example.com/img.jpg", "/images/p.jpg" |
| product_image_url | Invalid | IP32_IU | URL chứa XSS payload (javascript: protocol) | Validate & reject, hiển thị placeholder | url = "javascript:alert('XSS')" |
| product_image_url | Invalid | IP33_IU | URL không hợp lệ (malformed) | Lỗi 400 hoặc hiển thị broken image | url = "invalid-url", "htp://typo" |
| product_image_url | Invalid | IP34_IU | URL rỗng ("") | Hiển thị placeholder "No Image Available" | url = "" |
| product_image_url | Invalid | IP35_IU | NULL / Missing | Hiển thị placeholder hoặc lỗi | url = null |

---

### **XI. BIẾN: is_featured (Boolean, Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| is_featured | Valid | VP16_IF | Giá trị True | Sản phẩm đánh dấu nổi bật | is_featured = true |
| is_featured | Valid | VP17_IF | Giá trị False | Sản phẩm bình thường | is_featured = false |
| is_featured | Invalid | IP36_IF | Giá trị không phải Boolean (e.g., 1, "true", "yes") | Lỗi casting hoặc parse thất bại, HTTP 500 | is_featured = 1, "true" |
| is_featured | Invalid | IP37_IF | NULL / Missing | Mặc định = false | is_featured = null |

---

### **XII. BIẾN: created_at (Timestamp, Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| created_at | Valid | VP18_CA | Timestamp hợp lệ (≤ current_timestamp) | Hiển thị thời gian tạo, không ảnh hưởng logic | created_at = "2024-01-01T00:00:00Z" |
| created_at | Invalid | IP38_CA | Timestamp tương lai (> current_timestamp) | Lỗi logic hoặc cảnh báo dữ liệu sai | created_at = "2099-12-31T23:59:59Z" |
| created_at | Invalid | IP39_CA | Format timestamp không hợp lệ | Lỗi parse, HTTP 400 hoặc 500 | created_at = "invalid-date" |
| created_at | Invalid | IP40_CA | NULL / Missing | Lỗi NOT NULL constraint, HTTP 500 | created_at = null |

---

### **XIII. BIẾN: updated_at (Timestamp, Database State)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| updated_at | Valid | VP19_UA | Timestamp hợp lệ (≤ current_timestamp) | Hiển thị thời gian cập nhật, dùng cho cache invalidation | updated_at = "2024-06-08T12:00:00Z" |
| updated_at | Invalid | IP41_UA | Timestamp tương lai (> current_timestamp) | Cảnh báo dữ liệu sai, ảnh hưởng cache | updated_at = "2099-12-31T23:59:59Z" |
| updated_at | Invalid | IP42_UA | Format timestamp không hợp lệ | Lỗi parse, HTTP 400 hoặc 500 | updated_at = "invalid-date" |
| updated_at | Invalid | IP43_UA | NULL / Missing | Lỗi NOT NULL constraint, HTTP 500 | updated_at = null |

---

### **XIV. BIẾN: request_method (String Enum, HTTP Request)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| request_method | Valid | VP20_RM | HTTP GET | Trả về chi tiết sản phẩm | method = "GET" |
| request_method | Valid | VP21_RM | HTTP HEAD | Trả về header (tuỳ thiết kế) | method = "HEAD" |
| request_method | Invalid | IP44_RM | HTTP POST / PUT / DELETE | Lỗi 405 Method Not Allowed | method = "POST", "PUT", "DELETE" |
| request_method | Invalid | IP45_RM | Kiểu method không chuẩn | Lỗi 400 Bad Request | method = "GGT", "INVALID" |

---

### **XV. BIẾN: query_parameters (String, URL Query String)**

| Variable | Partition Type | Partition ID | Domain Range Description | Expected Behavior | Test Representative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| query_parameters | Valid | VP22_QP | Query string rỗng hoặc hợp lệ (e.g., ?lang=en) | Bỏ qua hoặc xử lý tuỳ logic | params = "", "?lang=en", "?utm_source=google" |
| query_parameters | Valid | VP23_QP | Query string chứa ký tự hợp lệ | Parse và xử lý | params = "?filter=active&sort=price" |
| query_parameters | Invalid | IP46_QP | Query string chứa ký tự đặc biệt không encode | Lỗi 400 Bad Request hoặc URL decode fail | params = "?search=<script>" |
| query_parameters | Invalid | IP47_QP | Query string quá dài (> 2000 ký tự) | Lỗi 414 URI Too Long hoặc cắt ngắn | params = "?q="+"x"*2001 |

---

## PHẦN 2: DANH SÁCH TÓNG HỢP CÁC PARTITION

### **Thống kê Partition:**

| Loại Partition | Số lượng | Mô tả |
| :--- | :--- | :--- |
| **Valid Partitions (VP)** | 23 | Các vùng dữ liệu hợp lệ được hệ thống chấp nhận |
| **Invalid Partitions (IP)** | 47 | Các vùng dữ liệu không hợp lệ, xử lý lỗi |
| **Tổng cộng** | **70 Partitions** | Bao phủ toàn bộ 15 biến hệ thống |

### **Phân bố Partition theo Biến:**

| Biến | VP | IP | Tổng |
| :--- | :--- | :--- | :--- |
| product_id | 1 | 5 | 6 |
| visibility_status | 3 | 3 | 6 |
| stock_quantity | 2 | 4 | 6 |
| user_role | 3 | 3 | 6 |
| product_price | 1 | 4 | 5 |
| category_id | 1 | 3 | 4 |
| discount_percentage | 1 | 3 | 4 |
| product_name | 1 | 3 | 4 |
| product_description | 1 | 3 | 4 |
| product_image_url | 1 | 4 | 5 |
| is_featured | 2 | 2 | 4 |
| created_at | 1 | 3 | 4 |
| updated_at | 1 | 3 | 4 |
| request_method | 2 | 2 | 4 |
| query_parameters | 2 | 2 | 4 |
| **TỔNG** | **23** | **47** | **70** |

---

## PHẦN 3: CHIẾN LƯỢC KIỂM THỬ TỪ PHÂN HOẠCH

### **Nguyên tắc lựa chọn Test Data:**
1. **Một representative từ mỗi Valid Partition** → Test case dương (Positive Test)
2. **Một representative từ mỗi Invalid Partition** → Test case âm (Negative Test)
3. **Kết hợp Partition của biến liên quan** (ví dụ: visibility_status × user_role) → Test case tổ hợp (Combination Test)

### **Ước tính số Test Cases cần thiết:**
- **Direct Testing (mỗi biến riêng lẻ):** ~70 test cases
- **Combination Testing (2 biến):** ~15-20 test cases (ưu tiên các combination quan trọng)
- **Total:** ~85-90 test cases từ phân hoạch tương đương

---

**Trạng thái Bước 2:** ✅ **HOÀN THÀNH**
- ✓ 70 Partitions được xác định (23 Valid, 47 Invalid)
- ✓ 15 biến được phân hoạch hoàn chỉnh
- ✓ Chiến lược kiểm thử từ partition được định hình

[WAITING] **Vui lòng duyệt Bước 2 để tiếp tục sang Bước 3: Tổ hợp Logic Hệ thống Sinh Bộ Test Cases Chuẩn GitHub (.MD).**
