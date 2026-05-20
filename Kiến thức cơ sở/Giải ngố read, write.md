```text
Giải thích read() vs write() (không bị “ngược” nếu hiểu đúng chiều dữ liệu)
├── Bản chất chung
│   ├── Cả hai đều làm việc với:
│   │   ├── file descriptor (fd)
│   │   └── vùng nhớ (buffer)
│   └── Khác nhau ở hướng dữ liệu
│
├── read()
│   ├── Cú pháp:
│   │   └── read(fd, buf, size)
│   │
│   ├── Hướng dữ liệu:
│   │   └── fd → buf
│   │
│   ├── Nghĩa là:
│   │   ├── đọc từ nguồn bên ngoài (fd)
│   │   └── ghi vào memory (buf)
│   │
│   └── Ví dụ:
│       └── read(0, buf, 10)
│           └── stdin → buf
│
├── write()
│   ├── Cú pháp:
│   │   └── write(fd, buf, size)
│   │
│   ├── Hướng dữ liệu:
│   │   └── buf → fd
│   │
│   ├── Nghĩa là:
│   │   ├── đọc dữ liệu từ memory (buf)
│   │   └── ghi ra bên ngoài (fd)
│   │
│   └── Ví dụ:
│       └── write(1, buf, 10)
│           └── buf → stdout
│
├── Tại sao bạn thấy “ngược”
│   ├── Vì:
│   │   ├── read(): ghi vào buf
│   │   └── write(): đọc từ buf
│   │
│   └── Nhưng thực ra:
│       └── buf luôn là “memory của bạn”
│
├── Cách nhớ đúng
│   ├── read
│   │   └── “đọc từ ngoài vào trong”
│   │
│   └── write
│       └── “ghi từ trong ra ngoài”
│
├── So sánh trực quan
│   ├── read()
│   │   └── [stdin/file] ───▶ [memory]
│   │
│   └── write()
│       └── [memory] ───▶ [stdout/file]
│
├── Áp dụng vào code exploit
│   ├── read()
│   │   └── bạn control input → ghi vào stack
│   │
│   └── write()
│       └── chương trình in dữ liệu từ memory ra ngoài
│
└── Kết luận
    ├── Đúng: write() đọc dữ liệu từ địa chỉ truyền vào
    ├── Nhưng không “ngược”, chỉ là chiều dữ liệu khác
    └── read = vào, write = ra
```
