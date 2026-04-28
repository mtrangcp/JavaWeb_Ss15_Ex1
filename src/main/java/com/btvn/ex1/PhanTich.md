Lỗi 1: Thiếu điều kiện còn hàng trong kho
Yêu cầu:stockQuantity > 0
Nhưng hàm hiện tại chỉ lọc: category, price

Không kiểm tra tồn kho.
-->Sản phẩm hết hàng vẫn xuất hiện.

Test case:
id	name	    category	price	    stockQuantity
1	iPhone X	Điện thoại	9,000,000	0

Lỗi 2: Dùng LessThan thay vì LessThanEqual
Yêu cầu nghiệp vụ: price <= maxPrice

Nhưng code hiện tại: price < maxPrice
chỉ nhỏ hơn, không lấy giá bằng.
--> Sản phẩm giá đúng bằng mức nhập sẽ bị loại.

Test case:
id	name	        category	price	    stockQuantity
2	Samsung A55	    Điện thoại	10,000,000	5