# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái → phải) | Trả về |
|---|---|---|
| `add("YC01")` | `['YC01']` | `None` |
| `add("YC02")` | `['YC01', 'YC02']` | `None` |
| `add("YC03")` | `['YC01', 'YC02', 'YC03']` | `None` |
| `add_urgent("GAP1")` | `['YC01', 'YC02', 'YC03', 'GAP1']` | `None` |
| `serve()` #1 | `['YC01', 'YC02', 'YC03']` | `'GAP1'` |
| `serve()` #2 | `['YC01', 'YC02']` | `'YC03'` |
| `serve()` #3 | `['YC01']` | `'YC02'` |
| `add("YC04")` | `['YC01', 'YC04']` | `None` |
| `serve()` #4 | `['YC01']` | `'YC04'` |
| `serve()` #5 | `[]` | `'YC01'` |
| `serve()` #6 | `[]` | `IndexError` |

ADT đang hoạt động: **Stack (LIFO — vào sau ra trước)** do `add`/`add_urgent` dùng `append` và `serve` dùng `pop`.

## 2. Vì sao GAP1 vẫn ra đầu tiên

Vì `GAP1` được thêm sau cùng vào cuối deque (`append`) và `serve` lấy từ cuối deque (`pop`), nên tình cờ đứng đầu Stack ở lượt lấy đầu tiên chứ không phải nhờ ưu tiên đầu hàng. Nếu thêm một yêu cầu thường sau `GAP1` (ví dụ `add("YC04")`), `serve()` sẽ lấy `YC04` trước cả `GAP1`.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

- `add_urgent(code)` dùng `self.waiting.appendleft(code)` để đưa yêu cầu gấp lên đầu hàng (bên trái).
- `serve()` dùng `self.waiting.popleft()` để phục vụ người đứng đầu hàng (bên trái).
- Khi gọi `add_urgent("G1")` rồi `add_urgent("G2")`: `G1` vào đầu thành `['G1', ...]`, sau đó `G2` vào đầu thành `['G2', 'G1', ...]`. Khi phục vụ sẽ ra `G2` trước rồi `G1` — đúng đặc tả ("nhiều yêu cầu gấp thì cái đến sau đứng trước").

## 4. Hàng rỗng

Khi `not self.waiting`, `serve()` trả về `None` ngay. Không ghi `None` vào `self.recent` vì `None` không phải mã yêu cầu được phục vụ.

## 5. recent với maxlen

- Dùng `deque(maxlen=3)` với `appendleft`: phần tử mới nhất nằm ở đầu (`index 0`), khi đủ 3 phần tử và thêm mới thì phần tử **cũ nhất ở bên phải (`index 2`)** tự động bị đẩy bỏ.
- Nếu đổi sang dùng `append` (mới nhất ở bên phải), `recent_list()` cần đảo chiều (ví dụ `list(reversed(self.recent))` hoặc `list(self.recent)[::-1]`) để trả về mới nhất trước.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `serve()` trên hàng rỗng | Trả `None`, `recent_list()` không đổi | Đạt: trả `None`, `recent_list()` không đổi |
| `add("A")`, `add_urgent("G1")`, `add_urgent("G2")`, `serve()` x3 | Phục vụ lần lượt `G2`, `G1`, `A` | Đạt: phục vụ lần lượt `G2`, `G1`, `A` |
| `add` 5 mã A..E, `serve()` x5, `recent_list()` | `['E', 'D', 'C']` | Đạt: `['E', 'D', 'C']` |
| Xen kẽ `add("YC01")`, `add_urgent("GAP1")`, `serve()`, `add("YC02")`, `serve()` | Phục vụ `GAP1`, rồi `YC01` | Đạt: phục vụ `GAP1`, rồi `YC01` |

## 7. Big-O của bốn thao tác sau khi sửa

- `add(code)`: $O(1)$ (`deque.append`)
- `add_urgent(code)`: $O(1)$ (`deque.appendleft`)
- `serve()`: $O(1)$ (`deque.popleft` và `recent.appendleft`)
- `recent_list()`: $O(1)$ (tối đa `maxlen = 3` phần tử)
