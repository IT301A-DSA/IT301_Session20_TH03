# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Trường hợp lỗi |
|---|---|---|---|
| Xem danh mục | Không có | Các sản phẩm theo `(giá, mã)`, sau đó `Có n sản phẩm` | Không có |
| Lọc trong khoảng | Hai giá nguyên, có thể có dấu chấm phân cách hàng nghìn | Các sản phẩm có `từ <= giá <= đến`, kể cả hai đầu; số lượng | Giá sai: `Giá phải là số nguyên từ 0 đến 200000000`; khoảng ngược: `Khoảng giá không hợp lệ: <từ> - <đến>` |
| Lọc dưới mức | Một giá | Sản phẩm có giá nhỏ hơn mức nhập | Giá sai như trên |
| Lọc từ mức trở lên | Một giá | Sản phẩm có giá lớn hơn hoặc bằng mức nhập | Giá sai như trên |
| Gợi ý ngân sách | Một giá ngân sách | Sản phẩm đắt nhất không vượt ngân sách và sản phẩm rẻ nhất vượt ngân sách; từng dòng không có kết quả ghi `không có` | Giá sai như trên |
| Thêm sản phẩm | Giá, mã `NK` + 4 chữ số, tên 1–40 ký tự | Chèn theo `(giá, mã)`; báo mã và vị trí bắt đầu từ 1 | Giá sai; mã sai; trùng mã; tên sai với thông báo tương ứng trong đề |
| Thoát | Chọn `5` | Báo số sản phẩm rồi tạm biệt | Lựa chọn khác `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

Khởi tạo danh mục mẫu và tập mã. Menu chính lặp đến khi người dùng chọn thoát. Mỗi lựa chọn gọi chức năng tương ứng; lỗi dữ liệu được bắt và in sau `Lỗi: ` để menu tiếp tục chạy. Menu lọc lặp riêng, lựa chọn `4` quay lại menu chính. Khi thêm, chỉ cập nhật danh mục và tập mã sau khi toàn bộ dữ liệu đã hợp lệ.

## 3. Mốc tìm cho bisect; vị trí trên dữ liệu mẫu

Danh mục sắp theo bộ `(giá, mã, tên)`. Với `bisect_left(catalog, (x,))`, bộ dò `(x,)` đứng trước tất cả bộ sản phẩm có cùng giá: khi so tuple, các phần tử đầu bằng nhau và tuple ngắn hơn đứng trước tuple dài.

| Giá dò | `bisect_left(catalog, (giá,))` | Ý nghĩa |
|---:|---:|---|
| 3.990.000 | 1 | Vị trí đầu của nhóm giá 3.990.000 |
| 4.000.000 | 3 | Sau nhóm 3.990.000, trước 6.490.000 |
| 8.990.000 | 4 | Vị trí đầu của nhóm giá 8.990.000 |
| 9.000.000 | 6 | Sau nhóm 8.990.000, trước 12.990.000 |

- `in_range`: bắt đầu tại `bisect_left((từ,))`, kết thúc tại `bisect_left((đến + 1,))`, rồi cắt lát.
- `below`: cắt từ đầu đến `bisect_left((giá,))`.
- `at_least`: cắt từ `bisect_left((giá,))` đến cuối.
- `suggest`: ranh giới đầu tiên có giá lớn hơn ngân sách là `bisect_left((ngân sách + 1,))`; phần tử ngay trước là lựa chọn vừa túi tiền nhất, phần tử tại ranh giới là lựa chọn vượt ngân sách rẻ nhất.

Mốc `đến + 1` biến điều kiện đóng `giá <= đến` thành ranh giới đầu tiên có giá lớn hơn `đến`. Dùng `bisect_right(catalog, (đến,))` không lấy được sau toàn bộ sản phẩm cùng giá: tuple `(đến,)` đứng trước các tuple `(đến, mã, tên)`, nên `bisect_right` có thể dừng trước nhóm giá bằng đúng `đến`.

## 4. Big-O

Tìm ranh giới bằng bisect là `O(log n)`. Lọc trả lát cắt có `k` sản phẩm nên tổng là `O(log n + k)`; gợi ý ngân sách là `O(log n)`. Thêm tìm vị trí trong `O(log n)`, nhưng chèn vào list cần dịch phần tử nên tổng thời gian `O(n)`; cập nhật tập mã trung bình `O(1)`.
