```text
Vai trò các thanh ghi (x86-64)
├── Nhóm điều khiển luồng chương trình
│   ├── RIP (Instruction Pointer)
│   │   └── Chứa địa chỉ lệnh hiện tại đang thực thi
│   │
│   ├── RSP (Stack Pointer)
│   │   └── Trỏ tới đỉnh stack (top of stack)
│   │
│   └── RBP (Base Pointer)
│       └── Mốc cố định của stack frame hiện tại
│
├── Nhóm truyền tham số (calling convention - System V AMD64)
│   ├── RDI → arg1
│   ├── RSI → arg2
│   ├── RDX → arg3
│   ├── RCX → arg4
│   ├── R8  → arg5
│   └── R9  → arg6
│
├── Giá trị trả về
│   └── RAX
│       └── Chứa return value của function
│
├── Nhóm general-purpose
│   ├── RAX
│   │   └── accumulator (tính toán, syscall)
│   │
│   ├── RBX
│   │   └── callee-saved (phải giữ nguyên qua function)
│   │
│   ├── RCX
│   │   └── counter (loop, shift)
│   │
│   ├── RDX
│   │   └── data register (chia, nhân)
│   │
│   ├── RSI
│   │   └── source index (copy, string ops)
│   │
│   ├── RDI
│   │   └── destination index
│   │
│   ├── R8 → R15
│   │   └── thanh ghi mở rộng
│
├── Caller vs Callee saved
│   ├── Caller-saved (có thể bị overwrite)
│   │   ├── RAX, RCX, RDX, RSI, RDI, R8–R11
│   │
│   └── Callee-saved (phải restore)
│       ├── RBX, RBP, R12–R15
│
├── Thanh ghi trạng thái
│   └── EFLAGS
│       ├── ZF (zero)
│       ├── CF (carry)
│       ├── SF (sign)
│       └── OF (overflow)
│
├── Liên hệ với exploit
│   ├── RIP → control flow (mục tiêu chính)
│   ├── RSP → pivot stack
│   ├── RBP → định vị local variable
│   └── RDI/RSI/RDX → control argument khi gọi hàm
│
└── Kết luận
    ├── Registers = state của CPU tại runtime
    ├── Quan trọng nhất khi exploit:
    │   ├── RIP
    │   ├── RSP
    │   └── RDI (truyền tham số)
    └── Hiểu register → hiểu cách chương trình thực thi
```
