![[Pasted image 20260520202919.png]]
![[Pasted image 20260520202938.png]]
#### Phân tích stack tại thời điểm ret của main

**Stack hiện tại**

RSP → 0x7ffd96d22fb8: 0x0000000000401249  ← return address = win+0  
      0x7ffd96d22fc0: 0x00007ffd96d23000  
      ...

RSP = 0x7ffd96d22fb8 → kiểm tra alignment:

0x7ffd96d22fb8 % 16 = 8   ← lệch 8, KHÔNG chia hết cho 16

**Diễn biến khi ret chạy**

ret = pop RIP:  
  RIP = *RSP = 0x401249    ← nhảy vào win+0  
  RSP += 8  
  RSP = 0x7ffd96d22fc0     ← RSP % 16 = 0 ✅

**Vấn đề xảy ra bên trong win**

win+0:  endbr64            ← RSP = 0x7ffd96d22fc0 (chia hết 16 ✅)  
win+4:  push rbp           → RSP -= 8 = 0x7ffd96d22fb8  (lệch 8 ❌)  
win+5:  mov rbp, rsp  
win+8:  lea rdi, ...  
win+f:  call 0x4010...     ← gặp call, RSP % 16 phải == 0  
                              nhưng RSP đang lệch 8 → CRASH

**Tại sao phải nhảy vào win+5?**

win+5:  mov rbp, rsp       ← bỏ qua push rbp  
win+8:  lea rdi, ...  
win+f:  call ...           ← RSP = 0x7ffd96d22fc0 (chia hết 16 ✅)

**Bỏ qua push rbp → RSP không bị trừ 8 → giữ nguyên alignment.**

**Tóm lại flow đúng**

main ret  
  → RSP += 8 = 0x7ffd96d22fc0  (% 16 == 0 ✅)  
  → RIP = win+5                 (bỏ qua push rbp)  
  → bên trong win gặp call      → RSP vẫn % 16 == 0 ✅  → không crash

|   |   |   |
|---|---|---|
|Nhảy vào|RSP trước call bên trong win|Kết quả|
|win+0|0x7ffd96d22fb8 (lệch 8)|❌ crash|
|win+5|0x7ffd96d22fc0 (chia hết 16)|✅ ok|