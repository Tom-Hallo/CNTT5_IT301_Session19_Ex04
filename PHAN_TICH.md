# Phân tích lỗi: cước giao theo khối lượng

## 1. Bảng tra chín kiện

`LIMITS = [500, 1000, 2000, 5000]`, `FEES = [22000, 27000, 33000, 45000, 60000]`:

| Khối lượng (g) | bisect_right | bisect_left | Cước mã hiện tại | Cước đúng |
|---:|---:|---:|---|---|
| 350 | 0 | 0 | `22000` | `22000` |
| 500 | 1 | 0 | `27000` | `22000` |
| 501 | 1 | 1 | `27000` | `27000` |
| 1000 | 2 | 1 | `33000` | `27000` |
| 2000 | 3 | 2 | `45000` | `33000` |
| 5000 | 4 | 3 | `60000` | `45000` |
| 7200 | 4 | 4 | `60000` | `60000` |
| 0 | 0 | 0 | `22000` | `Khối lượng không hợp lệ: 0` |
| -50 | 0 | 0 | `22000` | `Khối lượng không hợp lệ: -50` |

## 2. Vì sao kiện 500 g lên mức trên

Theo định nghĩa, `bisect_right(LIMITS, 500)` trả về vị trí chèn **sau** các phần tử bằng `500` trong `LIMITS`. Vì `LIMITS[0] == 500`, vị trí chèn sau nó là chỉ số `1`, dẫn tới lấy `FEES[1] = 27000` thay vì `FEES[0] = 22000`.

## 3. Vì sao kiểm thử trước không lộ lỗi

`bisect_left` và `bisect_right` chỉ trả về kết quả khác nhau khi giá trị cần tìm **có mặt đúng bằng phần tử trong `LIMITS`**. Khi khối lượng là giá trị "lẻ" không trùng ngưỡng (`350`, `501`, `7200`), hai hàm trả cùng một chỉ số (`0`, `1`, `4`), nên đợt kiểm thử trước không thử giá trị đúng ngưỡng đã không phát hiện lỗi.

## 4. Chọn bisect_left hay bisect_right

- Bài xếp loại điểm dùng `bisect_right` vì quy tắc là **"từ ngưỡng trở lên"** (đạt đúng ngưỡng thuộc mức cao hơn).
- Ở đây dùng quy tắc **"đến ngưỡng" (gồm cả ngưỡng)** — giá trị bằng ngưỡng thuộc mức thấp hơn (`<=`), nên phải chọn **`bisect_left`** (chèn trước các phần tử bằng `weight`).

## 5. Chặn khối lượng không dương

- Thiếu câu lệnh kiểm tra đầu hàm:
  ```python
  if weight <= 0:
      return f"Khối lượng không hợp lệ: {weight}"
  ```
- Đặt **ở đầu hàm**, ngay trước lệnh tra bảng `FEES[bisect_left(LIMITS, weight)]`, vì nếu tra bảng trước thì `bisect_left(LIMITS, 0)` hoặc `bisect_left(LIMITS, -50)` đều trả chỉ số `0` và tính nhầm thành `22000`.

## 6. Nếu đổi quy tắc

Nếu đổi thành **"từ 500 g trở lên tính 27.000 đồng"** (giá trị bằng ngưỡng thuộc mức cao hơn), hàm phù hợp là **`bisect_right`**. Khi đó kiện `500 g` có chỉ số `1`, được tính **`27000` đồng**.

## 7. Độ phức tạp

- Theo `k` mức cước (`k - 1` ngưỡng): `shipping_fee` dùng tìm kiếm nhị phân (`bisect_left`) nên có độ phức tạp thời gian $O(\log k)$, bộ nhớ phụ $O(1)$.
- Chuỗi `if ... elif` gồm `k` nhánh trong trường hợp xấu nhất duyệt tuần tự tốn $O(k)$. Với `k` lớn, `bisect` nhanh hơn và bảng cước dễ cấu hình qua dữ liệu `LIMITS`, `FEES` mà không phải sửa code nhánh.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `-50` | `Khối lượng không hợp lệ: -50` | `Khối lượng không hợp lệ: -50` |
| `0` | `Khối lượng không hợp lệ: 0` | `Khối lượng không hợp lệ: 0` |
| `1` | `22000` | `22000` |
| `500` / `501` | `22000` / `27000` | `22000` / `27000` |
| `1000` / `1001` | `27000` / `33000` | `27000` / `33000` |
| `2000` / `2001` | `33000` / `45000` | `33000` / `45000` |
| `5000` / `5001` | `45000` / `60000` | `45000` / `60000` |
