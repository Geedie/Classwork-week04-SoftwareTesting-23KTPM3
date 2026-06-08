# FR-06: Product Detail View - BVA Bước 2: Sinh các giá trị kiểm thử biên cụ thể

## Giả định tham số hệ thống:
- **Max_Stock** = 50 (tồn kho tối đa của sản phẩm)
- **Max_Product_ID** = 10000 (ID sản phẩm lớn nhất trong DB)
- **Max_Related_Products** = 10 (số sản phẩm liên quan tối đa)
- **Max_Available_Sizes** = 10 (số size variants tối đa)
- **Max_Available_Colors** = 10 (số màu variants tối đa)
- **Max_Price** = 1,000,000,000 VNĐ (giá tối đa hệ thống)

---

## Phần 1: Bảng giá trị kiểm thử biên cụ thể

| Tên biến UI | Kỹ thuật áp dụng | Điểm biên phân tích | Giá trị kiểm thử cụ thể (Test Data Input) | Phân loại Vùng (Valid / Invalid) |
| :--- | :--- | :--- | :--- | :--- |
| **product_id** | 3-point BVA | Biên dưới (Min = 1) | - 0<br>- 1<br>- 2 | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **product_id** | 3-point BVA | Biên trên (Max = 10000) | - 9999<br>- 10000<br>- 10001 | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **quantity_input** | 3-point BVA | Biên dưới (Min = 1) | - 0<br>- 1<br>- 2 | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **quantity_input** | 3-point BVA | Biên trên (Max = 50) | - 49<br>- 50<br>- 51 | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **price_display** | 3-point BVA | Biên dưới (Min = 0) | - -1 VNĐ<br>- 0 VNĐ<br>- 1 VNĐ | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **price_display** | 3-point BVA | Biên trên (Max = 1,000,000,000) | - 999,999,999 VNĐ<br>- 1,000,000,000 VNĐ<br>- 1,000,000,001 VNĐ | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **stock_quantity_display** | 3-point BVA | Biên dưới (Min = 0) | - -1<br>- 0<br>- 1 | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **product_name** | 3-point BVA | Biên dưới (Min = 1 ký tự) | - "" (0 ký tự)<br>- "A" (1 ký tự)<br>- "AB" (2 ký tự) | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **product_name** | 3-point BVA | Biên trên (Max = 255 ký tự) | - "A" × 254 ký tự<br>- "A" × 255 ký tự<br>- "A" × 256 ký tự | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **product_description** | 3-point BVA | Biên dưới (Min = 0 ký tự) | - -1 (không áp dụng)<br>- "" (0 ký tự)<br>- "A" (1 ký tự) | - N/A<br>- Valid (Min)<br>- Valid (Just Above) |
| **product_description** | 3-point BVA | Biên trên (Max = 5000 ký tự) | - "A" × 4999 ký tự<br>- "A" × 5000 ký tự<br>- "A" × 5001 ký tự | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **product_image_url** | 2-point BVA | Format hợp lệ | - "https://example.com/image.jpg"<br>- "http://cdn.example.com/product/123.png"<br>- "/images/product-1.jpg" | - Valid (HTTPS)<br>- Valid (HTTP)<br>- Valid (Relative Path) |
| **product_image_url** | 2-point BVA | Format không hợp lệ | - "javascript:alert('XSS')"<br>- "data:text/html,<script>alert('XSS')</script>"<br>- "invalid-url"<br>- "" (rỗng) | - Invalid (XSS injection)<br>- Invalid (Data URI abuse)<br>- Invalid (Malformed)<br>- Invalid (Empty) |
| **category_name** | 3-point BVA | Biên dưới (Min = 1 ký tự) | - "" (0 ký tự)<br>- "A" (1 ký tự)<br>- "AB" (2 ký tự) | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **category_name** | 3-point BVA | Biên trên (Max = 100 ký tự) | - "A" × 99 ký tự<br>- "A" × 100 ký tự<br>- "A" × 101 ký tự | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **visibility_status** | 2-point BVA | Giá trị hợp lệ (Enum) | - "Active"<br>- "Inactive"<br>- "Draft" | - Valid<br>- Valid<br>- Valid |
| **visibility_status** | 2-point BVA | Giá trị không hợp lệ (Enum) | - "ACTIVE" (case sensitive)<br>- "active" (case sensitive)<br>- "Unknown"<br>- "" (rỗng)<br>- "Activ" (typo) | - Invalid<br>- Invalid<br>- Invalid<br>- Invalid<br>- Invalid |
| **user_role** | 2-point BVA | Giá trị hợp lệ (Enum) | - "Guest"<br>- "Member"<br>- "Admin" | - Valid<br>- Valid<br>- Valid |
| **user_role** | 2-point BVA | Giá trị không hợp lệ (Enum) | - "GUEST" (case sensitive)<br>- "guest" (case sensitive)<br>- "SuperAdmin"<br>- "" (rỗng)<br>- "User" (typo) | - Invalid<br>- Invalid<br>- Invalid<br>- Invalid<br>- Invalid |
| **discount_percentage** | 3-point BVA | Biên dưới (Min = 0%) | - -1%<br>- 0%<br>- 1% | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **discount_percentage** | 3-point BVA | Biên trên (Max = 100%) | - 99%<br>- 100%<br>- 101% | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **discounted_price_display** | 3-point BVA | Biên dưới (Min = 0 VNĐ) | - -1 VNĐ<br>- 0 VNĐ<br>- 1 VNĐ | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **add_to_cart_button_state** | 2-point BVA | Trạng thái hợp lệ | - "enabled"<br>- "disabled" | - Valid<br>- Valid |
| **add_to_cart_button_state** | 2-point BVA | Trạng thái không hợp lệ | - "enable" (typo)<br>- "Enabled" (case sensitive)<br>- "" (rỗng)<br>- "active" (wrong enum value) | - Invalid<br>- Invalid<br>- Invalid<br>- Invalid |
| **product_rating_display** | 3-point BVA | Biên dưới (Min = 0.0 sao) | - -0.1 sao<br>- 0.0 sao<br>- 0.1 sao | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **product_rating_display** | 3-point BVA | Biên trên (Max = 5.0 sao) | - 4.9 sao<br>- 5.0 sao<br>- 5.1 sao | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **review_count_display** | 3-point BVA | Biên dưới (Min = 0 đánh giá) | - -1<br>- 0<br>- 1 | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **available_sizes** | 3-point BVA | Biên dưới (Min = 1 size) | - 0 sizes (list rỗng)<br>- 1 size (["S"])<br>- 2 sizes (["S", "M"]) | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **available_sizes** | 3-point BVA | Biên trên (Max = 10 sizes) | - 9 sizes (["XS", "S", "M", "L", "XL", "XXL", "XXXL", "4XL", "5XL"])<br>- 10 sizes (thêm "6XL")<br>- 11 sizes (thêm "7XL") | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **available_colors** | 3-point BVA | Biên dưới (Min = 1 màu) | - 0 colors (list rỗng)<br>- 1 color (["Red"])<br>- 2 colors (["Red", "Blue"]) | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **available_colors** | 3-point BVA | Biên trên (Max = 10 màu) | - 9 colors (["Red", "Blue", "Green", "Yellow", "Black", "White", "Gray", "Purple", "Orange"])<br>- 10 colors (thêm "Pink")<br>- 11 colors (thêm "Brown") | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **related_products_count** | 3-point BVA | Biên dưới (Min = 0 sản phẩm) | - -1<br>- 0<br>- 1 | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **related_products_count** | 3-point BVA | Biên trên (Max = 10 sản phẩm) | - 9<br>- 10<br>- 11 | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **product_sku** | 3-point BVA | Biên dưới (Min = 1 ký tự) | - "" (0 ký tự)<br>- "A" (1 ký tự)<br>- "AB" (2 ký tự) | - Invalid (OOB)<br>- Valid (Min)<br>- Valid (Just Above) |
| **product_sku** | 3-point BVA | Biên trên (Max = 50 ký tự) | - "A" × 49 ký tự<br>- "A" × 50 ký tự<br>- "A" × 51 ký tự | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **product_sku** | 2-point BVA | Format ký tự hợp lệ | - "SKU-123-ABC"<br>- "PROD-001-XY"<br>- "123ABC" | - Valid (with dashes)<br>- Valid (with dashes)<br>- Valid (no special char) |
| **product_sku** | 2-point BVA | Format ký tự không hợp lệ | - "SKU@123" (special char)<br>- "SKU 123" (space)<br>- "SKU_123" (underscore) | - Invalid<br>- Invalid<br>- Invalid |
| **shipment_time_range** | 3-point BVA | Biên dưới (Min = 0 ký tự) | - -1 (không áp dụng)<br>- "" (0 ký tự)<br>- "A" (1 ký tự) | - N/A<br>- Valid (Min)<br>- Valid (Just Above) |
| **shipment_time_range** | 3-point BVA | Biên trên (Max = 100 ký tự) | - "A" × 99 ký tự<br>- "A" × 100 ký tự<br>- "A" × 101 ký tự | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **shipment_time_range** | 2-point BVA | Format hợp lệ | - "3-5 ngày"<br>- "Giao hôm nay"<br>- "Giao trong 2 giờ"<br>- "Liên hệ cửa hàng" | - Valid<br>- Valid<br>- Valid<br>- Valid |
| **warranty_text** | 3-point BVA | Biên dưới (Min = 0 ký tự) | - -1 (không áp dụng)<br>- "" (0 ký tự)<br>- "A" (1 ký tự) | - N/A<br>- Valid (Min)<br>- Valid (Just Above) |
| **warranty_text** | 3-point BVA | Biên trên (Max = 500 ký tự) | - "A" × 499 ký tự<br>- "A" × 500 ký tự<br>- "A" × 501 ký tự | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **coupon_code_input** | 3-point BVA | Biên dưới (Min = 0 ký tự) | - -1 (không áp dụng)<br>- "" (0 ký tự - không nhập)<br>- "A" (1 ký tự) | - N/A<br>- Valid (Min)<br>- Valid (Just Above) |
| **coupon_code_input** | 3-point BVA | Biên trên (Max = 50 ký tự) | - "A" × 49 ký tự<br>- "A" × 50 ký tự<br>- "A" × 51 ký tự | - Valid (Just Below)<br>- Valid (Max)<br>- Invalid (OOB) |
| **coupon_code_input** | 2-point BVA | Format ký tự hợp lệ | - "DISCOUNT-2024"<br>- "SUMMER50"<br>- "ABC123-XYZ" | - Valid<br>- Valid<br>- Valid |
| **coupon_code_input** | 2-point BVA | Format ký tự không hợp lệ | - "DISCOUNT@2024" (ký tự đặc biệt)<br>- "DISCOUNT 2024" (space)<br>- "ĐẶCBIỆT" (ký tự Unicode) | - Invalid<br>- Invalid<br>- Invalid |

