# Đối chiếu đa số P2

Nguồn là năm tệp `nop_bai/p2/1.json` đến `5.json` tại thời điểm ghép. Mỗi thành viên được tính một phiếu cho một vật; không tính số frame như số phiếu. Quy tắc ghép mặc định giao frame gối cho người trước. Bản nhóm sau ghép có hai điều chỉnh dưới đây; các tệp cá nhân và bản gốc giữ nguyên.

| `gid` | Lựa chọn cho bản nhóm | Căn cứ |
|---|---|---|
| 5 | 6,956749 × 2,703150 × 2,501463 m; giữ đáy và mặt sau | STT1, STT2 và STT5 dùng cùng bộ kích thước. STT3 và STT4 dùng bộ khác. |
| 6 | 2,351 × 0,573 × 1,926 m; giữ đáy | STT1, STT2 và STT3 dùng cùng bộ kích thước. STT4 có bộ khác tại các frame còn hiện. |

Với `gid=1, 7–12`, bản nhóm giữ toàn bộ trạng thái, hình học và thuộc tính của STT5 ở frame 16–24 theo chỉ đạo trước đó của Khôi. Do công cụ mặc định dùng frame 16 của STT4, bảy keyframe frame 16 của STT5 được thêm vào bản ghép. Điều này không tự chứng minh chúng nằm trong ảnh hoặc đúng danh tính; Giang đã nêu nhận xét khác và cần được đối chiếu khi rà hình ảnh.

Với các vật còn lại, không có ba thành viên dùng cùng một bộ kích thước. Để xem các bộ gần nhau, lấy trung vị kích thước từng thành viên trong khúc của mình, sau đó tìm nhóm lớn nhất mà mỗi cặp lệch không quá 15% ở từng chiều; yêu cầu nhóm lớn hơn một nửa số thành viên có Track đó. Đây là phép sàng lọc, không thay thế kiểm ảnh/point cloud. Thử lấy bộ đại diện của nhóm gần nhau cho toàn bộ Track trong bản ghép, giữ tâm ngang và đáy, cho kết quả sau:

| `gid` | Thành viên trong nhóm gần nhau | Bộ thử (m) | Số điểm thô từng nằm trong box cũ nhưng bị loại trên toàn đoạn |
|---|---|---|---:|
| 2 | 1, 2, 3, 4 | 3,720 × 1,740 × 1,600 | 668 |
| 3 | 1, 2, 3, 4 | 3,524 × 1,696 × 1,523 | 207 |
| 4 | 2, 3, 5 | 4,520 × 1,880 × 2,020 | 1.915 |
| 13 | 2, 3, 4 | 0,491 × 0,635 × 1,669 | 67 |
| 15 | 1, 2, 3, 4 | 0,786 × 0,644 × 1,777 | 14 |
| 16 | 1, 2, 3 | 0,786 × 0,644 × 1,777 | 5 |

Với `gid=14, 17, 18`, phép thử trên không tìm được nhóm đủ điều kiện. Một điểm thô có thể thuộc mặt đất hoặc vật khác, và phép thử giữ tâm ngang nên chưa xét mọi cách đặt box. Do chưa phân loại được điểm thuộc vật, không thu nhỏ đồng loạt các Track này chỉ theo phép thử; giữ các box theo khúc và ghi lại để rà tiếp.

Lệnh ghép trên năm tệp đầu vào tạo 27 cảnh báo trong [CSV](khac_biet_p2_hien_tai.csv): 9 kích thước ở frame 3; 6 kích thước ở frame 11; frame 16 có 7 vật chỉ STT5 gán, 2 kích thước, 1 hướng và 2 cặp ghép gần tâm khác `gid`. CSV phản ánh **tệp cá nhân đầu vào trước các điều chỉnh ở bản nhóm**, không phải kết luận rằng các box được ghép gần tâm là cùng vật. Trong bản nhóm sau điều chỉnh, `gid=5/6` có kích thước ổn định, nhưng nhiều Track khác còn biến thiên; `gid=13/14` còn dấu hiệu dịch tâm tại frame 16–17. Cần rà trực quan trước khi coi mọi chênh lệch đã được xử lý.
