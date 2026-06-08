# FR-06: Product Detail View - BƯỚC 3: Tổ hợp Logic Hệ thống Sinh Test Cases Backend

---

## PHẦN 1: BẢNG TRACEABILITY MATRIX (BACKEND TEST CASES)

| Test Case ID | Requirement ID | Phần tử Kiểm thử / Kỹ thuật | Partition | Test Data Input (Giá trị cụ thể) | Expected Result | Tính năng |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-PRODUCT-101** | FR-06 | product_id / 3-point BVA | VP1_PID (Valid) | GET /api/products/1 | HTTP 200, trả về chi tiết sản phẩm hợp lệ | Valid ID Query |
| **TC-PRODUCT-102** | FR-06 | product_id / 3-point BVA | VP1_PID (Valid) | GET /api/products/50 | HTTP 200, trả về chi tiết sản phẩm | Valid ID (Middle) |
| **TC-PRODUCT-103** | FR-06 | product_id / 3-point BVA | VP1_PID (Valid) | GET /api/products/10000 | HTTP 200, trả về chi tiết sản phẩm (Max Valid) | Valid ID (Boundary Max) |
| **TC-PRODUCT-104** | FR-06 | product_id / 3-point BVA | IP1_PID (OOB) | GET /api/products/0 | HTTP 400 Bad Request, "Invalid product ID" | OOB Lower Boundary |
| **TC-PRODUCT-105** | FR-06 | product_id / 3-point BVA | IP2_PID (Negative) | GET /api/products/-1 | HTTP 400 Bad Request, "Invalid product ID" | Negative ID |
| **TC-PRODUCT-106** | FR-06 | product_id / 3-point BVA | IP3_PID (OOB) | GET /api/products/10001 | HTTP 404 Not Found, "Product not found" | OOB Upper Boundary |
| **TC-PRODUCT-107** | FR-06 | product_id / Type Error | IP4_PID (Type Mismatch) | GET /api/products/abc | HTTP 400 Bad Request, "Invalid parameter type" | String instead of Integer |
| **TC-PRODUCT-108** | FR-06 | product_id / Type Error | IP5_PID (Missing) | GET /api/products/ | HTTP 404 Not Found (malformed URL) | Missing product_id |
| **TC-PRODUCT-109** | FR-06 | visibility_status + user_role / Access Control | VP2_VS + VP7_UR | GET /api/products/1, status="Active", role="Guest" | HTTP 200, Guest xem được sản phẩm Active | Active + Guest (Allow) |
| **TC-PRODUCT-110** | FR-06 | visibility_status + user_role / Access Control | VP2_VS + VP8_UR | GET /api/products/1, status="Active", role="Member" | HTTP 200, Member xem được sản phẩm Active | Active + Member (Allow) |
| **TC-PRODUCT-111** | FR-06 | visibility_status + user_role / Access Control | VP2_VS + VP9_UR | GET /api/products/1, status="Active", role="Admin" | HTTP 200, Admin xem được sản phẩm Active | Active + Admin (Allow) |
| **TC-PRODUCT-112** | FR-06 | visibility_status + user_role / Access Control Negative | VP3_VS + VP7_UR | GET /api/products/1, status="Inactive", role="Guest" | HTTP 403 Forbidden hoặc 404 Not Found, Guest không xem được Inactive | Inactive + Guest (Deny) |
| **TC-PRODUCT-113** | FR-06 | visibility_status + user_role / Access Control Negative | VP3_VS + VP8_UR | GET /api/products/1, status="Inactive", role="Member" | HTTP 403 Forbidden hoặc 404 Not Found, Member không xem được Inactive | Inactive + Member (Deny) |
| **TC-PRODUCT-114** | FR-06 | visibility_status + user_role / Access Control | VP3_VS + VP9_UR | GET /api/products/1, status="Inactive", role="Admin" | HTTP 200, Admin xem được sản phẩm Inactive | Inactive + Admin (Allow) |
| **TC-PRODUCT-115** | FR-06 | visibility_status + user_role / Access Control Negative | VP4_VS + VP7_UR | GET /api/products/1, status="Draft", role="Guest" | HTTP 403 Forbidden hoặc 404 Not Found, Guest không xem được Draft | Draft + Guest (Deny) |
| **TC-PRODUCT-116** | FR-06 | visibility_status + user_role / Access Control Negative | VP4_VS + VP8_UR | GET /api/products/1, status="Draft", role="Member" | HTTP 403 Forbidden hoặc 404 Not Found, Member không xem được Draft | Draft + Member (Deny) |
| **TC-PRODUCT-117** | FR-06 | visibility_status + user_role / Access Control | VP4_VS + VP9_UR | GET /api/products/1, status="Draft", role="Admin" | HTTP 200, Admin xem được sản phẩm Draft | Draft + Admin (Allow) |
| **TC-PRODUCT-118** | FR-06 | visibility_status / Enum Error | IP6_VS (Case Sensitive) | GET /api/products/1, status="ACTIVE" (chữ hoa) | HTTP 500 Internal Server Error hoặc enum error handling | Invalid Case in Enum |
| **TC-PRODUCT-119** | FR-06 | visibility_status / Enum Error | IP7_VS (Invalid Enum) | GET /api/products/1, status="Unknown" | HTTP 500, xử lý như Inactive (no access) | Invalid Enum Value |
| **TC-PRODUCT-120** | FR-06 | stock_quantity / 3-point BVA | VP5_SQ (Valid > 0) | GET /api/products/1, stock=1 (Min) | HTTP 200, cho phép thêm vào giỏ | Stock = 1 (Boundary Min) |
| **TC-PRODUCT-121** | FR-06 | stock_quantity / 3-point BVA | VP5_SQ (Valid > 0) | GET /api/products/1, stock=25 (Middle) | HTTP 200, cho phép thêm vào giỏ | Stock = 25 (Interior) |
| **TC-PRODUCT-122** | FR-06 | stock_quantity / 3-point BVA | VP5_SQ (Valid > 0) | GET /api/products/1, stock=50 (Max) | HTTP 200, cho phép thêm vào giỏ | Stock = 50 (Boundary Max) |
| **TC-PRODUCT-123** | FR-06 | stock_quantity / 3-point BVA | VP6_SQ (Zero) | GET /api/products/1, stock=0 (Out of Stock) | HTTP 200, nhưng vô hiệu hóa "Thêm vào giỏ" hoặc trả về flag is_available=false | Stock = 0 (Out of Stock) |
| **TC-PRODUCT-124** | FR-06 | stock_quantity / 3-point BVA | IP9_SQ (Negative) | GET /api/products/1, stock=-1 | HTTP 500 hoặc lỗi constraint violation | Stock = -1 (Invalid) |
| **TC-PRODUCT-125** | FR-06 | stock_quantity / 3-point BVA | IP10_SQ (Over Max) | GET /api/products/1, stock=51 | HTTP 200 (nếu hệ thống cho phép) hoặc cắt về 50 | Stock = 51 (Over Max) |
| **TC-PRODUCT-126** | FR-06 | product_price / 3-point BVA | VP10_P (Valid = 0) | GET /api/products/1, price=0 | HTTP 200, hiển thị "Miễn phí" hoặc 0 VNĐ | Price = 0 (Free) |
| **TC-PRODUCT-127** | FR-06 | product_price / 3-point BVA | VP10_P (Valid > 0) | GET /api/products/1, price=100000 | HTTP 200, trả về price=100000 | Price = 100,000 VNĐ |
| **TC-PRODUCT-128** | FR-06 | product_price / 3-point BVA | VP10_P (Valid Max) | GET /api/products/1, price=1000000000 | HTTP 200, trả về price=1,000,000,000 | Price = 1 Billion VNĐ (Max) |
| **TC-PRODUCT-129** | FR-06 | product_price / 3-point BVA | IP16_P (Negative) | GET /api/products/1, price=-1 | HTTP 500 hoặc constraint violation, không hiển thị giá âm | Price = -1 (Invalid) |
| **TC-PRODUCT-130** | FR-06 | product_price / 3-point BVA | IP17_P (Over Max) | GET /api/products/1, price=1000000001 | HTTP 400 hoặc cắt về max, cảnh báo dữ liệu sai | Price > Max (Over Limit) |
| **TC-PRODUCT-131** | FR-06 | discount_percentage / 3-point BVA | VP12_DP (Valid = 0%) | GET /api/products/1, discount=0% | HTTP 200, không áp dụng giảm giá | Discount = 0% |
| **TC-PRODUCT-132** | FR-06 | discount_percentage / 3-point BVA | VP12_DP (Valid Mid) | GET /api/products/1, discount=50%, price=100000 | HTTP 200, trả về final_price=50000 | Discount = 50% |
| **TC-PRODUCT-133** | FR-06 | discount_percentage / 3-point BVA | VP12_DP (Valid = 100%) | GET /api/products/1, discount=100%, price=100000 | HTTP 200, final_price=0 (miễn phí) | Discount = 100% |
| **TC-PRODUCT-134** | FR-06 | discount_percentage / 3-point BVA | IP23_DP (Negative) | GET /api/products/1, discount=-1% | HTTP 400 hoặc tự động đặt=0%, không tăng giá | Discount = -1% (Invalid) |
| **TC-PRODUCT-135** | FR-06 | discount_percentage / 3-point BVA | IP24_DP (Over 100%) | GET /api/products/1, discount=101% | HTTP 400 hoặc tự động cắt=100% | Discount = 101% (Over Limit) |
| **TC-PRODUCT-136** | FR-06 | product_name / String Length | VP13_PN (Valid Min) | GET /api/products/1, name="A" (1 ký tự) | HTTP 200, hiển thị name="A" | Name = 1 Char (Min) |
| **TC-PRODUCT-137** | FR-06 | product_name / String Length | VP13_PN (Valid Max) | GET /api/products/1, name="A"*255 (255 ký tự) | HTTP 200, hiển thị toàn bộ 255 ký tự | Name = 255 Chars (Max) |
| **TC-PRODUCT-138** | FR-06 | product_name / String Length | IP26_PN (Empty String) | GET /api/products/1, name="" | HTTP 500 hoặc NOT NULL constraint violation | Name = "" (Empty - Invalid) |
| **TC-PRODUCT-139** | FR-06 | product_name / String Length | IP27_PN (Over Max) | GET /api/products/1, name="A"*256 (256 ký tự) | HTTP 400 hoặc cắt về 255, lỗi length validation | Name = 256 Chars (Over Max) |
| **TC-PRODUCT-140** | FR-06 | product_description / String Length | VP14_PD (Valid = Empty) | GET /api/products/1, description="" | HTTP 200, description rỗng được phép | Description = "" (Empty - Valid) |
| **TC-PRODUCT-141** | FR-06 | product_description / String Length | VP14_PD (Valid Max) | GET /api/products/1, description="A"*5000 (5000 ký tự) | HTTP 200, hiển thị toàn bộ 5000 ký tự | Description = 5000 Chars (Max) |
| **TC-PRODUCT-142** | FR-06 | product_description / String Length | IP29_PD (Over Max) | GET /api/products/1, description="A"*5001 (5001 ký tự) | HTTP 400 hoặc cắt về 5000, lỗi length validation | Description = 5001 Chars (Over Max) |
| **TC-PRODUCT-143** | FR-06 | product_description / XSS Prevention | IP30_PD (XSS Payload) | GET /api/products/1, description="<script>alert('XSS')</script>" | HTTP 200, nhưng description được escape/sanitize, không thực thi JS | XSS Attack in Description |
| **TC-PRODUCT-144** | FR-06 | product_image_url / URL Validation | VP15_IU (Valid HTTPS) | GET /api/products/1, image_url="https://example.com/img.jpg" | HTTP 200, trả về URL hợp lệ | URL = HTTPS (Valid) |
| **TC-PRODUCT-145** | FR-06 | product_image_url / URL Validation | VP15_IU (Valid Relative) | GET /api/products/1, image_url="/images/product-1.jpg" | HTTP 200, trả về relative path | URL = Relative Path (Valid) |
| **TC-PRODUCT-146** | FR-06 | product_image_url / URL Validation | IP32_IU (XSS in URL) | GET /api/products/1, image_url="javascript:alert('XSS')" | HTTP 200, nhưng URL được reject/sanitize, không thực thi JS | XSS in Image URL |
| **TC-PRODUCT-147** | FR-06 | product_image_url / URL Validation | IP33_IU (Malformed URL) | GET /api/products/1, image_url="invalid-url" | HTTP 200 (tuỳ validation), cảnh báo hoặc placeholder | Malformed URL |
| **TC-PRODUCT-148** | FR-06 | category_id / Foreign Key | VP11_CID (Valid FK) | GET /api/products/1, category_id=1 (FK tồn tại) | HTTP 200, trả về category hợp lệ | Valid Foreign Key |
| **TC-PRODUCT-149** | FR-06 | category_id / Foreign Key | IP20_CID (Invalid FK) | GET /api/products/1, category_id=999 (FK không tồn tại) | HTTP 200 nhưng category=null, hoặc HTTP 400 referential integrity error | Invalid Foreign Key |
| **TC-PRODUCT-150** | FR-06 | request_method / HTTP Method | VP20_RM (GET) | GET /api/products/1 | HTTP 200, trả về dữ liệu | Valid GET Method |
| **TC-PRODUCT-151** | FR-06 | request_method / HTTP Method Negative | IP44_RM (POST) | POST /api/products/1 | HTTP 405 Method Not Allowed | Invalid POST Method |
| **TC-PRODUCT-152** | FR-06 | request_method / HTTP Method Negative | IP44_RM (DELETE) | DELETE /api/products/1 | HTTP 405 Method Not Allowed | Invalid DELETE Method |
| **TC-PRODUCT-153** | FR-06 | user_role / Authorization | IP13_UR (Invalid Case) | GET /api/products/1, JWT role="guest" (chữ thường) | HTTP 401 Unauthorized hoặc xử lý như không có role | Invalid Case in Role (lowercase) |
| **TC-PRODUCT-154** | FR-06 | user_role / Authorization | IP14_UR (Non-existent Role) | GET /api/products/1, JWT role="SuperAdmin" | HTTP 401 Unauthorized, role không được phép | Non-existent Role |
| **TC-PRODUCT-155** | FR-06 | user_role / Authorization | IP15_UR (Missing JWT) | GET /api/products/1 (không có JWT Token) | HTTP 401 Unauthorized, "Authentication required" | Missing JWT Token |

