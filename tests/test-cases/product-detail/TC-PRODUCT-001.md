# TC-PRODUCT-001: Xem chi tiết sản phẩm - Biên dưới hợp lệ của product_id

## Requirement ID
FR-06

## Module / Test type / Technique
Product Detail View / Functional Testing / 3-Point BVA

## Preconditions
- Sản phẩm với ID=1 đã tồn tại trong database
- Sản phẩm có trạng thái Active
- Tồn kho = 10 sản phẩm
- Người dùng là Guest (chưa đăng nhập)

## Test data
| product_id | 1 |
| visibility_status | Active |
| stock_quantity | 10 |
| user_role | Guest |

## Test steps
1. Guest truy cập URL: `/products/1`
2. Hệ thống xử lý request
3. Kiểm tra giao diện hiển thị chi tiết sản phẩm
4. Kiểm tra nút "Thêm vào giỏ"
5. Kiểm tra trạng thái tồn kho

## Expected result
- HTTP Status: 200 OK
- Giao diện hiển thị chi tiết sản phẩm bình thường
- Trạng thái tồn kho: "Còn hàng (10)"
- Nút "Thêm vào giỏ" kích hoạt
- Cho phép nhập số lượng từ 1 đến 10

## Status / Related bugs
Not Run / None