---

## Phần 2: Tóm tắt phân tích kỹ thuật

### Phân bố Kỹ thuật BVA theo biến:

| Kỹ thuật | Số lượng biến | Danh sách biến |
| :--- | :--- | :--- |
| **3-point BVA (Numeric/Length)** | 24 | product_id, quantity_input, price_display, stock_quantity_display, product_name, product_description, category_name, discount_percentage, product_rating_display, review_count_display, available_sizes, available_colors, related_products_count, product_sku, shipment_time_range, warranty_text, coupon_code_input, discounted_price_display |
| **2-point BVA (Enum/URL Format)** | 10 | product_image_url, visibility_status, user_role, add_to_cart_button_state, product_sku (format), shipment_time_range (format), coupon_code_input (format) |
| **Tổng cộng** | **34** | **17 biến UI với các điểm biên khác nhau** |

### Phân loại giá trị biên:

| Phân loại | Số lượng | Ký hiệu | Mô tả |
| :--- | :--- | :--- | :--- |
| **Valid - Min** | ~17 | B (Boundary) | Giá trị tại biên dưới hợp lệ |
| **Valid - Just Above Min** | ~17 | JA (Just Above) | Giá trị ngay sát trên biên dưới |
| **Valid - Just Below Max** | ~17 | JB (Just Below) | Giá trị ngay sát dưới biên trên |
| **Valid - Max** | ~17 | B (Boundary) | Giá trị tại biên trên hợp lệ |
| **Invalid - OOB Min** | ~17 | OOB (Out of Boundary) | Giá trị vượt ra ngoài biên dưới |
| **Invalid - OOB Max** | ~17 | OOB (Out of Boundary) | Giá trị vượt ra ngoài biên trên |
| **Valid - Enum** | ~10 | Enum (Valid values) | Các giá trị enum hợp lệ |
| **Invalid - Enum** | ~15 | Enum (Invalid values) | Các giá trị enum không hợp lệ |

