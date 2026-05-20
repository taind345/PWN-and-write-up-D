```text
ROP_DATA_STORAGE_STRATEGY (Chiến lược lưu trữ dữ liệu trong ROP)
│
├── 1. VẤN ĐỀ: THIẾU CHUỖI "/bin/sh" SẴN TRONG BINARY
│   └── Cần tạo chuỗi trong bộ nhớ trước khi gọi execve/system
│
├── 2. TẠI SAO KHÔNG ĐẶT TRÊN STACK?
│   ├── 2.1. ASLR (Address Space Layout Randomization)
│   │   ├── Địa chỉ Stack thay đổi mỗi lần chạy
│   │   └── Không thể hardcode địa chỉ trả về cho RDI
│   │
│   ├── 2.2. Stack Noise (Nhiễu ngăn xếp)
│   │   ├── Lệnh push/pop trong ROP chain làm xê dịch RSP
│   │   └── Kernel có thể ghi đè vùng stack khi syscall
│   │
│   └── 2.3. Khó kiểm soát vị trí chính xác
│       └── Offset từ buffer đến chuỗi có thể thay đổi
│
├── 3. GIẢI PHÁP: SỬ DỤNG RW_SECTION (.bss / .data)
│   ├── 3.1. Đặc điểm của .bss
│   │   ├── Địa chỉ TĨNH (cố định) → Không bị ảnh hưởng bởi ASLR (nếu PIE tắt)
│   │   ├── Quyền READ | WRITE → Có thể ghi dữ liệu vào
│   │   └── Nằm xa Stack → Không bị va chạm với ROP chain
│   │
│   ├── 3.2. Công cụ ghi dữ liệu: gets() hoặc read()
│   │   ├── gets(rw_section) → Nhận input từ stdin ghi vào địa chỉ mục tiêu
│   │   └── Lý do dùng gets: Chỉ cần 1 tham số (RDI) → Đơn giản
│   │
│   └── 3.3. Quy trình 2 giai đoạn
│       ├── GĐ1 (Write-What-Where): ROP gọi gets(rw_section) → Gửi "/bin/sh\x00"
│       └── GĐ2 (Execute): ROP trỏ RDI = rw_section → gọi execve
│
├── 4. TẠI SAO DÙNG execve() THAY VÌ system()?
│   ├── 4.1. system() phụ thuộc libc
│   │   ├── Cần leak địa chỉ libc (ASLR)
│   │   └── Cần có PLT/GOT của system trong binary
│   │
│   ├── 4.2. execve() là SYSCALL trực tiếp
│   │   ├── Chỉ cần gadget `syscall` và điều khiển thanh ghi
│   │   ├── Số syscall: RAX = 59 (x86_64)
│   │   └── Tham số: RDI = path, RSI = argv, RDX = envp
│   │
│   └── 4.3. Ưu điểm của execve
│       ├── Hoạt động ngay cả khi không có libc leak
│       ├── Hoạt động với binary tĩnh (static linked)
│       └── Không cần setup stack cho con trỏ argv
│
└── 5. TÓM TẮT SƠ ĐỒ PAYLOAD (VISUAL)
    ┌─────────────────────────────────────────────────────────────┐
    │ [Padding đến RIP]                                           │
    │ [pop rdi] → [rw_section] → [gets@plt]        ← GĐ1: Ghi file│
    │ [pop rdi] → [rw_section]                     ← GĐ2: Set args│
    │ [pop rsi] → [0]                                             │
    │ [pop rdx] → [0]                                             │
    │ [pop rax] → [59]                                            │ 
    │ [syscall]                                 ← Trigger execve  │
    └─────────────────────────────────────────────────────────────┘
```

> [!NOTE] note
> Rdi: lưu địa chỉ chứa cái đối số
> --> chứ ko phải lưu trực tiếp giá trị đối số

![[Pasted image 20260520214516.png]]


![[Pasted image 20260520214541.png]]


