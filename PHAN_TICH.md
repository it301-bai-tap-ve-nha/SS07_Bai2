# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem sơ đồ ghế | Chọn menu `"1"` (`str`) | In sơ đồ ghế từng hàng, dòng MÀN HÌNH và `Còn trống <a>/<n> ghế` | Không có bẫy nhập phụ |
| 2. Đặt ghế | Chọn `"2"`, nhập tên ghế (`str`, vd: `"a5"`, `"C5"`) | `Đã đặt ghế <GHẾ>.` (vd: `Đã đặt ghế A5.`) | Sai dạng (`5B`, `CC5`, `C-1`, rỗng): `Lỗi: Ghế không hợp lệ` / Ngoài phòng (`F1`, `B11`, `A0`): `Lỗi: Ghế ngoài phòng chiếu` / Đặt trùng: `Lỗi: Ghế <GHẾ> đã có người đặt` |
| 3. Hủy ghế | Chọn `"3"`, nhập tên ghế (`str`, vd: `"c6"`) | `Đã hủy ghế <GHẾ>.` (vd: `Đã hủy ghế C6.`) | Sai dạng hoặc ngoài phòng như chức năng 2 / Hủy ghế đang trống: `Lỗi: Ghế <GHẾ> chưa được đặt` |
| 4. Tìm ghế ngồi cùng nhau | Chọn `"4"`, nhập số người (`str` đổi sang `int` từ 1 đến 10) | Có đủ ghế: `Gợi ý: <ghế đầu> đến <ghế cuối>` / Hết chỗ liền nhau: `Không còn đủ ghế liền nhau` | Nhập chữ, số âm, `0`, `11` hoặc bỏ trống: `Lỗi: Số người phải là số nguyên từ 1 đến 10` |
| 5. Thoát | Chọn menu `"5"` (`str`) | `Chúc quý khách xem phim vui vẻ!` rồi thoát chương trình | Nhập menu khác 1-5 (`x`, `0`, rỗng): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo phòng mẫu `hall = make_sample_hall()` (5 hàng x 10 ghế, đặt sẵn các ghế trong `BOOKED`).
2. Chạy vòng lặp `while True`:
   - Gọi `show_menu()` để in danh sách chức năng.
   - Đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: gọi `render(hall)` và `free_count(hall)` để in sơ đồ cùng số ghế còn trống.
   - Nếu `choice == "2"`: nhập chuỗi ghế, gọi `book(hall, text)` trong `try...except ValueError`. Nếu hợp lệ thì in `Đã đặt ghế <GHẾ>.`, nếu lỗi thì in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: nhập chuỗi ghế, gọi `cancel(hall, text)` trong `try...except ValueError`. Hợp lệ thì in `Đã hủy ghế <GHẾ>.`, lỗi thì in `Lỗi: <thông báo>`.
   - Nếu `choice == "4"`: nhập số người, kiểm tra xem có phải số nguyên từ 1 đến 10 không (sai thì báo lỗi rồi quay lại menu). Hợp lệ thì gọi `find_block(hall, k)` để tìm cụm ghế trống đầu tiên từ hàng A xuống và in gợi ý.
   - Nếu `choice == "5"`: in câu chào tạm biệt và `break` để dừng chương trình.
   - Nhập ngoài 1-5: in thông báo lựa chọn không hợp lệ và lặp lại menu.

Luồng tìm khối ghế `find_block(hall, k)`:
- Duyệt từng hàng từ trên xuống dưới (`r` từ `0` đến `R - 1`), mỗi hàng đặt biến đếm `dem = 0`.
- Quét từng ghế trong hàng từ trái sang phải (`c` từ `0` đến `C - 1`): gặp `"."` thì tăng `dem += 1`, gặp `"X"` thì reset `dem = 0`.
- Ngay khi `dem == k` thì tính ghế đầu ở cột `c -