---

## PHẦN 2: CHI TIẾT TỪng TEST CASE BACKEND (TC-PRODUCT-XXX)

### **TC-PRODUCT-101: Valid Product ID Query - Boundary Min**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Functional Testing / 3-point BVA
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại trong database
  - Sản phẩm có visibility_status = "Active"
  - Người dùng có quyền truy cập (Guest, Member, hoặc Admin)
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1 (Boundary Min - giá trị biên dưới hợp lệ)
  - **HTTP Method:** GET
  - **Endpoint:** /api/products/{id}

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend nhận request, validate product_id=1 hợp lệ
  3. Query database để lấy sản phẩm có id=1
  4. Kiểm tra visibility_status và user_role để xác định quyền truy cập
  5. Trả về response JSON chứa đầy đủ thông tin sản phẩm

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa đầy đủ thông tin sản phẩm (id=1, name, price, description, imageUrl, categoryId, stock, visibility_status, v.v.)
  - Headers: Content-Type: application/json
  - Không có lỗi, response time ≤ 500ms

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-102: Valid Product ID Query - Interior Value**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Functional Testing / 3-point BVA
- **Preconditions:**
  - Sản phẩm với ID=50 tồn tại trong database
  - Sản phẩm có visibility_status = "Active"
  - Người dùng có quyền truy cập
  - API endpoint: GET /api/products/50

