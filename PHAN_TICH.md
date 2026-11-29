# Phân tích lỗi: đếm số bước trong báo cáo doanh thu

- **Sinh viên thực hiện**: Đỗ Hoàng Sơn
- **Mã sinh viên**: PTIT-HCM-066
- **Môn học**: [IT301A-KS25] Cấu trúc dữ liệu & giải thuật
- **Bài tập**: Bài 2 - Lỗi đếm số bước trong báo cáo doanh thu Shopee (Session 02)

---

## 1. Các dòng lệnh của total_revenue và số lần chạy

| Dòng lệnh | Số lần chạy với n đơn |
|---|---|
| `total = 0` (Khởi tạo biến tổng) | 1 lần |
| `total += order["amount"]` (Cộng dồn tiền đơn hàng) | $n$ lần |
| `return total, steps` (Trả về kết quả) | 1 lần |

- **Tổng số bước**: $f(n) = n + 2$.
- **Dòng mà biến steps hiện đang đếm**: Trong mã cũ, dòng `steps += 1` chỉ nằm ở phía sau vòng lặp (ngay trước câu lệnh return), nên `steps` luôn bằng 1 với mọi giá trị $n$, hoàn toàn không đếm các bước trong thân vòng lặp và bước khởi tạo.

---

## 2. Vị trí đúng của steps += 1

1. Khởi tạo `steps = 1` ở đầu hàm để tính cho dòng lệnh `total = 0`.
2. Đặt `steps += 1` bên trong thân vòng lặp `for order in orders:`, ngay sau dòng `total += order["amount"]` để tính cho mỗi lần cộng dồn doanh thu.
3. Đặt `steps += 1` ngay trước dòng `return total, steps` để tính cho thao tác trả về kết quả.

---

## 3. Số bước của count_big_orders: f(n, k) =

Gọi $n$ là tổng số đơn hàng trong danh sách, và $k$ là số đơn lớn có giá trị $\ge threshold$ ($0 \le k \le n$).
- Dòng khởi tạo `count = 0`: 1 bước.
- Vòng lặp duyệt $n$ đơn:
  - Dòng kiểm tra điều kiện `if order["amount"] >= threshold:` thực thi ở mọi lượt lặp: $n$ bước.
  - Dòng tăng biến đếm `count += 1`: chỉ thực thi khi điều kiện đúng: $k$ bước.
- Dòng lệnh `return count, steps`: 1 bước.
- **Công thức tổng số bước**:
  $$f(n, k) = 1 + n + k + 1 = n + k + 2$$

---

## 4. Số bước nhỏ nhất và lớn nhất với 1.000 đơn

| Trường hợp | Khi nào | Số bước |
|---|---|---|
| **Nhỏ nhất (Best Case)** | Không có đơn hàng nào đạt ngưỡng ($k = 0$, toàn bộ đơn nhỏ) | $f(1000, 0) = 1000 + 0 + 2 = 1.002$ bước |
| **Lớn nhất (Worst Case)** | Toàn bộ 1.000 đơn đều đạt ngưỡng ($k = 1000$) | $f(1000, 1000) = 1000 + 1000 + 2 = 2.002$ bước |

---

## 5. Dòng điều kiện sai

- **Dòng điều kiện ban đầu**: `if order["amount"] > threshold:`
- **Nguyên nhân sai**: Yêu cầu nghiệp vụ nêu rõ tính các đơn có giá trị **từ 500.000đ trở lên** (tức là $\ge 500.000đ$). Việc sử dụng dấu so sánh lớn hơn nghiêm ngặt `>` đã bỏ qua các đơn có giá trị đúng bằng 500.000đ (`DH2003`), làm người bán chuẩn bị thiếu thùng đóng gói chống sốc.
- **Sửa lại thành**: `if order["amount"] >= threshold:`

---

## 6. Rút gọn Big-O

- Hàm `total_revenue`: Số bước là $f(n) = n + 2$. Bỏ hằng số tự do 2, ta có độ phức tạp thời gian là $O(n)$.
- Hàm `count_big_orders`: Trong trường hợp xấu nhất ($k = n$), số bước là $f(n) = 2n + 2$. Bỏ hằng số tự do 2 và bỏ hệ số nhân 2, ta có độ phức tạp thời gian là $O(n)$.
- **Từ điển `COMPLEXITY` chuẩn**:
  ```python
  COMPLEXITY = {
      "total_revenue": "O(n)",
      "count_big_orders": "O(n)",
  }
  ```

---

## 7. Số bước khi tăng từ 1.000 lên 10.000 đơn

- Do cả hai thuật toán đều có độ phức tạp thời gian tuyến tính $O(n)$, khi quy mô dữ liệu $n$ tăng gấp 10 lần (từ 1.000 lên 10.000 đơn), số bước thực hiện cũng tăng tỷ lệ thuận xấp xỉ 10 lần (từ khoảng 1.002 - 2.002 bước lên khoảng 10.002 - 20.002 bước).
