# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Với 4 đơn, `len(orders) - 1 = 3`, nên điều kiện `i < 3` chỉ cho `i` nhận các giá trị `0`, `1`, `2`. Đơn ở vị trí `3` (mã `DH1004`, đơn cuối danh sách) không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---:|---:|---|---|
| 1 | 0 | 1 | DH0901 - Đã giao | Không khớp mã cần tìm, `i` tăng lên 1 |
| 2 | 1 | 1 | DH0902 - Đã hủy | Gặp `continue`, bỏ qua `i += 1` |
| 3 trở đi | 1 | 1 | DH0902 - Đã hủy | Lặp lại mãi ở đơn này |

Vì sao vòng lặp không dừng:

Từ lượt 2 trở đi, `i` không còn thay đổi mà luôn bằng 1. Điều kiện `i < len(orders) - 1` tương đương `1 < 2` luôn đúng, nên vòng lặp không bao giờ dừng. `checked` trong mã cũ cũng không tăng vì lệnh `continue` chạy trước `checked += 1`.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng `continue` trong nhánh kiểm tra đơn đã hủy làm chương trình chuyển ngay sang lượt lặp tiếp theo, bỏ qua lệnh `i += 1`.

Có thể viết lại thân vòng lặp để mọi lượt đều tăng `i` như sau:

```python
checked += 1
if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
    return i, checked
i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

Theo quy ước, mỗi đơn được đọc đều phải tính là 1, kể cả đơn đã hủy. Trong mã hiện tại, đơn đã hủy không được cộng vào `checked`, vì `continue` được thực hiện trước lệnh `checked += 1`.

## 5. Tra mã DH0902 phải trả về gì

Tra `DH0902` phải trả về `(None, 3)`. Đơn `DH0902` ở vị trí 1 có trạng thái `Đã hủy`, nên được coi như không có và không được trả về vị trí 1. Hàm vẫn phải xét đủ 3 đơn, tính cả đơn đã hủy.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

- Tốt nhất: 1 đơn, khi mã cần tìm nằm ở đơn đầu tiên và đơn đó không bị hủy.
- Xấu nhất: n đơn, khi mã cần tìm ở đơn cuối cùng hoặc không tồn tại trong danh sách. Khi đó phải xét hết danh sách n đơn.

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `[{'code': 'DH1002', 'status': 'Đã giao'}, {'code': 'DH1003', 'status': 'Đang giao'}]`, tìm `DH1002` | `(0, 1)` | `(0, 1)` |
| Mã không có | `[{'code': 'DH1001', 'status': 'Đang giao'}, {'code': 'DH1002', 'status': 'Đã giao'}]`, tìm `DH9999` | `(None, 2)` | `(None, 2)` |
| Danh sách rỗng | `[]`, tìm `DH1001` | `(None, 0)` | `(None, 0)` |
