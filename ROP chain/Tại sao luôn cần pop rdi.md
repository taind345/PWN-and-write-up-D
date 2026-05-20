> [!NOTE] hỏi
> 📌 TẠI SAO ROP x64 LUÔN CẦN "pop rdi; ret"?

### 1. KHÁC BIỆT CỐT LÕI GIỮA x86 VÀ x64
```text
   ┌────────────────────────────────────────────────────────────┐
   │  x86 (32-bit)          │  x64 (64-bit)                     │
   ├────────────────────────┼───────────────────────────────────┤
   │ Tham số lấy từ STACK   │Tham số lấy từ THANH GHI (RDI, RSI)│
   │ (push arg; call func)  │ (mov rdi, arg; call func)         │
   └────────────────────────┴───────────────────────────────────┘
```
 

### 2. HẬU QUẢ NẾU KHÔNG DÙNG POP RDI

   ❌ Payload sai (stack chỉ chứa địa chỉ):

      [system_addr] + [bin_sh_addr]

   ➔ Khi system() chạy, RDI chứa "rác" ➔ system(giá_trị_rác) ➔ SEGFAULT.

### 3. VAI TRÒ CỦA GADGET "pop rdi; ret"

   ➤ Hoạt động như một "CẦN CẨU" nhấc dữ liệu từ Stack lên Thanh ghi.

   ➤ Thứ tự thực thi:

	      1. ret vào pop_rdi.
	
	      2. pop rdi lấy giá trị đỉnh stack (địa chỉ "/bin/sh") gán vào RDI.
	
	      3. ret vào system() với RDI đã sẵn sàng.

### 4. PAYLOAD CHUẨN X64 (MINH HỌA)
```text
   ┌─────────────┬─────────────────────────────────┐
   │ Stack Layout│ Ý nghĩa                         │
   ├─────────────┼─────────────────────────────────┤
   │ buffer      │ 'A' * offset                    │
   │ pop_rdi     │ Địa chỉ gadget (0x401xxx)       │
   │ bin_sh_addr │ Dữ liệu cho pop (được đưa vào RDI)│
   │ system_addr │ Hàm cần gọi sau khi set RDI     │
   └─────────────┴─────────────────────────────────┘
```
  

### 5. GHI NHỚ NHANH

   - x86:  func + ret_addr + arg1 + arg2   (tất cả trên stack)

   - x64:  pop_rdi + arg1 + pop_rsi + arg2 + func   (mỗi tham số cần 1 gadget pop)