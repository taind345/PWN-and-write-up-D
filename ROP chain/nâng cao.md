### 1. Kỹ thuật ret2csu (Universal Gadget trong x64)

Đây là một kỹ thuật bắt buộc phải biết khi làm việc với file binary 64-bit.

Vấn đề: Trong x64, để gọi hàm execve("/bin/sh", 0, 0) bạn cần kiểm soát 3 thanh ghi rdi, rsi, rdx. Tìm gadget pop rdx; ret trong binary nhỏ (được strip) là cực kỳ khó, thậm chí không có.

Giải pháp: Hầu hết mọi chương trình C được biên dịch với glibc đều chứa một hàm ẩn tên __libc_csu_init. Trong hàm này có 2 đoạn code mà cộng đồng gọi là "gadget vũ trụ" vì nó cho phép bạn kiểm soát rdi, rsi, và đặc biệt là rdx (một thanh ghi tham số thứ 3 rất hiếm gadget).

Cách nó hoạt động (đoạn code giả):

```assembly

; Gadget 1 (pop rbx, rbp, r12, r13, r14, r15)  
pop     rbx  
pop     rbp  
pop     r12  
pop     r13  
pop     r14  
pop     r15  
retn

; Gadget 2 (mov rdx, r13 ; ... call qword [r12+rbx*8])  
mov     rdx, r13       ; -> Đây chính là điều chúng ta cần! Lấy rdx từ r13  
mov     rsi, r14  
mov     edi, r15d  
call    qword [r12+rbx*8] ; Gọi hàm trỏ bởi r12
```
Ứng dụng thực tế:

1. Dùng Gadget 1 để ghi giá trị "/bin/sh" vào r15 (rdi), 0x0 vào r14 (rsi), và 0x0 vào r13 (rdx).
2. Sắp xếp rbx = 0, r12 = địa chỉ của hàm cần gọi (ví dụ: execve).
3. Nhảy vào Gadget 2. Nó sẽ set đủ 3 thanh ghi và gọi hàm.
### 2. Stack Pivot (Chuyển hướng Stack)

Vấn đề: Giả sử lỗi tràn bộ đệm rất nhỏ, bạn chỉ ghi đè được đúng 8 byte (đủ cho địa chỉ trả về) nhưng không đủ không gian để viết cả một ROP chain dài 100 byte phía sau. Lúc này, bạn cần dời stack đến một nơi khác mà bạn kiểm soát được.

Kỹ thuật:

Bạn tìm một gadget có dạng pop rsp; ret hoặc leave; ret.

- leave; ret: Đây là gadget vàng. leave tương đương với mov rsp, rbp; pop rbp.
- Kịch bản: Bạn kiểm soát được thanh ghi rbp (Base Pointer). Bạn trỏ rbp vào vùng nhớ bạn đã ghi dữ liệu (ví dụ: heap hoặc .bss).
- Hành động: Khi hàm lỗi kết thúc, nó thực thi leave, stack pointer rsp sẽ được chuyển đến vùng nhớ mới đó. Lúc này bạn có vô hạn không gian để chạy ROP Chain.

### 3. SROP (Sigreturn Oriented Programming)

Đây là kỹ thuật mạnh nhất nhưng cũng kén tình huống. Nó được sử dụng khi bạn không có gadget pop rax hoặc syscall để gọi execve.

Nguyên lý:

Khi kernel gửi tín hiệu (signal) đến chương trình, nó tạm dừng luồng thực thi và lưu toàn bộ trạng thái của CPU (tất cả các thanh ghi) vào một cấu trúc trên stack gọi là sigcontext. Khi kết thúc signal handler, kernel gọi system call rt_sigreturn (syscall number 15) để khôi phục lại toàn bộ trạng thái này.

Nếu bạn có thể giả mạo một sigcontext trên stack và sau đó gọi syscall sigreturn, bạn có thể set một lúc tất cả các thanh ghi (rax, rdi, rsi, rdx, rip) về bất kỳ giá trị nào bạn muốn.

Cách thực hiện:

1. Chỉ cần một gadget mov eax, 0xf; syscall (hoặc gadget pop rax đơn giản).
2. Viết payload giả mạo sigcontext lên stack.
3. Thiết lập rax = 0xf và syscall.
4. Kết quả: RIP nhảy đến execve, RDI trỏ đến "/bin/sh". Chỉ với 2 gadget nhỏ, bạn thay thế được cả tá gadget pop thông thường.

### 🧠 Mở rộng thêm: Khai thác Format String để Leak ASLR

Khi học ROP nâng cao, bạn sẽ thấy mình luôn cần một địa chỉ rò rỉ (leak). Nếu không có leak, bạn không thể tính được địa chỉ libc hay địa chỉ gadget vì ASLR.

Một bài tập hay để luyện tập là: Format String Bug -> Leak libc -> ROP Chain.

Ví dụ: Dùng %p hoặc %s để đọc một địa chỉ __libc_start_main từ stack, tính ra base của libc, sau đó cộng với offset để có được địa chỉ của gadget pop rdi và system.

### 📝 Gợi ý luyện tập thực hành

Nếu bạn muốn tự tay làm, đây là các bài tập có độ khó tăng dần từ dễ đến khó trên nền tảng [pwnable.tw](https://pwnable.tw/) hoặc pwn.college:

1. Start / ROP ([pwnable.tw](https://pwnable.tw/)): Bài ROP cơ bản x86.
2. Return to csu ([pwnable.tw](https://pwnable.tw/) - seethefile): Bài tập kinh điển về ret2csu x64.
3. SROP ([pwnable.tw](https://pwnable.tw/) - seethefile cũng có thể dùng SROP, hoặc bài SROP riêng).

Bạn muốn mình đi sâu hơn vào kỹ thuật nào trong 3 kỹ thuật trên không? Hay bạn muốn xem một ví dụ giải CTF mẫu từ đầu đến cuối (từ lúc có file binary đến lúc chiếm được shell) để thấy bức tranh tổng thể?

