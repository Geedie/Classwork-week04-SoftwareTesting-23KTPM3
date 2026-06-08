# TC-PRODUCT-017: Access Control - Sản phẩm Inactive khi user là Admin

## Requirement ID
FR-06

## Module / Test type / Technique
Product Detail View / Access Control / Positive Testing

## Preconditions
- Sản phẩm với ID=1 đã tồn tại trong database
- Sản phẩm có trạng thái Inactive
- Tồn kho = 10
- Người dùng là Admin (đã đăng nhập)
- JWT Token hợp lệ với role = "admin"

## Test data
| product_id | 1 |
| visibility_status | Inactive |
| stock_quantity | 10 |
| user_role | Admin |
| Authorization | Bearer <valid_admin_token> |

## Test steps
1. Admin truy cập URL: `/products/1` với JWT token
2. Hệ thống xác thực token và role
3. Hệ thống kiểm tra quyền truy cập
4. Kiểm tra giao diện hiển thị

## Expected result
- HTTP Status: 200 OK
- Response chứa đầy đủ thông tin sản phẩm Inactive
- Giao diện hiển thị chi tiết sản phẩm
- Admin nhìn thấy trạng thái "Inactive" rõ ràng
- Admin có quyền chỉnh sửa

## Status / Related bugs
Not Run / None
