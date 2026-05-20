### 1,

Trước hết, cần hiểu bộ nhớ là một không gian rất lớn, trong đó mỗi ô nhớ có một địa chỉ số (address). Mỗi địa chỉ chứa một giá trị. Có thể hình dung đơn giản như bảng:

- địa chỉ 133700 chứa một giá trị bí mật
- chương trình không biết trước giá trị này, chỉ biết địa chỉ

Trước đây, bạn đã dùng:

|   |
|---|
|mov rdi, 31337|

lệnh này gán trực tiếp giá trị 31337 vào rdi. Đây là immediate value (giá trị tức thời).

Tuy nhiên, assembly còn cho phép truy cập giá trị nằm trong bộ nhớ thông qua địa chỉ. Cú pháp:

mov rdi, [31337]

có ý nghĩa hoàn toàn khác:

- 31337 lúc này là địa chỉ bộ nhớ, không phải giá trị
- CPU sẽ truy cập vào ô nhớ tại địa chỉ đó
- lấy dữ liệu bên trong và đưa vào rdi

Dấu [] là điểm mấu chốt: nó nói với CPU rằng “hãy đọc dữ liệu tại địa chỉ này”.

Trong bài này, hệ thống đặt một giá trị bí mật tại địa chỉ 133700. Nhiệm vụ của bạn là:

- đọc giá trị tại địa chỉ đó
- đưa vào rdi (vì rdi là tham số của syscall exit)
- gọi exit để trả về giá trị đó

Chương trình hoàn chỉnh:

.intel_syntax noprefix

.global _start

_start:

mov rdi, [133700]

mov rax, 60

syscall

Cách hoạt động:

- CPU đọc dữ liệu từ địa chỉ 133700 → đưa vào rdi
- syscall exit lấy rdi làm exit code
- chương trình kết thúc với giá trị bí mật

Nếu đúng, /challenge/check sẽ so sánh exit code với giá trị đã đặt trong bộ nhớ và trả flag.