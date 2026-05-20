# Một số quy tắc căn bản khi phân tích

1. Xác định điểm bắt đầu – dùng start hoặc breakpoint ở đầu main.
2. Hiểu layout stack – quan sát rsp, rbp, và các giá trị xung quanh.
3. Đọc assembly – cần biết các lệnh cơ bản: mov, call, lea, cmp, jmp, add, sub. Dùng disas để xem toàn bộ hàm.
4. Theo dõi dữ liệu – dùng p, x để xem giá trị biến hoặc vùng nhớ.
5. Kiểm tra bảo vệ – dùng checksec (trong pwndbg gõ checksec) để biết có PIE, NX, canary, RELRO không.
6. Sử dụng vmmap – để biết vùng nhớ nào là code, stack, heap, libc.
7. Ghi chú lại địa chỉ – đặc biệt là địa chỉ các hàm, các vùng nhớ quan trọng.

# Các lệnh cơ bản trong pwndbg/GDB

### Di chuyển và chạy

- start – chạy chương trình và dừng ở main.
- run (hoặc r) – chạy (hoặc chạy lại) chương trình.
- continue (hoặc c) – tiếp tục chạy đến breakpoint tiếp theo.
- next (hoặc n) – chạy lệnh tiếp theo (không nhảy vào hàm con).
- step (hoặc s) – chạy lệnh tiếp theo, nhảy vào hàm nếu có.
- finish – chạy nốt hàm hiện tại rồi dừng.

### Breakpoint

- break *0x555555555358 – đặt breakpoint tại địa chỉ.
- break main – đặt breakpoint tại đầu hàm main.
- info breakpoints – xem các breakpoint đã đặt.
- delete – xóa breakpoint.

### Xem dữ liệu

- x/10x $rsp – xem 10 ô word (16 byte) từ stack (dạng hex).
- x/s $rdi – xem chuỗi tại địa chỉ trong rdi.
- p val – in giá trị biến val (nếu có symbol).
- p/x $rax – in thanh ghi rax dạng hex.

### Thông tin khác

- info registers – xem tất cả thanh ghi.
- disas – disassemble hàm hiện tại.
- disas main – disassemble hàm main.
- vmmap – xem bản đồ bộ nhớ (rất hữu ích để biết vùng code, stack, heap).
- search – tìm kiếm pattern trong bộ nhớ.

### Gợi ý với pwndbg

Pwndbg tự động hiển thị các phần REGISTERS, DISASM, STACK, BACKTRACE sau mỗi lần dừng. Bạn có thể tắt bớt bằng context hoặc context clear để chỉnh sửa.