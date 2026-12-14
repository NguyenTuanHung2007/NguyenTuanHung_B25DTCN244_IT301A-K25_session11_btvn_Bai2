# Phân tích và thiết kế: công thức khuyến mãi Haravan

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem giá khuyến mãi | Không có | `Công thức: <công thức>` và 3 dòng `<mã> \| <tên> \| <giá gốc> -> <giá KM>` | Hiển thị đúng giá theo công thức hợp lệ gần nhất |
| 2. Đổi công thức | `text`: `str` (hậu tố, cách nhau bởi khoảng trắng) | Chuẩn hóa khoảng trắng và in `Đã áp dụng: <công thức>` | Bẫy 2/3 (thiếu/thừa toán hạng, phần lạ, rỗng): `Lỗi: Biểu thức không hợp lệ`. Bẫy 4 (chia 0): `Lỗi: Không chia được cho 0`. Bẫy 5 (giá âm): `Lỗi: Giá sau khuyến mãi của <mã> bị âm` — tất cả đều giữ công thức cũ |
| 3. Thử công thức với một giá | `method`: `str` (`"1"`/`"2"`); `formula_text`: `str`; `price_text`: `str` (số nguyên không âm) | `Kết quả: <tiền>` | Bẫy 1 (`5 3 -` → `2đ`, `10 3 /` → `3đ`). Bẫy 4 (`1 0 / +` → `Lỗi: Không chia được cho 0`; `1 + 0 /` → `Lỗi: Biểu thức không hợp lệ`). Bẫy 5 (`method` sai: `Lựa chọn không hợp lệ.`; giá gốc không phải số: `Lỗi: Giá gốc phải là số nguyên không âm`) |
| 4. Đo so sánh hai giải pháp | Không có | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms)` cho `n = 1.000, 2.000, 4.000` | — |
| 5. Thoát & menu chính | `choice`: `str` (`"1"`..`"5"`) | `5`: `Đã lưu công thức. Tạm biệt!` và thoát | Bẫy 5 (nhập ngoài `1..5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
HÀM main():
    shop ← Shop()
    LẶP VÔ HẠN:
        show_menu()
        choice ← input("Chọn chức năng (1-5): ").strip()
        NẾU choice == "1":      in shop.formula và từng dòng từ promo_prices(shop)
        NGƯỢC LẠI NẾU "2":      đọc công thức → gọi set_formula(shop, text) hoặc bắt ValueError in "Lỗi: ..."
        NGƯỢC LẠI NẾU "3":      hỏi giải pháp (1/2), đọc công thức và giá → gọi eval_v1 / eval_v2 hoặc báo lỗi
        NGƯỢC LẠI NẾU "4":      gọi benchmark(SIZES) và in bảng so sánh
        NGƯỢC LẠI NẾU "5":      in "Đã lưu công thức. Tạm biệt!" và DỪNG
        NGƯỢC LẠI:              in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Hai giải pháp

### Giải pháp 1

- **Ý tưởng (`eval_v1`)**: Chuyển công thức thành `tokens`. Khi `len(tokens) > 1`, tìm toán tử đầu tiên từ trái sang phải ở vị trí `op_idx`, tính `apply(tokens[op_idx], tokens[op_idx - 2], tokens[op_idx - 1])` rồi cắt lát ghép lại list mới thay thế 3 phần tử bằng 1 kết quả. Lặp cho tới khi còn 1 số duy nhất.
- **Chạy tay trên `gia 3 + 2 * 1 - 4 /` với `gia = 1000`** (`tokens` ban đầu có `n = 9` phần tử):
  1. `[1000, 3, '+', 2, '*', 1, '-', 4, '/']` → gặp `'+'` tại `idx = 2`: `1000 + 3 = 1003` → `[1003, 2, '*', 1, '-', 4, '/']`
  2. Gặp `'*'` tại `idx = 2`: `1003 * 2 = 2006` → `[2006, 1, '-', 4, '/']`
  3. Gặp `'-'` tại `idx = 2`: `2006 - 1 = 2005` → `[2005, 4, '/']`
  4. Gặp `'/'` tại `idx = 2`: `2005 // 4 = 501` → `[501]` → trả về `501`.
- **Số phần tử bị duyệt, chép theo `n`**: Với công thức có `k = (n - 1) / 2` toán tử, mỗi lượt rút gọn list ngắn đi `2` phần tử nhưng phải chép lại toàn bộ `tokens` còn lại (`n + (n - 2) + (n - 4) + ... ≈ n² / 4` phần tử bị chép, `O(n²)`).
- **Mã giả**:

```text
HÀM eval_v1(text, price):
    tokens ← to_tokens(text, price)
    TRONG KHI len(tokens) > 1:
        tìm chỉ số op_idx đầu tiên có tokens[op_idx] thuộc OPS
        NẾU không thấy HOẶC op_idx < 2: BÁO LỖI INVALID
        val ← apply(tokens[op_idx], tokens[op_idx - 2], tokens[op_idx - 1])
        tokens ← tokens[:op_idx - 2] + [val] + tokens[op_idx + 1:]
    NẾU tokens[0] thuộc OPS: BÁO LỖI INVALID
    TRẢ VỀ tokens[0]
```

### Giải pháp 2

- **Ý tưởng (`eval_v2`)**: Dùng **ngăn xếp (`stack`)**, duyệt `tokens` đúng **một lượt** từ trái sang phải. Gặp số thì `append` vào `stack`; gặp toán tử thì `pop` 2 phần tử trên đỉnh (`b` trước, `a` sau để giữ đúng thứ tự `a op b`), tính `apply(op, a, b)` rồi `append` kết quả lại vào `stack`. Cuối cùng `stack` phải còn đúng 1 phần tử.
- **Chạy tay trên `gia 3 + 2 * 1 - 4 /` với `gia = 1000`**:
  - Đọc `1000` → `stack = [1000]`
  - Đọc `3` → `stack = [1000, 3]`
  - Đọc `'+'` → `b = 3, a = 1000` → `1000 + 3 = 1003` → `stack = [1003]`
  - Đọc `2` → `stack = [1003, 2]`
  - Đọc `'*'` → `b = 2, a = 1003` → `1003 * 2 = 2006` → `stack = [2006]`
  - Đọc `1` → `stack = [2006, 1]`
  - Đọc `'-'` → `b = 1, a = 2006` → `2006 - 1 = 2005` → `stack = [2005]`
  - Đọc `4` → `stack = [2005, 4]`
  - Đọc `'/'` → `b = 4, a = 2005` → `2005 // 4 = 501` → `stack = [501]` → trả về `501`.
- **Số phần tử bị duyệt, chép theo `n`**: Duyệt đúng `n` phần tử một lần, không cắt lát ghép list; mỗi số vào/ra `stack` đúng 1 lần (`O(n)`).
- **Mã giả**:

```text
HÀM eval_v2(text, price):
    tokens ← to_tokens(text, price)
    stack ← []
    VỚI MỖI token TRONG tokens:
        NẾU token thuộc OPS:
            NẾU len(stack) < 2: BÁO LỖI INVALID
            b ← stack.pop(); a ← stack.pop()
            stack.append(apply(token, a, b))
        NGƯỢC LẠI:
            stack.append(token)
    NẾU len(stack) != 1: BÁO LỖI INVALID
    TRẢ VỀ stack[0]
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | `O(n²)` (`29.9 ms` ở `n = 4.000` toán tử) | `O(n)` (`1.3 ms` ở `n = 4.000` toán tử) |
| Bộ nhớ phụ | `O(n)` (tạo bản sao `tokens` ở mỗi bước rút gọn) | `O(n)` (lưu `tokens` và `stack`) |
| Độ dễ đọc | Dễ hình dung theo kiểu rút gọn từng cụm | Rất gọn, chuẩn mực của thuật toán tính biểu thức hậu tố |
| Dễ bảo trì | Có vòng lặp tìm + cắt lát ghép mảng | Chỉ một vòng lặp tuyến tính, dễ mở rộng thêm toán tử |
| Phù hợp công thức dài | Không phù hợp: tăng bậc hai (~x3.5–x4 khi `n` gấp đôi) | Rất phù hợp: công thức 200.001 phần chạy dưới 1 giây |

Phiên bản Python, máy đo: Python 3.13.13 (Windows)

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 2.6 | 0.3 |
| 2.000 | 8.2 | 0.6 |
| 4.000 | 29.9 | 1.3 |

Lựa chọn và lý do: Chọn **Giải pháp 2 (`eval_v2` dùng ngăn xếp)** cho `set_formula` và `promo_prices`, vì độ phức tạp tuyến tính `O(n)` cho thời gian chạy tăng tỷ lệ thuận khi công thức dài ra (nhanh hơn Giải pháp 1 hơn **23 lần** ở 4.000 toán tử và xử lý được 200.001 phần trong `< 1s`), đồng thời mã ngắn gọn, dễ bảo trì và xử lý chính xác mọi lỗi theo đúng thứ tự trái sang phải.
