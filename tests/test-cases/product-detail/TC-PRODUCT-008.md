# TC-PRODUCT-008: Xem chi tiết sản phẩm hết hàng - Biên dưới stock_quantity

## Requirement ID
FR-06

## Module / Test type / Technique
Product Detail View / Functional Testing / 3-Point BVA

## Preconditions
- Sản phẩm với ID=1 đã tồn tại trong database
- Sản phẩm có trạng thái Active
- Tồn kho = 0 (Hết hàng)
- Người dùng là Guest

## Test data
| product_id | 1 |
| visibility_status | Active |
| stock_quantity | 0 |
| user_role | Guest |

## Test steps
1. Guest truy cập URL: `/products/1`
2. Hệ thống xử lý request và trả về chi tiết sản phẩm
3. Kiểm tra trạng thái tồn kho
4. Kiểm tra trạng thái nút "Thêm vào giỏ"
5. Kiểm tra ô nhập số lượng

## Expected result
- HTTP Status: 200 OK
- Giao diện hiển thị chi tiết sản phẩm
- Trạng thái tồn kho: "Hết hàng"
- Nút "Thêm vào giỏ" vô hiệu hóa
- Ô nhập số lượng không cho phép nhập

## Status / Related bugs
Not Run / None