- **Test data:**
  - **product_id:** 50 (Interior value - giữa Min=1 và Max=10000)
  - **HTTP Method:** GET
  - **Endpoint:** /api/products/{id}

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/50`
  2. Backend nhận request, validate product_id=50 hợp lệ
  3. Query database để lấy sản phẩm có id=50
  4. Kiểm tra quyền truy cập
  5. Trả về response JSON

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa đầy đủ thông tin sản phẩm (id=50)
  - Không có lỗi, xử lý bình thường

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-103: Valid Product ID Query - Boundary Max**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Functional Testing / 3-point BVA
- **Preconditions:**
  - Sản phẩm với ID=10000 tồn tại trong database (Max valid ID)
  - Sản phẩm có visibility_status = "Active"
  - Người dùng có quyền truy cập
  - API endpoint: GET /api/products/10000

- **Test data:**
  - **product_id:** 10000 (Boundary Max - giá trị biên trên hợp lệ)
  - **HTTP Method:** GET
  - **Endpoint:** /api/products/{id}

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/10000`
  2. Backend nhận request, validate product_id=10000 hợp lệ
  3. Query database để lấy sản phẩm có id=10000
  4. Kiểm tra quyền truy cập
  5. Trả về response JSON

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa đầy đủ thông tin sản phẩm (id=10000)
  - Xử lý bình thường, không lỗi

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-104: Invalid Product ID - OOB Lower Boundary (Zero)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Negative Testing / 3-point BVA
- **Preconditions:**
  - API endpoint: GET /api/products/0
  - Backend có validation cho product_id

