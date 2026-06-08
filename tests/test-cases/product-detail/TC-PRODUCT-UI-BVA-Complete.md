# FR-06: Product Detail View - Test Cases từ BVA (Boundary Value Analysis)

---

## PHẦN 1: BẢNG TRACEABILITY MATRIX

| Test Case ID | Requirement ID | Phần tử UI / Kỹ thuật | Giá trị Input / Test Data cụ thể | Kết quả mong đợi (Expected Result) |
| :--- | :--- | :--- | :--- | :--- |
| TC-PRODUCT-UI-001 | FR-06 | quantity_input / 3-point BVA | Nhập Số lượng = 0 | Hệ thống hiển thị cảnh báo lỗi "Số lượng tối thiểu là 1", không cho bấm nút "Thêm vào giỏ" |
| TC-PRODUCT-UI-002 | FR-06 | quantity_input / 3-point BVA | Nhập Số lượng = 1 | Hệ thống chấp nhận, nút "Thêm vào giỏ" kích hoạt |
| TC-PRODUCT-UI-003 | FR-06 | quantity_input / 3-point BVA | Nhập Số lượng = 2 | Hệ thống chấp nhận, nút "Thêm vào giỏ" kích hoạt |
| TC-PRODUCT-UI-004 | FR-06 | quantity_input / 3-point BVA | Nhập Số lượng = 49 | Hệ thống chấp nhận, nút "Thêm vào giỏ" kích hoạt |
| TC-PRODUCT-UI-005 | FR-06 | quantity_input / 3-point BVA | Nhập Số lượng = 50 | Hệ thống chấp nhận, nút "Thêm vào giỏ" kích hoạt |
| TC-PRODUCT-UI-006 | FR-06 | quantity_input / 3-point BVA | Nhập Số lượng = 51 | Hệ thống hiển thị cảnh báo lỗi "Số lượng vượt quá tồn kho (Tối đa: 50)", không cho bấm nút "Thêm vào giỏ" |
| TC-PRODUCT-UI-007 | FR-06 | price_display / 3-point BVA | Giá sản phẩm = -1 VNĐ | Hệ thống không hiển thị giá âm, thay vào đó hiển thị cảnh báo hoặc giá mặc định 0 VNĐ |
| TC-PRODUCT-UI-008 | FR-06 | price_display / 3-point BVA | Giá sản phẩm = 0 VNĐ | Hệ thống hiển thị "Miễn phí" hoặc "0 ₫", nút "Thêm vào giỏ" kích hoạt |
| TC-PRODUCT-UI-009 | FR-06 | price_display / 3-point BVA | Giá sản phẩm = 1 VNĐ | Hệ thống hiển thị "1 ₫" với định dạng tiền tệ hợp lệ |
| TC-PRODUCT-UI-010 | FR-06 | product_name / 3-point BVA | Tên sản phẩm = "" (0 ký tự) | Hệ thống không hiển thị trang chi tiết, hoặc hiển thị cảnh báo "Dữ liệu không hợp lệ" |
| TC-PRODUCT-UI-011 | FR-06 | product_name / 3-point BVA | Tên sản phẩm = "A" (1 ký tự) | Hệ thống hiển thị tên "A" trên giao diện, không cắt ngắn hoặc biến dạng |
| TC-PRODUCT-UI-012 | FR-06 | product_name / 3-point BVA | Tên sản phẩm = "AB" (2 ký tự) | Hệ thống hiển thị tên "AB" đầy đủ trên giao diện |
| TC-PRODUCT-UI-013 | FR-06 | product_name / 3-point BVA | Tên sản phẩm = "A" × 254 ký tự | Hệ thống hiển thị toàn bộ 254 ký tự, không cắt ngắn |
| TC-PRODUCT-UI-014 | FR-06 | product_name / 3-point BVA | Tên sản phẩm = "A" × 255 ký tự | Hệ thống hiển thị toàn bộ 255 ký tự (giá trị biên tối đa hợp lệ) |
| TC-PRODUCT-UI-015 | FR-06 | product_name / 3-point BVA | Tên sản phẩm = "A" × 256 ký tự | Hệ thống cắt ngắn hoặc từ chối lưu dữ liệu, hiển thị cảnh báo "Tên sản phẩm vượt quá 255 ký tự" |
| TC-PRODUCT-UI-016 | FR-06 | product_description / 3-point BVA | Mô tả sản phẩm = "" (0 ký tự) | Hệ thống chấp nhận (mô tả có thể để trống), không hiển thị nội dung mô tả hoặc hiển thị placeholder |
| TC-PRODUCT-UI-017 | FR-06 | product_description / 3-point BVA | Mô tả sản phẩm = "A" (1 ký tự) | Hệ thống hiển thị 1 ký tự mô tả trên giao diện, không cắt ngắn |
| TC-PRODUCT-UI-018 | FR-06 | product_description / 3-point BVA | Mô tả sản phẩm = "A" × 4999 ký tự | Hệ thống hiển thị toàn bộ 4999 ký tự mô tả (Just Below Max) |
| TC-PRODUCT-UI-019 | FR-06 | product_description / 3-point BVA | Mô tả sản phẩm = "A" × 5000 ký tự | Hệ thống hiển thị toàn bộ 5000 ký tự mô tả (giá trị biên tối đa hợp lệ) |
| TC-PRODUCT-UI-020 | FR-06 | product_description / 3-point BVA | Mô tả sản phẩm = "A" × 5001 ký tự | Hệ thống cắt ngắn hoặc từ chối lưu dữ liệu, hiển thị cảnh báo "Mô tả vượt quá 5000 ký tự" |
| TC-PRODUCT-UI-021 | FR-06 | visibility_status / 2-point BVA | Trạng thái sản phẩm = "Active" | Hệ thống hiển thị trang chi tiết sản phẩm cho tất cả người dùng (Guest, Member, Admin) |
| TC-PRODUCT-UI-022 | FR-06 | visibility_status / 2-point BVA | Trạng thái sản phẩm = "Inactive" | Hệ thống ẩn sản phẩm khỏi Guest/Member, chỉ Admin có thể xem (403 Forbidden hoặc 404 Not Found) |
| TC-PRODUCT-UI-023 | FR-06 | visibility_status / 2-point BVA | Trạng thái sản phẩm = "Draft" | Hệ thống ẩn sản phẩm khỏi Guest/Member, chỉ Admin có thể xem chi tiết |
| TC-PRODUCT-UI-024 | FR-06 | visibility_status / 2-point BVA | Trạng thái sản phẩm = "ACTIVE" (case sensitive) | Hệ thống không nhận dạng giá trị (xử lý lỗi), ẩn sản phẩm hoặc hiển thị lỗi 500 |
| TC-PRODUCT-UI-025 | FR-06 | visibility_status / 2-point BVA | Trạng thái sản phẩm = "Unknown" (giá trị không hợp lệ) | Hệ thống xử lý lỗi, ẩn sản phẩm hoặc hiển thị lỗi 500 Internal Server Error |
| TC-PRODUCT-UI-026 | FR-06 | user_role / 2-point BVA | Vai trò người dùng = "Guest" | Hệ thống cho phép Guest xem sản phẩm Active, nhưng không cho phép thanh toán trực tiếp |
| TC-PRODUCT-UI-027 | FR-06 | user_role / 2-point BVA | Vai trò người dùng = "Member" | Hệ thống cho phép Member xem, thêm vào giỏ hàng, và tiến hành thanh toán |
| TC-PRODUCT-UI-028 | FR-06 | user_role / 2-point BVA | Vai trò người dùng = "Admin" | Hệ thống cấp quyền Admin xem toàn bộ sản phẩm (Active, Inactive, Draft) và có khả năng chỉnh sửa |
| TC-PRODUCT-UI-029 | FR-06 | user_role / 2-point BVA | Vai trò người dùng = "GUEST" (case sensitive sai) | Hệ thống không nhận dạng role, xử lý như Guest hoặc hiển thị lỗi xác thực 401/403 |
| TC-PRODUCT-UI-030 | FR-06 | user_role / 2-point BVA | Vai trò người dùng = "SuperAdmin" (role không tồn tại) | Hệ thống không nhận dạng role, xử lý như Guest hoặc hiển thị lỗi xác thực 401/403 |
| TC-PRODUCT-UI-031 | FR-06 | discount_percentage / 3-point BVA | Phần trăm giảm giá = -1% | Hệ thống không áp dụng giảm giá âm, hiển thị giá gốc 100% |
| TC-PRODUCT-UI-032 | FR-06 | discount_percentage / 3-point BVA | Phần trăm giảm giá = 0% | Hệ thống không hiển thị vùng giảm giá, chỉ hiển thị giá gốc |
| TC-PRODUCT-UI-033 | FR-06 | discount_percentage / 3-point BVA | Phần trăm giảm giá = 1% | Hệ thống hiển thị giá gốc (gạch ngang) và giá sau giảm (99% giá gốc) |
| TC-PRODUCT-UI-034 | FR-06 | discount_percentage / 3-point BVA | Phần trăm giảm giá = 99% | Hệ thống hiển thị giá sau giảm (1% giá gốc) |
| TC-PRODUCT-UI-035 | FR-06 | discount_percentage / 3-point BVA | Phần trăm giảm giá = 100% | Hệ thống hiển thị sản phẩm miễn phí (giá sau giảm = 0 VNĐ) |
| TC-PRODUCT-UI-036 | FR-06 | discount_percentage / 3-point BVA | Phần trăm giảm giá = 101% | Hệ thống không chấp nhận giảm giá > 100%, hiển thị cảnh báo lỗi hoặc tự động đặt lại 100% |
| TC-PRODUCT-UI-037 | FR-06 | product_image_url / 2-point BVA | URL ảnh = "https://example.com/image.jpg" | Hệ thống tải và hiển thị ảnh từ URL HTTPS hợp lệ |
| TC-PRODUCT-UI-038 | FR-06 | product_image_url / 2-point BVA | URL ảnh = "javascript:alert('XSS')" | Hệ thống không thực thi JavaScript, hiển thị placeholder hoặc lỗi load ảnh |
| TC-PRODUCT-UI-039 | FR-06 | product_image_url / 2-point BVA | URL ảnh = "" (rỗng) | Hệ thống hiển thị hình ảnh placeholder hoặc lỗi load ảnh |
| TC-PRODUCT-UI-040 | FR-06 | product_rating_display / 3-point BVA | Điểm đánh giá = -0.1 sao | Hệ thống không hiển thị rating âm, mặc định đặt 0 sao hoặc ẩn vùng rating |
| TC-PRODUCT-UI-041 | FR-06 | product_rating_display / 3-point BVA | Điểm đánh giá = 0.0 sao | Hệ thống hiển thị "0/5 sao" hoặc "Chưa có đánh giá" |
| TC-PRODUCT-UI-042 | FR-06 | product_rating_display / 3-point BVA | Điểm đánh giá = 0.1 sao | Hệ thống hiển thị "0.1/5 sao" hoặc biểu tượng sao tương ứng |
| TC-PRODUCT-UI-043 | FR-06 | product_rating_display / 3-point BVA | Điểm đánh giá = 4.9 sao | Hệ thống hiển thị "4.9/5 sao" hoặc biểu tượng sao tương ứng |
| TC-PRODUCT-UI-044 | FR-06 | product_rating_display / 3-point BVA | Điểm đánh giá = 5.0 sao | Hệ thống hiển thị "5.0/5 sao" (đánh giá cao nhất) |
| TC-PRODUCT-UI-045 | FR-06 | product_rating_display / 3-point BVA | Điểm đánh giá = 5.1 sao | Hệ thống không hiển thị rating > 5.0, tự động giới hạn 5.0 sao hoặc hiển thị lỗi dữ liệu |
| TC-PRODUCT-UI-046 | FR-06 | coupon_code_input / 3-point BVA | Mã coupon = "" (không nhập) | Hệ thống cho phép bỏ trống, không áp dụng coupon, hiển thị giá gốc |
| TC-PRODUCT-UI-047 | FR-06 | coupon_code_input / 3-point BVA | Mã coupon = "A" (1 ký tự) | Hệ thống xác thực mã, nếu không tồn tại hiển thị lỗi "Mã coupon không hợp lệ" |
| TC-PRODUCT-UI-048 | FR-06 | coupon_code_input / 3-point BVA | Mã coupon = "A" × 50 ký tự | Hệ thống chấp nhận và xác thực mã coupon 50 ký tự |
| TC-PRODUCT-UI-049 | FR-06 | coupon_code_input / 3-point BVA | Mã coupon = "A" × 51 ký tự | Hệ thống cắt ngắn hoặc từ chối, hiển thị cảnh báo "Mã coupon vượt quá 50 ký tự" |
| TC-PRODUCT-UI-050 | FR-06 | coupon_code_input / 2-point BVA | Mã coupon = "DISCOUNT-2024" | Hệ thống chấp nhận format (chữ, số, dấu gạch ngang), xác thực giá trị |
| TC-PRODUCT-UI-051 | FR-06 | coupon_code_input / 2-point BVA | Mã coupon = "DISCOUNT@2024" | Hệ thống từ chối format (chứa ký tự đặc biệt @), hiển thị cảnh báo "Format mã coupon không hợp lệ" |

