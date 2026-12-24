# Phân tích lỗi: ô "Chuyến rẻ nhất"

List vào (theo giờ), kèm giá: FT101 (250), FT108 (290), FT102 (310), FT103 (250), FT110 (275), FT105 (290).

## 1. Cây chia và các lần trộn của mã hiện tại

Cây chia (khóa là giá):

```
                [101:250, 108:290, 102:310, 103:250, 110:275, 105:290]
                   /                                    \
     [101:250, 108:290, 102:310]              [103:250, 110:275, 105:290]
        /                \                        /                 \
  [101:250]    [108:290, 102:310]           [103:250]     [110:275, 105:290]
                  /        \                                 /         \
           [108:290]    [102:310]                     [110:275]    [105:290]
```

Các lần trộn (từ dưới lên), mã hiện tại dùng dấu `<`:

| Lần | Trộn | Kết quả |
|---|---|---|
| M1 | [108:290] + [102:310] | 108, 102 |
| M2 | [101:250] + [108, 102] | 101, 108, 102 |
| M3 | [110:275] + [105:290] | 110, 105 |
| M4 | [103:250] + [110, 105] | 103, 110, 105 |
| M5 (gốc) | [101:250, 108:290, 102:310] + [103:250, 110:275, 105:290] | **103**, 101, 110, **105**, 108, 102 |

Từ M1 đến M4 không có khóa bằng nhau giữa hai nửa nên đúng. Lỗi nằm ở M5. Kết quả của mã hiện tại: `FT103, FT101, FT110, FT105, FT108, FT102` (đã chạy, khớp với Console của đề).

## 2. Lần trộn đưa FT103 lên trước

Ở **M5**, so sánh đầu tiên là `left[0]` = FT101 (250) với `right[0]` = FT103 (250).

- Phép so sánh quyết định: `key(left[i]) < key(right[j])`, tức `250 < 250`, cho `False`.
- Nhánh `else` lấy phần tử bên **phải** (FT103) trước, nên FT103 vượt FT101.
- Diễn biến M5 đầy đủ: `250<250` F → lấy FT103; `250<275` T → FT101; `290<275` F → FT110; `290<290` F → FT105; bên phải hết, nối phần còn lại bên trái: FT108, FT102.
- Cặp bằng nhau thứ hai (FT108 290 và FT105 290) cũng bị đảo: FT105 ra trước FT108. Lỗi này chưa bị khách thấy ở k = 3 vì nằm ngoài ba chuyến đầu, nhưng sẽ lộ khi k >= 5.

## 3. Tính ổn định và dấu so sánh

- **Tính ổn định:** nếu hai phần tử có khóa bằng nhau thì sau khi xếp, thứ tự tương đối của chúng giống thứ tự trong list vào. Ở bài này, list vào theo giờ, nên các chuyến cùng giá giữ thứ tự giờ (sớm trước).
- Bước cần tính ổn định là **bước chọn phần tử trong vòng trộn khi hai khóa bằng nhau**. Hai nửa trái/phải được cắt từ list gốc, mọi phần tử bên trái đứng trước mọi phần tử bên phải. Khi khóa bằng nhau phải lấy **bên trái** trước.
- Dấu `<` làm khóa bằng nhau rơi vào nhánh `else`, lấy bên phải trước, đảo thứ tự gốc. Phải dùng `<=` (hoặc `key(right[j]) < key(left[i])` để lấy bên phải), để lấy bên trái khi bằng nhau.

## 4. Vì sao lỗi không lộ khi mọi chuyến khác giá

Dấu `<` và `<=` chỉ khác nhau khi hai khóa **bằng nhau**. Nếu mọi giá khác nhau thì không bao giờ có trường hợp bằng, hai dấu cho cùng kết quả, nên lỗi không thể xuất hiện.

## 5. Lát cắt với k âm và cách sửa

Kết quả đã chạy với danh sách đã xếp `ranked` có 6 phần tử:

- `ranked[:-1]` là **mọi phần tử trừ phần tử cuối**, tức 5 phần tử. Đó là lý do khách nhập -1 vẫn thấy năm chuyến. (Mã hiện tại cho `FT103, FT101, FT110, FT105, FT108`.)
- `ranked[:0]` là `[]`, nên k = 0 đúng. Nhưng k = -2 cho 4 phần tử, k = -5 cho 1 phần tử, k <= -6 mới cho `[]`; chỉ k = 0 là ngẫu nhiên đúng.
- Sửa trong `cheapest`: kiểm tra đầu hàm `if k <= 0: return []`, trước khi xếp. Cũng tránh được việc xếp vô ích.

## 6. Dùng sorted thay thế

Có. `sorted` của Python **ổn định**, và list vào đã theo thứ tự giờ. Các chuyến cùng giá giữ nguyên thứ tự giờ, nên quy định cùng giá thì chuyến sớm trước vẫn được giữ. Đã chạy: `sorted(trips, key=lambda t: t[1])` cho `FT101, FT103, FT110, FT108, FT105, FT102`, giống kết quả đúng của `merge_sort_by` sau khi sửa. Đề cấm dùng `sorted`/`sort` trong bài vì mục tiêu là tự viết Merge sort. Điều kiện của kết quả này là list vào phải đã theo giờ.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

- **Thời gian:** Merge sort là O(n log n); lấy `k` chuyến đầu và dựng list mã là O(k) với k <= n. Tổng của `cheapest`: **O(n log n)**.
- **Bộ nhớ phụ:** mỗi mức đệ quy tạo list mới có tổng n phần tử, và `result` cuối có n phần tử, nên bộ nhớ phụ là **O(n)**, cộng ngăn xếp đệ quy O(log n). `trips` không bị sửa.
- **Khi k rất nhỏ (k = 3) và n lớn**, không cần xếp toàn bộ. Ý tưởng:
  - Duyệt một lần và giữ một **heap** (hoặc mảng) k phần tử rẻ nhất, khóa `(giá, vị trí trong list)` để cùng giá vẫn chuyến sớm trước. Thời gian O(n log k), bộ nhớ O(k).
  - Với k cố định rất nhỏ, có thể duyệt k lượt tìm min, mỗi lượt O(n), tổng O(nk).
  - Hoặc dùng quickselect để tìm phần tử thứ k rồi chỉ xếp k phần tử đầu, trung bình O(n + k log k).

## 8. Bộ dữ liệu thử

Đã chạy với mã sau khi sửa. Mã trước khi sửa cũng được chạy trên các bộ này để đối chiếu (cột cuối).

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa | Mã cũ |
|---|---|---|---|
| Sáu chuyến, k = 0 | `[]` | `[]`, `trips` không đổi | `[]` (đúng ngẫu nhiên vì `[:0]`) |
| Sáu chuyến, k = 10 (lớn hơn n) | cả 6 mã: `FT101, FT103, FT110, FT108, FT105, FT102` | đúng như mong đợi, `trips` không đổi | 6 mã nhưng sai thứ tự: `FT103, FT101, FT110, FT105, FT108, FT102` |
| List rỗng, k = 3 | `[]` | `[]` | `[]` |
| Ba chuyến cùng giá 300: A 05:00, B 08:00, C 11:00, k = 2 | `['A', 'B']` (giữ thứ tự giờ) | `['A', 'B']`, `trips` không đổi | `['C', 'B']`, sai |

Ngoài ra, `python chuyen_re_nhat.py` in đúng bốn dòng cần hiển thị và `pytest -q` báo `5 passed`.
