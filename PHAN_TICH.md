# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tin nhắn | Chọn `1` (`str`) | `Tin nhắn: <nội dung>` | Tin nhắn rỗng: `Tin nhắn: (trống)` |
| 2. Gõ một từ | Chọn `2`, từ cần gõ (`str`) | `Tin nhắn: <nội dung mới>` (và xóa sạch `redo_stack`) | Từ rỗng / có khoảng trắng / > 20 ký tự: `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự` |
| 3. Xóa từ cuối | Chọn `3` (`str`) | `Đã xóa "<từ>". Tin nhắn: <nội dung>` (và xóa sạch `redo_stack`) | Tin nhắn đang trống: `Lỗi: Tin nhắn đang trống` |
| 4. Hoàn tác | Chọn `4` (`str`) | `Đã hoàn tác (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung>` | Không còn thao tác trong `undo_stack`: `Lỗi: Không có thao tác để hoàn tác` |
| 5. Làm lại | Chọn `5` (`str`) | `Đã làm lại (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung>` | `redo_stack` trống (hoặc vừa bị xóa do thao tác mới): `Lỗi: Không có thao tác để làm lại` |
| 6. Thoát | Chọn `6` (`str`) | `Đã lưu bản nháp. Tạm biệt!` và dừng | Nhập lựa chọn ngoài `1..6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `draft = Draft()` và gõ sẵn 3 từ `"Chào"`, `"anh"`, `"Hùng"` bằng `type_word(draft, word)`.
2. Lặp vô hạn:
   - In menu `show_menu()`, đọc `choice = input("Chọn chức năng (1-6): ").strip()`.
   - `choice == "1"`: in `Tin nhắn: {draft.text()}`.
   - `choice == "2"`: đọc `text`, gọi `type_word(draft, text)` (`strip()`, kiểm tra độ dài `1..20` và không chứa khoảng trắng -> thêm vào `draft.words`, đẩy `("gõ", word)` vào `undo_stack`, làm rỗng `redo_stack`).
   - `choice == "3"`: gọi `delete_word(draft)` (kiểm tra `words` khác rỗng -> `pop()` từ cuối `words`, đẩy `("xóa", word)` vào `undo_stack`, làm rỗng `redo_stack`).
   - `choice == "4"`: gọi `undo(draft)` (lấy thao tác ở đỉnh `undo_stack`; nếu `"gõ"` thì bỏ từ cuối `words`, nếu `"xóa"` thì thêm lại từ vào cuối `words`; đẩy thao tác sang `redo_stack`).
   - `choice == "5"`: gọi `redo(draft)` (lấy thao tác ở đỉnh `redo_stack`; nếu `"gõ"` thì thêm lại từ vào cuối `words`, nếu `"xóa"` thì bỏ từ cuối `words`; đẩy thao tác lại `undo_stack`).
   - `choice == "6"`: in `Đã lưu bản nháp. Tạm biệt!` và `break`.
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.
   - Mọi `ValueError` từ các hàm nghiệp vụ đều được bắt và in `Lỗi: <thông báo>`.

## 3. Hai ngăn xếp sau từng thao tác

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo `"Chào anh Hùng"` | `Chào anh Hùng` | `[("gõ","Chào"), ("gõ","anh"), ("gõ","Hùng")]` | `[]` |
| Chọn `1` (Xem tin nhắn) | `Chào anh Hùng` | `[("gõ","Chào"), ("gõ","anh"), ("gõ","Hùng")]` | `[]` |
| Chọn `3` (Xóa `"Hùng"`) | `Chào anh` | `[("gõ","Chào"), ("gõ","anh"), ("gõ","Hùng"), ("xóa","Hùng")]` | `[]` |
| Chọn `2` (Gõ `"Lan"`) | `Chào anh Lan` | `[("gõ","Chào"), ("gõ","anh"), ("gõ","Hùng"), ("xóa","Hùng"), ("gõ","Lan")]` | `[]` |
| Chọn `4` (Hoàn tác) | `Chào anh` | `[("gõ","Chào"), ("gõ","anh"), ("gõ","Hùng"), ("xóa","Hùng")]` | `[("gõ","Lan")]` |

## 4. Đỉnh ở cuối hay ở đầu list

Đỉnh ngăn xếp nên đặt ở **cuối list** (dùng `append` và `pop()`), không nên đặt ở đầu list (`insert(0, x)` và `pop(0)`):

| Cách cài đặt | `push(value)` | `pop()` | Lý do |
|---|---|---|---|
| **Đỉnh ở cuối list** (`append`, `pop()`) | **$O(1)$ khấu hao** | **$O(1)$** | Chỉ thao tác ở cuối vùng nhớ, không phải dịch chuyển các phần tử còn lại. |
| **Đỉnh ở đầu list** (`insert(0, ...)`, `pop(0)`) | **$O(n)$** | **$O(n)$** | Mỗi lần thêm hoặc lấy ở chỉ số `0` đều phải dồn toàn bộ $n$ phần tử phía sau sang phải hoặc sang trái 1 ô. |