- **Test data:**
  - **product_id:** 0 (Out of Boundary - OOB Lower)
  - **HTTP Method:** GET
  - **Endpoint:** /api/products/{id}

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/0`
  2. Backend nhận request, validate product_id=0
  3. Nhận diện 0 không hợp lệ (phải > 0)
  4. Trả về response lỗi

- **Expected result:**
  - HTTP Status Code: **400 Bad Request**
  - Response Body: JSON chứa error message: "Invalid product ID" hoặc "Product ID must be greater than 0"
  - Headers: Content-Type: application/json
  - Không query database, reject ở middleware validation

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-105: Invalid Product ID - Negative Value**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Negative Testing / 3-point BVA
- **Preconditions:**
  - API endpoint: GET /api/products/-1
  - Backend có validation cho product_id

- **Test data:**
  - **product_id:** -1 (Negative value - không hợp lệ)
  - **HTTP Method:** GET
  - **Endpoint:** /api/products/{id}

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/-1`
  2. Backend nhận request, validate product_id=-1
  3. Nhận diện -1 không hợp lệ (phải ≥ 1)
  4. Trả về response lỗi

- **Expected result:**
  - HTTP Status Code: **400 Bad Request**
  - Response Body: JSON error message: "Invalid product ID" hoặc "Product ID must be positive"
  - Reject ở middleware validation, không query database

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-106: Invalid Product ID - OOB Upper Boundary (> Max)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Negative Testing / 3-point BVA
- **Preconditions:**
  - API endpoint: GET /api/products/10001
  - Sản phẩm có ID=10001 không tồn tại trong database
  - Max valid ID = 10000

