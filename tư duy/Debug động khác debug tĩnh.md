

```
Ghi chú Ôn tập Pwn: Phân bổ Bộ nhớ & Sai lệch Môi trường (Environment Shift)
├── 1. Quy tắc sử dụng Địa chỉ trong Khai thác
│   ├── Vùng nhớ Tĩnh (.text, .bss, .data)
│   │   ├── Chứa: Mã lệnh (gadget), hàm (main, puts), biến toàn cục.
│   │   ├── Đặc điểm: Vị trí cố định (nếu tắt PIE).
│   │   └── Quy tắc: SỬ DỤNG ĐỊA CHỈ TUYỆT ĐỐI (Hardcode, VD: 0x401014).
│   └── Vùng nhớ Động (Stack, Heap)
│       ├── Chứa: Biến cục bộ, Buffer input, Return Address.
│       ├── Đặc điểm: Luôn xê dịch, ngay cả khi đã tắt ASLR.(tắt aslr thì nó lệch khi gdb động và tĩnh thôi)
│       │   --> mỗi lần gdb động thì nó sẽ cho địa chỉ giống nhau , khi tắt aslr
│       └── Quy tắc: CHỈ SỬ DỤNG OFFSET hoặc THANH GHI (ROP). Tuyệt đối KHÔNG hardcode địa chỉ (0x7fff...).
│
├── 2. Biến Môi trường (Environment Variables)
│   ├── Bản chất: Cặp giá trị (VD: USER=taki, PWD=...) do OS nạp vào tiến trình lúc khởi chạy.
│   └── Vị trí: Chiếm giữ vị trí cao nhất trên đỉnh Stack.
│
└── 3. Hiện tượng Sai lệch Môi trường (Environment Shift)
    ├── Cơ chế hoạt động
    │   └── Biến môi trường càng lớn/nhiều -> Càng tạo lực ép đẩy khối dữ liệu bên dưới (Buffer, Return Address) tụt xuống địa chỉ thấp hơn.
    ├── Nghịch lý GDB vs Pwntools
    │   ├── Debug bằng GDB: Môi trường "vô trùng", biến môi trường ít -> Đo được địa chỉ Stack ở vị trí A.
    │   ├── Chạy bằng Python: Kế thừa toàn bộ biến môi trường từ Terminal (rất nặng) -> Stack bị ép đẩy xuống vị trí B.
    │   └── Hậu quả: Địa chỉ lấy từ GDB mang vào Exploit Script sẽ trỏ vào vùng nhớ rác -> Lỗi SIGSEGV.
    └── Giải pháp khắc phục
        └── Ép đồng bộ môi trường trống trong script: p = process('./bof5', env={}, aslr=False)
```


