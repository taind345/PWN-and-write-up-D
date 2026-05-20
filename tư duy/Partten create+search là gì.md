> [!NOTE] Hỏi
>  van chua hieu co che cua pattern search.search o day la search cai gi?

# Cơ chế của pattern search

### Trước tiên — pattern create tạo ra cái gì?
```gdb
gef➤  pattern create 32  
Aaaaaaaabaaaaaaacaaaaaaadaaaaaaae
```


Đây là chuỗi được thiết kế đặc biệt: mỗi đoạn 8 byte liên tiếp là duy nhất, không đoạn nào giống đoạn nào.

aaaaaaaab  ← đoạn 1  
aaaaaaac   ← đoạn 2  
aaaaaaad   ← đoạn 3  
...

### Khi làm tràn buffer — điều gì xảy ra?

Pattern ghi đè toàn bộ stack:
```text
┌─────────────────┐  
│ aaaaaaaab       │ ← byte 0-7    (buffer)  
│ aaaaaaac        │ ← byte 8-15  
│ aaaaaaad        │ ← byte 16-23  
│ aaaaaaae        │ ← byte 24-31  
│ aaaaaaaf        │ ← byte 32-39  (saved RBP)  
│ aaaaaaag        │ ← byte 40-47  ← return address bị ghi đè bởi đoạn này  
└─────────────────┘
```

### **Khi ret thực thi:**
```assembly
RIP = 0x6161616161616167   ← chính là "aaaaaaag" dưới dạng hex
```


### pattern search thực ra làm gì?
```text
gef➤  pattern search $rsp
```

GEF đọc giá trị đang nằm trong RSP — ví dụ 0x6161616161616167 — rồi tra ngược vào bảng pattern xem đoạn đó nằm ở vị trí thứ mấy trong chuỗi ban đầu.
```text
"aaaaaaag" nằm ở vị trí byte thứ 40  
                        ↓  
                   offset = 40
```


**Tức là search ở đây = tra cứu vị trí, không phải tìm kiếm trong bộ nhớ.**

### Hình dung đơn giản nhất

Giống như bạn in số trang vào từng tờ giấy, rồi xé lộn xộn. Khi nhặt được 1 tờ lên, bạn đọc số trang → biết ngay tờ đó ở vị trí thứ mấy — không cần lật từ đầu tìm.

Pattern hoạt động y hệt vậy: mỗi đoạn 8 byte tự mang thông tin về vị trí của nó.

Tóm lại
```text
pattern create  →  tạo chuỗi mỗi đoạn 8 byte unique  
     ↓  
làm tràn buffer →  return address bị ghi đè bởi 1 đoạn nào đó  
     ↓  
crash, RIP/RSP chứa đoạn pattern đó  
     ↓  
pattern search  →  đọc giá trị trong RIP/RSP, tra ngược ra vị trí  
     ↓  
"offset = 40"   →  cần 40 byte padding trước khi ghi đè return address
```


