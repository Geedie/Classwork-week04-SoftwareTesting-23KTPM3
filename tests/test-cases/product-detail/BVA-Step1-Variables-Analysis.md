# FR-06: Product Detail View - BVA Bước 1: Xác định Biến UI

## Phần 1: Danh sách toàn bộ biến UI có áp dụng BVA

| Tên biến trên UI (UI Variable) | Kiểu dữ liệu / Định dạng | Mô tả ràng buộc kỹ thuật trên UI | Phạm vi biên lý thuyết (Theoretical Boundary Range) |
| :--- | :--- | :--- | :--- |
| product_id | Integer (URL Parameter / Path) | Định danh sản phẩm được truyền qua URL path `/products/:id`. Dùng để lấy thông tin sản phẩm từ DB. | ID sản phẩm phải là số nguyên dương > 0, tối đa bằng ID lớn nhất trong DB (max_product_id). ID ≤ 0 hoặc không tồn tại sẽ trả lỗi. |
| quantity_input | Integer | Ô nhập số lượng sản phẩm muốn thêm vào giỏ hàng. Input field trên giao diện. | Từ 1 đến stock_quantity của sản phẩm đó. Không được nhập ≤ 0, không được vượt quá tồn kho. |
| price_display | Float / Currency Format (VNĐ) | Vùng hiển thị giá sản phẩm dưới dạng text/label. Định dạng: dấu phân cách nghìn (X.XXX.XXX ₫). | Giá ≥ 0. Nếu giá là 0, có thể hiển thị "Miễn phí" hoặc "0 ₫". Giá âm không hợp lệ. Giá cao nhất không vượt quá giá tối đa hệ thống cho phép. |
| stock_quantity_display | Integer (Display Only) | Vùng hiển thị số lượng tồn kho hiện có (ví dụ: "Còn hàng (10)"). Có thể là text động hoặc badge. | Từ 0 đến max_stock của sản phẩm. Nếu = 0 hiển thị "Hết hàng". Nếu > 0 hiển thị "Còn hàng (n)" hoặc chỉ số lượng. |
| product_name | String (Text Display) | Tiêu đề/tên sản phẩm hiển thị trên UI. | Độ dài: từ 1 đến 255 ký tự. Không được rỗng. Phải được escape/sanitize trước khi render (chống XSS). |
| product_description | String (Text Display - Multi-line) | Mô tả chi tiết sản phẩm, có thể chứa định dạng (HTML escape, markdown, plain text). | Độ dài: từ 0 đến 5000 ký tự. Có thể rỗng. Phải được escape/sanitize trước khi render. Độ dài lớn có thể ảnh hưởng hiệu năng render. |
| product_image_url | String (URL / Image Source) | Đường dẫn ảnh sản phẩm được render trong `<img src="">`. | URL phải có format hợp lệ (http://, https://, hoặc relative path). Nếu URL không hợp lệ hoặc ảnh load lỗi, hiển thị placeholder. Độ dài URL ≤ 2000 ký tự. |
| category_name | String (Text Display) | Tên danh mục sản phẩm được hiển thị liên kết hoặc label. | Độ dài: từ 1 đến 100 ký tự. Không được rỗng. Phải tương ứng với category_id lưu trong DB. |
| visibility_status | String (Display / Control Logic) | Trạng thái hiển thị của sản phẩm: "Active", "Inactive", "Draft". Ảnh hưởng quyền truy cập và khả năng hiển thị UI. | Giá trị hợp lệ: "Active", "Inactive", "Draft". Chỉ sản phẩm Active mới hiển thị cho Guest/Member. Inactive/Draft chỉ Admin xem. |
| user_role | String (Control Logic / Session State) | Vai trò người dùng hiện tại (từ JWT Token): "Guest", "Member", "Admin". Điều khiển quyền truy cập chi tiết sản phẩm. | Giá trị hợp lệ: "Guest", "Member", "Admin". Nếu role không hợp lệ, xử lý như Guest (quyền tối thiểu). |
| discount_percentage | Integer / Float (Display) | Phần trăm giảm giá áp dụng cho sản phẩm (nếu có mã coupon hoặc khuyến mãi). | Từ 0 đến 100 (%). Nếu = 0, không hiển thị vùng giảm giá. Nếu > 0, hiển thị giá gốc (gạch ngang) + giá sau giảm. |
| discounted_price_display | Float / Currency Format (VNĐ) | Giá sau khi áp dụng discount (nếu có mã giảm giá). Hiển thị bên cạnh giá gốc. | Giá sau giảm ≥ 0 và < price_original. Định dạng: dấu phân cách nghìn. Nếu không có discount, trường này ẩn hoặc không hiển thị. |
| add_to_cart_button_state | String (UI Control State) | Trạng thái nút "Thêm vào giỏ": "enabled" (kích hoạt) hoặc "disabled" (vô hiệu hóa). | Nút enabled khi: stock > 0 AND user_role ≠ "admin_only" AND quantity_input ≤ stock. Nút disabled khi: stock = 0 hoặc quantity_input > stock. |
| product_rating_display | Float (Display) | Điểm đánh giá trung bình của sản phẩm (ví dụ: 4.5 sao). | Từ 0 đến 5.0 sao (scale). Hiển thị: "4.5/5" hoặc biểu tượng sao. Nếu chưa có đánh giá, hiển thị "Chưa có đánh giá" hoặc "0/5". |
| review_count_display | Integer (Display) | Số lượng đánh giá/bình luận sản phẩm. | Từ 0 đến N (không giới hạn). Nếu = 0, hiển thị "Chưa có đánh giá". Nếu > 0, hiển thị "(X) đánh giá" hoặc link "Xem X bình luận". |
| available_sizes | Array / String (Display / Select) | Danh sách kích cỡ sản phẩm có sẵn (nếu sản phẩm có variants). Hiển thị dạng dropdown, radio button, hoặc badge. | Ít nhất 1 size có sẵn (min = 1). Tối đa N sizes (tùy hệ thống, ví dụ: 10 sizes). Nếu tất cả size hết hàng, vô hiệu hóa dropdown hoặc hiển thị "Hết hàng". |
| available_colors | Array / String (Display / Select) | Danh sách màu sắc sản phẩm có sẵn (nếu sản phẩm có variants). | Ít nhất 1 màu (min = 1). Tối đa N màu. Nếu tất cả màu hết hàng, vô hiệu hóa dropdown hoặc hiển thị "Hết hàng". |
| related_products_count | Integer (Display) | Số lượng sản phẩm liên quan được hiển thị ở cuối trang. | Từ 0 đến max_related_products (ví dụ: 10). Nếu = 0, ẩn phần "Sản phẩm liên quan". Nếu > 0, hiển thị carousel hoặc grid danh sách. |
| product_sku | String (Display) | Mã SKU (Stock Keeping Unit) sản phẩm, hiển thị trên UI cho mục đích tham khảo. | Độ dài: từ 1 đến 50 ký tự. Format: có thể chứa chữ, số, dấu gạch ngang. Phải là unique trong DB. |
| shipment_time_range | String (Display) | Phạm vi thời gian giao hàng (ví dụ: "3-5 ngày"). Hiển thị dưới phần "Thông tin giao hàng". | Format: "X-Y ngày" hoặc "Giao hôm nay" hoặc "Giao trong X giờ". Phải được cập nhật từ backend. Nếu không có dữ liệu, hiển thị "Liên hệ cửa hàng". |
| warranty_text | String (Text Display) | Thông tin bảo hành sản phẩm. | Độ dài: từ 0 đến 500 ký tự. Nếu rỗng, không hiển thị phần bảo hành hoặc hiển thị "Không có bảo hành". |
| coupon_code_input | String (Input Field) | Ô nhập mã coupon/khuyến mãi (nếu hỗ trợ). | Độ dài: từ 0 đến 50 ký tự (có thể rỗng nếu không nhập). Format: có thể chứa chữ, số, dấu gạch ngang. Phải validate format trước khi gửi server. |

---

## Phần 2: Ghi chú phân tích

### Các biến UI được xác định thuộc các nhóm:

1. **Biến Nhập Liệu (Input Fields):**
   - quantity_input
   - coupon_code_input
   - available_sizes (select)
   - available_colors (select)

2. **Biến Hiển Thị Động (Display/Rendering):**
   - price_display
   - stock_quantity_display
   - product_name
   - product_description
   - product_image_url
   - category_name
   - discount_percentage
   - discounted_price_display
   - product_rating_display
   - review_count_display
   - product_sku
   - shipment_time_range
   - warranty_text

3. **Biến Điều Khiển Logic (Control Logic/State):**
   - product_id (URL parameter)
   - visibility_status
   - user_role
   - add_to_cart_button_state
   - available_sizes (control variant selection)
   - available_colors (control variant selection)

4. **Biến Tính Toán (Calculated/Derived):**
   - discounted_price_display (tính từ price_display × (1 - discount_percentage/100))
   - add_to_cart_button_state (tính từ logic: stock > 0 AND quantity ≤ stock)

---

## Phần 3: Chú thích kỹ thuật quan trọng

- **Biến URL Parameter (product_id):** Tuy không phải input field thông thường, nhưng có ảnh hưởng trực tiếp đến nội dung UI được render, nên cần kiểm thử biên.
- **Biến Control State (visibility_status, user_role):** Điều khiển luồng hiển thị/ẩn các phần tử UI. Cần kiểm thử BVA để đảm bảo access control.
- **Biến String (product_name, product_description, ...):** Cần kiểm thử độ dài ký tự (boundary length) và XSS injection.
- **Biến Numeric (price, stock, rating, ...):** Cần kiểm thử ranh giới min/max value.
- **Biến Array (available_sizes, available_colors, related_products_count):** Cần kiểm thử số lượng phần tử trong array (min = 0 hoặc 1, max = limit hệ thống).

---

**Trạng thái:** Chờ duyệt danh sách biến trước khi chuyển sang Bước 2 (xác định giá trị biên cụ thể).
