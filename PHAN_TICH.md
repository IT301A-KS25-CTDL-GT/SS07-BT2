Phân tích lỗi: tính năng "Phát ngay"

Danh sách ban đầu: ZM001 -> ZM002 -> ZM003 -> ZM004, head = ZM001, tail = ZM004, size = 4.

1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Dòng playlist.add_first(code) luôn chạy self.size += 1. Nhưng bước gỡ node (prev.next = prev.next.next) chỉ cắt node ra khỏi chuỗi liên kết mà không giảm size. Kết quả: gỡ 1 bài (không trừ), thêm 1 bài (cộng 1), nên size = 5. Thiếu dòng playlist.size -= 1 ngay sau khi gỡ node.

2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Trước lần gọi: ZM003 -> ZM001 -> ZM002 -> ZM004, tail = ZM004 (đang đứng cuối). Vòng lặp dừng ở prev = ZM002, rồi ZM002.next = None gỡ ZM004 ra khỏi chuỗi. Nhưng tail vẫn trỏ tới node ZM004 cũ, node này giờ đã bị tách khỏi danh sách. Cần thêm, ngay sau khi gỡ:

python
if node is playlist.tail:
    playlist.tail = prev
3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Danh sách lúc này là ZM004 -> ZM003 -> ZM001 -> ZM002, ZM004 đang ở head. Vòng while prev.next is not None chỉ so sánh prev.next.value, tức là chỉ xét từ node thứ hai trở đi. Head không bao giờ được xét, nên vòng lặp không tìm thấy ZM004, chạy hết danh sách mà không break. Sau đó add_first("ZM004") vẫn chạy và tạo thêm một ZM004 nữa. Cần kiểm tra riêng playlist.head.value == code trước vòng lặp.

4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

Vòng while kết thúc vì prev.next is None (đi hết danh sách), không phải do break. Code không phân biệt hai cách thoát vòng lặp này: sau vòng lặp luôn chạy playlist.add_first(code) và return True. Vì vậy ZM999, bài không hề có, vẫn bị thêm vào đầu. Cần kiểm tra prev.next is None sau vòng lặp, nếu đúng thì return False ngay.

5. Vì sao ZM005 không xuất hiện?

Do lỗi ở câu 2: tail vẫn trỏ tới node ZM004 cũ đã bị tách khỏi danh sách. add_last("ZM005") chạy self.tail.next = node, tức là nối ZM005 sau node ZM004 cũ đó. Node này không còn nằm trên đường đi từ head, nên duyệt từ head không bao giờ tới ZM005 (còn size vẫn tăng, nên hiển thị số bài sai so với số bài nhìn thấy).

6. Vì sao danh sách rỗng báo AttributeError?

Danh sách rỗng có head = None, nên prev = playlist.head là None. Câu lệnh while prev.next is not None gọi None.next, nên Python báo AttributeError: 'NoneType' object has no attribute 'next'. Cần kiểm tra playlist.head is None và trả False trước khi duyệt.

7. Các trường hợp play_now phải kiểm tra và giá trị trả về

Thứ tự kiểm tra: rỗng, rồi head, rồi tìm kiếm, rồi mới gỡ.

Thứ tự	Trường hợp	Việc cần làm	Trả về
1	Danh sách rỗng	Không làm gì (không được duyệt None)	False
2	Bài đã ở đầu	Không làm gì	True
3	Không có bài	Duyệt hết, giữ nguyên danh sách, không thêm gì	False
4	Bài ở giữa	prev.next = node.next, size -= 1, add_first	True
4	Bài ở cuối	Như trên, và thêm tail = prev	True
8. Big-O thời gian của play_now và lý do

O(n), với n là số bài. Chi phí do vòng while tìm node đứng trước bài cần chuyển quyết định: danh sách liên kết đơn không truy cập trực tiếp theo giá trị, nên trường hợp xấu nhất (bài ở cuối hoặc không có) phải duyệt qua cả n node. Phần gỡ node và add_first chỉ là vài phép gán nên là O(1). Bộ nhớ thêm là O(1) vì chỉ dùng vài biến con trỏ.