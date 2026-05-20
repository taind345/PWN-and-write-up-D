

## 1. Heap là gì?

Heap là vùng nhớ dùng để cấp phát động trong chương trình (C/C++). Các hàm như malloc, calloc, realloc và free làm việc trên heap. Khác với stack (tự động quản lý theo LIFO), heap cho phép cấp phát và giải phóng theo ý muốn, do đó việc quản lý phức tạp hơn và thường tiềm ẩn nhiều lỗ hổng.

Trong CTF, mục tiêu khai thác heap thường là:

- Ghi đè lên con trỏ hàm (như __free_hook, malloc_hook) để giành quyền điều khiển luồng thực thi.
- Thay đổi dữ liệu nhạy cảm, hoặc thực hiện arbitrary write/read.

## 2. Kiến thức căn bản cần biết

2.1. Cấu trúc chunk (vùng nhớ được cấp phát)

Mỗi lần malloc(size) trả về một con trỏ đến vùng dữ liệu. Ngay trước vùng dữ liệu đó có một header gọi là chunk metadata (thường 16 byte trong 64-bit):

text

    chunk  
    +-------------------+ <-- chunk pointer (mem)  
    |   prev_size       | (nếu chunk trước free)  
    +-------------------+  
    |   size            | (bao gồm 3 bit flag: PREV_INUSE, IS_MMAPPED,     NON_MAIN_ARENA)  
    +-------------------+ <-- user data (returned by malloc)  
    |   user data       |  
    |   ...             |  
    +-------------------+

- size: kích thước chunk (luôn là bội số của 16, 3 bit cuối dùng làm flag).
- PREV_INUSE (bit 0): nếu bằng 1, chunk liền trước đang được sử dụng; nếu 0, chunk trước đã free và prev_size chứa kích thước của nó.
- Khi chunk được free, vùng user data được tái sử dụng để lưu các con trỏ (fd, bk) cho các bin.

### 2.2. Các bin (danh sách quản lý chunk free)

Sau khi free, chunk không được trả về OS ngay mà được đưa vào các bin để tái sử dụng. Các bin quan trọng:

- tcache (thread caching) – từ glibc 2.26 trở đi: mỗi kích thước có một singly linked list, tối đa 7 chunk. Tcache không kiểm tra nhiều, dễ khai thác.
- fastbins – các chunk nhỏ (<= 0x80 trên 64-bit, tùy glibc). Dùng singly linked list, không kiểm tra lỗi double free ngay lập tức.
- unsorted bin – nơi chứa chunk vừa free, trước khi được phân loại vào small/large bins. Là double linked list.
- small bins và large bins – quản lý chunk theo kích thước, double linked list.

### 2.3. Một số kiểm tra an toàn (security checks)

Glibc có các kiểm tra để phát hiện tấn công heap, như:

- Double free detection (trừ fastbins và tcache có thể bị lừa).
- Corrupted size vs prev_size.
- Chunk overlapping.
- Safe linking (glibc 2.32+): mã hóa con trỏ fd/bk trong tcache/fastbins.

## 3. Các kỹ thuật khai thác heap cơ bản (thường gặp trong CTF)

Dưới đây là một số kỹ thuật phổ biến, mỗi kỹ thuật thường đi kèm một bài CTF cụ thể.

### 3.1. Tcache poisoning

Nguyên lý: Tcache dùng singly linked list, không kiểm tra con trỏ fd có hợp lệ không. Nếu ta có thể ghi đè fd của một chunk trong tcache, lần malloc tiếp theo sẽ trả về địa chỉ ta mong muốn (thường là vùng chứa hook).

Điều kiện: Có lỗi ghi đè heap (heap overflow, use-after-free, double free) để sửa fd.

Ví dụ:

1. Free hai chunk cùng size vào tcache.
2. Dùng lỗi ghi đè sửa fd của chunk đầu tiên thành địa chỉ target (ví dụ __free_hook).
3. malloc hai lần: lần đầu lấy chunk bị sửa fd (chunk đó sẽ bị loại khỏi list), lần thứ hai lấy target (vì fd trỏ tới đó).

### 3.2. Fastbin dup (double free)

