# FR-06: Product Detail View - BƯỚC 1: Phân tích Biến Hệ thống & Điều kiện Ràng buộc (Backend/Logic)

---

## PHẦN 1: DANH SÁCH BIẾN HỆ THỐNG BACKEND/LOGIC

| Tên biến | Kiểu dữ liệu | Mô tả ràng buộc kỹ thuật | Nguồn dữ liệu | Phạm vi giá trị |
| :--- | :--- | :--- | :--- | :--- |
| **product_id** | Integer | Định danh sản phẩm truyền qua URL path `/products/:id`. Được sử dụng để query sản phẩm từ DB. Giá trị phải > 0 và tồn tại trong bảng products. | URL Parameter | 1 ≤ product_id ≤ max_product_id (tùy hệ thống, giả sử ≤ 10000) |
| **visibility_status** | String (Enum) | Trạng thái hiển thị sản phẩm: Active (công khai), Inactive (ẩn khỏi Guest/Member), Draft (chỉ Admin xem). Ảnh hưởng trực tiếp đến access control logic trên backend. | Database (products table) | Giá trị hợp lệ: "Active", "Inactive", "Draft" |
| **stock_quantity** | Integer | Số lượng tồn kho của sản phẩm. Kiểm soát khả năng thêm vào giỏ hàng. Nếu stock = 0, không cho phép thêm vào giỏ. Nếu stock > 0, người dùng có thể thêm từ 1 đến stock. | Database (products table) | 0 ≤ stock_quantity ≤ max_stock (giả sử max_stock = 50) |
| **user_role** | String (Enum) | Vai trò người dùng lấy từ JWT Token hoặc session. Xác định quyền truy cập chi tiết sản phẩm. Guest không đăng nhập, Member đã đăng nhập, Admin có toàn quyền. | JWT Token / Session (Authorization header) | Giá trị hợp lệ: "Guest", "Member", "Admin" |
| **product_price** | Float / Decimal | Giá sản phẩm tính bằng VNĐ. Dùng cho hiển thị và tính toán giảm giá. Phải ≥ 0, không được âm. | Database (products table) | price ≥ 0, thường ≤ 1,000,000,000 VNĐ |
| **category_id** | Integer | Khóa ngoại tham chiếu bảng categories. Dùng để hiển thị danh mục sản phẩm và kiểm tra tính hợp lệ. | Database (products table) | 1 ≤ category_id, phải tồn tại trong bảng categories |
| **discount_percentage** | Integer / Float | Phần trăm giảm giá áp dụng cho sản phẩm (nếu có coupon hoặc khuyến mãi). Không được âm hoặc > 100%. | Database (products table hoặc promotions table) | 0 ≤ discount_percentage ≤ 100 (%) |
| **product_name** | String (VARCHAR) | Tên sản phẩm. Độ dài bị ràng buộc trong DB schema, thường là VARCHAR(255). Phải khác rỗng. | Database (products table) | 1 ≤ length(product_name) ≤ 255 ký tự |
| **product_description** | String (TEXT) | Mô tả chi tiết sản phẩm. Có thể dài tùy ý, phải escape/sanitize trước khi render. | Database (products table) | 0 ≤ length(product_description) ≤ 5000 ký tự |
| **product_image_url** | String (VARCHAR) | Đường dẫn ảnh sản phẩm. Phải là URL hợp lệ hoặc relative path. Dùng để hiển thị trên UI. | Database (products table) | length(product_image_url) ≤ 2000 ký tự, phải có format URL hợp lệ |
| **is_featured** | Boolean | Cờ để xác định sản phẩm nổi bật. Ảnh hưởng đến hiển thị trên trang danh sách. | Database (products table) | True / False |
| **created_at** | Timestamp | Thời gian tạo sản phẩm. Dùng cho audit trail. | Database (products table) | Timestamp hợp lệ, thường ≤ current_timestamp |
| **updated_at** | Timestamp | Thời gian cập nhật sản phẩm lần cuối. Dùng cho cache invalidation. | Database (products table) | Timestamp hợp lệ, thường ≤ current_timestamp |
| **request_method** | String | HTTP method của request (GET, POST, etc.). Để kiểm soát loại request được phép. | HTTP Request Header | Thường là "GET" để xem chi tiết sản phẩm |
| **query_parameters** | String | Các tham số query (nếu có), ví dụ: ?lang=en&utm_source=google. Có thể ảnh hưởng đến format response. | URL Query String | Tuỳ điều kiện, thường optional |

