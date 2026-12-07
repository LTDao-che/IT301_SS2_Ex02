Phân tích và thiết kế: kho sách Fahasa

1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| 1         | Không nhập thêm| Danh sách có số thứ tự và dòng Tổng: đầu sách, cuốn, trị giá  | Kho rỗng: Kho sách đang trống. |
| 2         | Mã sách (str); nếu đã có: số lượng nhập (str); nếu mới: tên (str), giá (str), số lượng (str) | Đã có: Mã đã có: ... và Đã cộng thêm sách. Tồn mới: Mã mới: Đã thêm sách mới | Lỗi: Lỗi: thông báo, kho giữ nguyên |
| 3         | Mã sách (str), số lượng bán (str) | Đã bán. tên còn còn lại cuốn. | Mã không có, quá tồn, hoặc số lượng sai: Lỗi: thông báo, tồn giữ nguyên |
| 4         | Không nhập thêm| Top 3 sách tồn nhiều nhất: và danh sách có số thứ tự | Kho rỗng: Kho sách đang trống. |


2. Luồng chương trình
- khởi tạo make_books trong main
- Menu lặp
+ gọi menu
+ hiện lựa chọn choice = input("Chọn chức năng (1-5): ").strip()
+ Lựa chọn số 1: gọi show_books(books).
+ Lựa chọn số 2: gọi receive_menu(books).
+ Lựa chọn số 3: gọi sell_menu(books).
+ Lựa chọn số 4: gọi top_menu(books).
+ Lựa chọn số 5: in "Đã đóng sổ kho. Hẹn gặp lại!" và thoát khỏi vòng lặp
+ Lựa chọn khác sẽ in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và lặp lại menu.

3. Top 3 và thứ tự của kho; bộ nhớ phụ
- Không sắp xếp trực tiếp trên books vì kho cần giữ nguyên thứ tự hiện tại

4. Big-O

| Chức năng   | Big-O thời gian | Lý do |
| Chức năng 1 | O(n)            | Duyệt qua toàn bộ n đầu sách để in và tính tổng số cuốn, tổng trị giá |
| Chức năng 2 | O(n)            | Tìm mã sách qua n đầu sách hiện có (nếu mã mới thì thêm vào cuối mất O(1)) |
| Chức năng 3 | O(n)            | Duyệt tìm mã sách trên n đầu sách rồi cập nhật số lượng tồn |
| Chức năng 4 | O(nlogn)        | Sắp xếp danh sách n đầu sách theo số lượng tồn giảm dần rồi lấy k phần tử đầu |