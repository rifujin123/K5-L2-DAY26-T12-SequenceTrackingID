# Rà dữ liệu P2 của Quang cho lượt kiểm chéo STT5

Lượt rà bằng công cụ do trợ lý thực hiện theo yêu cầu Khôi; đây là kết quả sàng lọc dữ liệu, chưa phải xác nhận trực quan của Thường, Quang hay QC. Nguồn `nop_bai/p2/1.json`, SHA-256 `02d417934d78623ea7527e1cbc840654181db376bf0f30fb008fd4f4024a9056`; đối chiếu với `nop_bai/p1/1.json`, `SO_ID.csv` và point cloud trong `cvat/d26_nhom_backup.zip`.

- P2 có 17 Track, không có Shape. Mỗi frame 0–3 có 17 box hiện, không có `gid` trống hoặc trùng trong frame; lớp của các `gid` phù hợp sổ ID. Kích thước keyframe của mỗi Track trong đoạn không thay đổi quá 0,01 m.
- Ghép một-một theo tâm giữa P1 và P2 trong từng frame 0–3 được 17/17 cặp. Không cặp nào lệch tâm quá 0,3 m, kích thước quá 15% hoặc hướng quá 15°. Ghép gần nhau không chứng minh hai box cùng một vật ngoài đời.
- `gid=4` có lớp **Car** ở P2 trong frame 0–2, trong khi box ghép theo tâm trong P1 mang lớp **Truck**. Tại frame 3, cả hai là Car; lớp Car tại frame 3 đã được ghi nhận sửa theo review trong `KIEM_CHEO.md`. Quang cần xem trực tiếp và xác nhận lớp các frame 0–2; không tự coi sai khác là lỗi của P2.
- Đếm điểm LiDAR thô nằm trong từng cuboid P2: mọi box frame 0–3 đều có ít nhất 10 điểm trong hộp. Đây không phải số điểm đã xác định thuộc vật; không thay thế kiểm tra độ ôm, mặt đất hoặc che khuất.
- Ở frame gối 3, 17 cặp Quang–Khôi khớp lớp và `gid`; 11 cặp vẫn lệch kích thước quá 15%. Chi tiết và các giới hạn của phép so sánh ở `report/qc/kiem_cheo_p2_khoi_giang.md`. Riêng cyclist `gid=6`, Khôi chọn chiều dài 2,351 m; Quang đang dùng 1,269 m và cần xác nhận, xử lý trong phần của mình.

**Còn mở:** kiểm trực quan ID, màu instance, hình học, che khuất/Outside; chuyển phát hiện cho Quang và QC, sau đó chờ chủ khúc xác nhận đã xử lý. Chưa có bằng chứng các bước này đã thực hiện.

## Cập nhật bản Quang sau sửa

`nop_bai/p2/1.json` hiện có SHA-256 `978eff35fcfb51c608d36c167c18c6efa6d947697da14ad003f55a6d9c046ef2`. Theo dữ liệu Track hiện tại, `gid=4` là `Car`; cyclist `gid=6` đã dùng kích thước 2,351 × 0,573 × 1,926 m. Các mô tả `gid=6` dài 1,269 m và 11 chênh lệch ở phần trên là kết quả lịch sử. So với bản Khôi sau sửa `gid=15`, frame 3 còn 9 cặp lệch kích thước trên 15% (`gid=4, 7–11, 13, 14, 17`); việc chốt từng cặp vẫn còn mở. Lượt rà dữ liệu không thay thế xác nhận trực quan hoặc xác nhận sửa của các chủ khúc.

### Chuẩn bị kiểm trực quan bản mới

Đã tạo bản sao CVAT local `task 68/job 68` từ dữ liệu PCD/ảnh gốc và annotation Quang SHA-256 nêu trên. Đối chiếu dữ liệu task với JSON cho thấy cả 17 Track khớp lớp, `gid`, các keyframe, tọa độ, thuộc tính và cờ; bản sao không sửa task của Quang.

Rà lại frame 0–3 trên bản JSON mới: mỗi frame có 17 box, không có `gid` trống hoặc trùng; mọi box chứa ít nhất 10 điểm LiDAR thô. Ghép theo tâm với P1 được 17/17 cặp ở mỗi frame. Điểm khác đáng chú ý là `gid=4` đổi từ `Truck` ở P1 frame 0–2 sang `Car` trong P2, và `gid=6` được tăng kích thước so với P1 theo quyết định nhóm. Kết quả ghép gần tâm và số điểm thô không chứng minh danh tính, điểm thuộc vật, độ ôm hoặc việc đã kiểm đủ điều kiện trên ảnh camera. Chưa ghi nhận hoàn tất kiểm trực quan và xác nhận xử lý từ chủ khúc/QC.