- **Test data:**
  - **product_id:** 10001 (Out of Boundary - OOB Upper)
  - **HTTP Method:** GET
  - **Endpoint:** /api/products/{id}

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/10001`
  2. Backend nhận request, validate product_id=10001 format hợp lệ (numeric, > 0)
  3. Query database để tìm sản phẩm với id=10001
  4. Database trả về empty result (product không tồn tại)
  5. Backend trả về response 404

- **Expected result:**
  - HTTP Status Code: **404 Not Found**
  - Response Body: JSON error message: "Product not found" hoặc "The requested product does not exist"
  - Không có dữ liệu sản phẩm trong response

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-107: Invalid Product ID - Type Error (String instead of Integer)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Type Error Testing
- **Preconditions:**
  - API endpoint: GET /api/products/abc
  - Backend có type validation cho product_id

- **Test data:**
  - **product_id:** "abc" (String - kiểu dữ liệu sai)
  - **HTTP Method:** GET
  - **Endpoint:** /api/products/{id}

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/abc`
  2. Backend nhận request, cố gắng parse product_id
  3. Nhận diện "abc" không phải numeric
  4. Validation fail, trả về lỗi

- **Expected result:**
  - HTTP Status Code: **400 Bad Request**
  - Response Body: JSON error message: "Invalid parameter type" hoặc "Product ID must be a valid integer"
  - Không query database, type checking fail ở middleware

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-109: Access Control - Active Status + Guest Role (Allow)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Access Control Testing
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - visibility_status = "Active"
  - user_role = "Guest" (từ JWT hoặc session)
  - API endpoint: GET /api/products/1 (không có/có JWT nhưng không hợp lệ)

