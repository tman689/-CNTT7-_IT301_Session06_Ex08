# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch
Với list `["A", "B", "C", "D", "E", "F"]` (`n = 6`, chỉ số hợp lệ `0..5`):

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
| :--- | :--- | :---: | :---: |
| `pop(0)` | Xóa `"A"` (chỉ số 0); dồn trái 5 phần tử: `B, C, D, E, F` | `5` | `6` |
| `pop(5)` | Xóa `"F"` (chỉ số 5, cuối list); không có phần tử nào phía sau để dồn | `0` | `1` |
| `insert(0, x)` | Chèn `x` vào đầu (chỉ số 0); dịch phải toàn bộ 6 phần tử: `A, B, C, D, E, F` | `6` | `5` |
| `insert(6, x)` | Chèn `x` vào cuối (chỉ số 6); không có phần tử nào phía sau chỉ số 6 để dịch | `0` | `-1` |

- **So với công thức trong mã hiện tại:**
  - Với `pop(i)`: mã hiện tại trả về `n - i` (bị lệch `+1`), trong khi số tham chiếu phải dịch đúng là `n - i - 1` (với `0 <= i < n`).
  - Với `insert(i, x)`: mã hiện tại trả về `n - i - 1` (bị lệch `-1`), trong khi sau khi kẹp `i` vào `[0, n]`, số tham chiếu phải dịch đúng là `n - i`.

## 2. `pop(-1)`
- Mã hiện tại kiểm tra `-n <= i < n` (`-6 <= -1 < 6` đúng), nhưng không quy đổi chỉ số âm về chỉ số dương trước khi tính mà áp thẳng `n - i`: `6 - (-1) = 7` (vô lý vì list chỉ có 6 phần tử).
- Chỉ số `-1` trên list độ dài `n = 6` phải được đổi thành `i + n = -1 + 6 = 5` (chỉ số của phần tử cuối `"F"`). Khi đó `n - idx - 1 = 6 - 5 - 1 = 0`.

## 3. `insert(99, x)`
- Mã hiện tại chỉ kẹp nhánh trên `if i > n: i = n` (nên `99` thành `6`), rồi tính sai theo công thức `n - i - 1`: `6 - 6 - 1 = -1` (số tham chiếu dịch không thể là số âm).
- Nếu kẹp đúng `i` vào đoạn `[0, n]` trước (với `i < 0` thì `i = 0`, với `i > n` thì `i = n`; nên `99` được kẹp thành `6`) rồi áp công thức đúng `n - i`: `6 - 6 = 0`.

## 4. `queue_cost`: vì sao gấp đôi; công thức đóng
- **Vì sao gấp đôi:** Mã hiện tại tính `k * shift_cost("pop", n, 0)` — tức giả định lần `pop(0)` nào cũng diễn ra trên hàng dài đủ `n` người (`n - 1` lần dịch mỗi lần). Thực tế, sau mỗi lần lấy người ở đầu hàng (`t = 0, 1, ..., m - 1` với `m = min(n, k)`), hàng ngắn đi `t` người nên lần thứ `t` chỉ dịch `n - t - 1` tham chiếu (giảm dần về `0`). Lấy giá trị trung bình khoảng `(n - 1) / 2` thay vì `n - 1` khiến ước lượng của mã hiện tại lớn gần gấp đôi kết quả thực tế.
- **Công thức đóng khi `k = n`:**
  $$\sum_{t=0}^{n-1} (n - t - 1) = (n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2}$$

## 5. Hàng 200.000 người: `pop(0)` và đảo một lần rồi `pop()`
Với `n = 200.000`:
- **Phục vụ bằng `pop(0)` liên tiếp (`n` lần):** Tổng số tham chiếu phải dịch là:
  $$\frac{200\,000 \times 199\,999}{2} = 19\,999\,900\,000$$
  Độ phức tạp thời gian: **$O(n^2)$**.
- **Đảo hàng một lần rồi phục vụ bằng `pop()`:** Đảo danh sách `n` phần tử tốn khoảng `n` bước dịch/hoán đổi ($O(n)$), và mỗi lần `pop()` ở cuối danh sách tốn $O(1)$ dịch tham chiếu (`0` lần dịch trên mỗi `pop()`), nên tổng chi phí chỉ là **$O(n)$** (nhanh và ít tốn kém hơn rất nhiều so với $O(n^2)$ khi `n = 200.000`).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| :--- | :--- | :--- |
| List rỗng (`n = 0`): `shift_cost("pop", 0, 0)` | Báo `ValueError("chỉ số không hợp lệ")` | Đạt |
| Chỉ số `-n`: `shift_cost("pop", 6, -6)` | Trả về `5` (vì `-6 + 6 = 0`, xóa phần tử đầu dồn 5 phần tử sau) | Đạt |
| `insert` với chỉ số rất âm: `shift_cost("insert", 6, -99)` | Trả về `6` (kẹp `-99` về `0`, dịch toàn bộ 6 phần tử sang phải) | Đạt |
| `k` lớn hơn `n`: `queue_cost(5, 9)` | Trả về `10` (`4 + 3 + 2 + 1 + 0`, chỉ phục vụ tối đa `5` người) | Đạt |