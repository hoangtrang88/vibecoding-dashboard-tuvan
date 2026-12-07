# Hướng dẫn nhanh: Dashboard tư vấn

## Các phần trong `dashboard.html`

- **HTML** tạo cấu trúc trang; **CSS** định dạng giao diện và hỗ trợ máy tính, máy tính bảng, điện thoại.
- **JavaScript** xử lý tương tác và cung cấp `SupabaseAPI` để đọc/ghi bảng `yeu_cau_tu_van`.
- Supabase JS v2 được tải từ CDN. Trình duyệt kết nối bằng URL project và publishable key; dữ liệu lưu trên Supabase, không chỉ trong bộ nhớ của trang.
- Cột `id` cần được cấu hình tự tăng/tự sinh để thao tác tạo và nạp dữ liệu mẫu có thể bỏ qua giá trị ID.

## Các hàm dữ liệu

- `list(searchText)`: lấy danh sách mới nhất trước; tìm kiếm trong tên hoặc email.
- `get(id)`: lấy một yêu cầu theo mã.
- `create(values)`: kiểm tra dữ liệu rồi thêm yêu cầu mới.
- `update(id, changes)`: kiểm tra và cập nhật những trường được gửi.
- `remove(id)`: xóa yêu cầu theo mã.
- `reset()`: xóa các yêu cầu trong bảng rồi thêm lại 5 bản ghi mẫu. Nút đặt lại có hộp xác nhận.

Các kết quả giữ dạng `{ status, data, message }`: **200** thành công, **201** tạo mới, **400** dữ liệu/lỗi yêu cầu không hợp lệ, **404** không tìm thấy. Công tắc mô phỏng lỗi mạng chủ động làm thao tác thất bại để kiểm tra giao diện.

## Lưu ý bảo mật

Publishable key được đặt ở giao diện trình duyệt nên người dùng có thể xem được; không đặt `service_role` key tại đây. Vì vai trò `anon` hiện có quyền SELECT, INSERT, UPDATE, DELETE, bất kỳ ai truy cập ứng dụng đều có thể thao tác dữ liệu theo chính sách RLS. Chỉ dùng quyền này với dữ liệu phù hợp và không nhạy cảm; không chia sẻ trang công khai nếu chưa giới hạn quyền truy cập.

Nút **Đặt lại dữ liệu mẫu** xóa dữ liệu hiện có trong bảng trước khi nạp lại mẫu. Nếu thao tác nạp mẫu thất bại sau khi xóa, cần kiểm tra bảng Supabase và chạy lại sau khi khắc phục lỗi.