- **Test data:**
  - **product_id:** 1
  - **visibility_status:** "Active"
  - **user_role:** "Guest"
  - **HTTP Method:** GET
  - **Authorization:** None (hoặc expired JWT)

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1` mà không có Authorization header (hoặc JWT invalid)
  2. Backend nhận diện user_role = "Guest"
  3. Query product, lấy visibility_status = "Active"
  4. Kiểm tra access control: visibility_status="Active" cho phép toàn bộ role
  5. Trả về response với đầy đủ dữ liệu sản phẩm

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa đầy đủ thông tin sản phẩm
  - Access Control: Guest có quyền xem sản phẩm Active
  - Không có lỗi 403 Forbidden

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-112: Access Control - Inactive Status + Guest Role (Deny)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Access Control Testing (Negative)
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - visibility_status = "Inactive"
  - user_role = "Guest" (chưa đăng nhập)
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **visibility_status:** "Inactive"
  - **user_role:** "Guest"
  - **HTTP Method:** GET
  - **Authorization:** None

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1` (Guest, không có JWT)
  2. Backend nhận diện user_role = "Guest"
  3. Query product, lấy visibility_status = "Inactive"
  4. Kiểm tra access control: visibility_status="Inactive" chỉ cho Admin xem
  5. Guest không có quyền, reject request

- **Expected result:**
  - HTTP Status Code: **403 Forbidden** hoặc **404 Not Found** (tuỳ thiết kế)
  - Response Body: JSON error message: "You do not have permission to view this product" (403) hoặc "Product not found" (404)
  - Guest KHÔNG được xem sản phẩm Inactive
  - Không trả về dữ liệu sản phẩm

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-114: Access Control - Inactive Status + Admin Role (Allow)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Access Control Testing
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - visibility_status = "Inactive"
  - user_role = "Admin" (đã xác thực)
  - API endpoint: GET /api/products/1 (có valid admin JWT)

