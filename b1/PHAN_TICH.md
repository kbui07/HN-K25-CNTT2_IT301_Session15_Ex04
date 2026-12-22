
# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm cũ | Thực ra đếm |
|---|---|---|
| Selection | Sau vòng lặp trong | Số lượt vòng lặp ngoài (4 lượt). |
| Bubble | Bên trong if | Số lần đổi chỗ hai phần tử. |
| Insertion | Bên trong while | Số lần dịch chuyển phần tử sang phải. |

Cả ba bộ đếm đều đặt sai vị trí nên kết quả không phản ánh đúng số phép so sánh.

## 2. Selection trên list đã xếp

Danh sách: `[12, 18, 25, 31, 40]`

Vòng lặp trong vẫn phải chạy để tìm phần tử nhỏ nhất.

- Lượt i = 0: 4 lần so sánh.
- Lượt i = 1: 3 lần so sánh.
- Lượt i = 2: 2 lần so sánh.
- Lượt i = 3: 1 lần so sánh.

Tổng số phép so sánh:

4 + 3 + 2 + 1 = 10.

Mã cũ báo 4 vì bộ đếm đặt ngoài vòng lặp trong. Kết quả đúng là 10.

## 3. Bubble trên list gần xếp xong

Danh sách ban đầu: `[12, 25, 18, 31, 40]`

**Lượt 1:**

| Cặp được so sánh | Kết quả |
|---|---|
| 12 và 25 | Không đổi chỗ |
| 25 và 18 | Đổi chỗ |
| 25 và 31 | Không đổi chỗ |
| 31 và 40 | Không đổi chỗ |

Sau lượt 1: `[12, 18, 25, 31, 40]`

Có 4 phép so sánh và 1 lần đổi chỗ.

**Lượt 2:**

| Cặp được so sánh | Kết quả |
|---|---|
| 12 và 18 | Không đổi chỗ |
| 18 và 25 | Không đổi chỗ |
| 25 và 31 | Không đổi chỗ |

Có 3 phép so sánh và không có lần đổi chỗ nào.

Thuật toán dừng vì cờ `swapped` bằng False.

Tổng số phép so sánh thật: 4 + 3 = 7.

Mã cũ chỉ đếm lần đổi chỗ nên báo 1. Kết quả đúng là 7.

## 4. Insertion trên list gần xếp xong

Danh sách ban đầu: `[12, 25, 18, 31, 40]`

- Lượt i = 1: key = 25. So sánh 12 > 25 sai, vòng dịch dừng. Có 1 phép so sánh.
- Lượt i = 2: key = 18. So sánh 25 > 18 đúng, dịch 25 sang phải. Tiếp tục so sánh 12 > 18 sai nên vòng dịch dừng. Có 2 phép so sánh.
- Lượt i = 3: key = 31. So sánh 25 > 31 sai, vòng dịch dừng. Có 1 phép so sánh.
- Lượt i = 4: key = 40. So sánh 31 > 40 sai, vòng dịch dừng. Có 1 phép so sánh.

Tổng số phép so sánh: 1 + 2 + 1 + 1 = 5.

Lần so sánh làm vòng dịch dừng vẫn phải được đếm vì đó là phép so sánh hai phần tử dữ liệu.

Mã cũ chỉ đếm lần dịch chuyển nên báo 1. Kết quả đúng là 5.

## 5. Vì sao dòng xếp ngược trùng số đúng

Với danh sách xếp ngược:

- Bubble sort: Mỗi phép so sánh đều dẫn đến đổi chỗ hai phần tử.
- Insertion sort: Mỗi phép so sánh đều dẫn đến dịch chuyển phần tử vì phần tử đứng trước luôn lớn hơn key.

Do đó, số lần đổi chỗ hoặc dịch chuyển bằng số phép so sánh.

Hai bộ đếm cũ tình cờ cho kết quả đúng với dữ liệu xếp ngược, nhưng cách đặt bộ đếm vẫn sai.

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion |
|---|---:|---:|---:|
| Đã xếp | 10 | 4 | 4 |
| Gần xếp xong | 10 | 7 | 5 |
| Xáo trộn | 10 | 9 | 8 |
| Xếp ngược | 10 | 10 | 10 |

**Lựa chọn thuật toán:**

- Đã xếp: Bubble hoặc Insertion đều phù hợp.
- Gần xếp xong: Insertion phù hợp nhất.
- Xáo trộn: Insertion có số phép so sánh ít nhất.
- Xếp ngược: Cả ba có cùng số phép so sánh. Có thể chọn Selection vì số lần đổi chỗ tối đa chỉ là n - 1.

Kết luận: Insertion sort phù hợp với dữ liệu đã gần xếp xong hoặc ít phần tử sai vị trí. Selection sort có số phép so sánh ổn định, không phụ thuộc thứ tự ban đầu.

## 7. Đếm thêm j >= 0

Nếu muốn đếm cả điều kiện `j >= 0`, cần tăng bộ đếm mỗi lần kiểm tra điều kiện này.

Với Insertion sort, số đếm sẽ bằng số phép so sánh dữ liệu cộng với số lần kiểm tra điều kiện biên thất bại.

Ví dụ với 100 phần tử:

- List đã xếp: 99 phép so sánh dữ liệu, không có lần kiểm tra biên thất bại. Tổng là 99.
- List xếp ngược: 4950 phép so sánh dữ liệu và 99 lần kiểm tra biên thất bại. Tổng là 5049.

Kết luận về độ phức tạp không thay đổi:

- Dữ liệu đã xếp: O(n), n tăng gấp đôi thì số đếm xấp xỉ gấp 2.
- Dữ liệu xếp ngược: O(n²), n tăng gấp đôi thì số đếm xấp xỉ gấp 4.

## 8. Bộ dữ liệu thử

| Dữ liệu | Selection | Bubble | Insertion |
|---|---:|---:|---:|
| List rỗng `[]` | 0 | 0 | 0 |
| Một phần tử `[7]` | 0 | 0 | 0 |
| 100 phần tử đã xếp `list(range(100))` | 4950 | 99 | 99 |
| 100 phần tử xếp ngược `list(range(100, 0, -1))` | 4950 | 4950 | 4950 |

Các bộ dữ liệu trên giúp kiểm tra trường hợp không có phần tử, một phần tử, dữ liệu đã xếp và dữ liệu xếp ngược.

Sau khi sửa, cả ba thuật toán phải sắp xếp tăng dần chính xác và trả về đúng số phép so sánh theo đặc tả.
