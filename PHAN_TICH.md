# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Lựa chọn `"1"` (`str`) | Mỗi bưu cục một dòng `<stt>. <tên bưu cục>: <số lượng> bưu phẩm` | Không có lỗi dữ liệu |
| 2. Nhận bưu phẩm | `office_text`, `code`, `time_text` (`str`) | Chuẩn hóa mã bưu phẩm (in hoa), thêm vào cuối bưu cục tương ứng và in `Đã nhận <MÃ> tại bưu cục <tên>` | Kiểm tra **đúng thứ tự** (**Bẫy 4** — lỗi bưu cục báo trước kể cả khi mã và giờ cùng sai):<br>1. `Lỗi: Bưu cục phải từ 1 đến <k>`<br>2. `Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số`<br>3. `Lỗi: Mã bưu phẩm đã có: <MÃ>`<br>4. `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>5. `Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| 3. Xem bảng kê chung | Lựa chọn `"3"` (`str`) | Từng dòng `<stt>. <giờ> \| <mã>` theo thứ tự giờ nhận tăng dần và dòng `Tổng <n> bưu phẩm, <c> phép so sánh`. Không sửa dữ liệu gốc (**Bẫy 3**). | **Bẫy 1 (cùng giờ):** `VP1001` (Cầu Giấy) trước `VP1002` (Hà Đông); `VP1004` (Cầu Giấy) trước `VP1006` (Long Biên).<br>**Bẫy 2 (rỗng / 1 bưu cục):** không có bưu phẩm trả `([], 0)`; 1 bưu cục trả list mới.<br>**Bẫy 5 (20 bưu cục, 40.000 bưu phẩm):** trộn xong dưới 3 giây, không dùng `sort()`, `sorted()`. |
| 4. Xem bưu phẩm trong khung giờ | `start_text`, `end_text` (`str`) | Các bưu phẩm có `start <= giờ <= end` (tính cả hai đầu) theo thứ tự bảng kê chung | **Giờ sai:** `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>**Khung giờ ngược:** `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`<br>**Không có bưu phẩm:** `Không có bưu phẩm trong khung giờ này` |
| 5. Thoát | Lựa chọn `"5"` (`str`) | In `Tạm biệt!` và thoát vòng lặp | **Menu chính sai** (khác `1`–`5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
offices <- make_offices()
LẶP vô hạn:
    show_menu()
    choice <- input("Chọn chức năng (1-5): ").strip()
    NẾU choice == "1":
        VỚI MỖI (idx, (office_name, parcels)) TRONG enumerate(offices, start=1):
            In "{idx}. {office_name}: {len(parcels)} bưu phẩm"
    NGƯỢC LẠI NẾU choice == "2":
        Đọc office_text, code, time_text
        THỬ:
            added_code, office_name <- add_parcel(offices, office_text, code, time_text)
            In "Đã nhận {added_code} tại bưu cục {office_name}"
        BẮT ValueError AS error: In "Lỗi: {error}"
    NGƯỢC LẠI NẾU choice == "3":
        rows, comparisons <- merge_all(offices)
        show_rows(rows)
        In "Tổng {len(rows)} bưu phẩm, {comparisons} phép so sánh"
    NGƯỢC LẠI NẾU choice == "4":
        Đọc start_text, end_text
        THỬ:
            rows <- in_window(offices, start_text, end_text)
            NẾU rows rỗng: In "Không có bưu phẩm trong khung giờ này"
            NGƯỢC LẠI: show_rows(rows)
        BẮT ValueError AS error: In "Lỗi: {error}"
    NGƯỢC LẠI NẾU choice == "5":
        In "Tạm biệt!"
        THOÁT vòng lặp
    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật `merge_all(offices)` từng bước
1. Khởi tạo `merged = []`, `total_comparisons = 0`.
2. Lặp qua từng bưu cục `(_, parcels)` trong `offices`:
   - Gọi `merged, comparisons = merge_two(merged, parcels)` (trộn list kết quả hiện tại ở bên trái với danh sách `parcels` của bưu cục ở bên phải; trả list mới).
   - Cộng dồn `total_comparisons += comparisons`.
3. Trả về `(merged, total_comparisons)`.

### Lưu đồ

```mermaid
flowchart TD
    A["Bắt đầu: merged = [], total = 0"] --> B{"Còn bưu cục trong offices?"}
    B -- Không --> E["Trả về (merged, total)"]
    B -- Có --> C["Lấy parcels của bưu cục kế tiếp"]
    C --> D["merged, cmp = merge_two(merged, parcels); total += cmp"]
    D --> B
```

### Chạy tay trên 3 bưu cục mẫu

- **Bưu cục 1 — Cầu Giấy:** `[VP1001(07:10), VP1004(08:40), VP1007(10:05)]`
- **Bưu cục 2 — Hà Đông:** `[VP1002(07:10), VP1005(09:00)]`
- **Bưu cục 3 — Long Biên:** `[VP1003(06:55), VP1006(08:40), VP1008(11:30)]`

