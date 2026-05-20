# 1. Trình tự thực thi thực tế

Khi bạn chạy một file thực thi (ví dụ trên Linux), quy trình diễn ra như sau:

1. Hệ điều hành (OS Kernel): Khi bạn gõ lệnh chạy chương trình, Kernel sẽ nạp file thực thi vào bộ nhớ, thiết lập không gian địa chỉ và ngăn xếp (stack).
2. Entry Point (_start): Kernel chuyển quyền điều khiển cho điểm vào mặc định của chương trình, thường là hàm _start (được cung cấp bởi thư viện C chuẩn như libc).
3. Khởi tạo môi trường (C Runtime Setup): Tại _start, một loạt các công việc "hậu trường" sẽ được thực hiện:

4. Thiết lập các biến môi trường và tham số dòng lệnh (argc, argv).
5. Khởi tạo bộ nhớ cho các biến toàn cục.
6. Gọi các hàm khởi tạo (constructors) cho các đối tượng tĩnh hoặc thư viện liên kết động.

7. Gọi hàm main: Sau khi mọi thứ đã sẵn sàng, _start mới thực hiện lệnh gọi đến hàm main của bạn.
8. Dọn dẹp (Cleanup): Khi main kết thúc (return), quyền điều khiển quay lại _start để giải phóng bộ nhớ và thoát chương trình một cách sạch sẽ.

> [!NOTE] Title
> Nạp file thực thi (binary) vào mem-->_start--> main-->_start

# 2. Tại sao chúng ta ít khi thấy quá trình này?

Hầu hết các trình biên dịch (như GCC hay Clang) tự động liên kết mã nguồn của bạn với một file đối tượng hệ thống (thường là crt1.o - C Runtime Begin). File này chứa hàm _start thực sự.

- Với lệnh start trong GDB: GDB sẽ tự động đặt một điểm dừng ẩn tại main và chạy qua tất cả các bước khởi tạo phức tạp phía trên để đưa bạn thẳng đến code của mình.
- Với lệnh starti: Bạn đang yêu cầu GDB dừng ngay tại bước số 2 (hàm _start), trước khi bất kỳ bước khởi tạo nào diễn ra.

> [!NOTE]
> Liên kết file runtime.o chứa
> 
> _start để vào file thực thi
> 
> Lệnh start: Chạy đến hàm main
> 
> Lệnh starti: Chạy đến hàm _start

# 3. Các trường hợp ngoại lệ

Không phải lúc nào cũng có main. Ví dụ:

- Lập trình nhúng/Hệ điều hành: Bạn phải tự viết hàm khởi tạo và nhảy thẳng vào code xử lý mà không qua thư viện chuẩn.
- Viết Assembly thuần: Bạn có thể chỉ định bất kỳ nhãn nào làm entry point cho linker, không nhất thiết phải đặt tên là main.

Tóm lại: main là điểm bắt đầu của logic lập trình viên, nhưng _start mới là điểm bắt đầu của tiến trình (process).