![[Pasted image 20260520203301.png]]

> [!NOTE]
> Ban đầu mình định dùng phương pháp chèn shell code vào đầu buffer
> 
> --> gặp lỗi--> hóa ra là do biến môi trường nên mỗi lần chạy--> địa chỉ buffer và return nó bị sai 
> 
> -->sau đó mình khắc phục bằng NOPsled+ env=0
> 
> --> một lần nữa vẫn sai
> 
> --> mình đọc thì ra là do hệ điều hành dùng aslr mỗi lần chạy script exloit
> 
> --> thêm viến aslr=False là ok

[[Debug động khác debug tĩnh]]


![[Pasted image 20260520203320.png]]

> [!NOTE]
> NOTE thêm: tại sao exploit của jht đúng
> 
> --> do ko động đến địa chỉ vùng stack
> 
> --> dùng gadget call rax để nhảy tới vùng chứa địa chỉ shell code
> 
> --> do bài này đặc biệt nên mới dùng gadget đo như thế
> 
> --> (input đầu tiên lưu shell sẽ được cho địa chỉ vào rax
> 
> --> nên call rax sẽ call tới shell code