---

## PHẦN 2: CHI TIẾT TỪng TEST CASE

### TC-PRODUCT-UI-001: Kiểm thử biên dưới OOB - Số lượng = 0

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:** 
  - Người dùng đã đăng nhập vào hệ thống
  - Trang chi tiết sản phẩm đã load thành công
  - Sản phẩm có số lượng tồn kho trong DB là 50
  - Ô nhập số lượng (quantity_input) trống hoặc có giá trị mặc định

- **Test data:**
  - Số lượng nhập vào: **0**
  - Phân loại: Invalid (Out of Boundary - OOB Min)

- **Test steps:**
  1. Người dùng truy cập trang chi tiết sản phẩm có sẵn trong hệ thống.
  2. Người dùng xóa giá trị mặc định trong ô nhập số lượng (quantity_input) và nhập giá trị **0**.
  3. Người dùng bấm nút "Thêm vào giỏ" để kiểm tra phản hồi của hệ thống.

- **Expected result:**
  - Hệ thống hiển thị thông báo lỗi: "Số lượng tối thiểu là 1"
  - Nút "Thêm vào giỏ" bị vô hiệu hóa (disabled) hoặc không cho phép submit form
  - Hàng không được thêm vào giỏ hàng
  - Người dùng vẫn ở trang chi tiết sản phẩm

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-002: Kiểm thử biên dưới hợp lệ - Số lượng = 1 (Min)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Người dùng đã đăng nhập vào hệ thống
  - Trang chi tiết sản phẩm đã load thành công
  - Sản phẩm có số lượng tồn kho trong DB là 50
  - Ô nhập số lượng trống hoặc có giá trị mặc định

- **Test data:**
  - Số lượng nhập vào: **1**
  - Phân loại: Valid (Boundary Min)

- **Test steps:**
  1. Người dùng truy cập trang chi tiết sản phẩm có sẵn trong hệ thống.
  2. Người dùng xóa giá trị mặc định trong ô nhập số lượng và nhập giá trị **1**.
  3. Người dùng bấm nút "Thêm vào giỏ".

