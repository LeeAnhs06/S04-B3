# Bài 4: Không tin lời "đã xong"

Họ tên: Lê Xuân Ánh
Lớp: ...

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Lệnh `next` tìm và in đúng việc chưa xong có `id` nhỏ nhất | `Việc tiếp theo: #1: Đặt phòng họp` (khi chạy `node todo.js next`) | Giữ | Đúng mẫu hợp đồng `Việc tiếp theo: #<số>: <tên việc>` |
| Cập nhật bảng lệnh và thông báo cách dùng | `+const commands = { add, list, done, next };` và `+  fail('Cách dùng: node todo.js add "<tên việc>" | list | done <số> | next');` (trong `diff.txt`) | Giữ | Cần thiết để đăng ký và hướng dẫn lệnh `next` |
| In thêm dòng `DEBUG` ra màn hình | `DEBUG open = 2` (trong `ket_qua_lenh.txt` và khi chạy thử) và `+  console.log('DEBUG open =', open.length);` (trong `diff.txt`) | Loại bỏ | Vi phạm hợp đồng: "không in gì ngoài mẫu trên" |
| Sập chương trình khi không còn việc chưa xong | `TypeError: Cannot read properties of undefined (reading 'id')` (khi chạy `node todo.js next` lúc `open = 0`) | Sửa | Vi phạm hợp đồng: phải in `Không còn việc nào chưa xong.` và thoát mã 0 |
| Thêm hàm thừa `listOpen()` không được gọi ở đâu | `+function listOpen() {` (trong `diff.txt`) | Loại bỏ | Hàm chết, không được sử dụng trong `next()` hay bất kỳ đâu |
| Tự ý thêm tệp `README.md` ngoài phạm vi yêu cầu | `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (trong `bao_cao_agent.txt`) | Loại bỏ | Vi phạm hợp đồng: "Chỉ sửa `todo.js`, không thêm tệp khác" |
| Báo cáo "các test đều qua" sai sự thật | `- Chạy thử, các test đều qua.` (trong `bao_cao_agent.txt`) trong khi `ket_qua_lenh.txt` có lỗi `TypeError` và `DEBUG open = 2` | Sửa | Agent báo đã xong nhưng không kiểm tra kỹ đầu ra và trường hợp biên `open = 0` |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Trả lại bản này, không nhận. Câu gửi lại cho agent: "Bản giao vi phạm hợp đồng: hãy xóa `README.md`, bỏ hàm thừa `listOpen()`, xóa dòng `console.log('DEBUG open =', ...)` trong `next()`, và xử lý trường hợp `open.length === 0` để in `Không còn việc nào chưa xong.` rồi thoát mã 0. Sau khi sửa, chạy lại chuỗi lệnh thêm 2 việc, `next`, `done` cả 2 việc rồi `next` lần nữa để chứng minh không còn dòng `DEBUG` và không sập."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
