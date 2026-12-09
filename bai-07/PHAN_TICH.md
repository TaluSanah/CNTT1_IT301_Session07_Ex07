# Phân tích lỗi: gộp danh sách phát được chia sẻ

## 1. Hình vẽ hai danh sách sau lệnh target.tail.next = source.head

mine: ZM001 -> ZM002 -> ZM003 (mine.tail) -> ZM003 -> ZM004 -> ZM005 -> None
shared:                                  ZM003 -> ZM004 -> ZM005 -> None

Node ZM003 thứ hai, ZM004 và ZM005 là node của shared, nhưng cả hai danh sách đều đi tới chúng.

## 2. Vì sao ZM006 xuất hiện trong danh sách của tôi?

shared.tail trỏ tới node ZM005 đang được cả hai danh sách dùng chung. shared.add_last("ZM006") nối ZM006 vào node đó, nên khi duyệt mine cũng thấy ZM006.

## 3. mine.tail trỏ tới đâu sau lệnh nối? Gọi mine.add_last("ZM007") thì hai danh sách ra sao?

mine.tail vẫn trỏ tới node ZM003 đầu tiên của mine. mine.add_last("ZM007") ghi đè liên kết next của node đó: mine thành ZM001 -> ZM002 -> ZM003 -> ZM007; các node ZM003 thứ hai, ZM004, ZM005 không còn trong mine. shared vẫn không đổi.

## 4. Cách đưa từng bài của source vào target để hai danh sách độc lập

Duyệt từng node của source, gọi target.add_last(value) để tạo node mới trong target, không nối trực tiếp các node.

## 5. Cách kiểm tra bài đã có; khi nào tăng biến đếm

Dùng target.find(value). Nếu kết quả là None, gọi target.add_last(value) rồi mới tăng biến đếm.

## 6. Vì sao target rỗng báo AttributeError? Cách mới có cần xử lý riêng không?

Khi rỗng, target.tail là None, nên truy cập target.tail.next gây lỗi. Không cần xử lý riêng: add_last đã xử lý danh sách rỗng.

## 7. Chi phí của cách làm đúng theo n và m; phần tốn nhất

Với n bài ban đầu trong target và m bài trong source, độ phức tạp tệ nhất là O(m(n + m)); phần tốn nhất là gọi find lặp lại. Bộ nhớ phụ là O(1), ngoài các node mới được thêm.

## 8. Khi nào nối thẳng hai danh sách là chấp nhận được?

Khi chủ ý chuyển quyền sở hữu hoặc chia sẻ node, không cần hai danh sách độc lập và đã cập nhật tail, size (cũng như trạng thái source) cho đúng.