- **Expected result:**
  - Hệ thống chấp nhận số lượng **1** mà không hiển thị lỗi
  - Nút "Thêm vào giỏ" kích hoạt (enabled)
  - Hàng được thêm vào giỏ hàng thành công với số lượng **1**
  - Hệ thống hiển thị thông báo "Đã thêm vào giỏ hàng"

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-003: Kiểm thử biên dưới Just Above - Số lượng = 2

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Người dùng đã đăng nhập vào hệ thống
  - Trang chi tiết sản phẩm đã load thành công
  - Sản phẩm có số lượng tồn kho trong DB là 50
  - Ô nhập số lượng trống hoặc có giá trị mặc định

- **Test data:**
  - Số lượng nhập vào: **2**
  - Phân loại: Valid (Just Above Min)

- **Test steps:**
  1. Người dùng truy cập trang chi tiết sản phẩm có sẵn trong hệ thống.
  2. Người dùng xóa giá trị mặc định trong ô nhập số lượng và nhập giá trị **2**.
  3. Người dùng bấm nút "Thêm vào giỏ".

- **Expected result:**
  - Hệ thống chấp nhận số lượng **2** mà không hiển thị lỗi
  - Nút "Thêm vào giỏ" kích hoạt (enabled)
  - Hàng được thêm vào giỏ hàng thành công với số lượng **2**
  - Hệ thống hiển thị thông báo "Đã thêm 2 sản phẩm vào giỏ hàng"

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-004: Kiểm thử biên trên Just Below - Số lượng = 49

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Người dùng đã đăng nhập vào hệ thống
  - Trang chi tiết sản phẩm đã load thành công
  - Sản phẩm có số lượng tồn kho trong DB là 50
  - Ô nhập số lượng trống hoặc có giá trị mặc định

- **Test data:**
  - Số lượng nhập vào: **49**
  - Phân loại: Valid (Just Below Max)

- **Test steps:**
  1. Người dùng truy cập trang chi tiết sản phẩm có sẵn trong hệ thống.
  2. Người dùng xóa giá trị mặc định trong ô nhập số lượng và nhập giá trị **49**.
  3. Người dùng bấm nút "Thêm vào giỏ".

- **Expected result:**
  - Hệ thống chấp nhận số lượng **49** mà không hiển thị lỗi
  - Nút "Thêm vào giỏ" kích hoạt (enabled)
  - Hàng được thêm vào giỏ hàng thành công với số lượng **49**
  - Hệ thống hiển thị thông báo "Đã thêm 49 sản phẩm vào giỏ hàng"

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-005: Kiểm thử biên trên hợp lệ - Số lượng = 50 (Max)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Người dùng đã đăng nhập vào hệ thống
  - Trang chi tiết sản phẩm đã load thành công
  - Sản phẩm có số lượng tồn kho trong DB là 50
  - Ô nhập số lượng trống hoặc có giá trị mặc định

- **Test data:**
  - Số lượng nhập vào: **50**
  - Phân loại: Valid (Boundary Max)

- **Test steps:**
  1. Người dùng truy cập trang chi tiết sản phẩm có sẵn trong hệ thống.
  2. Người dùng xóa giá trị mặc định trong ô nhập số lượng và nhập giá trị **50**.
  3. Người dùng bấm nút "Thêm vào giỏ".

- **Expected result:**
  - Hệ thống chấp nhận số lượng **50** (tồn kho tối đa) mà không hiển thị lỗi
  - Nút "Thêm vào giỏ" kích hoạt (enabled)
  - Hàng được thêm vào giỏ hàng thành công với số lượng **50**
  - Hệ thống hiển thị thông báo "Đã thêm 50 sản phẩm vào giỏ hàng"

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-006: Kiểm thử biên trên OOB - Số lượng = 51 (Max+1)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Người dùng đã đăng nhập vào hệ thống
  - Trang chi tiết sản phẩm đã load thành công
  - Sản phẩm có số lượng tồn kho trong DB là 50
  - Ô nhập số lượng trống hoặc có giá trị mặc định

- **Test data:**
  - Số lượng nhập vào: **51**
  - Phân loại: Invalid (Out of Boundary - OOB Max)

- **Test steps:**
  1. Người dùng truy cập trang chi tiết sản phẩm có sẵn trong hệ thống.
  2. Người dùng xóa giá trị mặc định trong ô nhập số lượng và nhập giá trị **51** (vượt quá tồn kho).
  3. Người dùng bấm nút "Thêm vào giỏ" để kiểm tra phản hồi của hệ thống.

- **Expected result:**
  - Hệ thống hiển thị thông báo lỗi: "Số lượng vượt quá tồn kho (Tối đa: 50)"
  - Nút "Thêm vào giỏ" bị vô hiệu hóa (disabled) hoặc không cho phép submit form
  - Hàng không được thêm vào giỏ hàng
  - Người dùng vẫn ở trang chi tiết sản phẩm

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-007: Kiểm thử biên dưới OOB - Giá sản phẩm = -1 VNĐ

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm được thiết lập với giá = -1 VNĐ trong DB (dữ liệu test)
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập sản phẩm

- **Test data:**
  - Giá sản phẩm hiển thị: **-1 VNĐ**
  - Phân loại: Invalid (Out of Boundary - OOB Min)

- **Test steps:**
  1. Quản trị viên hệ thống nhập giá sản phẩm = -1 VNĐ vào DB (hoặc bằng API).
  2. Người dùng truy cập trang chi tiết sản phẩm này.
  3. Quan sát cách hệ thống xử lý giá âm trên giao diện.

- **Expected result:**
  - Hệ thống không hiển thị giá âm (-1 VNĐ) trên giao diện người dùng
  - Thay vào đó, hệ thống hiển thị giá mặc định **0 VNĐ** hoặc hiển thị cảnh báo "Giá dữ liệu không hợp lệ"
  - Hoặc hệ thống ngăn không cho tạo sản phẩm với giá âm (validation DB level)

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-008: Kiểm thử biên dưới hợp lệ - Giá sản phẩm = 0 VNĐ (Min)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm được thiết lập với giá = 0 VNĐ trong DB (sản phẩm miễn phí)
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập sản phẩm