---

## Phần 3: Hướng dẫn chuẩn bị Test Data

### Nhóm 1: Numeric Boundary (Số nguyên)
- Các biến: product_id, quantity_input, discount_percentage, review_count_display, related_products_count
- Chuẩn bị: Min-1, Min, Min+1, Max-1, Max, Max+1

### Nhóm 2: String Length Boundary (Độ dài ký tự)
- Các biến: product_name, product_description, category_name, product_sku, shipment_time_range, warranty_text, coupon_code_input
- Chuẩn bị: Empty string, 1 char, 2 chars, ..., Max-1 chars, Max chars, Max+1 chars

### Nhóm 3: Floating Point Boundary (Số thực)
- Các biến: price_display, discounted_price_display, product_rating_display
- Chuẩn bị: Negative, 0, Small positive, Near max, Max, Over max

### Nhóm 4: Enum Testing (Giá trị hạng mục)
- Các biến: visibility_status, user_role, add_to_cart_button_state
- Chuẩn bị: Valid enums (case-sensitive), Invalid enums, Typos, Empty values

### Nhóm 5: Array/Collection Boundary (Số phần tử)
- Các biến: available_sizes, available_colors
- Chuẩn bị: Empty array, 1 element, 2 elements, ..., Max-1 elements, Max elements, Max+1 elements

### Nhóm 6: URL/Format Validation (Kiểm tra định dạng)
- Các biến: product_image_url, product_sku (format), coupon_code_input (format)
- Chuẩn bị: Valid formats, Invalid formats, XSS injection attempts, Malformed URLs

---

**Trạng thái:** Danh sách giá trị biên cụ thể đã hoàn thành. Sẵn sàng chuyển sang Bước 3 (kết hợp để viết Test Cases hoàn chỉnh).
