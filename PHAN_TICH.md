# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)
Code cũ thêm vào cuối list (`append`) nhưng lại lấy và xem ở đầu list (`pop(0)`, `_items[0]`), nên đang coi đầu list là thùng trên cùng.

| Thao tác | _items sau thao tác | Trả về |
| :--- | :--- | :--- |
| `BoxStack()` | `[]` | `None` |
| `push("TH01")` | `["TH01"]` | `None` |
| `push("TH02")` | `["TH01", "TH02"]` | `None` |
| `push("TH03")` | `["TH01", "TH02", "TH03"]` | `None` |
| `peek()` | `["TH01", "TH02", "TH03"]` | `"TH01"` (lẽ ra `"TH03"`) |
| `pop()` | `["TH02", "TH03"]` | `"TH01"` (lẽ ra `"TH03"`) |
| `peek()` | `["TH02", "TH03"]` | `"TH02"` |
| `pop()` | `["TH03"]` | `"TH02"` |
| `pop()` | `[]` | `"TH03"` |
| `is_empty()` | `[]` | `True` |
| `peek()` (khi rỗng) | `[]` | `IndexError: list index out of range` |

## 2. Đỉnh ở đầu hay cuối list; push và pop
- Code hiện tại: `push` ở cuối list, `pop(0)` và `peek()` ở đầu list -> không làm việc ở cùng một đầu.
- Stack (LIFO) cần `push` và `pop` ở cùng một đầu thì phần tử vào sau mới nằm ở đỉnh và được lấy ra trước.
- Sửa: đặt đỉnh ở cuối list, dùng `append()` khi `push` và `pop()` khi `pop`.

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa
Với $n$ thùng:
- Trước khi sửa (`pop(0)`): mỗi lần lấy ở đầu phải đẩy phần tử sau sang trái. Lần 1 dịch $n-1$, lần 2 dịch $n-2$... Lấy hết cả chồng dịch tổng cộng $n(n-1)/2$ lần (100.000 thùng thì dịch gần 5 tỷ lần). Độ phức tạp: `pop()` là $O(n)$, lấy hết là $O(n^2)$.
- Sau khi sửa (`pop()` cuối list): lấy ở cuối không cần dịch phần tử nào (0 lần dịch). Độ phức tạp: `push`, `pop`, `peek`, `is_empty`, `size` đều $O(1)$, lấy hết $n$ thùng là $O(n)$ (100.000 phần tử chạy rất nhanh, dưới 0,5s).

## 4. peek trên chồng rỗng
- Khi list rỗng, gọi `_items[0]` hoặc `_items[-1]` bị lỗi `IndexError: list index out of range`.
- Cần kiểm tra rỗng trước và `raise IndexError("ngăn xếp rỗng")`.

## 5. Các thứ tự lấy ra có thể với 3 thùng
Khi đẩy `"TH01"`, `"TH02"`, `"TH03"`, có 5 thứ tự hợp lệ:
- `TH03, TH02, TH01`
- `TH02, TH03, TH01`
- `TH02, TH01, TH03`
- `TH01, TH03, TH02`
- `TH01, TH02, TH03`

Thứ tự `TH01, TH02, TH03` có thể xảy ra nếu đẩy thùng nào lấy thùng đó ra ngay (`push -> pop` từng thùng).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| :--- | :--- | :--- |
| Chồng rỗng | `is_empty()` True, `size()` 0, `peek()` và `pop()` báo `IndexError("ngăn xếp rỗng")` | Đúng |
| Chồng 1 thùng (`TH01`) | `peek()` ra `"TH01"`, `size()` 1, `pop()` ra `"TH01"`, sau đó rỗng | Đúng |
| Push sau khi pop (`push 1, 2 -> pop -> push 3`) | Đỉnh là `"TH03"`, `size()` 2, lấy ra `"TH03"` rồi `"TH01"` | Đúng |
| Peek liên tiếp 2 lần (`push 1, 2`) | Đều ra `"TH02"`, `size()` vẫn là 2 | Đúng |

## 7. Đổi sang chuỗi nút (Linked List)
- Nên đặt đỉnh ở `head` để thêm và lấy ở đầu đều $O(1)$ (nếu đặt ở `tail` mà không có `prev` thì lấy ra sẽ phải duyệt từ đầu tốn $O(n)$).
- Máy quét không cần sửa nếu giữ nguyên tên hàm và lỗi `IndexError("ngăn xếp rỗng")`.