Đúng — dùng chung 1 vùng stack duy nhất, nhưng mỗi hàm chiếm một stack frame riêng biệt trên đó.

Hình dung toàn bộ stack

địa chỉ thấp (stack kết thúc ở đây)
```text


┌──────────────────────────────────────┐  ← 0x7ffffffde000 (địa chỉ thấp hơn)  
│                                      │  
│      STACK FRAME CỦA FOO             │  
│                                      │  
│  Local variables của foo             │  ← RSP hiện tại (sau khi sub rsp)  
│  (được cấp phát ở đây)               │  
│                                      │  
├──────────────────────────────────────┤  
│  Saved RBP của foo                   │  ← RBP của foo (lưu RBP cũ của main)  
│  (8 byte - do push rbp)              │  
├──────────────────────────────────────┤  
│  Return address vào foo              │  ← do lệnh call tự động push  
│  (trỏ về lệnh tiếp theo trong main)  │  
├──────────────────────────────────────┤  
│                                      │  
│      STACK FRAME CỦA MAIN            │  
│                                      │  
│  Local variables của main            │  ← Đây là vùng nhớ của main  
│  (được cấp phát trước khi gọi foo)   │  
│                                      │  
├──────────────────────────────────────┤  
│  Saved RBP của main                  │  ← RBP của main  
│  (lưu RBP cũ của _start)             │  
├──────────────────────────────────────┤  
│  Return address vào main             │  ← do _start call main  
│(trỏ về _start hoặc __libc_start_main)│  
├──────────────────────────────────────┤  
│                                      │  
│      STACK FRAME CỦA _start          │  
│                                      │  
└──────────────────────────────────────┘  ← 0x7fffffff0000 (địa chỉ cao hơn)

địa chỉ cao (stack bắt đầu từ đây)

Tất cả đều nằm trong 1 vùng nhớ liên tục — chỉ là RSP dịch lên/xuống để phân chia.
```

### Diễn biến khi main gọi win

```text
main đang chạy:  
  RSP = 0x7ffe1000   ← đỉnh stack của main  

CALL win:
 push return_addr   → RSP = 0x7fffe0f8  
  push rbp           → RSP = 0x7fffe0f0  
  sub rsp, 0x20      → RSP = 0x7fffe0d0   ← đỉnh stack của win
  
win kết thúc (ret):  
  RSP trở về 0x7ffe1000   ← frame win biến mất  
  tiếp tục trong main
```
 

**Tại sao quan trọng trong pwn?**

Vì dùng chung stack, khi bạn overflow buffer trong main:
```text
[buffer main][saved RBP][return address] ← ghi đè thành địa chỉ win
```

Khi main ret → RSP trỏ vào return address bạn đã ghi đè → RIP nhảy thẳng vào win — dù main chưa bao giờ call win.

