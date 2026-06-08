# TC-PRODUCT-024: User Interaction - Vượt quá tồn kho khi nhập quantity

## Requirement ID
FR-06

## Module / Test type / Technique
Product Detail View / User Interaction / Boundary Testing

## Preconditions
- Sản phẩm với ID=1 đã tồn tại trong database
- Sản phẩm có trạng thái Active
- Tồn kho = 1 sản phẩm
- Người dùng là Member (đã đăng nhập)

## Test data
| product_id | 1 |
| visibility_status | Active |
| stock_quantity | 1 |
| user_role | Member |
| quantity_input | 2 |

## Test steps
1. Member truy cập URL: `/products/1`
2. Hệ thống hiển thị chi tiết sản phẩm
3. Member nhập giá trị quantity = 2
4. Member bấm nút "Thêm vào giỏ"
5. Hệ thống xác thực số lượng

## Expected result
- Hiển thị cảnh báo: "Số lượng vượt quá tồn kho (Tối đa: 1)"
- Nút "Thêm vào giỏ" vô hiệu hóa hoặc không cho submit
- Hoặc HTTP 400 Bad Request từ backend
- Hàng không được thêm vào giỏ

## Status / Related bugs
Not Run / None
