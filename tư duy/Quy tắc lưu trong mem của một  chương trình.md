

```
├── 2. Tại sao biết win_variable nằm cạnh input[]?
│   ├── Dựa vào struct
│   │   ├── struct {
│   │   │   char input[63];
│   │   │   int win_variable;
│   │   │   }
│   │
│   ├── Quy tắc của C
│   │   ├── Các field trong struct nằm liên tiếp trong memory
│   │   └── Theo thứ tự khai báo
│   │
│   ├── Layout thực tế
│   │   ├── [input (63 bytes)]
│   │   ├── [padding (có thể có)]
│   │   └── [win_variable (4 bytes)]
│   │
│   ├── Ngoài ra chương trình còn in ra:
│   │   └── (&win_variable - &input)
│   │
│   └── Kết luận
│       └── Overflow input → ghi đè win_variable là chắc chắn
│
├── 3. Làm sao biết giá trị nào nằm trên stack?
│   ├── Nguyên tắc chung
│   │   ├── Local variables → nằm trên stack
│   │   ├── Function arguments → thường qua register + stack
│   │   └── Return address → luôn trên stack
│   │
│   ├── Trong chương trình này
│   │   ├── data (struct) → stack
│   │   ├── size → stack
│   │   ├── saved rbp → stack
│   │   └── return address → stack
│   │
│   ├── Cách xác định thực tế
│   │   ├── Cách 1: đọc code
│   │   │   └── biến local → stack
│   │   │
│   │   ├── Cách 2: dùng GDB
│   │   │   ├── info frame
│   │   │   ├── x/… $rsp
│   │   │   └── quan sát layout
│   │   │
│   │   └── Cách 3: chương trình đã dump sẵn
│   │       └── DUMP_STACK()
│   │
│   ├── Stack layout tổng quát
│   │   ├── input buffer
│   │   ├── win_variable
│   │   ├── các biến khác
│   │   ├── saved rbp
│   │   └── return address
│   │
│   └── Điều quan trọng
│       ├── Stack là vùng nhớ liên tục
│       └── Overflow sẽ ghi đè tuần tự từ dưới lên
│
└── Kết luận tổng thể
    ├── read() ghi trực tiếp vào địa chỉ bạn đưa
    ├── struct đảm bảo input và win_variable nằm cạnh nhau
    └── Stack layout có thể suy ra từ code + GDB + quy tắc C
```

└── Kết luận (trong stack)
 ├── Biến khai báo trước → địa chỉ cao hơn
 └── Biến khai báo sau → địa chỉ thấp hơn