---

## PHẦN 2: DANH SÁCH CÁC RÀNG BUỘC LOGIC CHÉO (CROSS-SYSTEM CONSTRAINTS)

### **C1: Ràng buộc Truy cập Hệ thống (Access Control)**
- **Mô tả:** Quyền truy cập chi tiết sản phẩm phụ thuộc vào kết hợp của `visibility_status` + `user_role`.
- **Qui tắc:**
  - Nếu visibility_status = "Active" → Toàn bộ Guest, Member, Admin đều xem được
  - Nếu visibility_status = "Inactive" → Chỉ Admin xem được (Guest/Member nhận 403 Forbidden hoặc 404 Not Found)
  - Nếu visibility_status = "Draft" → Chỉ Admin xem được (Guest/Member nhận 403 Forbidden hoặc 404 Not Found)
- **Tác động:** Nếu vi phạm, hệ thống phải reject request ngay ở backend trước khi trả về dữ liệu
- **Precedence:** Backend access control > Frontend UI control

---

### **C2: Ràng buộc Giỏ Hàng (Add-to-Cart Logic)**
- **Mô tả:** Khi user cố gắng thêm sản phẩm vào giỏ hàng, phải kiểm tra kết hợp: `stock_quantity` + `quantity_input` + `user_role`.
- **Qui tắc:**
  - Nếu stock_quantity = 0 → Không cho phép thêm, trả về lỗi "Hết hàng"
  - Nếu stock_quantity > 0 → Cho phép thêm, nhưng quantity_input phải ≤ stock_quantity
  - Nếu quantity_input > stock_quantity → Từ chối, trả về lỗi "Vượt quá tồn kho"
  - Guest: Giỏ lưu ở localStorage, không persist vào DB
  - Member: Giỏ lưu vào DB, persist trong session người dùng
  - Admin: Có thể thêm (nếu cần test) hoặc bị restrict tuỳ thiết kế
- **Tác động:** Lỏng hệ thống → Cho phép user mua nhiều hơn tồn kho, dẫn tới overbooking
- **Precedence:** Kiểm tra backend trước

---

### **C3: Ràng buộc Giảm Giá (Discount Calculation)**
- **Mô tả:** Giảm giá được tính toán dựa trên: `product_price` + `discount_percentage`.
- **Qui tắc:**
  - Nếu discount_percentage = 0% → Giá sau = product_price (không giảm)
  - Nếu 0 < discount_percentage ≤ 100% → Giá sau = product_price × (1 - discount_percentage/100)
  - Nếu discount_percentage > 100% → Lỗi, từ chối hoặc đặt lại = 100%
  - Nếu discount_percentage < 0% → Lỗi, từ chối hoặc đặt lại = 0%
  - Final price phải ≥ 0 (không âm)
- **Tác động:** Lỏng hệ thống → Mất lợi nhuận (discount > 100%) hoặc logic lỗi (price âm)
- **Precedence:** Kiểm tra backend + DB constraint

---

### **C4: Ràng buộc Dữ liệu Cơ bản (Data Integrity)**
- **Mô tả:** Toàn bộ dữ liệu sản phẩm phải đảm bảo NOT NULL cho các trường bắt buộc.
- **Qui tắc:**
  - product_id: NOT NULL, PRIMARY KEY, UNIQUE
  - product_name: NOT NULL, VARCHAR(255)
  - product_price: NOT NULL, >= 0
  - stock_quantity: NOT NULL, DEFAULT = 0, >= 0
  - visibility_status: NOT NULL, DEFAULT = "Active", CHECK IN ("Active", "Inactive", "Draft")
  - category_id: NOT NULL, FOREIGN KEY
  - created_at: NOT NULL, DEFAULT = CURRENT_TIMESTAMP
- **Tác động:** Vi phạm → Dữ liệu corrupt, query fail, response error 500
- **Precedence:** DB schema level (strict)

---