Fastbins không kiểm tra double free ngay. Ta có thể free cùng một chunk hai lần, tạo vòng lặp, sau đó ghi đè fd để lấy chunk tại vị trí bất kỳ.

Các bước:

1. Free chunk A vào fastbin.
2. Free chunk B (cùng size) vào fastbin.
3. Free lại chunk A → lúc này fastbin có A → B → A.
4. malloc lần 1: ra A.
5. malloc lần 2: ra B.
6. malloc lần 3: ra A lần nữa, lúc này ta có hai con trỏ trỏ đến cùng vùng nhớ A.
7. Ghi đè fd của A (trong fastbin) bằng địa chỉ target.
8. malloc tiếp theo sẽ trả về target.

### 3.3. Unsorted bin attack

Khi một chunk được free vào unsorted bin, nó sẽ để lại con trỏ bk trỏ đến main_arena (hoặc arena). Nếu ta ghi đè được bk của chunk đó, sau đó malloc một chunk có kích thước lớn hơn, glibc sẽ ghi đè giá trị tại địa chỉ bk + 0x10 thành địa chỉ của arena.

Kỹ thuật này thường dùng để ghi một giá trị lớn (arena address) vào một vị trí bất kỳ, ví dụ để thay đổi global_max_fast hoặc dùng trong House of Orange.

### 3.4. House of Force (old)

Khai thác lỗi overflow trên top chunk để thay đổi top chunk size, sau đó malloc một kích thước âm hoặc rất lớn để đưa top chunk đến vị trí bất kỳ (như hook). Tuy nhiên kỹ thuật này không hoạt động trên glibc mới do kiểm tra chặt chẽ.

### 3.5. House of Orange

Kỹ thuật tạo ra unsorted bin mà không cần free, bằng cách làm top chunk không đủ lớn để đáp ứng malloc, khiến glibc gọi sysmalloc và free top chunk cũ vào unsorted bin. Kết hợp với unsorted bin attack và ghi đè _IO_list_all để khai thác File Stream.

### 3.6. Ghi đè hook (__free_hook, __malloc_hook)

Thường là mục tiêu cuối cùng: ghi địa chỉ hàm system (hoặc one gadget) vào hook. Sau đó gọi free hoặc malloc tương ứng để kích hoạt. Ví dụ: ghi system vào __free_hook, rồi free một chunk chứa string /bin/sh.

## 4. Luồng khai thác điển hình

	1. Leak địa chỉ – cần biết địa chỉ của heap, libc, stack (tuỳ tình huống). Thường dùng lỗi UAF (use-after-free) hoặc heap overflow để đọc dữ liệu nhạy cảm như con trỏ fd trỏ vào libc (trong unsorted bin).
	2. Xây dựng primitive – có thể ghi đè (write-what-where) hoặc điều khiển con trỏ hàm.
	3. Ghi đè hook / return address – giành quyền điều khiển RIP.
	4. Get shell – thường là gọi system("/bin/sh") hoặc one gadget RCE.

## 5. Một số lưu ý khi thực hành

- Xác định phiên bản glibc: mỗi phiên bản có cấu trúc và kiểm tra khác nhau (tcache xuất hiện từ 2.26, safe linking từ 2.32). Dùng pwninit hoặc ldd để biết.
- Dùng công cụ: pwntools, gdb với pwndbg/gef để debug heap.
- Chú ý alignment: heap thường căn chỉnh 16 byte, cần tính toán offset chính xác.
- Tập làm các bài cơ bản: như "first fit", "fastbin dup", "tcache poisoning" trên các nền tảng như [pwnable.tw](https://pwnable.tw/), pwn.college, CTF challenges.

## 6. Ví dụ minh họa (tcache poisoning đơn giản)

Giả sử ta có lỗi heap overflow và có thể ghi đè fd của chunk trong tcache.

```c
// Giả sử chunk A được free vào tcache  
// overflow từ chunk khác ghi đè fd của A thành &__free_hook  
malloc(0x50); // lấy chunk A ra  
malloc(0x50); // lúc này trả về địa chỉ &__free_hook  
// Bây giờ ta có thể ghi 8 byte vào __free_hook  
// Ghi địa chỉ system  
// free một chunk chứa "/bin/sh"
```
*Trong pwntools, ta sẽ tính toán offset và dùng p64() để ghi.*
