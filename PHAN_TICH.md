# Phân tích và thiết kế: Quay lại, Tiến tới VnExpress

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | `Đang đọc: <MÃ>` | Không có |
| 2 | `mã bài` (str) | `Đang đọc: <MÃ>` (xóa sạch `forward`; đủ 5 bài cũ thì bài cũ nhất rơi khỏi `back`) | `Lỗi: Mã bài phải có dạng A và 3 chữ số`, `Lỗi: Bạn đang đọc bài <MÃ>` |
| 3 | Không cần nhập | `Đang đọc: <MÃ>` (đẩy bài hiện tại sang `forward`) | Hết bài quay lại: `Lỗi: Không có bài để quay lại` |
| 4 | Không cần nhập | `Đang đọc: <MÃ>` (đẩy bài hiện tại vào `back`) | Hết bài tiến tới: `Lỗi: Không có bài để tiến tới` |
| 5 (2 cách xem) | `1` (quay lại) hoặc `2` (tiến tới) (str) | Các mã cách nhau bởi `, ` theo thứ tự tới trước đứng trước | Rỗng in `(trống)`; không làm đổi `back`, `forward`; menu phụ sai: `Lựa chọn không hợp lệ.` |
| Menu chính | Lựa chọn `1`..`6` (str) | Chạy mục tương ứng; chọn `6` in `Cảm ơn bạn đã đọc VnExpress!` và dừng | Nhập sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo `reader = Reader()` (`current = "A100"`, `back = deque(maxlen=5)`, `forward = []`).
2. Lặp vô hạn:
   - In menu và đọc `choice`.
   - Chọn `"1"`: in `reader.current`.
   - Chọn `"2"`: nhập mã bài, gọi `visit` để kiểm tra mã, lưu bài cũ vào `back`, cập nhật `current`, xóa `forward`.
   - Chọn `"3"`: gọi `go_back` lấy từ cuối `back` và đẩy `current` vào `forward`.
   - Chọn `"4"`: gọi `go_forward` lấy từ đỉnh `forward` và đẩy `current` vào `back`.
   - Chọn `"5"`: hiện menu phụ gọi `history` với `"back"` hoặc `"forward"` để xem mà không sửa dữ liệu.
   - Chọn `"6"`: in lời chào và `break`.
   - Mọi `ValueError` bắt lại in `Lỗi: ...`; chọn sai menu báo nhập lại.

## 3. Trạng thái sau từng thao tác

| Thao tác | current | back (cũ -> mới) | forward (đáy -> đỉnh) |
|---|---|---|---|
| Ban đầu | `A100` | `[]` | `[]` |
| `go_back()` (lỗi) | `A100` | `[]` | `[]` |
| `visit("a201")` | `A201` | `[A100]` | `[]` |
| `visit("A202")` | `A202` | `[A100, A201]` | `[]` |
| `visit("A202")` (lỗi) | `A202` | `[A100, A201]` | `[]` |

## 4. deque(maxlen) và Big-O

- Xóa phần tử đầu `list` (`pop(0)`) mỗi lần đầy tốn **O(n)** vì phải dồn toàn bộ các phần tử sau sang trái một ô, và nếu cắt sai đầu có thể làm mất bài vừa đọc ở cuối.
- `deque(maxlen=5)` khi đầy 5 phần tử mà `append` thêm bài mới sẽ **tự động đẩy bỏ phần tử cũ nhất ở đầu bên trái** trong **O(1)**, giữ lại đúng 5 bài gần nhất.
- Big-O:
  - `visit`: **O(1)** (cập nhật `back` `O(1)`; `forward.clear()` xóa các phần tử đang có).
  - `go_back`, `go_forward`: **O(1)** (`append` và `pop` ở cuối `deque`/list).
  - `history`: **O(k)** với `k` là độ dài `back` (`<= 5`) hoặc `forward`.
