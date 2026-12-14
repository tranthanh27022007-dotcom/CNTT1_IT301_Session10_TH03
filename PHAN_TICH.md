# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Input | Output thường và trường hợp lỗi |
|---|---|---|
| `LinkedStack` | Giá trị bất kỳ khi `push`; không cần input cho thao tác còn lại. | `push`, `pop`, `peek`, `is_empty`, `size` lần lượt thêm, lấy, xem đỉnh, kiểm tra rỗng, lấy số phần tử. `pop`/`peek` trên ngăn xếp rỗng báo `IndexError("ngăn xếp rỗng")`. |
| `check_template(text)` | Chuỗi mẫu, vị trí tính từ 1. | Trả `None` nếu hợp lệ; nếu sai trả thông báo lỗi đầu tiên khi quét từ trái sang phải. Ngoặc trong cặp nháy kép không được kiểm tra. Chuỗi rỗng cân bằng nên hàm này trả `None`; giới hạn độ dài do `clean` xử lý. |
| `is_balanced(text)` | Chuỗi mẫu. | Trả `True` khi `check_template` trả `None`, ngược lại `False`. |
| `clean(text)` | Chuỗi mẫu nhập từ menu. | Bỏ khoảng trắng đầu/cuối và trả chuỗi đã làm sạch nếu dài 1–200 ký tự; chuỗi rỗng/toàn khoảng trắng hoặc dài hơn 200 ký tự báo `ValueError("Mẫu in phải có từ 1 đến 200 ký tự")`. |
| Chức năng 1 — xem mẫu | Không có. | In các mẫu hiện có theo số thứ tự. |
| Chức năng 2 — thêm mẫu | Mẫu in; qua `clean` và `check_template`. | Hợp lệ: thêm và báo `Đã thêm mẫu <số thứ tự>.`; ngoặc sai: `Lỗi: <thông báo check_template>`; rỗng/quá dài: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`. Không thêm mẫu khi lỗi. |
| Chức năng 3 — kiểm tra mẫu | Chọn chế độ phụ `1` hoặc `2`, sau đó nhập mẫu. | Chế độ 1 chỉ in `Hợp lệ` / `Không hợp lệ`; chế độ 2 in `Hợp lệ` hoặc thông báo lỗi chi tiết. Menu phụ sai in `Lựa chọn không hợp lệ.`; mẫu rỗng/quá dài in `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`. |
| Chức năng 4 — thoát | Chọn `4`. | In `Đã lưu các mẫu in. Tạm biệt!` rồi kết thúc. |

Các bẫy kiểm tra ngoặc: `([)]` có đủ số lượng nhưng sai thứ tự, báo vị trí 3; `a)(` báo vị trí 2 ngay khi gặp `)` không có ngoặc mở; `{[(` còn nhiều ngoặc mở nên báo dấu `(` ở vị trí 3; `"{" "}"` hợp lệ vì ngoặc trong nháy kép bị bỏ qua. Nháy kép không đóng báo vị trí mở nháy. Trong menu chính, lựa chọn không phải số báo `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`; số ngoài 1–4 báo `Lựa chọn không hợp lệ.`.

## 2. Luồng chương trình

1. Menu chính khởi tạo các mẫu có sẵn, lặp và đọc lựa chọn; thao tác xem chỉ liệt kê mẫu.
2. Thao tác thêm: nhận chuỗi → `clean` → `check_template` → nếu không lỗi thì thêm vào danh sách và báo số thứ tự; lỗi được hiển thị và quay lại menu.
3. Thao tác kiểm tra: đọc chế độ phụ → nếu chế độ sai thì báo lỗi và quay lại menu; nếu đúng thì làm sạch mẫu rồi gọi `check_template`. Chế độ 1 đổi kết quả thành đúng/sai, chế độ 2 hiển thị lỗi chi tiết hoặc `Hợp lệ`.
4. `check_template`: khởi tạo `LinkedStack`, quét từng ký tự từ trái sang phải. Khi ngoài nháy kép, gặp ngoặc mở thì đẩy cặp (loại ngoặc, vị trí) lên ngăn xếp; gặp ngoặc đóng thì kiểm tra đỉnh, báo lỗi nếu ngăn xếp rỗng/khác loại, nếu khớp thì lấy đỉnh ra. Nháy kép mở/tắt vùng văn bản nguyên văn. Cuối chuỗi, ưu tiên báo nháy chưa đóng; nếu không, báo ngoặc mở trên đỉnh gần cuối nhất; nếu không còn lỗi thì trả `None`.
5. Mọi lỗi dữ liệu nhập được báo ngay tại thao tác tương ứng, không làm kết thúc vòng menu; chọn thoát kết thúc chương trình.

## 3. Chạy tay `check_template`

Ngăn xếp lưu `(ngoặc mở, vị trí)`, hiển thị từ đáy đến đỉnh.

| Mẫu | Ký tự ngoặc (vị trí) | Ngăn xếp sau khi xử lý | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` (6) | `[('(', 6)]` | Đẩy ngoặc mở. |
| `Giảm (10%]` | `]` (10) | `[('(', 6)]` | Sai cặp: `]` cần `[` nhưng đỉnh là `(`. Dừng, báo `Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6`. |
| `([)]` | `(` (1) | `[('(', 1)]` | Đẩy ngoặc mở. |
| `([)]` | `[` (2) | `[('(', 1), ('[', 2)]` | Đẩy ngoặc mở. |
| `([)]` | `)` (3) | `[('(', 1), ('[', 2)]` | Sai cặp: `)` cần `(` nhưng đỉnh là `[`. Dừng, báo `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2`. |

## 4. Big-O, bộ nhớ

Chỉ đếm số lượng ngoặc chỉ phát hiện thiếu/thừa số lượng, không lưu được thứ tự và loại ngoặc đang chờ đóng; vì vậy sẽ bỏ lọt trường hợp như `([)]`. Ngăn xếp so sánh ngoặc đóng với ngoặc mở gần nhất, nên phát hiện đúng thứ tự và vị trí.

Với mẫu dài `n`, thời gian là `O(n)` trong trường hợp xấu nhất (mỗi ký tự quét tối đa một lần, thao tác ngăn xếp `O(1)`). Bộ nhớ phụ là `O(n)` trong trường hợp xấu nhất; đạt cực đại khi các ngoặc mở liên tiếp không được đóng, chẳng hạn chuỗi chỉ gồm ngoặc mở. Nháy kép làm bỏ qua ngoặc bên trong nên các ký tự đó không làm tăng kích thước ngăn xếp.
