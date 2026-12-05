# Phân tích và thiết kế: đổi tiền Tết Vietcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Phương án ít tờ nhất) | `raw: str` -> `amount: int` | `"Đổi: <k> tờ <mệnh_giá>, ..."` (bỏ mệnh giá 0 tờ) và lưu vào lịch sử phiên | Không phải số nguyên, không bội 10.000đ, hoặc ngoài `10.000đ..3.000.000đ`: `"Lỗi: Số tiền phải là bội của 10.000đ, từ 10.000đ đến 3.000.000đ"`. |
| 2 (Số cách đổi) | Chọn giải pháp `"1"` / `"2"`, nhập `raw: str` | `"Có <k> cách đổi <tiền>."` (10.000đ có 1 cách, 20.000đ có 2 cách, 3.000.000đ có 393.119 cách) | Menu phụ khác `"1"`, `"2"`: `"Lựa chọn không hợp lệ."`. Số tiền sai: báo `"Lỗi: Số tiền phải là bội của 10.000đ..."`. |
| 3 (Lịch sử trong phiên) | Chọn `"3"` từ menu chính | Danh sách đánh số `"<stt>. Đã đổi: <tiền> (<chi_tiết_tờ>)"` | Chưa thực hiện lượt đổi nào ở chức năng 1: `"Chưa có lượt đổi nào."` |
| 4 (Đo so sánh) | Chọn `"4"` từ menu chính | Bảng thời gian (ms) của hai giải pháp ứng với `500.000đ`, `1.000.000đ`, `1.500.000đ` | Không có dữ liệu nhập từ người dùng. |
| 5 & Menu chính | Lựa chọn `str` | Chọn `"5"`: `"Chúc mừng năm mới! Hẹn gặp lại."` | Nhập khác `1..5`: `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."` |

## 2. Luồng chương trình

```text
Khởi tạo history = []
Lặp vô hạn:
    In menu chính (1..5), đọc choice
    Nếu choice == "1": đọc số tiền -> parse_amount() (bọc try/except) -> gọi fewest_notes() đệ quy -> in kết quả & lưu vào history
    Nếu choice == "2": chọn giải pháp (1 hoặc 2) -> đọc số tiền & parse_amount() -> gọi count_ways_v1 hoặc count_ways_v2 -> in số cách
    Nếu choice == "3": in các lượt đổi trong history (hoặc báo "Chưa có lượt đổi nào.")
    Nếu choice == "4": gọi benchmark((500000, 1000000, 1500000)) -> in bảng so sánh (ms)
    Nếu choice == "5": in lời chúc Tết -> kết thúc
    Ngược lại: báo lựa chọn không hợp lệ (1-5)
```

## 3. Hai giải pháp đếm số cách đổi

### Giải pháp 1: Đệ quy chia hai nhánh trên mệnh giá (`count_ways_v1`)
- **Ý tưởng:** Tại mệnh giá `DENOMS[i]`, tách thành 2 trường hợp rời nhau: **dùng ít nhất thêm 1 tờ `DENOMS[i]`** (còn đổi `amount - DENOMS[i]` với `DENOMS[i:]`) hoặc **bỏ hẳn `DENOMS[i]`** (đổi `amount` với `DENOMS[i+1:]`). Vì xét các mệnh giá theo thứ tự cố định giảm dần nên không bao giờ đếm trùng hoán vị thứ tự đưa tờ.
- **Cây lời gọi với `50.000đ`** *(sau khi bỏ nhanh `500k, 200k, 100k` do lớn hơn `50k`, xét từ `i = 3` tức `[50k, 20k, 10k]`)*:
  ```text
  f(50k, từ 50k) = 4
  ├── Dùng 50k -> f(0, từ 50k) = 1                                [Cách 1: 50k]
  └── Bỏ 50k   -> f(50k, từ 20k) = 3
      ├── Dùng 20k -> f(30k, từ 20k) = 2
      │   ├── Dùng 20k -> f(10k, từ 20k) -> bỏ 20k -> f(10k, từ 10k) = 1  [Cách 2: 20k+20k+10k]
      │   └── Bỏ 20k   -> f(30k, từ 10k) -> f(20k, từ 10k) -> f(10k, từ 10k)* = 1 [Cách 3: 20k+3×10k]
      └── Bỏ 20k   -> f(50k, từ 10k) -> f(40k, từ 10k) -> f(30k, từ 10k)* -> f(20k, từ 10k)* -> f(10k, từ 10k)* = 1 [Cách 4: 5×10k]
  ```
