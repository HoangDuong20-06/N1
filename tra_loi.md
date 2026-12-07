# N1 - Đọc kế hoạch trước khi viết hàm

## Bước phải chọn "No, keep planning"

**Bước 1** ("Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi") phải chọn **No, keep planning**.

Vì sao:

- `sort` sắp xếp ngay trên mảng đang có (in-place), nên danh sách gốc `tasks` sẽ bị đổi thứ tự; đề bắt buộc danh sách gốc phải giữ nguyên cho màn hình lịch sử.
- Kế hoạch so sánh `due` bằng chuỗi nhưng không nói xử lý `due: null`; việc chưa có hạn sẽ bị so sánh sai và có thể đứng trước việc có hạn.
- Kế hoạch không nói giữ thứ tự cũ khi hai việc cùng hạn.

Bước 2 cũng chưa đủ: "đưa việc đã xong xuống cuối" mới chỉ tách nhóm, chưa nói trong nhóm đã xong cũng phải xếp theo hạn. Vì vậy cần tiếp tục planning để bổ sung các quy tắc này trước khi viết mã.

## Những trường hợp kế hoạch chưa nói tới

- Việc có `due: null` phải đứng sau mọi việc có hạn (kể cả trong nhóm đã xong), không được đứng đầu.
- Hai việc cùng hạn phải giữ đúng thứ tự xuất hiện ban đầu (sắp xếp ổn định).
- Nhóm việc đã xong cũng phải xếp theo hạn, không chỉ đơn thuần đẩy xuống cuối.
- Phải trả về mảng mới và không được đổi thứ tự hay nội dung của `list` gốc.
- Danh sách rỗng phải trả về mảng rỗng, không lỗi.

## Cách làm

Hàm `sortByDue(list)` gắn vị trí ban đầu cho từng việc, sắp xếp theo thứ tự: chưa xong trước đã xong → trong cùng nhóm, hạn sớm trước, `due: null` sau cùng → cùng hạn thì giữ vị trí cũ. Hàm trả về mảng mới, không sửa `list`.

Không viết test tự động; chỉ chạy thử `script.js` để xem kết quả:

```text
$ node script.js
Sau khi xếp: T1,T2,T4,T6,T7,T8,T3,T5
Danh sách gốc: T1,T2,T3,T4,T5,T6,T7,T8
```

Danh sách gốc giữ nguyên thứ tự; hai việc đã xong (T3, T5) xuống cuối và trong nhóm đã xong vẫn xếp theo hạn.
