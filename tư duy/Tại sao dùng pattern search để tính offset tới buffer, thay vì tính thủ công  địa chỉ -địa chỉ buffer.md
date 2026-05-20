# Tại sao dùng pattern search để tính offset tới buffer, thay vì tính thủ công p/d địa chỉ -địa chỉ buffer??

Tại sao $rsp - buffer_addr cho kết quả sai?

Vì khi chương trình crash, ret đã chạy rồi.

Nhớ lại ret làm gì

ret =  pop RIP  
       tức là:  
       RIP = *RSP  
       RSP += 8       ← RSP đã dịch chuyển

Vậy tại thời điểm crash, RSP không trỏ vào return address nữa — nó đã nhảy qua 8 byte rồi.

Hình dung cụ thể
```text
Trước ret:  
┌─────────────────┐  
│ buffer          │ ← buffer_addr  
│ ...padding...   │  
│ return address  │ ← RSP đang ở đây  (offset = 72)  
└─────────────────┘  

Sau ret (lúc crash):  
┌─────────────────┐  
│ buffer          │ ← buffer_addr  
│ ...padding...   │  
│ return address  │ ← RSP đã qua đây rồi  
│ +8              │ ← RSP hiện tại ở đây  
└─────────────────┘

-Nên kết quả tính tay bị lệch 8

p/d $rsp - buffer_addr = 80   ← sai  
                                 thực ra offset = 80 - 8 = 72 ✅

-Nếu muốn tính tay đúng:

p/d $rsp - 8 - buffer_addr
```

Đó chính là vị trí return address trước khi ret pop nó ra.



Đúng — vì pattern search không bị ảnh hưởng bởi việc RSP đã dịch sau ret.

Pattern search không quan tâm RSP đang ở đâu, nó chỉ đọc giá trị tại RSP rồi tra ngược:
```text
*RSP = "aaaaaaag"  ← đoạn pattern nằm ở vị trí 72  
                         ↓  
output: "offset = 72"   ← đây là offset thật từ buffer đến return address

Còn tính tay $rsp - buffer_addr thì phải nhớ trừ thêm 8 — dễ sai nếu quên.
```

Tóm lại

|   |   |   |
|---|---|---|
|Cách|Kết quả|Lưu ý|
|pattern search $rsp|Luôn đúng|Dùng cái này|
|$rsp - buffer_addr|Lệch 8|Phải tự trừ 8|
|$rsp - 8 - buffer_addr|Đúng|Dễ quên bước trừ 8|

Trong thực tế làm pwn, pattern search là cách chuẩn vì nó tự xử lý hết — bạn chỉ việc lấy con số output ra dùng luôn.