- **Vì sao Giải pháp 1 chậm:** Rất nhiều bài toán con `(số_tiền_còn_lại, i)` bị tính lặp lại nhiều lần. Ngay ở `50.000đ`, `f(30k, từ 10k)` và `f(20k, từ 10k)` đã gọi lặp 2 lần, `f(10k, từ 10k)` gọi lặp 3 lần; khi lên `1.500.000đ`–`3.000.000đ`, cùng một số tiền còn lại có thể đạt tới từ hàng nghìn cách chọn tờ lớn khác nhau (`1×200k`, `2×100k`, `1×100k + 2×50k`...), làm toàn bộ nhánh con phía sau bị tính lại bùng nổ.
- **Mã giả:**
  ```text
  Hàm count_ways_v1(amount, i = 0):
      Nếu amount == 0: trả về 1
      Nếu amount < 0 hoặc i >= len(DENOMS): trả về 0
      Trả về count_ways_v1(amount - DENOMS[i], i) + count_ways_v1(amount, i + 1)
  ```

### Giải pháp 2: Quy hoạch động mảng 1 chiều theo đơn vị 10.000đ (`count_ways_v2`)
- **Ý tưởng:** Quy đổi số tiền và mệnh giá theo đơn vị `10.000đ` (`target = amount // 10000 <= 300`, các mệnh giá thành `[50, 20, 10, 5, 2, 1]`). Tạo mảng `ways[0..target]` với `ways[0] = 1`, lần lượt duyệt từng mệnh giá `coin` và cộng dồn `ways[s] += ways[s - coin]` từ nhỏ đến lớn. Mỗi bài toán con chỉ tính đúng một lần, không đệ quy.
- **Mã giả:**
  ```text
  Hàm count_ways_v2(amount, i = 0):
      Nếu amount == 0: trả về 1
      Nếu amount < 0 hoặc amount % 10000 != 0 hoặc i >= len(DENOMS): trả về 0
      target = amount // 10000
      ways = [1] + [0] * target
      Cho mỗi denom trong DENOMS[i:]:
          coin = denom // 10000
          Cho s chạy từ coin đến target:
              ways[s] += ways[s - coin]
      Trả về ways[target]
  ```

## 4. So sánh

| Tiêu chí | Giải pháp 1 (`count_ways_v1`) | Giải pháp 2 (`count_ways_v2`) |
|---|---|---|
| Tốc độ (số đo) | Tăng vọt phi tuyến (`1.1 ms` -> `19.9 ms` -> `149.7 ms` khi tăng mỗi `500k`) | Tuyến tính `O(m · S)` với `m = 6`, `S = amount / 10000` (`0.059 ms` ở `1.500.000đ`) |
| Bộ nhớ phụ | `O(S + m)` khung trên call stack | `O(S)` cho mảng `ways` (tối đa `301` số nguyên với `3.000.000đ`) |
| Độ sâu đệ quy | Tối đa `amount // 10000 + 6` tầng (~`306` tầng ở `3.000.000đ`; nếu nâng hạn mức lên `10.000.000đ` sẽ bị `RecursionError`) | **`0` tầng** (vòng lặp thuần, không dùng call stack đệ quy) |
| Độ dễ đọc | Ngắn gọn, diễn đạt trực tiếp tư duy chọn / bỏ mệnh giá | Ngắn gọn (7 dòng lặp), chuẩn mẫu bài toán đổi tiền quy hoạch động |
| Phù hợp quầy đổi tiền | Không phù hợp: khách đổi `3.000.000đ` phải chờ lâu | **Rất phù hợp**: phản hồi tức thời dưới `0,2 ms` cho mọi mức tiền tới `3.000.000đ` |

Phiên bản Python, máy đo: Python 3.13, Windows 11 (CPU Intel64)

| Số tiền | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 500.000đ | `1.1` | `0.018` |
| 1.000.000đ | `19.9` | `0.034` |
| 1.500.000đ | `149.7` | `0.059` |

Lựa chọn và lý do: Chọn **Giải pháp 2 (`count_ways_v2`)** cho nghiệp vụ quầy đổi tiền vì nó khử hoàn toàn việc tính lặp các bài toán con và không dùng call stack đệ quy: ở mức `1.500.000đ` đã nhanh hơn **2.500 lần** (`0.059 ms` so với `149.7 ms`), tính `3.000.000đ` (`393.119` cách) chỉ mất ~`0,12 ms` (nhanh hơn yêu cầu 1 giây hàng nghìn lần) và an toàn tuyệt đối trước `RecursionError`.
