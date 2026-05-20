> [!NOTE]
> nói chung là hàm tự viết thì nạp sẵn trước vào mem , còn hàm của thư viện (hàm dùng sẵn, ko cần viết )thì khi chạy nó mới nạp

Để trả lời ngắn gọn: Trên không gian bộ nhớ ảo (Virtual Memory), toàn bộ các hàm của chương trình chính đều được nạp (ánh xạ) sẵn trước khi luồng thực thi bắt đầu. ==Tuy nhiên, đối với các thư viện bên ngoài và trên RAM vật lý, hệ thống sử dụng cơ chế nạp trễ (lazy loading) để tối ưu hóa.==

Dưới đây là chi tiết cách hệ điều hành xử lý việc nạp hàm vào bộ nhớ:

### 1. Đối với các hàm nội bộ của chương trình (Main Executable)

Bao gồm tất cả các hàm do người dùng tự viết (main, win) hoặc do trình biên dịch tự sinh ra (_start, _init_proc).

- Ánh xạ toàn bộ vào Bộ nhớ ảo (Virtual Memory): Khi bạn chạy chương trình, OS Loader (trình nạp của hệ điều hành) sẽ đọc cấu trúc file thực thi (ví dụ: file ELF trên Linux) và ánh xạ (map) toàn bộ phân vùng chứa mã lệnh (.text) vào một không gian địa chỉ bộ nhớ ảo.
- Có mặt ngay từ đầu: Tất cả các hàm này đều đã tồn tại ở một địa chỉ bộ nhớ cụ thể trước khi lệnh đầu tiên (_start) được thực thi. Điều này giải thích tại sao trong các bài tập Pwn/CTF, bạn có thể dùng lỗi Buffer Overflow để ghi đè Return Address và nhảy đến hàm win bất cứ lúc nào, dù hàm win chưa từng được gọi trong luồng thực thi hợp lệ.

- Tối ưu RAM vật lý (Demand Paging): Dù toàn bộ hàm đã có địa chỉ trên bộ nhớ ảo, nhưng hệ điều hành không copy toàn bộ file vào RAM vật lý (Physical Memory) ngay lập tức. Chỉ khi CPU thực thi đến dòng code nào, vùng nhớ tương ứng mới thực sự được đẩy từ ổ cứng lên RAM (cơ chế Page Fault). Tuy nhiên, ở góc độ người phân tích (như khi dùng IDA), bạn có thể coi như chúng đã nằm sẵn trong bộ nhớ.
![[Pasted image 20260520211450.png]]

### 2. Đối với các hàm thuộc Thư viện động (Dynamic Libraries)

Bao gồm các hàm hệ thống hoặc thư viện chuẩn như printf, system, read nằm trong file .so (Linux) hoặc .dll (Windows). Cơ chế nạp các hàm này phụ thuộc vào cách trình liên kết (Linker) được cấu hình:

- **Lazy Binding** (Liên kết trễ - Mặc định): Để tiết kiệm thời gian khởi động, hệ điều hành không nạp và phân giải địa chỉ của tất cả các hàm thư viện ngay từ đầu. Thay vào đó, nó sử dụng bảng GOT (Global Offset Table) và PLT (Procedure Linkage Table).  
    Chỉ khi hàm (ví dụ: printf) được gọi lần đầu tiên, hệ thống mới tạm dừng luồng thực thi, đi tìm địa chỉ thực của printf trong thư viện libc, nạp vào bộ nhớ và ghi lại vào bảng GOT. Từ lần gọi thứ 2 trở đi, chương trình sẽ nhảy thẳng đến địa chỉ đã lưu mà không cần tìm lại.
- **Eager Binding** (Nạp toàn bộ - Full RELRO): Nếu chương trình được biên dịch với cờ bảo mật Full RELRO (Relocation Read-Only), hệ thống sẽ vô hiệu hóa Lazy Binding. Khi đó, trước khi hàm main chạy, trình liên kết động (Dynamic Linker) bắt buộc phải tìm và nạp địa chỉ của tất cả các hàm thư viện vào bảng GOT, sau đó khóa bảng này lại để chống ghi đè (GOT Overwrite).
-