# Phân tích lỗi: lịch trực tài xế

## 1. Sơ đồ tham chiếu của make_board(3) (mã hiện tại)

Mã cũ dùng `[[]] * 3` tạo ra một list ngoài gồm **3 ô tham chiếu** (`board[0]`, `board[1]`, `board[2]`), nhưng cả 3 ô này đều trỏ về **duy nhất 1 list con chung** trong bộ nhớ:

```text
board (list ngoài gồm 3 ô):
  [0] ──┐
  [1] ──┼──> [ ]   (cùng một đối tượng list con duy nhất)
  [2] ──┘
```

- **Kiểm chứng bằng toán tử `is`:**
  - `board = [[]] * 3`
  - `board[0] is board[1]` trả về **`True`** (và `board[1] is board[2]` cũng là `True`).
  - Do cùng trỏ về một list con nên khi gọi `assign(board, 0, "An")`, cả 3 ngày đều hiện `"An"`, và `count_shifts(board, "An")` đếm thành `3` ca thay vì `1`.

## 2. make_board sau khi sửa; kiểm chứng bằng is

```python
def make_board(days):
    # Mỗi vòng lặp tạo một đối tượng list con độc lập mới.
    return [[] for _ in range(days)]
```

- **Kiểm chứng lại bằng toán tử `is`:**
  - `board = make_board(3)` $\rightarrow$ `[[], [], []]`
  - `board[0] is board[1]` trả về **`False`** (`board[0] is board[2]` và `board[1] is board[2]` đều là **`False`**).
  - Sau khi `assign(board, 0, "An")` và `assign(board, 1, "Bình")`, lịch trực là `[['An'], ['Bình'], []]` và `count_shifts(board, "An")` trả về **`1`**.

## 3. Chạy tay remove_absent

Đầu vào: `drivers = ["An", "Bình", "Chi", "Dũng", "Em"]`, `absent = ["Bình", "Chi"]` (với mã cũ `for name in drivers: if name in absent: drivers.remove(name)`):

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt |
|---|---|---|---|
| 1 | 0 | An | `["An", "Bình", "Chi", "Dũng", "Em"]` |
| 2 | 1 | Bình | `["An", "Chi", "Dũng", "Em"]` |
| 3 | 2 | Dũng | `["An", "Chi", "Dũng", "Em"]` |
| 4 | 3 | Em | `["An", "Chi", "Dũng", "Em"]` |

**Vì sao Chi bị bỏ qua:**
- Ở lượt 2 (chỉ số `1`), `"Bình"` bị xóa ngay trên chính list đang duyệt (`drivers.remove("Bình")`).
- Khi `"Bình"` bị gỡ bỏ, tất cả các phần tử đứng sau đều **dồn sang trái 1 ô**, khiến `"Chi"` từ chỉ số `2` tụt về chỉ số `1` (chiếm chỗ của `"Bình"` vừa xóa), `"Dũng"` tụt về chỉ số `2`, `"Em"` tụt về chỉ số `3`.
- Sang lượt 3, bộ lặp tuần tự của `for` vẫn **tăng bộ đếm nội bộ lên chỉ số `2`**, nên nó đọc ngay phần tử `"Dũng"` ở chỉ số `2` và **nhảy cóc hoàn toàn qua `"Chi"`** đang nằm ở chỉ số `1`.

## 4. Danh sách có tên trùng

Với `drivers = ["An", "An", "Bình", "An"]` và `absent = ["An"]`, chạy tay mã hiện tại:
1. Lượt 1 (chỉ số `0`, `"An"`): gọi `drivers.remove("An")` xóa `"An"` ở chỉ số 0 $\rightarrow$ `["An", "Bình", "An"]` (`"An"` thứ hai dồn về chỉ số 0 và bị bỏ qua).
2. Lượt 2 (chỉ số `1`, `"Bình"`): giữ nguyên $\rightarrow$ `["An", "Bình", "An"]`.
3. Lượt 3 (chỉ số `2`, `"An"`): gọi `drivers.remove("An")` — vì `list.remove` xóa lần xuất hiện **đầu tiên** từ trái sang nên xóa `"An"` ở chỉ số 0 $\rightarrow$ `["Bình", "An"]`.
4. Lượt 4 (chỉ số `3 >= len(drivers) = 2`): vòng lặp kết thúc.

- **Kết quả của mã hiện tại:** **`["Bình", "An"]`** (vẫn còn sót một phần tử `"An"` ở cuối danh sách!).

## 5. remove_absent sau khi sửa; kiểm chứng sửa tại chỗ; Big-O

```python
def remove_absent(drivers, absent):
    # Xóa tại chỗ khỏi drivers mọi tài xế có tên trong absent, giữ thứ tự những người còn lại.
    absent_set = set(absent)
    drivers[:] = [name for name in drivers if name not in absent_set]
```

- **Kiểm chứng sửa tại chỗ bằng `is` trước và sau khi gọi:**
  - `drivers = ["An", "An", "Bình", "An"]`
  - `same = drivers`
  - `remove_absent(drivers, ["An"])`
  - Kiểm tra `same is drivers` $\rightarrow$ **`True`** và `same == ["Bình"]` (`drivers == ["Bình"]`). Nhờ phép gán lát cắt `drivers[:] = ...`, đối tượng list gốc trong bộ nhớ được cập nhật trực tiếp nội dung mà không thay đổi tham chiếu.
- **Độ phức tạp Big-O của bản sửa:**
  - Gọi $n = \text{len}(\text{drivers})$ và $m = \text{len}(\text{absent})$.
  - Tạo `absent_set = set(absent)` tốn thời gian **$O(m)$** (và không gian phụ $O(m)$).
  - Duyệt qua $n$ phần tử của `drivers`, mỗi lần kiểm tra `name not in absent_set` tốn $O(1)$ trung bình, rồi chép các phần tử giữ lại về `drivers[:]` tốn **$O(n)$**.
  - **Tổng thời gian:** **$O(n + m)$** (tuyến tính), **bộ nhớ phụ:** **$O(n + m)$**. (Khắc phục hoàn toàn nguy cơ $O(n^2)$ khi gọi `remove` lặp lại trong vòng lặp).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Vắng hai người liền nhau: `drivers = ["An", "Bình", "Chi", "Dũng", "Em"]`, `absent = ["Bình", "Chi"]` | `["An", "Dũng", "Em"]` | `["An", "Dũng", "Em"]` |
| Tên trùng nhiều lần: `drivers = ["An", "An", "Bình", "An"]`, `absent = ["An"]` | `["Bình"]` | `["Bình"]` |
| Không ai vắng: `drivers = ["An", "Bình", "Chi"]`, `absent = []` | `["An", "Bình", "Chi"]` | `["An", "Bình", "Chi"]` |
| Cả danh sách vắng: `drivers = ["An", "Bình"]`, `absent = ["An", "Bình"]` | `[]` | `[]` |
