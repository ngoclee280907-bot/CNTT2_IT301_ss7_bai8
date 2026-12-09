# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

- Sau play_first(), current ở ZM001
- Sau next_song(), current ở ZM002
- prev_song() hiện tại đi theo next nên current chuyển sang ZM003 thay vì ZM001

## 2. Dòng lệnh cần sửa trong prev_song

Dòng cũ: self.current = self.current.next
Sửa thành: self.current = self.current.prev
Vì muốn lùi về bài trước thì phải đi theo prev

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

current đang ở ZM003, mà ZM003.next là None.
Sau khi gán, current trở thành None.
Lỗi AttributeError xảy ra vì None không có thuộc tính value.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Nếu dời current trước thì current có thể thành None, làm mất dấu bài đang phát.
Vì vậy cần kiểm tra biên trước để giữ nguyên current khi không thể chuyển bài.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

- Bài cuối: self.current.next is None
- Bài đầu: self.current.prev is None
- Trước đó phải kiểm tra self.current không phải None

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

current có giá trị None.

Dòng self.current = self.current.next báo lỗi:
AttributeError: 'NoneType' object has no attribute 'next'

Vì None không có thuộc tính next

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Khi danh sách rỗng, head là None.
Gán current = head làm current thành None.
Khi truy cập current.value sẽ báo AttributeError.

Cần kiểm tra head is None trước và trả về "Danh sách phát đang trống."

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

Danh sách liên kết đôi chỉ cần đi theo next hoặc prev một lần nên có độ phức tạp O(1)

Dù có 3 hay 3.000 bài thì số bước không phụ thuộc vào n

Danh sách liên kết đơn không có prev nên phải duyệt từ head để tìm node đứng trước current, mất O(n) trong trường hợp xấu nhất.

## Bảng trạng thái (nên điền)

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None | ZM001 | Đang phát: ZM001 |
| next_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi. |
| next_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp. |

