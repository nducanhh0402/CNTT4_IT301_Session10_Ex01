# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | _items sau thao tác | Trả về |
|---|---|---|
| push TH01, TH02, TH03 | ['TH01', 'TH02', 'TH03'] | None |
| peek() | ['TH01', 'TH02', 'TH03'] | TH01 |
| pop() | ['TH02', 'TH03'] | TH01 |
| peek() | ['TH02', 'TH03'] | TH02 |
| pop() | ['TH03'] | TH02 |
| pop() | [] | TH03 |
| peek() | [] | Lỗi IndexError: list index out of range |

Thùng TH01 (xếp vào đầu tiên) bị coi nhầm là thùng trên cùng.

## 2. Đỉnh ở đầu hay cuối list; push và pop

Mã hiện tại đặt push ở cuối list còn pop và peek lại lấy ở đầu list (làm việc ở hai đầu ngược nhau nên thành vào trước ra trước). Để đúng nguyên tắc vào sau ra trước, cả push và pop đều phải thao tác ở cùng một đầu (cuối list).

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

Với chồng n thùng, pop(0) hiện tại phải dịch n - 1 tham chiếu sang trái nên tốn O(n) mỗi lần lấy, lấy hết chồng tốn O(n^2). Sau khi sửa sang pop() ở cuối, mỗi lần lấy tốn O(1) và lấy hết chồng chỉ tốn O(n).

## 4. peek trên chồng rỗng

Mã cũ không kiểm tra chồng rỗng trước khi đọc _items[0] nên văng lỗi list index out of range. Cần kiểm tra nếu is_empty() thì báo IndexError("ngăn xếp rỗng"), ngược lại trả về _items[-1].

## 5. Các thứ tự lấy ra có thể với 3 thùng

Các thứ tự lấy ra hợp lệ khi xếp và lấy xen kẽ: TH01-TH02-TH03, TH01-TH03-TH02, TH02-TH01-TH03, TH02-TH03-TH01, TH03-TH02-TH01. Thứ tự TH01, TH02, TH03 xảy ra được nếu mỗi lần xếp 1 thùng xong đều lấy ra ngay trước khi xếp thùng tiếp theo.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng rỗng gọi peek() và pop() | Báo IndexError("ngăn xếp rỗng") | Đạt |
| Chồng 1 thùng TH01, gọi peek() rồi pop() | peek trả TH01, pop trả TH01 và chồng rỗng | Đạt |
| Xếp TH01, TH02 -> pop() -> push TH09 -> peek() | peek trả TH09 | Đạt |
| Xếp TH01, TH02 rồi peek() liên tiếp 2 lần | Cả hai lần trả TH02, size vẫn bằng 2 | Đạt |