| Bước | Phép so sánh trong bước | Số so sánh của bước | Tổng tích lũy | `merged` sau bước (list mới) |
|---|---|---|---|---|
| Khởi tạo | — | `0` | `0` | `[]` |
| Trộn bưu cục 1 (Cầu Giấy) | `left` rỗng, vòng `while` không chạy | `0` | **`0`** | `[VP1001(07:10), VP1004(08:40), VP1007(10:05)]` |
| Trộn bưu cục 2 (Hà Đông) | `07:10≤07:10` (T), `08:40≤07:10` (F), `08:40≤09:00` (T), `10:05≤09:00` (F) | `4` | **`4`** | `[VP1001(07:10), VP1002(07:10), VP1004(08:40), VP1005(09:00), VP1007(10:05)]` |
| Trộn bưu cục 3 (Long Biên) | `07:10≤06:55` (F), `07:10≤08:40` (T), `07:10≤08:40` (T), `08:40≤08:40` (T), `09:00≤08:40` (F), `09:00≤11:30` (T), `10:05≤11:30` (T) | `7` | **`11`** | `[VP1003(06:55), VP1001(07:10), VP1002(07:10), VP1004(08:40), VP1006(08:40), VP1005(09:00), VP1007(10:05), VP1008(11:30)]` |

Tổng kết quả: `8` bưu phẩm, **`11`** phép so sánh (sau từng bưu cục: **`0`**, **`4`**, **`11`**).

## 4. Quy định cùng giờ

Quy định cùng giờ được bảo đảm nhờ **hai yếu tố kết hợp**:
1. **Thứ tự gọi trong `merge_all`:** luôn đặt `merged` (chứa các bưu cục đã xét trước đó) ở tham số **`left`** và bưu cục mới hơn ở tham số **`right`** (`merge_two(merged, parcels)`).
2. **Điều kiện `<=` trong `merge_two`:** khi `left[i][0] == right[j][0]` (hai bưu phẩm cùng giờ), biểu thức `left[i][0] <= right[j][0]` trả về **`True`**, nên bưu phẩm bên **`left`** (từ bưu cục đứng trước trong `offices`) luôn được lấy trước bưu phẩm bên `right`.

Do tính ổn định được giữ ở từng bước trộn (tính bắc cầu), khi trộn xong toàn bộ `k` bưu cục, mọi cặp bưu phẩm cùng giờ từ bất kỳ hai bưu cục nào đều giữ đúng thứ tự bưu cục trước đi trước (ví dụ `VP1001` Cầu Giấy trước `VP1002` Hà Đông lúc `07:10`, và `VP1004` Cầu Giấy trước `VP1006` Long Biên lúc `08:40`).

## 5. Chi phí khi có k bưu cục

Giả sử có $k$ bưu cục, mỗi bưu cục có $m$ bưu phẩm (tổng $N = k \cdot m$ bưu phẩm).

- **Số phần tử được chép khi trộn lần lượt:**
  - Lần 1 (`0` + `m`): chép $m$ phần tử.
  - Lần 2 (`m` + `m`): chép $2m$ phần tử.
  - Lần 3 (`2m` + `m`): chép $3m$ phần tử.
  - ...
  - Lần $k$ (`(k-1)m` + `m`): chép $k \cdot m$ phần tử.
  - **Tổng số phần tử được chép:**
    $$m + 2m + 3m + \dots + km = m \cdot \frac{k(k + 1)}{2} \approx \frac{k^2 \cdot m}{2} = O(k^2 m) = O(k N)$$
  Phần tử của các bưu cục đầu bị đọc và chép lặp lại tới gần $k$ lần!

- **Cách trộn khác tốn ít hơn (gợi ý):**
  - **Trộn chia đôi theo cặp (Divide & Conquer / bottom-up pairwise merge):** ghép cặp các bưu cục gần bằng nhau để trộn từng đôi một (lặp qua $\lceil \log_2 k \rceil$ tầng). Khi đó mỗi phần tử chỉ được chép qua $\lceil \log_2 k \rceil$ tầng thay vì $k$ tầng, tổng chi phí giảm từ $O(k N)$ xuống **$O(N \log k) = O(km \log k)$** (và nếu giữ kết quả trộn bên trái trước bên phải trong từng cặp thì vẫn giữ nguyên quy định cùng giờ!).
  - *(Hoặc dùng **min-heap kích thước $k$** / `k-way merge`: mỗi lần lấy phần tử nhỏ nhất theo khóa `(giờ, chỉ số bưu cục, chỉ số phần tử)`, thời gian cũng đạt $O(N \log k)$ và bộ nhớ phụ chỉ $O(k)$ cho heap.)*
