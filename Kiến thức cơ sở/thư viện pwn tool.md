- **sendafter(delim, data)**: Chỉ gửi chính xác những gì bạn truyền vào data.
- **sendlineafter(delim, data)**: Gửi data, sau đó tự động đính kèm thêm một ký tự xuống dòng \n ở cuối. Nó mô phỏng việc bạn gõ chữ xong và bấm phím Enter trên bàn phím.

**p.recv()** (viết tắt của receive) là hàm dùng để đọc dữ liệu do chương trình đích in ra và đưa vào biến trong Python để xử lý.
- p.recv(n): Chờ và đọc chính xác n bytes (ví dụ p.recv(6) chỉ lấy 6 ký tự).
- p.recv() (không tham số): Đọc tất cả các dữ liệu đang tồn tại sẵn trong bộ đệm (buffer) ngay tại thời điểm gọi lệnh.