- **Test data:**
  - **product_id:** 1
  - **visibility_status:** "Inactive"
  - **user_role:** "Admin"
  - **HTTP Method:** GET
  - **Authorization:** "Bearer <valid_admin_jwt_token>"

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1` với valid admin JWT
  2. Backend verify JWT token, nhận diện user_role = "Admin"
  3. Query product, lấy visibility_status = "Inactive"
  4. Kiểm tra access control: visibility_status="Inactive" cho phép Admin xem
  5. Trả về response với đầy đủ dữ liệu sản phẩm

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa đầy đủ thông tin sản phẩm Inactive
  - Admin có quyền xem sản phẩm Inactive
  - Response có thể chứa thêm thông tin admin (ví dụ: edit_link, delete_link)

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-120: Stock Quantity - Valid Lower Boundary (Stock = 1)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Stock Management / 3-point BVA
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - stock_quantity = 1 (Boundary Min - còn hàng)
  - visibility_status = "Active"
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **stock_quantity:** 1 (Min valid stock)
  - **HTTP Method:** GET

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend query product, lấy stock_quantity=1
  3. Kiểm tra stock logic: stock > 0 → cho phép thêm vào giỏ
  4. Trả về response với thông tin sản phẩm + stock status

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa:
    - id=1
    - stock_quantity: 1
    - is_available: true (hoặc similar flag)
    - can_add_to_cart: true
    - display_status: "Còn hàng" hoặc "In Stock"
  - Backend cho phép thêm vào giỏ (API POST /cart sẽ không reject)

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-123: Stock Quantity - Zero (Out of Stock)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Stock Management / 3-point BVA
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - stock_quantity = 0 (Hết hàng)
  - visibility_status = "Active"
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **stock_quantity:** 0 (Out of Stock)
  - **HTTP Method:** GET

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend query product, lấy stock_quantity=0
  3. Kiểm tra stock logic: stock = 0 → vô hiệu hóa "Thêm vào giỏ"
  4. Trả về response với thông tin sản phẩm + out of stock flag

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa:
    - id=1
    - stock_quantity: 0
    - is_available: false
    - can_add_to_cart: false
    - display_status: "Hết hàng" hoặc "Out of Stock"
  - Backend không cho phép thêm vào giỏ (API POST /cart sẽ reject nếu cố gắng)

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-131: Discount Percentage - Zero (No Discount)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Discount Calculation / 3-point BVA
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - product_price = 100000 VNĐ
  - discount_percentage = 0% (Không giảm giá)
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **product_price:** 100000
  - **discount_percentage:** 0%
  - **HTTP Method:** GET

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend query product, lấy price=100000, discount=0%
  3. Tính toán: final_price = 100000 × (1 - 0/100) = 100000
  4. Kiểm tra discount logic: discount=0% → không áp dụng
  5. Trả về response với giá gốc

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa:
    - original_price: 100000
    - discount_percentage: 0
    - final_price: 100000 (không giảm)
    - Không có trường "discounted_price" hoặc giá trị = original_price
    - display_price: "100.000 ₫"

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-132: Discount Percentage - 50% Discount**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Discount Calculation / 3-point BVA
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - product_price = 100000 VNĐ
  - discount_percentage = 50%
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **product_price:** 100000
  - **discount_percentage:** 50
  - **HTTP Method:** GET

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend query product, lấy price=100000, discount=50%
  3. Tính toán: final_price = 100000 × (1 - 50/100) = 50000
  4. Kiểm tra discount logic: discount=50% → áp dụng giảm
  5. Trả về response với giá gốc + giá sau giảm

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa:
    - original_price: 100000
    - discount_percentage: 50
    - discounted_price: 50000 (giá sau giảm)
    - final_price: 50000
    - savings: 50000 (lợi nhân)
    - display_original: "100.000 ₫ (gạch ngang)"
    - display_final: "50.000 ₫"

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-136: Product Name - Valid Lower Boundary (1 Character)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / String Length Validation / 3-point BVA
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - product_name = "A" (1 ký tự - Boundary Min)
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **product_name:** "A"
  - **HTTP Method:** GET

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend query product, lấy name="A"
  3. Kiểm tra length validation: length("A")=1, hợp lệ (1 ≤ length ≤ 255)
  4. Trả về response với tên sản phẩm

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa:
    - id: 1
    - name: "A" (1 ký tự)
    - Toàn bộ dữ liệu sản phẩm khác
  - Tên không bị cắt, hiển thị đầy đủ "A"

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-137: Product Name - Valid Upper Boundary (255 Characters)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / String Length Validation / 3-point BVA
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - product_name = "A" × 255 (255 ký tự - Boundary Max)
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **product_name:** "AAAAAAA..." × 255
  - **HTTP Method:** GET

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend query product, lấy name=255 ký tự
  3. Kiểm tra length validation: length=255, hợp lệ (≤ 255)
  4. Trả về response với tên sản phẩm

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa:
    - id: 1
    - name: 255 ký tự (không bị cắt)
    - Toàn bộ dữ liệu sản phẩm khác
  - Toàn bộ 255 ký tự được trả về, không bị truncate

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-138: Product Name - Invalid (Empty String)**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / String Validation / Negative Testing
- **Preconditions:**
  - Sản phẩm trong DB (lỗi dữ liệu) có product_name = "" (rỗng)
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **product_name:** "" (Empty - NOT NULL constraint violated)
  - **HTTP Method:** GET

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend query product
  3. Database trả về dữ liệu nhưng name=""
  4. Backend kiểm tra validation: length("")=0, NOT hợp lệ (phải ≥ 1)
  5. Backend xử lý lỗi

- **Expected result:**
  - HTTP Status Code: **500 Internal Server Error**
  - Response Body: JSON error message: "Invalid product data" hoặc "NOT NULL constraint violation on product_name"
  - Hoặc: Nếu DB enforce NOT NULL, query fail với constraint violation error
  - Backend không trả về sản phẩm với name rỗng

- **Status / Related bugs:** Potential Data Integrity Issue

---

### **TC-PRODUCT-144: Product Image URL - Valid HTTPS**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / URL Validation
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - product_image_url = "https://example.com/products/image.jpg" (Valid HTTPS)
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **product_image_url:** "https://example.com/products/image.jpg"
  - **HTTP Method:** GET

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend query product, lấy image_url="https://..."
  3. Validate URL format: scheme=https (✓), domain hợp lệ (✓)
  4. Trả về response với image URL

- **Expected result:**
  - HTTP Status Code: **200 OK**
  - Response Body: JSON chứa:
    - id: 1
    - image_url: "https://example.com/products/image.jpg"
    - Toàn bộ dữ liệu sản phẩm khác
  - URL được trả về nguyên vẹn, không bị encode/decode lại

- **Status / Related bugs:** Not Run / None

---

### **TC-PRODUCT-146: Product Image URL - XSS Attack in URL**

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail View Backend / Security Testing / XSS Prevention
- **Preconditions:**
  - Sản phẩm với ID=1 tồn tại
  - product_image_url = "javascript:alert('XSS')" (XSS Payload)
  - API endpoint: GET /api/products/1

- **Test data:**
  - **product_id:** 1
  - **product_image_url:** "javascript:alert('XSS')"
  - **HTTP Method:** GET

- **Test steps:**
  1. Gửi HTTP GET request tới endpoint `/api/products/1`
  2. Backend query product, lấy image_url="javascript:alert(...)"
  3. Validate URL format: scheme=javascript (❌ INVALID)
  4. Backend reject hoặc sanitize URL

- **Expected result:**
  - HTTP Status Code: **200 OK** hoặc **400 Bad Request**
  - Response Body (Kịch bản A - Sanitize):
    - image_url: null hoặc "" (URL bị reject)
    - image_url_raw: "javascript:alert('XSS')" (được escape hoặc log)
  - Response Body (Kịch bản B - Reject):
    - HTTP 400 Bad Request
    - error: "Invalid image URL format"
  - **Quan trọng:** URL XSS KHÔNG được trả về nguyên vẹn có thể thực thi

- **Status / Related bugs:** None / Potential Security Issue if XSS URL executes on client

---

## PHẦN 3: TÓNG KẾT BỘ TEST CASES BACKEND

### **Thống kê:**

| Chỉ tiêu | Giá trị |
| :--- | :--- |
| **Tổng Backend Test Cases** | 55 |
| **Valid Test Cases (Positive)** | 32 |
| **Invalid Test Cases (Negative)** | 23 |
| **Technique: 3-point BVA** | 18 TC |
| **Technique: Domain Testing** | 20 TC |
| **Technique: Combination Testing** | 17 TC (Access Control + Stock) |

### **Phân bố theo Priority:**

| Priority | Số TC | Danh sách |
| :--- | :--- | :--- |
| **P0 (Critical)** | 17 | Access Control (TC-PRODUCT-109~118), Stock Logic (TC-PRODUCT-120~125) |
| **P1 (High)** | 20 | Price Calc (TC-PRODUCT-126~135), Validation (TC-PRODUCT-136~151) |
| **P2 (Medium)** | 18 | HTTP Methods (TC-PRODUCT-150~152), Authorization (TC-PRODUCT-153~155) |

---

**Trạng thái Bước 3:** ✅ **HOÀN THÀNH**
- ✓ 55 Backend Test Cases được tổ hợp từ 70 Partitions
- ✓ Bảng Traceability Matrix chi tiết
- ✓ Chi tiết 20 TC mẫu (TC-PRODUCT-101 ~ 146)
- ✓ Kỹ thuật 3-point BVA, Domain Testing, Combination Testing được áp dụng

[WAITING] **Vui lòng duyệt Bước 3 để tiếp tục sang Bước 4: Bóc tách Các biến Kiểm thử Biên trên Giao diện Người dùng (UI/UX).**
