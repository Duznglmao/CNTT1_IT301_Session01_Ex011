# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | price: số nguyên (đồng); percent: số nguyên | Giá sau giảm, làm tròn xuống nghìn, không thấp hơn 1.000đ | percent ngoài 1..90 báo ValueError "Phần trăm giảm phải từ 1 đến 90." |
| `apply_discount_in_place(prices, percent)` | prices: list số nguyên; percent: số nguyên | None; giá mới ghi ngay trên list prices | percent sai: ValueError, list chưa bị sửa phần tử nào; list rỗng vẫn trả về None |
| `discounted_copy(prices, percent)` | prices: list số nguyên; percent: số nguyên | List mới chứa giá sau giảm, đúng thứ tự; list gốc giữ nguyên | percent sai: ValueError; list rỗng trả về [] |
| `total_after_discount(prices, percent)` | prices: list số nguyên; percent: số nguyên | Tổng giá sau giảm của mọi sản phẩm | percent sai: ValueError; list rỗng trả về 0 |

## 2. Công thức làm tròn xuống đến nghìn đồng

Chỉ dùng phép tính số nguyên:

- Bước 1: discounted = price * (100 - percent) // 100
- Bước 2: rounded = discounted // 1000 * 1000
- Bước 3: nếu rounded < 1000 thì lấy 1000 (giá sàn)

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | 220.150 | 220.000 |
| 99.000 | 84.150 | 84.000 |
| 1.500 | 1.275 | 1.000 |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Ban đầu prices trỏ tới list duy nhất [259000, 99000, 1490000, 1500].

- apply_discount_in_place: vẫn chỉ có MỘT list, các phần tử bị ghi đè ngay trên list đó. Không có list thứ hai.
- discounted_copy: có HAI list độc lập. prices vẫn trỏ list gốc [259000, 99000, 1490000, 1500]; result trỏ list mới [220000, 84000, 1266000, 1000].
- total_after_discount: chỉ có MỘT list prices như ban đầu, cộng dồn vào một biến tổng, không tạo list nào.

## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` | O(n) | O(1) |
| `discounted_copy` | O(n) | O(n) |
| `total_after_discount` | O(n) | O(1) |

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè: với 200.000 sản phẩm, discounted_copy tạo thêm list 200.000 phần tử rồi gán đè vẫn tốn bộ nhớ cho list mới và phải sao chép; apply_discount_in_place sửa tại chỗ nên bộ nhớ phụ O(1), hợp yêu cầu "không tạo thêm list nào" của màn hình Áp dụng.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

discounted_price kiểm tra percent ở đầu hàm nên bị gọi một lần cho mỗi sản phẩm. Với 200.000 sản phẩm, discounted_copy chạy phép kiểm tra 200.000 lần. Mỗi lần kiểm tra là O(1) nên tổng vẫn O(n), không đổi Big-O.

Nếu percent sai, vòng lặp gọi discounted_price ngay ở phần tử đầu tiên; discounted_price báo ValueError TRƯỚC khi bất kỳ phần tử nào được ghi đè, nên list không bị giảm giá dở dang.