### **C5: Ràng buộc Yêu cầu HTTP (Request Validation)**
- **Mô tả:** Request phải có đúng format và parameter hợp lệ.
- **Qui tắc:**
  - HTTP Method: Phải là GET (hoặc HEAD)
  - URL format: `/products/:id` hoặc `/api/products/:id`
  - product_id (URL param): Phải là số nguyên > 0, không phải chuỗi chữ hay ký tự đặc biệt
  - Authorization header: Nếu user_role = "Member" hoặc "Admin", phải có JWT Token hợp lệ và chưa expired
  - Content-Type response: Phải là application/json (hoặc HTML tuỳ thiết kế)
- **Tác động:** Vi phạm → Backend từ chối, trả về 400 Bad Request, 401 Unauthorized, 405 Method Not Allowed
- **Precedence:** Middleware validation (trước khi vào handler)

---

### **C6: Ràng buộc Xác thực Dữ liệu (Input/Output Validation)**
- **Mô tả:** Toàn bộ dữ liệu từ DB phải được sanitize/escape trước khi trả về API.
- **Qui tắc:**
  - product_name, product_description: Escape HTML/JavaScript tags, prevent XSS injection
  - product_image_url: Validate format URL, không cho phép javascript: hoặc data: protocol
  - Numeric fields (price, stock, discount): Validate kiểu dữ liệu, range
  - String fields: Validate độ dài, ký tự hợp lệ
- **Tác động:** Vi phạm → XSS attack, SQL injection, data corruption
- **Precedence:** Backend sanitization (bắt buộc)

---

### **C7: Ràng buộc Hiệu Năng (Performance)**
- **Mô tả:** Query backend không được vượt quá thời gian timeout cho phép.
- **Qui tắc:**
  - Response time: Thường ≤ 500ms (tuỳ SLA)
  - Database query: Nên sử dụng index trên product_id, visibility_status để tối ưu
  - Caching: Có thể cache response trong CDN hoặc Redis để giảm tải DB
- **Tác động:** Vi phạm → Timeout 504 Gateway Timeout, user experience tệ
- **Precedence:** Infrastructure/DevOps level

---

## PHẦN 3: TÓNG KẾT PHÂN TÍCH BIẾN HỆ THỐNG

### **Phân loại Biến theo Loại:**

| Loại Biến | Số lượng | Danh sách |
| :--- | :--- | :--- |
| **Input Parameter (URL/Request)** | 3 | product_id, request_method, query_parameters |
| **System State Variable (Database)** | 11 | visibility_status, stock_quantity, product_price, category_id, discount_percentage, product_name, product_description, product_image_url, is_featured, created_at, updated_at |
| **Context/Session Variable** | 1 | user_role |
| **Tổng cộng** | **15 biến** | - |

### **Phân loại theo Tính Chất:**

| Tính chất | Số lượng | Ví dụ |
| :--- | :--- | :--- |
| **Numeric (kiểm thử biên)** | 4 | product_id, stock_quantity, product_price, discount_percentage |
| **String/Enum (kiểm thử domain)** | 6 | visibility_status, user_role, request_method, product_name, product_description, product_image_url |
| **Timestamp (kiểm thử thời gian)** | 2 | created_at, updated_at |
| **Boolean** | 1 | is_featured |
| **Foreign Key** | 1 | category_id |
| **Query String** | 1 | query_parameters |

### **Độ Ưu Tiên Kiểm Thử (Testing Priority):**

| Mức Độ | Ràng Buộc | Biến Liên Quan |
| :--- | :--- | :--- |
| **Critical (P0)** | Access Control (C1) | visibility_status, user_role |
| **Critical (P0)** | Add-to-Cart Logic (C2) | stock_quantity, user_role |
| **High (P1)** | Discount Calculation (C3) | discount_percentage, product_price |
| **High (P1)** | Data Integrity (C4) | product_id, product_name, product_price, stock_quantity, visibility_status |
| **High (P1)** | Request Validation (C5) | product_id, request_method, user_role |
| **Medium (P2)** | Data Sanitization (C6) | product_name, product_description, product_image_url |
| **Medium (P2)** | Performance (C7) | - (infrastructure level) |

---

**Trạng thái Bước 1:** ✅ **HOÀN THÀNH**
- ✓ 15 biến hệ thống backend/logic được xác định
- ✓ 7 ràng buộc logic chéo được phân tích
- ✓ Độ ưu tiên kiểm thử được xác định

[WAITING] **Vui lòng duyệt Bước 1 để tiếp tục sang Bước 2: Phân hoạch Tương đương & Xác định Miền Giá trị.**
