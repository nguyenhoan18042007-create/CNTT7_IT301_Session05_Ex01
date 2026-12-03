# Phân tích lỗi: bảng giá cước theo km

## 1. last() với bảng 4 mức

Bảng có 4 mức nên chỉ số hợp lệ là 0, 1, 2, 3. Mã cũ gọi
`get(size()) = get(4)`, vượt phạm vi. Cần gọi `get(size() - 1) = get(3)`,
trả về 8000. Bảng rỗng không có mức cuối; sau khi sửa, `last()` gọi
`get(-1)` và báo đúng lỗi của ADT.

## 2. Điều kiện trong _check; vì sao lỗi là list index out of range

Điều kiện cũ `i < 0 or i > size()` chỉ chặn chỉ số lớn hơn n,
bỏ lọt i = n. Điều kiện đúng là `i < 0 or i >= size()`.

| Chỉ số | Đặc tả với bảng 4 mức | _check của mã hiện tại |
|---|---|---|
| -1 | Báo IndexError("Chỉ số ngoài phạm vi bảng giá") | Chặn đúng |
| 3 | Hợp lệ, trả về 8000 khi get | Cho qua đúng |
| 4 | Báo IndexError("Chỉ số ngoài phạm vi bảng giá") | Cho qua sai |

Do 4 lọt qua `_check`, `get(4)` truy cập trực tiếp `self._data[4]`.
Chính list phát sinh `IndexError("list index out of range")`, không phải
thông báo lỗi mà FareTable quy định. Với `set(4, value)`, mã cũ dùng
insert nên còn có thể chèn vào cuối thay vì báo lỗi.

## 3. _data và size() sau set(1, 11000)

Nếu bỏ qua lỗi last để chạy tiếp, trạng thái cũ sau thao tác là:

```text
Trước: [12000, 10000, 9000, 8000]         size = 4
Sau:   [12000, 11000, 10000, 9000, 8000]  size = 5
```

`insert(1, 11000)` chèn thêm một mức, dịch 3 tham chiếu của các giá
10000, 9000, 8000 sang phải. Số mức tăng và các km sau bị đổi giá.
Chi phí dịch là n - i, trường hợp xấu nhất O(n).

Cần gán `self._data[i] = value` để thay giá tại chỗ:

```text
[12000, 11000, 9000, 8000], size = 4
```

## 4. Big-O sau khi sửa

| Thao tác | Big-O | Giải thích |
|---|---|---|
| get | O(1) | Kiểm tra biên rồi đọc một vị trí list |
| set | O(1) | Kiểm tra biên rồi thay một giá, không dịch phần tử |
| size | O(1) | len(list) đọc độ dài được lưu sẵn |
| last | O(1) | size và get đều O(1) |

Các thao tác trên dùng O(1) bộ nhớ phụ. Khởi tạo từ n giá dùng O(n)
thời gian và O(n) bộ nhớ cho bản sao list.

## 5. Vì sao không đọc thẳng _data

Client cần gọi `table.last()`, không dùng `table._data[-1]`.
Truy cập trực tiếp phụ thuộc cách lưu trữ nội bộ và bỏ qua kiểm tra,
thông báo lỗi của ADT. Nếu đổi cấu trúc lưu trữ, các client đó sẽ phải
sửa theo. Giữ truy cập qua get, set, size, last giúp bảo toàn hợp đồng
của FareTable.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| FareTable([15000]); last(); size() | 15000; 1 | Đạt |
| Bảng 4 mức; get(4) và set(4, 1000) | Cả hai báo IndexError với đúng thông báo; bảng không đổi | Đạt |
| Bảng 4 mức; get(-1) và set(-1, 1000) | Cả hai báo IndexError với đúng thông báo; bảng không đổi | Đạt |
| Bảng 4 mức; set(3, 8500); last(); size() | [12000, 10000, 9000, 8500]; 8500; 4 | Đạt |
| FareTable([]); last(), get(0), set(0, 1000) | Đều báo IndexError với đúng thông báo; size vẫn 0 | Đạt |

Bộ test gốc được giữ nguyên. Chạy `python -m pytest -q`: 4 test đạt.
Chạy `python bang_gia.py` cho đúng toàn bộ 5 dòng kết quả của đề.

