Dưới đây là bản ghi chú tổng hợp ngắn gọn về hai vấn đề bạn vừa hỏi: **cơ chế lệnh `ret`** và **kích thước địa chỉ trên stack trong x86-64**.

```text

┌─────────────────────────────────────────────────────────────────────┐
│  📌 NOTE: CƠ CHẾ LỆNH ret & KÍCH THƯỚC ĐỊA CHỈ TRÊN STACK (x86-64)  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. LỆNH ret HOẠT ĐỘNG NHƯ THẾ NÀO?                                 │
│     ─────────────────────────────────────────────────────────────── │
│     • ret ≡ POP RIP  (lệnh logic, không tồn tại thực)               │
│                                                                     │
│     Quy trình:                                                      │
│       ① RIP ← [RSP]   // Đọc 8 byte tại đỉnh stack vào RIP          │
│       ② RSP ← RSP + 8 // Điều chỉnh stack pointer lên 8 byte        │
│                                                                     │
│     → Luôn pop đúng 8 byte đầu tiên tính từ RSP.                    │
│                                                                     │
│  2. ĐỊA CHỈ 64-BIT CHIẾM BAO NHIÊU BYTE TRÊN STACK?                 │
│     ─────────────────────────────────────────────────────────────── │
│     • Một địa chỉ 64-bit = 8 byte (64 bit / 8 = 8 byte)             │
│     • Dù thực tế chỉ dùng 48 bit cho địa chỉ ảo, vẫn lưu đủ 64 bit. │
│     • Mỗi lần push/pop đều thao tác trên 8 byte.                    │
│                                                                     │
│  3. HỆ QUẢ TRONG ROP CHAIN                                          │
│     ─────────────────────────────────────────────────────────────── │
│     • Mỗi gadget/dữ liệu trong payload cách nhau 8 byte.            │
│     • Dùng p64() để đóng gói địa chỉ.                               │
│     • Padding đến return address phải là bội số của 8 byte.         │
│                                                                     │
│  🔍 VÍ DỤ MINH HỌA                                                  │
│     ─────────────────────────────────────────────────────────────── │
│     Stack trước ret:          Stack sau ret:                        │
│     ┌──────────────┐          ┌──────────────┐                      │
│     │ 0x401234     │← RSP     │ 0xdeadbeef   │← RSP (đã +8)         │
│     ├──────────────┤          ├──────────────┤                      │
│     │ 0xdeadbeef   │          │    ...       │                      │
│     └──────────────┘          └──────────────┘                      │
│     RIP = 0x401234                                                  │
│                                                                     │
│  📝 GHI NHỚ NHANH:                                                  │
│     • x86: ret = pop eip (4 byte)                                   │
│     • x64: ret = pop rip (8 byte)                                   │
│     • Không có lệnh "pop rip" thật, chỉ có ret làm việc đó.         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

```

> [!NOTE] note
> Rsp là địa chỉ bắt đầu lưu 8 byte đó

```text
         Stack (mỗi ô là 8 byte - QWORD)  
┌─────────────────────┬──────────────────────┐  
│ 0x7ffffffde000      │ 0x0000000000000000   │ ← Slot / QWORD 1  
├─────────────────────┼──────────────────────┤  
│ 0x7ffffffde008      │ 0x0000000000401234   │ ← Slot / QWORD 2 (Return Address)  
├─────────────────────┼──────────────────────┤  
│ 0x7ffffffde010      │ 0x00007ffff7e5c2b0   │ ← Slot / QWORD 3  
└─────────────────────┴──────────────────────┘
```


📝 Tóm gọn vào Note ôn tập

```text
┌─────────────────────────────────────────────────────────────────────┐  
│  📌 THUẬT NGỮ CHO "1 TẦNG 8 BYTE" TRÊN STACK                        │  
├─────────────────────────────────────────────────────────────────────┤  
│  • Tên chuẩn trong Assembly: QWORD (Quadword - 64-bit).             │  
│  • Tên giao tiếp thường dùng: STACK SLOT.                           │  
│  • Không có tên chính thức như "Stack Level".                       │  
└─────────────────────────────────────────────────────────────────────┘
```
