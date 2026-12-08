# Phân tích lỗi: mã giới thiệu bạn bè

## 1. Chạy tay valid_chars("@B") và valid_chars("A@")

Mã hiện tại: `return code[0] in LETTERS + DIGITS or valid_chars(code[1:])`
valid_chars("@B"):

| Lời gọi | Chuỗi | Giá trị trả về                   |
| ------- | ----- | -------------------------------- |
| 1       | "@B"  | False or valid_chars("B") = True |
| 2       | "B"   | True or ... = True (dừng ngay)   |

valid_chars("A@"):

| Lời gọi | Chuỗi | Giá trị trả về                      |
| ------- | ----- | ----------------------------------- |
| 1       | "A@"  | True or ... = True (không gọi tiếp) |

Cả hai đều trả True dù chứa "@".

Hàm hiện tại đang kiểm tra: có ít nhất một ký tự hợp lệ nên khi dùng hoặc nó sẽ đũng ở mọi trường hợp
trong khi đề cần mọi ký tự đều phải hợp lệ

Phần ghép đúng:phải dùng and
ký tự đầu thỏa mãn và phần còn lại cx phải thỏa mãn

## 2. Cơ sở của valid_chars

Trường hợp cơ sở code = "" trả True là đúng chuỗi rỗng không có ký tự nào vi phạm

## 3. Chạy tay count_digit_chars("MOMO100")

| Lời gọi | Chuỗi     | Ký tự đầu | Trả về                     |
| ------- | --------- | --------- | -------------------------- |
| 1       | "MOMO100" | M         | lời gọi 2                  |
| 2-4     | ...       | O, M, O   | không đếm, đi tiếp         |
| 5       | "100"     | 1         | 1 + lời gọi 6              |
| 6       | "00"      | 0         | không đếm (sai), lời gọi 7 |
| 7       | "0"       | 0         | không đếm (sai), lời gọi 8 |
| 8       | ""        | cơ sở     | 0                          |

Sửa: kiểm tra `code[0] in DIGITS` (đủ "0123456789"). Khi đó ra 3.

## 4. Điều kiện độ dài; độ dài biên

Mã hiện tại viết `len(code) > 6`, nên độ dài đúng 6 bị loại.
Đề là "từ 6 đến 10, tính cả hai đầu" nên phải là `6 <= len(code) <= 10`.
Độ dài biên cần thử: 5 (loại), 6 (nhận), 10 (nhận), 11 (loại).

## 5. is_valid_code("") và thứ tự điều kiện

Phép `and` dùng đánh giá ngắn mạch: `len("") > 6` hoặc `6 <= len("")` đã
False nên các điều kiện sau, trong đó có `code[0]`, không được tính. Vì vậy
không có IndexError.

## 6. Bảng thử

| Mã               | Mã hiện tại | Mong đợi | Quy định liên quan      |
| ---------------- | ----------- | -------- | ----------------------- |
| MOMO2024         | hợp lệ      | hợp lệ   | đủ cả 4 quy định        |
| MOMO@24          | hợp lệ      | không    | 3 (có ký tự "@")        |
| MOMO10           | không       | hợp lệ   | 1 (dài 6), 4 (2 chữ số) |
| AB1234           | không       | hợp lệ   | 1 (dài 6)               |
| MOMO100          | không       | hợp lệ   | 4 (đếm sót chữ số 0)    |
| 1MOMO23          | không       | không    | 2 (bắt đầu bằng số)     |
| MOMOVN           | không       | không    | 4 (không có chữ số)     |
| (rỗng)           | không       | không    | 1 (độ dài 0)            |
| ABC12 (5)        | không       | không    | 1 (ngắn hơn 6)          |
| ABCD12 (6)       | không       | hợp lệ   | 1 (biên dưới)           |
| ABCDEFGH12 (10)  | không       | hợp lệ   | 1 (biên trên)           |
| ABCDEFGHI12 (11) | không       | không    | 1 (dài hơn 10)          |
| Mã               | Mã hiện tại | Mong đợi | Quy định liên quan      |
| ---              | ----------- | -------- | ------------------      |
|                  |             |          |                         |
