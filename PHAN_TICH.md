# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
- Biến `i` chạy các giá trị **0, 1, 2** (do `i < len(orders) - 1` tức `i < 3`).
- Đơn không bao giờ được xét: phần tử cuối `orders[3]` (`{"code": "DH1004", "status": "Đang giao"}`).

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | `orders[0]` (`DH0901`, `Đã giao`) | Không khớp, tăng `i` lên `1` |
| 2 | 1 | 1 | `orders[1]` (`DH0902`, `Đã hủy`) | Gặp `continue` trước `i += 1`, `i` giữ `1` |
| 3 | 1 | 1 | `orders[1]` (`DH0902`, `Đã hủy`) | Tiếp tục gặp `continue`, `i = 1`, `checked = 1` |

Vì sao vòng lặp không dừng: Từ lượt 2, `i` luôn giữ giá trị `1`. Nhánh `if` gặp đơn `"Đã hủy"` gọi `continue` bỏ qua `i += 1`, khiến điều kiện `1 < 2` luôn đúng mãi.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
- Dòng lệnh bỏ qua `i += 1`: **`continue`** bên trong `if orders[i]["status"] == "Đã hủy":`.
- Thân vòng lặp sửa lại:

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không
**Không** (trong mã cũ), vì lệnh `checked += 1` nằm sau `continue`.

## 5. Tra mã DH0902 phải trả về gì
Trả về **`(None, 3)`**. Không trả về vị trí `1` vì theo quy tắc nghiệp vụ, đơn `"Đã hủy"` coi như không có.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
- **Tốt nhất:** **`1`** (khớp ngay đơn đầu `i = 0` không bị hủy).
- **Xấu nhất:** **`n`** (mã không tồn tại, mã nằm ở đơn `"Đã hủy"`, hoặc khớp ở đơn cuối `i = n - 1`).

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `[{"code": "DH101", "status": "Đang giao"}, {"code": "DH102", "status": "Đã giao"}]`, `"DH102"` | `(1, 2)` | `(1, 2)` |
| Mã không có | `[{"code": "DH101", "status": "Đã hủy"}, {"code": "DH102", "status": "Đã giao"}]`, `"DH999"` | `(None, 2)` | `(None, 2)` |
| Danh sách rỗng | `[]`, `"DH101"` | `(None, 0)` | `(None, 0)` |