# BÁO CÁO PHÂN TÍCH LỖI ĐẾM SỐ BƯỚC TRONG HỆ THỐNG BÁO CÁO DOANH THU SHOPEE

> 👤 **Học viên:** Đỗ Hoàng Sơn | **Mã SV:** PTIT-HCM-066
> 🏫 **Môn học:** ptit-it301a-ks25-cautrucdulieu

---

## 📊 Sơ đồ thiết kế hệ thống (Flowchart)

> 💡 *Sơ đồ dưới đây được render tự động trực tiếp trên GitHub bằng Mermaid. Bạn cũng có thể tải file **`bt2.drawio`** trong repository này để mở và chỉnh sửa trực tiếp trên [Draw.io (diagrams.net)](https://app.diagrams.net).* 

```mermaid
graph TD
  Start([Bắt đầu hàm]) --> Init[Khởi tạo biến steps và bộ đếm] 
  Init --> Loop{Duyệt qua từng đơn hàng trong danh sách?}
  Loop -- Còn đơn --> CheckCond[Kiểm tra điều kiện đơn hàng]
  CheckCond --> IncStep[Tăng biến steps và cập nhật kết quả]
  IncStep --> Loop
  Loop -- Hết danh sách --> ReturnStep[Thực hiện dòng return và cộng bước cuối]
  ReturnStep --> End([Kết thúc và trả về kết quả kèm số bước])
```

---

## Nhiệm vụ 1: Phân tích lỗi

Sau khi kiểm tra mã nguồn hiện tại của hàm total_revenue và count_big_orders, tôi nhận thấy các lỗi logic nghiêm trọng trong cách đặt vị trí cộng dồn biến steps và biểu thức tính toán độ phức tạp:

1. Đối với hàm total_revenue: Lệnh steps += 1 đang bị đặt ở ngoài vòng lặp for, khiến cho dù danh sách có 10 hay 1.000 phần tử thì biến steps chỉ được cộng đúng 1 lần duy nhất. Theo quy ước đếm bước (mỗi dòng lệnh thực thi là 1 bước), trong vòng lặp lệnh tổng tiền được cộng dồn n lần, cộng thêm dòng khởi tạo và dòng return, tổng số bước chính xác phải là n + 2.

2. Đối với hàm count_big_orders: Dòng lệnh đếm steps tăng bên trong khối điều kiện if khiến cho số bước hiện tại chỉ tăng lên khi gặp đơn hàng lớn (thỏa mãn điều kiện), dẫn đến trường hợp toàn đơn nhỏ thì số bước không phản ánh đúng số lượng phần tử duyệt qua. Ngoài ra, điều kiện so sánh order['amount'] > threshold đang dùng dấu lớn hơn nghiêm ngặt (>), khiến cho các đơn có giá trị đúng bằng 500.000đ bị bỏ sót không được tính là đơn lớn.

3. Về độ phức tạp Big-O: Các chuỗi định nghĩa trong COMPLEXITY đang giữ nguyên dạng chưa rút gọn O(n + 2) và O(2n + 2). Theo quy tắc rút gọn Big-O, ta loại bỏ các hệ số nhân và hằng số cộng, do đó cả hai hàm đều có độ phức tạp thời gian ở mức O(n). Dù số bước chi tiết khác nhau (n + 2 so với 2n + 2), khi n tiến tới vô cùng thì tốc độ tăng trưởng tuyến tính là như nhau.

- Tổng số bước chuẩn của total_revenue với n đơn là n + 2.
- Đơn hàng đúng 500.000đ phải được tính là đơn lớn (dùng toán tử >= thay vì >).
- Rút gọn Big-O của cả hai hàm thành O(n).

## Nhiệm vụ 2: Sửa lỗi mã nguồn

Đã tiến hành chỉnh sửa trực tiếp tệp bao_cao.py theo đúng yêu cầu: dời lệnh tăng bước vào bên trong vòng lặp của total_revenue, sửa điều kiện so sánh thành >= trong count_big_orders, và cập nhật lại từ điển COMPLEXITY dạng rút gọn.

Kết quả chạy thử trên console hoàn toàn trùng khớp với yêu cầu của đề bài:

| Kịch bản kiểm tra | Kết quả mong đợi | Kết quả thực tế sau khi sửa |
| --- | --- | --- |
| Tổng doanh thu 5 đơn mẫu | (2519000, 7) | (2519000, 7) |
| Đếm đơn từ 500.000đ | (3, 10) | (3, 10) |
| 1.000 đơn nhỏ, tổng doanh thu | 1002 bước | 1002 bước |
| 1.000 đơn nhỏ, đếm đơn lớn | 1002 bước | 1002 bước |
| 1.000 đơn lớn, đếm đơn lớn | 2002 bước | 2002 bước |

---

## 📁 Danh sách tệp tin nộp bài trong Repository
- 📝 `bt2.docx`: Báo cáo tài liệu phân tích nghiệp vụ hoàn chỉnh.
- 🎨 `bt2.drawio`: File thiết kế sơ đồ chuẩn theo quy định đề bài (mở trực tiếp bằng [Draw.io](https://app.diagrams.net) hoặc Lucidchart).
- 💻 `bao_cao.py`: Mã nguồn chương trình.
