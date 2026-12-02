# Phân tích và thiết kế: bảng xếp hạng Liên Quân

## 1. Input / Output

| Chức năng | Input | Output / Bẫy |
|---|---|---|
| Top k | k nguyên dương | Hạng, tên, điểm; k > n lấy hết; rỗng trả []; k sai báo lỗi |
| Cập nhật | Tên, điểm trận | Điểm và hạng mới; điểm trận nguyên từ -100 đến 100, điểm mới ≥ 0 |
| Tra hạng | Tên | Hạng hoặc thông báo không có người chơi |
| Đo | 500, 1000, 2000 người | Thời gian hai bản và tỉ lệ tăng |
| Thoát | 5 | `Đã khóa bảng xếp hạng. GG!` |

Tên không phân biệt hoa thường, bỏ khoảng trắng hai đầu. Nhập sai báo đúng thông báo đề, không đổi dữ liệu.

Luồng: tạo dữ liệu → hiện menu → nhập → xử lý hoặc báo lỗi → lặp; chọn 5 thì thoát.

## 2. Phân tích bản cũ

| Hàm | Cách làm | Số bước / Big-O |
|---|---|---|
| top_slow | Lặp tìm người cao điểm nhất | Lấy hết: n(n−1)/2 so sánh, O(n²) |
| rank_slow | Dựng cả bảng rồi tìm tên | O(n²) + O(n) = O(n²) |

Tra một người vẫn phải dựng toàn bộ bảng nên chậm.

## 3. Thiết kế bản mới; bằng điểm

- `top_fast`: sắp xếp điểm giảm dần, lấy k người. Sắp xếp ổn định giữ thứ tự đăng ký khi bằng điểm.
- `rank_fast`: hạng = 1 + số người điểm cao hơn + số người bằng điểm đăng ký trước.
- Không đổi danh sách gốc, không gọi bản cũ; `rank_fast` không sắp xếp.
- Rỗng: top trả []; không thấy tên: hạng trả None.

## 4. Big-O và số đo

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| top_slow, lấy hết / rank_slow | O(n²) | O(n) |
| top_fast | O(n log n) | O(n) |
| rank_fast | O(n) | O(1) |

Máy đo: Python 3.12.16, Linux x86_64; timeit, một lần tra.

| n | Bản cũ (ms) | Bản mới (ms) |
|---|---|---|
| 500 | 4,306 | 0,063 |
| 1.000 | 20,531 (x4,77) | 0,121 (x1,92) |
| 2.000 | 71,521 (x3,48) | 0,253 (x2,09) |

Chọn bản mới vì tra hạng O(n), phù hợp dữ liệu lớn.

## Nghiên cứu mở rộng

`sorted` trên 200.000 số, trung bình 5 lần:

| Dữ liệu | Thời gian (ms) |
|---|---|
| Ngẫu nhiên | 60,759 |
| Đã xếp | 1,373 |
| Xếp ngược | 1,571 |
| Đã xếp, đổi chỗ 1% vị trí | 3,497 |

Ổn định: bằng điểm giữ thứ tự cũ. Ví dụ A:100 đăng ký trước B:100 thì A vẫn trước B.

Timsort tận dụng các đoạn đã có thứ tự nên nhanh trên dữ liệu gần xếp; tốt nhất O(n), xấu nhất O(n log n).

Nguồn: https://docs.python.org/3/howto/sorting.html