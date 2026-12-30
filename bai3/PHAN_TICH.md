# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1. Xem lịch theo tiêu chí | criterion (chuỗi: 1, 2, hoặc 3, có thể có khoảng trắng thừa) | Danh sách các suất chiếu đã sắp xếp theo định dạng STT. mã | giờ | Pphòng | phim | ghế ghế, không làm thay đổi lịch gốc. | Lỗi: Tiêu chí phải là 1, 2 hoặc 3 (khi nhập ngoài 1-3, chuỗi rỗng, chữ). |
| 2. Đặt vé | code (chuỗi: mã suất, không phân biệt hoa/thường), seats_text (chuỗi: số nguyên dương) | Đã đặt vé suất mã, còn n ghế (và trừ trực tiếp số ghế trống trong shows). | Không có mã: Lỗi: Không có suất mã. Ghế trống = 0: Lỗi: Suất mã đã hết vé. Số vé <= 0, > ghế trống, số thập phân, chữ: Lỗi: Số vé phải từ 1 đến ghế trống. |
| 3. Xem suất còn vé | Không có dữ liệu nhập | Danh sách các suất có ghế trống > 0, sắp xếp theo tiêu chí 1 (giờ tăng, phòng tăng). | Các suất có 0 ghế (hoặc vừa đặt hết vé) không xuất hiện. |
| 4. Thoát | Chọn 4 | Tạm biệt! và kết thúc chương trình. | Nhập lựa chọn menu ngoài 1-4: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4. |

## 2. Luồng chương trình

1. Khởi tạo danh sách suất chiếu mẫu shows = make_shows().
2. Vào vòng lặp while True:
* In menu chính (4 chức năng).
* Đọc lựa chọn choice (dùng .strip()).
* Dùng match choice:
* case "1": In menu phụ 3 tiêu chí, đọc criterion, gọi sort_shows(shows, criterion) trong try...except ValueError. Hợp lệ thì gọi show_rows(rows), lỗi thì in Lỗi: thông báo.
* case "2": Đọc code và seats_text, gọi book(shows, code, seats_text) trong try...except ValueError. Hợp lệ thì in Đã đặt vé suất mã, còn n ghế, lỗi thì in Lỗi: thông báo.
* case "3": Gọi still_open(shows) và in bằng show_rows(rows).
* case "4": In Tạm biệt! và break để thoát vòng lặp.
* case _: In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.





## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Trong Python, khi so sánh hai tuple A và B, Python so sánh từng phần tử theo thứ tự từ trái sang phải:

* So sánh A[0] với B[0]. Nếu khác nhau thì dừng và trả kết quả ngay.
* Nếu bằng nhau, tiếp tục so sánh A[1] với B[1], rồi A[2] với B[2].

Khóa tuple của 3 tiêu chí:

* Tiêu chí 1 (giờ tăng, cùng giờ phòng tăng): (s[2], s[3]) tức là (giờ, phòng).
* Tiêu chí 2 (ghế trống giảm, cùng ghế giờ tăng, cùng giờ phòng tăng): (-s[4], s[2], s[3]) tức là (-ghế trống, giờ, phòng). Đổi dấu -s[4] vì Python mặc định sắp xếp tăng dần; số ghế càng lớn thì số âm càng nhỏ nên đứng trước.
* Tiêu chí 3 (tên phim A-Z, cùng phim giờ tăng): (s[1], s[2]) tức là (phim, giờ).

Chạy tay tiêu chí 2 trên 6 suất mẫu:

1. S01 (19:30, P3, 42 ghế) có khóa (-42, "19:30", 3)
2. S02 (09:15, P1, 120 ghế) có khóa (-120, "09:15", 1)
3. S03 (09:15, P2, 42 ghế) có khóa (-42, "09:15", 2)
4. S04 (21:50, P1, 0 ghế) có khóa (0, "21:50", 1)
5. S05 (14:00, P2, 80 ghế) có khóa (-80, "14:00", 2)
6. S06 (19:30, P1, 42 ghế) có khóa (-42, "19:30", 1)

Thứ tự kết quả sau khi xếp tăng dần theo tuple:

1. S02: (-120, "09:15", 1) (120 ghế)
2. S05: (-80, "14:00", 2) (80 ghế)
3. S03: (-42, "09:15", 2) (42 ghế, giờ 09:15)
4. S06: (-42, "19:30", 1) (42 ghế, giờ 19:30, phòng 1)
5. S01: (-42, "19:30", 3) (42 ghế, giờ 19:30, phòng 3)
6. S04: (0, "21:50", 1) (0 ghế)

## 4. Vì sao reverse=True sai

Nếu dùng khóa (ghế trống, giờ, phòng) kèm reverse=True, Python sẽ đảo ngược toàn bộ thứ tự của mọi tiêu chí trong tuple, bao gồm cả giờ chiếu và số phòng.

Với 3 suất cùng 42 ghế (S03, S06, S01), kết quả bị sai thành:

1. S01 (42, "19:30", 3) — giờ muộn nhất, phòng lớn nhất lại lên trước
2. S06 (42, "19:30", 1)
3. S03 (42, "09:15", 2) — giờ sớm nhất lại bị đẩy xuống cuối

Trong khi thứ tự đúng phải là S03 rồi đến S06 rồi đến S01.

## 5. Big-O, sorted và list.sort()

 Độ phức tạp Big-O của sort_shows: O(n log n) trong trường hợp trung bình và xấu nhất (vì Python dùng thuật toán Timsort). Do đó với n = 20.000 suất, thời gian chạy rất nhanh (dưới 2 giây).
 Khác biệt giữa sorted() và list.sort():
sorted(iterable, key=...) trả về một list mới đã sắp xếp và không làm thay đổi dữ liệu gốc shows.
list.sort() sắp xếp tại chỗ (in-place) trực tiếp trên list gốc và trả về None. Nếu dùng shows.sort(), lịch gốc sẽ bị mất thứ tự lên lịch ban đầu.