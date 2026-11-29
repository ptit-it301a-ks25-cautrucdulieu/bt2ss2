# Bài Tập 2 - Session 2: Lỗi đếm số bước trong báo cáo doanh thu Shopee

- **Học viên**: Đỗ Hoàng Sơn
- **Mã sinh viên**: PTIT-HCM-066
- **Lớp**: [IT301A-KS25] Cấu trúc dữ liệu & giải thuật
- **Repository**: [bt2ss2](https://github.com/ptit-it301a-ks25-cautrucdulieu/bt2ss2)

---

## 1. Bối cảnh & Đề bài

![Lỗi đếm số bước trong báo cáo doanh thu Shopee](minh_hoa.png)

Hệ thống chạy hai báo cáo cho gian hàng Shopee:
1. `total_revenue(orders)`: Tính tổng doanh thu và đếm số bước thực thi ($f(n) = n + 2$).
2. `count_big_orders(orders, threshold)`: Đếm số đơn có giá trị từ `threshold` trở lên và đếm số bước thực thi ($f(n, k) = n + k + 2$).

---

## 2. Kết quả kiểm tra (Unit Test)

Chạy kiểm tra tự động với tệp `kiem_tra.py`:
```bash
python3 kiem_tra.py
```

Kết quả:
```text
ĐẠT      | tổng doanh thu và số bước
ĐẠT      | số bước của total_revenue bằng n + 2
ĐẠT      | đếm đơn từ ngưỡng trở lên
ĐẠT      | số bước của count_big_orders khi ít và nhiều đơn lớn
ĐẠT      | Big-O đã rút gọn
Kết quả: 5/5 mục đạt
```

---

## 3. Cấu trúc thư mục bài làm
- `bao_cao.py`: Mã nguồn hoàn chỉnh đã sửa các lỗi đếm bước, sửa điều kiện `>= threshold` và rút gọn Big-O.
- `kiem_tra.py`: Kịch bản kiểm tra tự động 5 tiêu chí của bài.
- `PHAN_TICH.md`: Tài liệu phân tích chi tiết quy tắc đếm bước, công thức toán học và đánh giá độ phức tạp thuật toán.
- `bt2.docx`: Báo cáo chi tiết định dạng Word (.docx) nộp bài.
- `minh_hoa.png`: Sơ đồ hình ảnh minh họa bài toán.