### Điểm cần rà thêm: Car `gid=3` ở frame 0–3

Sổ ID mô tả `gid=3` là xe SLK đỗ bên trái. Tâm y của Track trong bản Quang lần lượt là 6,394; 5,985; 5,376; 6,282 m tại frame 0–3: riêng từ frame 2 sang 3 tâm dịch khoảng 0,906 m theo y. Box hiện tại lần lượt chứa 15, 21, 13 và 15 điểm LiDAR thô. Đây là dấu hiệu cần xem trực tiếp, không tự kết luận xe bị đổi ID hoặc box sai: vị trí cảm biến, khối bị che và dữ liệu thưa có thể ảnh hưởng đánh giá.

Để sàng lọc, thử giữ nguyên các thành phần khác và thay y bằng 6,282 m của frame 3 thì số điểm thô trong hộp ở frame 0–3 lần lượt là 15, 19, 12 và 15; số điểm nằm trong cả hai hộp lần lượt là 15, 19, 12 và 15. Các phép đếm không xác định điểm nào thuộc xe và không chứng minh phương án y nào đúng. Cần Quang kiểm ảnh RGB/point cloud frame 0–3 và xác nhận tâm cùng thuộc tính che khuất; chưa sửa annotation của Quang.

### Quan sát trực quan bản sao task 68

Đã mở task 68 trên CVAT, chuyển `Color by → Instance` và xem lần lượt frame 0, 1, 2, 3 ở góc tổng quan; mỗi frame hiển thị 17 Track. Ở mức phóng đại này, các box của cụm người và xe còn chồng nhau, nên chưa thể khẳng định danh tính từng vật hoặc đóng toàn bộ lượt kiểm màu/ID chỉ từ quan sát tổng quan.

Đã chọn Track số 13 của task, tương ứng `gid=3` trong JSON, xem Top/Side/Front tại frame 2 và 3. Điểm trong box thưa, phù hợp với số đếm thô ở trên; chỉ từ các hình chiếu này chưa xác định chắc điểm thuộc SLK hay vị trí tâm đúng. Đối chiếu ảnh RGB frame 0–3 cho thấy xe SLK phía sau xe đỗ gần hơn chỉ lộ một phần; thuộc tính `occlusion` của `gid=3` đang là `0` trong các frame này. Quang cần xem lại mức che khuất và đối chiếu trực tiếp box với ảnh/point cloud. Chưa sửa task nguồn hoặc khẳng định mức `1`/`2` khi chưa xác định chắc phần thân bị che.

### Cụm điểm sát cạnh Car `gid=4`, frame 3

Rà ba hình chiếu dựng từ point cloud frame 0 và 3 theo hệ tọa độ box Quang. Ở frame 3 có **41 điểm thô** trong dải 0–0,4 m sát ngoài một cạnh rộng của box `gid=4`, cùng phạm vi chiều dài box và từ 0,2 m trên đáy đến đỉnh box. Với cùng phép lọc, bên trong hộp có 87 điểm và cạnh đối diện có 0 điểm trong dải tương ứng; frame 0 có 77 điểm trong hộp và 0 điểm ở mỗi dải ngoài. Đây là dấu hiệu cần soi Top/Front, không chứng minh 41 điểm đều thuộc xe hay tự quyết định mở rộng box.

Box Quang frame 3 có tâm khoảng (38,413; 3,727) m, kích thước 4,204 × 1,838 × 1,859 m; box Khôi có tâm khoảng (38,299; 3,467) m, kích thước 4,542 × 1,867 × 2,175 m. Hai box đã được ghi nhận lệch kích thước; đề nghị Quang và Khôi kiểm đúng cụm điểm, phần thân/gương, vị trí tâm và đáy trên ảnh/point cloud trước khi chốt. Chưa sửa annotation của Quang.

Đã xem trực tiếp `task 68/job 68` ở frame 3, chọn Track 14 và mở chi tiết xác nhận `gid=4`. Trên các hình chiếu Top và Front có các điểm nằm sát ngoài cạnh box; tại frame 0 cũng đã mở cùng Track để so sánh. Quan sát này phù hợp với dấu hiệu trong phép lọc điểm ở trên, nhưng không đủ để phân loại từng điểm là thân xe, gương hay nền. Chưa thay đổi bản Quang, và phần kiểm nhận của chủ khúc vẫn mở.
