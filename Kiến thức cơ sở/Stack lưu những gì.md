![[Pasted image 20260520203932.png]]
 
### stack lưu những gì
 
 Trong stack (ngăn xếp) của một chương trình, khi một hàm được gọi, một stack frame (khung ngăn xếp) sẽ được tạo ra để lưu trữ các dữ liệu cục bộ của hàm đó.

Các thành phần chính thường xuất hiện trong stack frame (từ địa chỉ cao đến thấp – stack thường phát triển về phía địa chỉ thấp trên x86/x64) bao gồm:

1. Địa chỉ trả về (Return Address) – nơi chương trình sẽ quay lại sau khi hàm kết thúc.
2. Tham số truyền qua hàm – nếu số lượng tham số nhiều, các tham số sẽ được push lên stack (trừ một vài tham số đầu tiên được truyền qua thanh ghi trong các calling convention hiện đại).
3. Frame Pointer (ebp / rbp) cũ – để khôi phục lại khung stack của hàm gọi (nếu có sử dụng frame pointer).
4. Biến cục bộ – bao gồm buffer, các biến kiểu nguyên, con trỏ, mảng, struct nhỏ.
5. Các thanh ghi cần được lưu tạm (saved registers) – nếu trình biên dịch quyết định giữ lại giá trị của một số thanh ghi trước khi sử dụng trong hàm.

Ngoài ra, buffer mà bạn đề cập chính là một dạng biến cục bộ (thường là mảng). Khi khai báo char buf[64], 64 byte đó sẽ nằm ngay trong stack, chính là vùng mà nếu không kiểm soát cẩn thận có thể dẫn đến tràn bộ đệm (buffer overflow) – một lỗ hổng kinh điển trong khai thác bảo mật.

Vậy câu nói của bạn là chính xác. Stack chính là nơi lưu tạm tất cả những thứ đó trong suốt thời gian thực thi hàm.

