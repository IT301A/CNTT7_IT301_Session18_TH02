# Phân tích và thiết kế: bảng giá khuyến mãi Co.opmart

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng giá | Lựa chọn `"1"` (`str`) | Các dòng `<stt>. <tên> - <giá> đ` tăng dần theo giá, cùng giá xếp theo tên | Không sửa bảng gốc `items` |
| 2. Thêm sản phẩm | `name` (`str`), `price_text` (`str`) | `Đã thêm <tên>` | - Tên rỗng: `Lỗi: Tên sản phẩm không được để trống`<br>- Trùng tên (không phân biệt hoa/thường): `Lỗi: Sản phẩm đã có: <tên>`<br>- Giá sai: `Lỗi: Giá phải là số nguyên từ 1000 đến 5000000` |
| 3. Đổi giá | `name` (`str`), `price_text` (`str`) | `Đã đổi giá <tên>: <cũ> -> <mới>` | - Không có sản phẩm: `Lỗi: Không có sản phẩm <tên>`<br>- Giá sai: `Lỗi: Giá phải là số nguyên từ 1000 đến 5000000` |
| 4. Xem k sản phẩm rẻ nhất | `k_text` (`str`) | `k` dòng `<stt>. <tên> - <giá> đ` tăng dần | - `k` ngoài `[1, n]` hoặc không phải số nguyên: `Lỗi: Số sản phẩm phải từ 1 đến <n>` |
| 5. Thoát | Lựa chọn `"5"` (`str`) | `Đang có <n> sản phẩm. Tạm biệt!` và thoát | - Chọn sai menu: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `items = make_items()`.
2. Vào vòng lặp `while True`:
   - In menu bằng `show_menu()` và đọc `choice` (`strip()`).
   - `"1"`: gọi `show_rows(merge_sort_items(items))`.
   - `"2"`: đọc `name`, `price_text`, gọi `add_item(...)`, in `Đã thêm <tên>` hoặc `Lỗi: <err>`.
   - `"3"`: đọc `name`, `price_text`, gọi `update_price(...)`, in `Đã đổi giá ...` hoặc `Lỗi: <err>`.
   - `"4"`: đọc `k_text`, gọi `cheapest(...)`, in bằng `show_rows(...)` hoặc `Lỗi: <err>`.
   - `"5"`: in `Đang có <len(items)> sản phẩm. Tạm biệt!` và `break`.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Merge sort: giải thuật, lưu đồ, cây chia trên 6 sản phẩm

- **B1 (Cơ sở):** Nếu `len(items) == 0` trả `[]`; nếu `len(items) == 1` trả `[items[0]]` (list mới).
- **B2 (Chia):** `mid = len(items) // 2`.
- **B3–B4 (Xếp hai nửa):** `left = merge_sort_items(items[:mid])`, `right = merge_sort_items(items[mid:])`.
- **B5 (Trộn):** Dùng hai con trỏ `i, j` so sánh theo `comes_first`, nối phần dư của cả hai nửa vào `merged`.

Cây chia trên 6 sản phẩm mẫu:
- Gốc (6) -> trái (3): `[Sữa tươi 1L, Gạo ST25 5kg, Nước mắm 500ml]` + phải (3): `[Dầu ăn 1L, Mì gói thùng, Bánh quy]`
- Trái (3) -> (1) + (2) -> trộn thành `[Sữa tươi 1L, Gạo ST25 5kg, Nước mắm 500ml]`
- Phải (3) -> (1) + (2) -> trộn thành `[Dầu ăn 1L, Bánh quy, Mì gói thùng]`
- Trộn gốc -> `[Sữa tươi 1L(32000), Bánh quy(39000), Nước mắm 500ml(39000), Dầu ăn 1L(52000), Mì gói thùng(105000), Gạo ST25 5kg(165000)]`.

## 4. Ba câu hỏi kiểm tra đệ quy

1. **Điều kiện dừng có đạt tới không?** Có, vì mỗi lần gọi cắt lát tại `mid = n // 2` với `n >= 2` nên kích thước giảm chặt về `0` hoặc `1`.
2. **Trường hợp cơ sở có đúng không?** Đúng; nếu chỉ viết `len(items) == 1` và trả chính `items` thì vừa không có nhánh cho list rỗng `[]`, vừa vi phạm yêu cầu trả list mới cho list 1 phần tử.
3. **Kết hợp kết quả đệ quy có đúng không?** Có, trộn hai nửa đã xếp theo `comes_first` giữ đúng thứ tự giá tăng dần và tên tăng dần khi bằng giá.

## 5. Big-O và so sánh với Selection sort

- **Merge sort:** Thời gian $O(n \log n)$ ở mọi trường hợp; bộ nhớ phụ $O(n)$. Với $n = 50.000$, số bước cỡ $n \log_2 n$ nên hoàn thành nhanh trong giới hạn 3 giây.
- **Selection sort:** Thời gian $O(n^2)$ với $\frac{n(n - 1)}{2} \approx 1,25 \times 10^9$ phép so sánh cho $n = 50.000$, quá chậm trong Python thuần.