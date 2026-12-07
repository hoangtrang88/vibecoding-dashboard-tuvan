# Hướng dẫn nhanh: Dashboard tư vấn

## 1. Các phần trong `dashboard.html`

- **HTML**: tạo cấu trúc giao diện như tiêu đề, thống kê, danh sách và biểu mẫu.
- **CSS**: định dạng màu sắc, bố cục và cách hiển thị trên máy tính, máy tính bảng, điện thoại.
- **JavaScript**: gồm `MockAPI` giả lập backend và các hàm điều khiển giao diện.

Giao diện gọi `MockAPI` để thao tác dữ liệu:

- `list()` lấy danh sách và tìm kiếm; `get(id)` lấy một yêu cầu.
- `create(data)` tạo mới; `update(id, changes)` sửa; `remove(id)` xóa.
- `reset()` khôi phục dữ liệu mẫu; `setNetworkError()` bật hoặc tắt lỗi mạng giả lập.

Tất cả chỉ chạy trong trình duyệt, không kết nối máy chủ.

## 2. Ý nghĩa mã trạng thái

- **200**: thao tác thành công, chẳng hạn xem, sửa hoặc xóa yêu cầu.
- **201**: đã tạo yêu cầu mới thành công.
- **400**: dữ liệu không hợp lệ, ví dụ email sai định dạng.
- **404**: không tìm thấy yêu cầu có mã được hỏi.

## 3. Luồng tạo yêu cầu

1. Bấm **Tạo yêu cầu mới** để mở biểu mẫu.
2. Khi gửi, JavaScript đọc tên, email và nhu cầu tư vấn; nút tạm khóa để tránh gửi lặp.
3. Giao diện gọi `MockAPI.create()`. API giả lập chờ khoảng 0,8 giây rồi kiểm tra dữ liệu.
4. Nếu dữ liệu sai, trả **400** và hiện lỗi. Nếu hợp lệ, thêm yêu cầu vào đầu danh sách và trả **201**.
5. Giao diện đóng biểu mẫu, báo thành công, tải lại danh sách và thống kê.

Khi sửa, giao diện gọi `update()` thay vì `create()`.

## 4. Vì sao tải lại trang làm mất thay đổi?

Dữ liệu chỉ nằm trong biến `records` ở bộ nhớ tạm. Khi nhấn **F5**, JavaScript chạy lại và nạp 5 bản ghi mẫu ban đầu. Vì không dùng máy chủ, cơ sở dữ liệu hay `localStorage`, yêu cầu thêm hoặc sửa trước đó sẽ không được giữ lại.
