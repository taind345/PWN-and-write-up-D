
# Rsp phải chia hết 16 ???
Không hẳn — chỉ cần align tại những thời điểm cụ thể, không phải mọi lúc.

##### **Quy tắc chính xác**

RSP phải chia hết cho 16 ngay trước khi call một hàm.

Trong hàm đang chạy → RSP có thể là bất cứ giá trị nào  
Ngay trước CALL     → RSP % 16 == 0  ✅ bắt buộc

![[Pasted image 20260520205026.png]]

##### **Ví dụ hợp lệ**

```text
RSP = 0x...ff8   ← đang giữa hàm, lệch → hoàn toàn ổn  
RSP = 0x...ff0   ← chuẩn bị call → ok ✅  

CALL foo:  
  push ret_addr → RSP = 0x...fe8   (lệch 8, bình thường)

Trong foo:  
  push rbp      → RSP = 0x...fe0   (thẳng lại ✅)  
  sub rsp, 0x20 → RSP = 0x...fc0   (vẫn chia hết 16 ✅)

```
**Tóm lại**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| Thời điểm                  | Yêu cầu                          |     |
| Đang thực thi trong hàm    | Không bắt buộc                   |     |
| Ngay trước call hàm khác   | RSP % 16 == 0 ✅                  |     |
| Ngay sau call (đầu callee) | RSP % 16 == 8 (do push ret addr) |     |
| Sau push rbp ở đầu hàm     | RSP % 16 == 0 ✅                  |     |

##### Thực tế trong pwn

Khi bạn kiểm soát RIP và nhảy thẳng vào giữa hàm (bypass prologue), bạn phải tự đảm bảo alignment vì không có push rbp nào giúp bạn nữa — đó là lý do cần gadget ret để chỉnh RSP.

### ví dụ thực tế
![[Pasted image 20260520204655.png]]

> [!NOTE]
> Ví dụ ở đây ==> khi mà gặp lệnh ret thì diễn biến trên stack như thế này:
> 
> Pop rip==> hiểu là rip=rsp
> 
> --> lúc này rsp phải chia hết cho 16--> nếu ko lệnh pop rip sẽ ko chạy được-->tức rip ko nhảy sang hàm khác được.--> nên ta mới phải cho nhảy đến win+5 chứ ko phải win+0.

 **==> Hiểu như trên là sai** 
 [[Bof3]]

![[Pasted image 20260520205052.png]]
 
