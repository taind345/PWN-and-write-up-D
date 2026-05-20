```text
ROP_EXPLOITABILITY_INDICATORS (Dấu hiệu nhận biết khả năng khai thác ROP)
│
├── 1. LỖ HỔNG BỘ NHỚ (ĐIỀU KIỆN CẦN)
│   ├── 1.1. Buffer Overflow (Tràn bộ đệm)
│   │   ├── Ghi đè được Return Address trên stack
│   │   └── Kiểm soát được RIP (Instruction Pointer)
│   │
│   ├── 1.2. Format String Bug (Lỗi chuỗi định dạng)
│   │   ├── Có thể ghi đè GOT (Global Offset Table)
│   │   └── Hoặc leak địa chỉ để vượt qua ASLR/PIE
│   │
│   ├── 1.3. Use-After-Free / Heap Overflow
│   │   └── Có thể ghi đè con trỏ hàm hoặc vtable (kết hợp ROP trên heap)
│   │
│   └── 1.4. SEH Overwrite (Windows)
│       └── Ghi đè bộ xử lý ngoại lệ cấu trúc
│
├── 2. CƠ CHẾ BẢO VỆ HIỆN TẠI (ẢNH HƯỞNG ĐẾN ĐỘ KHÓ)
│   ├── 2.1. NX / DEP (Non-Executable Stack) = BẮT BUỘC CÓ ĐỂ DÙNG ROP
│   │   ├── Nếu NX TẮT → Dùng shellcode trực tiếp (đơn giản hơn ROP)
│   │   └── Nếu NX BẬT → ROP là lựa chọn hàng đầu ✓
│   │
│   ├── 2.2. ASLR (Address Space Layout Randomization)
│   │   ├── ASLR TẮT → Địa chỉ tĩnh, dễ dàng hardcode gadget ✓
│   │   └── ASLR BẬT → Cần leak địa chỉ (vd: puts(GOT) → tính libc base)
│   │
│   ├── 2.3. PIE (Position Independent Executable)
│   │   ├── PIE TẮT → Địa chỉ binary cố định, gadget trong binary luôn có sẵn ✓
│   │   └── PIE BẬT → Cần leak địa chỉ code section của chính binary
│   │
│   ├── 2.4. Stack Canary
│   │   ├── Có Canary → Phải leak hoặc brute-force trước khi ghi đè return address
│   │   └── Không Canary → Ghi đè trực tiếp ✓
│   │
│   └── 2.5. FORTIFY_SOURCE / RELRO
│       ├── Full RELRO → Không ghi đè được GOT (phải dùng hook khác như __malloc_hook)
│       └── Partial RELRO → Có thể ghi đè GOT để chiếm quyền điều khiển
│
├── 3. SỰ PHONG PHÚ CỦA GADGET (ĐIỀU KIỆN ĐỦ)
│   ├── 3.1. Kích thước binary / thư viện
│   │   ├── Binary lớn, nhiều code → Nhiều gadget hữu ích ✓
│   │   └── Binary nhỏ, tĩnh → Ít gadget, có thể phải dùng kỹ thuật nâng cao (SROP, ret2csu)
│   │
│   ├── 3.2. Các gadget tối thiểu cần có
│   │   ├── [BẮT BUỘC] pop rdi; ret (hoặc gadget điều khiển tham số đầu tiên)
│   │   ├── [TÙY CHỌN] pop rsi; pop rdx; ret (nếu cần nhiều tham số)
│   │   ├── [BẮT BUỘC] syscall / int 0x80 (để gọi execve nếu không có libc)
│   │   └── [HỮU ÍCH] leave; ret (để stack pivot)
│   │
│   └── 3.3. Sự tồn tại của các hàm hỗ trợ trong PLT/GOT
│       ├── Có puts/printf@plt → Leak libc dễ dàng ✓
│       ├── Có read/write@plt → Ghi dữ liệu vào bộ nhớ tùy ý ✓
│       └── Có system@plt → Quá dễ, chỉ cần setup RDI là xong ✓
│
├── 4. DẤU HIỆU TỪ DEBUGGER (GDB)
│   ├── 4.1. Chạy `checksec ./binary`
│   │   ├── NX enabled   → Cần ROP
│   │   ├── No PIE       → Gadget địa chỉ cố định
│   │   └── No Canary    → Ghi đè trực tiếp không cần leak
│   │
│   ├── 4.2. Tìm offset bằng pattern (cyclic)
│   │   └── Xác định chính xác vị trí ghi đè RIP → Có thể kiểm soát luồng thực thi
│   │
│   └── 4.3. Dùng ROPgadget / Ropper
│       ├── Nếu tìm thấy `pop rdi; ret` → Khả thi cao ✓
│       └── Nếu không tìm thấy gadget điều khiển tham số → Cần kỹ thuật cao hơn (Ret2csu)
│
└── 5. TỔNG KẾT NHANH (CHECKLIST TRƯỚC KHI KHAI THÁC)
    ┌─────────────────────────────────────────────────────────────────┐
    │ ☑ Có lỗi tràn bộ đệm ghi đè được RIP?                           │
    │ ☑ NX được bật? (Nếu không, cân nhắc dùng shellcode)             │
    │ ☑ Có gadget `pop rdi`?                                          │
    │ ☑ Biết địa chỉ của một vùng nhớ ghi được (.bss, .data)?         │
    │ ☑ Có hàm leak (puts, printf) để vượt ASLR nếu cần?              │
    └─────────────────────────────────────────────────────────────────┘
```
