# TC-PRODUCT-015: Access Control - Sản phẩm Inactive khi user là Guest

## Requirement ID
FR-06

## Module / Test type / Technique
Product Detail View / Access Control / Negative Testing

## Preconditions
- Sản phẩm với ID=1 đã tồn tại trong database
- Sản phẩm có trạng thái Inactive
- Tồn kho = 10
- Người dùng là Guest (chưa đăng nhập)

## Test data
| product_id | 1 |
| visibility_status | Inactive |
| stock_quantity | 10 |
| user_role | Guest |

## Test steps
1. Guest truy cập URL: `/products/1`
2. Hệ thống kiểm tra quyền truy cập
3. Kiểm tra phản hồi từ server

## Expected result
HTTP Status: 403 Forbidden hoặc 404 Not Found
- Kịch bản A: HTTP 403 - Từ chối truy cập
- Kịch bản B: HTTP 404 - Sản phẩm được ẩn
Guest không được xem chi tiết sản phẩm Inactive

## Status / Related bugs
Not Run / None