- **Test data:**
  - Giá sản phẩm hiển thị: **0 VNĐ**
  - Phân loại: Valid (Boundary Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có giá = 0 VNĐ.
  2. Quan sát cách hệ thống hiển thị giá trên giao diện.
  3. Kiểm tra nút "Thêm vào giỏ" có kích hoạt hay không.

- **Expected result:**
  - Hệ thống hiển thị "Miễn phí" hoặc **"0 ₫"** với định dạng tiền tệ hợp lệ
  - Nút "Thêm vào giỏ" kích hoạt (enabled)
  - Sản phẩm có thể được thêm vào giỏ hàng mà không lỗi

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-009: Kiểm thử biên dưới Just Above - Giá sản phẩm = 1 VNĐ

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm được thiết lập với giá = 1 VNĐ trong DB
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập sản phẩm

- **Test data:**
  - Giá sản phẩm hiển thị: **1 VNĐ**
  - Phân loại: Valid (Just Above Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có giá = 1 VNĐ.
  2. Quan sát cách hệ thống hiển thị giá trên giao diện.
  3. Kiểm tra định dạng tiền tệ và hiển thị đúng không.

- **Expected result:**
  - Hệ thống hiển thị "1 ₫" với định dạng tiền tệ hợp lệ (không có dấu phân cách hàng nghìn vì < 1000)
  - Nút "Thêm vào giỏ" kích hoạt (enabled)
  - Sản phẩm có thể được thêm vào giỏ hàng

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-010: Kiểm thử biên dưới OOB - Tên sản phẩm = "" (0 ký tự)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có tên = "" (chuỗi rỗng)
  - Trang chi tiết sản phẩm cố gắng load
  - Người dùng có quyền truy cập

- **Test data:**
  - Tên sản phẩm: **"" (0 ký tự - rỗng)**
  - Phân loại: Invalid (Out of Boundary - OOB Min)

- **Test steps:**
  1. Quản trị viên hệ thống tạo hoặc chỉnh sửa sản phẩm với tên = "" (rỗng) trong DB.
  2. Người dùng truy cập trang chi tiết sản phẩm này.
  3. Quan sát hành vi của hệ thống khi hiển thị tên rỗng.

- **Expected result:**
  - Hệ thống không hiển thị trang chi tiết sản phẩm, hoặc hiển thị lỗi "Dữ liệu sản phẩm không hợp lệ"
  - Hoặc hệ thống hiển thị placeholder "Chưa có tên sản phẩm"
  - Hoặc hệ thống ngăn không cho tạo sản phẩm với tên rỗng (validation DB level)

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-011: Kiểm thử biên dưới hợp lệ - Tên sản phẩm = "A" (1 ký tự)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có tên = "A" (1 ký tự)
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập

- **Test data:**
  - Tên sản phẩm: **"A" (1 ký tự)**
  - Phân loại: Valid (Boundary Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có tên = "A".
  2. Quan sát cách hệ thống hiển thị tên trên giao diện.
  3. Kiểm tra tên không bị cắt ngắn hoặc biến dạng.

- **Expected result:**
  - Hệ thống hiển thị tên sản phẩm "A" đầy đủ trên tiêu đề trang
  - Tên không bị cắt ngắn, không bị ẩn
  - Trang chi tiết sản phẩm hiển thị bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-012: Kiểm thử biên dưới Just Above - Tên sản phẩm = "AB" (2 ký tự)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có tên = "AB" (2 ký tự)
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập

- **Test data:**
  - Tên sản phẩm: **"AB" (2 ký tự)**
  - Phân loại: Valid (Just Above Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có tên = "AB".
  2. Quan sát cách hệ thống hiển thị tên trên giao diện.
  3. Kiểm tra tên đầy đủ và không bị cắt.

- **Expected result:**
  - Hệ thống hiển thị tên sản phẩm "AB" đầy đủ trên tiêu đề trang
  - Tên không bị cắt ngắn hoặc ẩn
  - Trang chi tiết sản phẩm hiển thị bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-013: Kiểm thử biên trên Just Below - Tên sản phẩm = 254 ký tự

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có tên = chuỗi 254 ký tự (VD: "A" × 254)
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập

- **Test data:**
  - Tên sản phẩm: **"A" × 254 ký tự**
  - Phân loại: Valid (Just Below Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có tên = 254 ký tự.
  2. Quan sát cách hệ thống hiển thị tên dài trên giao diện.
  3. Kiểm tra toàn bộ 254 ký tự có được hiển thị hay bị cắt.

- **Expected result:**
  - Hệ thống hiển thị toàn bộ 254 ký tự của tên sản phẩm
  - Tên không bị cắt ngắn ở giữa
  - Có thể wrap về nhiều dòng tuỳ thiết kế CSS, nhưng không bị mất dữ liệu

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-014: Kiểm thử biên trên hợp lệ - Tên sản phẩm = 255 ký tự (Max)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có tên = chuỗi 255 ký tự (VD: "A" × 255)
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập

- **Test data:**
  - Tên sản phẩm: **"A" × 255 ký tự (Boundary Max)**
  - Phân loại: Valid (Boundary Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có tên = 255 ký tự.
  2. Quan sát cách hệ thống hiển thị tên ở giới hạn tối đa.
  3. Kiểm tra toàn bộ 255 ký tự có được hiển thị.

- **Expected result:**
  - Hệ thống hiển thị toàn bộ 255 ký tự của tên sản phẩm
  - Tên không bị cắt ngắn, không bị ẩn
  - Trang chi tiết sản phẩm hiển thị bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-015: Kiểm thử biên trên OOB - Tên sản phẩm = 256 ký tự

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Quản trị viên cố gắng tạo sản phẩm với tên = 256 ký tự (vượt biên)
  - Hoặc sản phẩm trong DB có tên = 256 ký tự (do API/backend cho phép)
  - Trang chi tiết sản phẩm load

- **Test data:**
  - Tên sản phẩm: **"A" × 256 ký tự**
  - Phân loại: Invalid (Out of Boundary - OOB Max)

- **Test steps:**
  1. Quản trị viên nhập tên sản phẩm = 256 ký tự vào form tạo/chỉnh sửa sản phẩm.
  2. Bấm "Lưu" để kiểm tra xác thực.
  3. Nếu lưu được, truy cập trang chi tiết sản phẩm để quan sát.

- **Expected result:**
  - Hệ thống cắt ngắn tên sản phẩm về 255 ký tự, hoặc từ chối lưu
  - Hiển thị cảnh báo lỗi: "Tên sản phẩm không được vượt quá 255 ký tự"
  - Hoặc hệ thống cắt ngắn tự động khi hiển thị trên UI (thường không khuyến khích)

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-016: Kiểm thử biên dưới hợp lệ - Mô tả sản phẩm = "" (0 ký tự)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có mô tả = "" (rỗng, được phép)
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập

- **Test data:**
  - Mô tả sản phẩm: **"" (0 ký tự - rỗng)**
  - Phân loại: Valid (Boundary Min - mô tả có thể trống)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có mô tả = "" (rỗng).
  2. Quan sát cách hệ thống xử lý mô tả trống trên giao diện.
  3. Kiểm tra vùng mô tả có bị collapse hoặc hiển thị placeholder.

- **Expected result:**
  - Hệ thống chấp nhận mô tả rỗng (không bắt buộc)
  - Không hiển thị nội dung mô tả, hoặc hiển thị placeholder "Chưa có mô tả"
  - Trang chi tiết sản phẩm vẫn hiển thị bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-017: Kiểm thử biên dưới Just Above - Mô tả sản phẩm = 1 ký tự

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có mô tả = "A" (1 ký tự)
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập

- **Test data:**
  - Mô tả sản phẩm: **"A" (1 ký tự)**
  - Phân loại: Valid (Just Above Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có mô tả = 1 ký tự.
  2. Quan sát cách hệ thống hiển thị mô tả ngắn trên giao diện.
  3. Kiểm tra ký tự không bị ẩn hoặc cắt.

- **Expected result:**
  - Hệ thống hiển thị 1 ký tự "A" trong vùng mô tả
  - Ký tự không bị cắt, không bị ẩn
  - Trang chi tiết sản phẩm hiển thị bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-018: Kiểm thử biên trên Just Below - Mô tả sản phẩm = 4999 ký tự

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có mô tả = chuỗi 4999 ký tự
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập

- **Test data:**
  - Mô tả sản phẩm: **"A" × 4999 ký tự**
  - Phân loại: Valid (Just Below Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có mô tả = 4999 ký tự.
  2. Quan sát cách hệ thống hiển thị mô tả dài trên giao diện.
  3. Kiểm tra toàn bộ nội dung có được hiển thị.

- **Expected result:**
  - Hệ thống hiển thị toàn bộ 4999 ký tự của mô tả
  - Không bị cắt ngắn ở giữa, không bị ẩn
  - Có thể wrap về nhiều dòng, nhưng dữ liệu đầy đủ
  - Hiệu năng render vẫn bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-019: Kiểm thử biên trên hợp lệ - Mô tả sản phẩm = 5000 ký tự (Max)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có mô tả = chuỗi 5000 ký tự
  - Trang chi tiết sản phẩm đã load thành công
  - Người dùng có quyền truy cập

- **Test data:**
  - Mô tả sản phẩm: **"A" × 5000 ký tự (Boundary Max)**
  - Phân loại: Valid (Boundary Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có mô tả = 5000 ký tự.
  2. Quan sát cách hệ thống hiển thị mô tả ở giới hạn tối đa.
  3. Kiểm tra toàn bộ nội dung được hiển thị đầy đủ.

- **Expected result:**
  - Hệ thống hiển thị toàn bộ 5000 ký tự của mô tả
  - Không bị cắt ngắn, không bị ẩn
  - Trang chi tiết sản phẩm vẫn hiển thị bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-020: Kiểm thử biên trên OOB - Mô tả sản phẩm = 5001 ký tự

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Quản trị viên cố gắng tạo sản phẩm với mô tả = 5001 ký tự (vượt biên)
  - Hoặc sản phẩm trong DB có mô tả = 5001 ký tự (do backend cho phép)

- **Test data:**
  - Mô tả sản phẩm: **"A" × 5001 ký tự**
  - Phân loại: Invalid (Out of Boundary - OOB Max)

- **Test steps:**
  1. Quản trị viên nhập mô tả = 5001 ký tự vào form tạo/chỉnh sửa sản phẩm.
  2. Bấm "Lưu" để kiểm tra xác thực.
  3. Nếu lưu được, truy cập trang chi tiết sản phẩm để quan sát.

- **Expected result:**
  - Hệ thống cắt ngắn mô tả về 5000 ký tự, hoặc từ chối lưu
  - Hiển thị cảnh báo lỗi: "Mô tả sản phẩm không được vượt quá 5000 ký tự"
  - Hoặc hệ thống cắt ngắn tự động khi hiển thị trên UI

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-021: Kiểm thử Enum - Trạng thái sản phẩm = "Active"

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có visibility_status = "Active"
  - Người dùng (Guest, Member, Admin) truy cập trang

- **Test data:**
  - Trạng thái sản phẩm: **"Active"** (Valid Enum)
  - Phân loại: Valid

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có trạng thái = "Active".
  2. Quan sát xem sản phẩm có được hiển thị cho tất cả người dùng không.
  3. Kiểm tra nút "Thêm vào giỏ" có kích hoạt.

- **Expected result:**
  - Hệ thống hiển thị trang chi tiết sản phẩm cho Guest, Member, và Admin
  - Nút "Thêm vào giỏ" kích hoạt (enabled)
  - Sản phẩm có thể được thêm vào giỏ hàng

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-022: Kiểm thử Enum - Trạng thái sản phẩm = "Inactive"

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có visibility_status = "Inactive"
  - Người dùng (Guest, Member, Admin) truy cập trang

- **Test data:**
  - Trạng thái sản phẩm: **"Inactive"** (Valid Enum)
  - Phân loại: Valid

- **Test steps:**
  1. Guest truy cập trang chi tiết sản phẩm có trạng thái = "Inactive".
  2. Quan sát hệ thống có ẩn sản phẩm từ Guest/Member hay không.
  3. Admin truy cập trang này để kiểm tra quyền xem.

- **Expected result:**
  - Guest/Member: Hệ thống hiển thị lỗi 403 Forbidden hoặc 404 Not Found, không cho phép xem chi tiết
  - Admin: Hệ thống cho phép xem chi tiết sản phẩm Inactive
  - Nút "Thêm vào giỏ" vô hiệu hóa (disabled) cho Admin

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-023: Kiểm thử Enum - Trạng thái sản phẩm = "Draft"

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có visibility_status = "Draft"
  - Người dùng (Guest, Member, Admin) truy cập trang

- **Test data:**
  - Trạng thái sản phẩm: **"Draft"** (Valid Enum)
  - Phân loại: Valid

- **Test steps:**
  1. Guest truy cập trang chi tiết sản phẩm có trạng thái = "Draft".
  2. Quan sát hệ thống có ẩn sản phẩm từ Guest/Member hay không.
  3. Admin truy cập trang này để kiểm tra quyền xem.

- **Expected result:**
  - Guest/Member: Hệ thống hiển thị lỗi 403 Forbidden hoặc 404 Not Found, không cho phép xem chi tiết
  - Admin: Hệ thống cho phép xem chi tiết sản phẩm Draft
  - Nút "Thêm vào giỏ" vô hiệu hóa (disabled) cho Admin

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-024: Kiểm thử Enum - Trạng thái sản phẩm = "ACTIVE" (case sensitive sai)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có visibility_status = "ACTIVE" (chữ hoa - sai case)
  - Trang chi tiết sản phẩm cố gắng load

- **Test data:**
  - Trạng thái sản phẩm: **"ACTIVE"** (Invalid Enum - case sensitive)
  - Phân loại: Invalid

- **Test steps:**
  1. Quản trị viên hệ thống nhập trạng thái = "ACTIVE" (chữ hoa) vào DB.
  2. Người dùng truy cập trang chi tiết sản phẩm này.
  3. Quan sát hệ thống có xử lý lỗi hay không.

- **Expected result:**
  - Hệ thống không nhận dạng giá trị enum "ACTIVE" (không khớp với "Active")
  - Hệ thống ẩn sản phẩm hoặc hiển thị lỗi 500 Internal Server Error
  - Hoặc hệ thống xử lý như status không hợp lệ, mặc định ẩn sản phẩm

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-025: Kiểm thử Enum - Trạng thái sản phẩm = "Unknown" (giá trị không tồn tại)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có visibility_status = "Unknown" (không phải trong danh sách enum)
  - Trang chi tiết sản phẩm cố gắng load

- **Test data:**
  - Trạng thái sản phẩm: **"Unknown"** (Invalid Enum - giá trị không được phép)
  - Phân loại: Invalid

- **Test steps:**
  1. Quản trị viên hệ thống nhập trạng thái = "Unknown" vào DB (hoặc qua API).
  2. Người dùng truy cập trang chi tiết sản phẩm này.
  3. Quan sát hệ thống xử lý lỗi enum không hợp lệ.

- **Expected result:**
  - Hệ thống không nhận dạng giá trị "Unknown"
  - Hệ thống ẩn sản phẩm hoặc hiển thị lỗi 500 Internal Server Error
  - Hoặc hệ thống xử lý như status mặc định (giả sử = "Inactive"), ẩn sản phẩm từ người dùng thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-026: Kiểm thử Enum - Vai trò người dùng = "Guest" (không đăng nhập)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Người dùng chưa đăng nhập, vai trò = "Guest"
  - Sản phẩm có trạng thái = "Active" và tồn kho > 0
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - Vai trò người dùng: **"Guest"** (Valid Enum)
  - Phân loại: Valid

- **Test steps:**
  1. Người dùng (chưa đăng nhập) truy cập trang chi tiết sản phẩm.
  2. Quan sát quyền hạn của Guest (có thể xem, thêm vào giỏ hay không).
  3. Kiểm tra nút "Thêm vào giỏ" hoặc "Mua ngay" có kích hoạt.

- **Expected result:**
  - Guest có thể xem trang chi tiết sản phẩm Active
  - Guest có thể thêm sản phẩm vào giỏ hàng (giỏ lưu ở localStorage)
  - Guest không thể thanh toán trực tiếp, phải đăng nhập trước

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-027: Kiểm thử Enum - Vai trò người dùng = "Member" (đã đăng nhập)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Người dùng đã đăng nhập, vai trò = "Member"
  - Sản phẩm có trạng thái = "Active" và tồn kho > 0
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - Vai trò người dùng: **"Member"** (Valid Enum)
  - Phân loại: Valid

- **Test steps:**
  1. Người dùng (đã đăng nhập) truy cập trang chi tiết sản phẩm.
  2. Quan sát quyền hạn của Member (xem, thêm vào giỏ, thanh toán).
  3. Kiểm tra nút "Thêm vào giỏ" hoặc "Mua ngay" có kích hoạt.

- **Expected result:**
  - Member có thể xem trang chi tiết sản phẩm Active
  - Member có thể thêm sản phẩm vào giỏ hàng (lưu vào DB)
  - Member có thể tiến hành thanh toán trực tiếp
  - Nút "Mua ngay" hoặc "Thêm vào giỏ" kích hoạt (enabled)

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-028: Kiểm thử Enum - Vai trò người dùng = "Admin" (quản trị viên)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Người dùng đã đăng nhập, vai trò = "Admin"
  - Sản phẩm có trạng thái = "Active", "Inactive", hoặc "Draft"
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - Vai trò người dùng: **"Admin"** (Valid Enum)
  - Phân loại: Valid

- **Test steps:**
  1. Admin truy cập trang chi tiết sản phẩm (bất kỳ trạng thái).
  2. Quan sát quyền hạn của Admin (xem, chỉnh sửa, thêm vào giỏ, xóa).
  3. Kiểm tra nút "Chỉnh sửa", "Xóa", "Thêm vào giỏ" có kích hoạt.

- **Expected result:**
  - Admin có thể xem trang chi tiết sản phẩm (bất kỳ trạng thái)
  - Admin có nút "Chỉnh sửa sản phẩm" kích hoạt (enabled)
  - Admin có nút "Xóa sản phẩm" kích hoạt (enabled)
  - Admin có thể thêm vào giỏ hàng (để test, không nhất thiết phải mua)

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-029: Kiểm thử Enum - Vai trò người dùng = "GUEST" (case sensitive sai)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Hệ thống nhận giá trị vai trò = "GUEST" (chữ hoa - sai case) từ JWT Token
  - Người dùng cố gắng truy cập trang chi tiết sản phẩm

- **Test data:**
  - Vai trò người dùng: **"GUEST"** (Invalid Enum - case sensitive)
  - Phân loại: Invalid

- **Test steps:**
  1. Tạo JWT Token với role = "GUEST" (chữ hoa) thay vì "Guest".
  2. Sử dụng token này để truy cập trang chi tiết sản phẩm.
  3. Quan sát hệ thống xử lý role không hợp lệ.

- **Expected result:**
  - Hệ thống không nhận dạng role "GUEST" (không khớp với "Guest")
  - Hệ thống xử lý như authentication error hoặc hiển thị lỗi 401/403
  - Hoặc hệ thống xử lý như role không hợp lệ, mặc định ẩn quyền hạn (no access)

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-030: Kiểm thử Enum - Vai trò người dùng = "SuperAdmin" (role không tồn tại)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Hệ thống nhận giá trị vai trò = "SuperAdmin" từ JWT Token (role không được phép)
  - Người dùng cố gắng truy cập trang chi tiết sản phẩm

- **Test data:**
  - Vai trò người dùng: **"SuperAdmin"** (Invalid Enum - giá trị không tồn tại)
  - Phân loại: Invalid

- **Test steps:**
  1. Tạo JWT Token với role = "SuperAdmin" (role không được phép).
  2. Sử dụng token này để truy cập trang chi tiết sản phẩm.
  3. Quan sát hệ thống xử lý role không được phép.

- **Expected result:**
  - Hệ thống không nhận dạng role "SuperAdmin"
  - Hệ thống xử lý như authentication error hoặc hiển thị lỗi 401/403
  - Hoặc hệ thống xử lý như role không hợp lệ, mặc định xử lý như "Guest"

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-031: Kiểm thử biên dưới OOB - Phần trăm giảm giá = -1%

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có discount_percentage = -1% (dữ liệu không hợp lệ)
  - Trang chi tiết sản phẩm tải được
  - Giá gốc = 100,000 VNĐ

- **Test data:**
  - Phần trăm giảm giá: **-1%**
  - Phân loại: Invalid (Out of Boundary - OOB Min)

- **Test steps:**
  1. Quản trị viên hệ thống nhập discount = -1% vào DB.
  2. Người dùng truy cập trang chi tiết sản phẩm này.
  3. Quan sát cách hệ thống hiển thị giảm giá âm.

- **Expected result:**
  - Hệ thống không áp dụng giảm giá âm (không tăng giá)
  - Hệ thống hiển thị giá gốc 100% (không tính toán -1%)
  - Không hiển thị vùng "Giá sau giảm"
  - Hoặc hệ thống hiển thị cảnh báo "Dữ liệu giảm giá không hợp lệ"

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-032: Kiểm thử biên dưới hợp lệ - Phần trăm giảm giá = 0%

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có discount_percentage = 0% (không giảm giá)
  - Trang chi tiết sản phẩm tải được
  - Giá gốc = 100,000 VNĐ

- **Test data:**
  - Phần trăm giảm giá: **0%**
  - Phân loại: Valid (Boundary Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có discount = 0%.
  2. Quan sát vùng giảm giá trên giao diện.
  3. Kiểm tra giá hiển thị.

- **Expected result:**
  - Hệ thống không hiển thị vùng "Giảm giá"
  - Chỉ hiển thị giá gốc = 100,000 VNĐ
  - Không hiển thị "Giá sau giảm" hoặc tag giảm giá

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-033: Kiểm thử biên dưới Just Above - Phần trăm giảm giá = 1%

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có discount_percentage = 1%
  - Trang chi tiết sản phẩm tải được
  - Giá gốc = 100,000 VNĐ

- **Test data:**
  - Phần trăm giảm giá: **1%**
  - Phân loại: Valid (Just Above Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có discount = 1%.
  2. Quan sát vùng giảm giá trên giao diện.
  3. Kiểm tra tính toán giá sau giảm.

- **Expected result:**
  - Hệ thống hiển thị vùng "Giảm giá 1%"
  - Hiển thị giá gốc (gạch ngang): 100,000 VNĐ
  - Hiển thị "Giá sau giảm": 99,000 VNĐ (100% - 1% = 99%)
  - Tính toán đúng: 100,000 × (1 - 1/100) = 99,000 VNĐ

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-034: Kiểm thử biên trên Just Below - Phần trăm giảm giá = 99%

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có discount_percentage = 99%
  - Trang chi tiết sản phẩm tải được
  - Giá gốc = 100,000 VNĐ

- **Test data:**
  - Phần trăm giảm giá: **99%**
  - Phân loại: Valid (Just Below Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có discount = 99%.
  2. Quan sát vùng giảm giá trên giao diện.
  3. Kiểm tra tính toán giá sau giảm.

- **Expected result:**
  - Hệ thống hiển thị vùng "Giảm giá 99%"
  - Hiển thị giá gốc (gạch ngang): 100,000 VNĐ
  - Hiển thị "Giá sau giảm": 1,000 VNĐ (100% - 99% = 1%)
  - Tính toán đúng: 100,000 × (1 - 99/100) = 1,000 VNĐ

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-035: Kiểm thử biên trên hợp lệ - Phần trăm giảm giá = 100%

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có discount_percentage = 100% (miễn phí)
  - Trang chi tiết sản phẩm tải được
  - Giá gốc = 100,000 VNĐ

- **Test data:**
  - Phần trăm giảm giá: **100%**
  - Phân loại: Valid (Boundary Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có discount = 100%.
  2. Quan sát vùng giảm giá trên giao diện.
  3. Kiểm tra tính toán giá sau giảm.

- **Expected result:**
  - Hệ thống hiển thị vùng "Giảm giá 100%"
  - Hiển thị giá gốc (gạch ngang): 100,000 VNĐ
  - Hiển thị "Giá sau giảm: Miễn phí" hoặc "0 ₫"
  - Tính toán đúng: 100,000 × (1 - 100/100) = 0 VNĐ

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-036: Kiểm thử biên trên OOB - Phần trăm giảm giá = 101%

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có discount_percentage = 101% (vượt biên)
  - Trang chi tiết sản phẩm tải được
  - Giá gốc = 100,000 VNĐ

- **Test data:**
  - Phần trăm giảm giá: **101%**
  - Phân loại: Invalid (Out of Boundary - OOB Max)

- **Test steps:**
  1. Quản trị viên hệ thống nhập discount = 101% vào DB.
  2. Người dùng truy cập trang chi tiết sản phẩm này.
  3. Quan sát cách hệ thống xử lý giảm giá > 100%.

- **Expected result:**
  - Hệ thống không chấp nhận giảm giá > 100%
  - Hệ thống tự động đặt lại discount = 100% (hoặc 0%)
  - Hiển thị cảnh báo: "Phần trăm giảm giá không được vượt quá 100%"
  - Hoặc giá sau giảm = 0 VNĐ (không âm)

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-037: Kiểm thử Format URL - URL ảnh = "https://example.com/image.jpg" (Valid HTTPS)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có image_url = "https://example.com/image.jpg"
  - URL hợp lệ và ảnh thực sự tồn tại
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - URL ảnh: **"https://example.com/image.jpg"**
  - Phân loại: Valid (HTTPS URL)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có ảnh từ URL HTTPS.
  2. Quan sát giao diện hiển thị ảnh.
  3. Kiểm tra ảnh load và display bình thường.

- **Expected result:**
  - Hệ thống tải ảnh từ URL HTTPS thành công
  - Ảnh hiển thị đầy đủ trên trang chi tiết sản phẩm
  - Không có lỗi CORS hoặc security warning

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-038: Kiểm thử Format URL - URL ảnh = "javascript:alert('XSS')" (XSS Injection)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Security & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có image_url = "javascript:alert('XSS')" (injection attempt)
  - Trang chi tiết sản phẩm cố gắng load

- **Test data:**
  - URL ảnh: **"javascript:alert('XSS')"**
  - Phân loại: Invalid (XSS Injection Attack)

- **Test steps:**
  1. Quản trị viên hệ thống nhập URL ảnh = "javascript:alert('XSS')" vào DB.
  2. Người dùng truy cập trang chi tiết sản phẩm này.
  3. Quan sát hệ thống có thực thi JavaScript hay không.

- **Expected result:**
  - Hệ thống **KHÔNG** thực thi JavaScript, không hiển thị alert box
  - Ảnh hiển thị lỗi load hoặc hiển thị placeholder
  - Hoặc hệ thống sanitize/escape URL, biến URL thành string text
  - Trang web vẫn an toàn, không bị XSS attack

- **Status / Related bugs:** None / Potential Security Issue if JavaScript executes

---

### TC-PRODUCT-UI-039: Kiểm thử Format URL - URL ảnh = "" (Empty URL)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có image_url = "" (rỗng)
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - URL ảnh: **"" (rỗng)**
  - Phân loại: Invalid (Empty URL)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có URL ảnh = "".
  2. Quan sát vùng ảnh trên giao diện.
  3. Kiểm tra có hiển thị placeholder hay broken image.

- **Expected result:**
  - Hệ thống không hiển thị broken image icon
  - Hiển thị placeholder hoặc hình ảnh mặc định "No Image Available"
  - Vùng ảnh vẫn có layout bình thường, không bị collapse

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-040: Kiểm thử biên dưới OOB - Điểm đánh giá = -0.1 sao

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có product_rating = -0.1 (dữ liệu không hợp lệ)
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - Điểm đánh giá: **-0.1 sao**
  - Phân loại: Invalid (Out of Boundary - OOB Min)

- **Test steps:**
  1. Quản trị viên hệ thống nhập rating = -0.1 vào DB.
  2. Người dùng truy cập trang chi tiết sản phẩm này.
  3. Quan sát cách hệ thống hiển thị rating âm.

- **Expected result:**
  - Hệ thống không hiển thị rating âm
  - Mặc định đặt rating = 0.0 sao hoặc ẩn vùng rating
  - Hiển thị "Chưa có đánh giá" thay vì -0.1 sao

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-041: Kiểm thử biên dưới hợp lệ - Điểm đánh giá = 0.0 sao (Min)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có product_rating = 0.0 (chưa có đánh giá)
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - Điểm đánh giá: **0.0 sao**
  - Phân loại: Valid (Boundary Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có rating = 0.0 sao.
  2. Quan sát vùng đánh giá trên giao diện.
  3. Kiểm tra hiển thị số sao hoặc chữ.

- **Expected result:**
  - Hệ thống hiển thị "0/5 sao" hoặc "Chưa có đánh giá"
  - Không hiển thị biểu tượng sao (hoặc 0 sao được highlight)
  - Hiển thị đúng trạng thái chưa đánh giá

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-042: Kiểm thử biên dưới Just Above - Điểm đánh giá = 0.1 sao

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có product_rating = 0.1
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - Điểm đánh giá: **0.1 sao**
  - Phân loại: Valid (Just Above Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có rating = 0.1 sao.
  2. Quan sát vùng đánh giá trên giao diện.
  3. Kiểm tra hiển thị số sao hoặc chữ.

- **Expected result:**
  - Hệ thống hiển thị "0.1/5 sao" hoặc biểu tượng sao tương ứng
  - Hiển thị đúng giá trị rating 0.1
  - Giao diện không bị lỗi hoặc collapse

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-043: Kiểm thử biên trên Just Below - Điểm đánh giá = 4.9 sao

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có product_rating = 4.9
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - Điểm đánh giá: **4.9 sao**
  - Phân loại: Valid (Just Below Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có rating = 4.9 sao.
  2. Quan sát vùng đánh giá trên giao diện.
  3. Kiểm tra hiển thị số sao hoặc chữ.

- **Expected result:**
  - Hệ thống hiển thị "4.9/5 sao" hoặc biểu tượng sao tương ứng
  - Hiển thị đúng giá trị rating 4.9 (sao xanh/gold tuỳ thiết kế)
  - Giao diện hiển thị bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-044: Kiểm thử biên trên hợp lệ - Điểm đánh giá = 5.0 sao (Max)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có product_rating = 5.0 (đánh giá cao nhất)
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - Điểm đánh giá: **5.0 sao**
  - Phân loại: Valid (Boundary Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm có rating = 5.0 sao.
  2. Quan sát vùng đánh giá trên giao diện.
  3. Kiểm tra hiển thị 5 sao đầy đủ.

- **Expected result:**
  - Hệ thống hiển thị "5.0/5 sao" hoặc biểu tượng 5 sao
  - Hiển thị đúng giá trị rating 5.0 (5 sao được highlight/color)
  - Giao diện hiển thị bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-045: Kiểm thử biên trên OOB - Điểm đánh giá = 5.1 sao

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Sản phẩm trong DB có product_rating = 5.1 (vượt biên)
  - Trang chi tiết sản phẩm tải được

- **Test data:**
  - Điểm đánh giá: **5.1 sao**
  - Phân loại: Invalid (Out of Boundary - OOB Max)

- **Test steps:**
  1. Quản trị viên hệ thống nhập rating = 5.1 vào DB.
  2. Người dùng truy cập trang chi tiết sản phẩm này.
  3. Quan sát cách hệ thống xử lý rating > 5.0.

- **Expected result:**
  - Hệ thống không hiển thị rating > 5.0
  - Tự động giới hạn rating = 5.0 sao
  - Hoặc hiển thị lỗi dữ liệu: "Dữ liệu rating không hợp lệ"

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-046: Kiểm thử biên dưới hợp lệ - Mã coupon = "" (không nhập)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Trang chi tiết sản phẩm tải được
  - Có vùng nhập mã coupon/khuyến mãi
  - Người dùng có thể để trống (không nhập)

- **Test data:**
  - Mã coupon nhập: **"" (rỗng - không nhập)**
  - Phân loại: Valid (Boundary Min - bỏ trống được)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm.
  2. Bỏ trống ô nhập mã coupon (không nhập gì).
  3. Bấm "Thêm vào giỏ" hoặc "Mua ngay".

- **Expected result:**
  - Hệ thống chấp nhận bỏ trống (không bắt buộc nhập)
  - Không áp dụng coupon, hiển thị giá gốc 100%
  - Sản phẩm được thêm vào giỏ hàng bình thường

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-047: Kiểm thử biên dưới Just Above - Mã coupon = "A" (1 ký tự)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Trang chi tiết sản phẩm tải được
  - Có vùng nhập mã coupon/khuyến mãi

- **Test data:**
  - Mã coupon nhập: **"A" (1 ký tự)**
  - Phân loại: Valid (Just Above Min)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm.
  2. Nhập mã coupon = "A" (1 ký tự) vào ô input.
  3. Bấm "Áp dụng coupon" hoặc tự động validate.

- **Expected result:**
  - Hệ thống xác thực mã coupon
  - Nếu mã "A" không tồn tại: hiển thị lỗi "Mã coupon không hợp lệ"
  - Nếu mã "A" tồn tại: áp dụng discount tương ứng

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-048: Kiểm thử biên trên hợp lệ - Mã coupon = 50 ký tự (Max)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Trang chi tiết sản phẩm tải được
  - Có vùng nhập mã coupon/khuyến mãi
  - Mã coupon dài 50 ký tự tồn tại trong DB

- **Test data:**
  - Mã coupon nhập: **"A" × 50 ký tự (Boundary Max)**
  - Phân loại: Valid (Boundary Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm.
  2. Nhập mã coupon = 50 ký tự vào ô input.
  3. Bấm "Áp dụng coupon" hoặc tự động validate.

- **Expected result:**
  - Hệ thống chấp nhận và xác thực mã coupon 50 ký tự
  - Nếu mã tồn tại: áp dụng discount tương ứng
  - Nếu mã không tồn tại: hiển thị lỗi "Mã coupon không hợp lệ"

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-049: Kiểm thử biên trên OOB - Mã coupon = 51 ký tự

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Trang chi tiết sản phẩm tải được
  - Có vùng nhập mã coupon/khuyến mãi

- **Test data:**
  - Mã coupon nhập: **"A" × 51 ký tự (vượt biên)**
  - Phân loại: Invalid (Out of Boundary - OOB Max)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm.
  2. Nhập mã coupon = 51 ký tự vào ô input.
  3. Bấm "Áp dụng coupon" hoặc cố gắng submit form.

- **Expected result:**
  - Hệ thống cắt ngắn hoặc từ chối mã coupon
  - Hiển thị cảnh báo lỗi: "Mã coupon không được vượt quá 50 ký tự"
  - Hoặc hệ thống cắt ngắn tự động về 50 ký tự trước khi gửi

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-050: Kiểm thử Format Coupon - Mã coupon = "DISCOUNT-2024" (Valid Format)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Trang chi tiết sản phẩm tải được
  - Có vùng nhập mã coupon/khuyến mãi
  - Mã coupon "DISCOUNT-2024" tồn tại trong DB

- **Test data:**
  - Mã coupon nhập: **"DISCOUNT-2024"** (format: chữ, số, dấu gạch ngang)
  - Phân loại: Valid (Valid Format)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm.
  2. Nhập mã coupon = "DISCOUNT-2024" vào ô input.
  3. Bấm "Áp dụng coupon" hoặc tự động validate.

- **Expected result:**
  - Hệ thống chấp nhận format "DISCOUNT-2024"
  - Nếu mã tồn tại: xác thực thành công, áp dụng discount
  - Hiển thị thông báo "Áp dụng mã coupon thành công"
  - Giá được cập nhật sau discount

- **Status / Related bugs:** Not Run / None

---

### TC-PRODUCT-UI-051: Kiểm thử Format Coupon - Mã coupon = "DISCOUNT@2024" (Invalid Format)

- **Requirement ID:** FR-06
- **Module / Test type:** Product Detail UI / Functional & Validation Test
- **Preconditions:**
  - Trang chi tiết sản phẩm tải được
  - Có vùng nhập mã coupon/khuyến mãi

- **Test data:**
  - Mã coupon nhập: **"DISCOUNT@2024"** (format không hợp lệ: ký tự đặc biệt @)
  - Phân loại: Invalid (Invalid Format)

- **Test steps:**
  1. Truy cập trang chi tiết sản phẩm.
  2. Nhập mã coupon = "DISCOUNT@2024" vào ô input.
  3. Bấm "Áp dụng coupon" hoặc cố gắng submit.

- **Expected result:**
  - Hệ thống từ chối format có ký tự đặc biệt (@)
  - Hiển thị cảnh báo lỗi: "Format mã coupon không hợp lệ (chỉ chứa chữ, số, dấu gạch ngang)"
  - Hoặc ngăn không cho submit form
  - Mã coupon không được áp dụng

- **Status / Related bugs:** Not Run / None

---

## PHẦN 3: TÓNG KẾT BỘ TEST CASES

### Thống kê tổng quát:

| Số lượng | Chi tiết |
| :--- | :--- |
| **Tổng Test Cases** | 51 |
| **3-point BVA** | 31 test cases |
| **2-point BVA** | 20 test cases |
| **Biến UI được cover** | 17 biến |
| **Phạm vi Boundary** | Min, Just Above Min, Just Below Max, Max, Out of Boundary (OOB) |
| **Phạm vi Enum** | Valid Values, Invalid Values (case sensitive, typos, invalid enum) |

### Phân bố theo loại biến:

| Loại Biến | Số TC | Danh sách TC |
| :--- | :--- | :--- |
| **Numeric (quantity, price, stock, discount, rating)** | 21 | TC-PRODUCT-UI-001 ~ 006, 007 ~ 009, 031 ~ 036, 040 ~ 045 |
| **String Length (name, description, sku, coupon)** | 16 | TC-PRODUCT-UI-010 ~ 020, 046 ~ 051 |
| **Enum (visibility_status, user_role)** | 10 | TC-PRODUCT-UI-021 ~ 030 |
| **URL/Format (image_url, coupon format)** | 4 | TC-PRODUCT-UI-037 ~ 039, 050 ~ 051 |

### Kích hoạt điểm biên:

| Điểm Biên | Số TC | Ký hiệu |
| :--- | :--- | :--- |
| **OOB Min** | 8 | Out of Boundary - Dưới giới hạn tối thiểu |
| **Min (Boundary)** | 8 | Tại giới hạn dưới hợp lệ |
| **Just Above Min** | 8 | Ngay sát trên biên dưới |
| **Just Below Max** | 8 | Ngay sát dưới biên trên |
| **Max (Boundary)** | 8 | Tại giới hạn trên hợp lệ |
| **OOB Max** | 7 | Out of Boundary - Vượt giới hạn tối đa |
| **Valid Enum** | 10 | Giá trị enum hợp lệ |
| **Invalid Enum / Format** | 14 | Giá trị enum/format không hợp lệ |

---

**Trạng thái:** ✅ **Bộ test cases hoàn chỉnh sẵn sàng thực thi trên trang FR-06: Product Detail View**.

Các test cases có thể được import vào hệ thống quản lý test (TestRail, Zephyr, Azure DevOps, v.v.) hoặc thực thi thủ công theo từng kịch bản chi tiết.
