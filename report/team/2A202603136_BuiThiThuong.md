# Báo cáo cá nhân — Bùi Thị Thường — 2A202603136

## 1. Thông tin thành viên

- Họ tên: Bùi Thị Thường
- MSSV: 2A202603136
- Email: Chưa cung cấp theo thống nhất của nhóm
- Nhóm / level: T12 / L2
- STT trong nhóm: 5, tương ứng tệp cá nhân `5.json`
- Khúc phụ trách: frame 16–24; frame 16 gối với STT4, Phạm Đức Manh.
- Vai trò: rà kích thước, hướng và frame gối; kiểm chéo khúc STT1 theo lịch vòng.

## 2. Phần việc phụ trách

Phụ trách cuboid 3D Phase 1 và Track/`gid` Phase 2 cho frame 16–24; đối chiếu frame 16 với Manh và kiểm chéo phần Quang. Khôi đã nhận làm thêm phần của Thường.

## 3. Đóng góp và tình trạng thực hiện

### Hiệu chỉnh và thống nhất cách gán

Nhóm đã thống nhất cách gán và quyết định không thực hiện bước gán thử frame 0 và 12. Không ghi nhận bước gán thử này đã hoàn thành. Các ngưỡng đối chiếu kích thước và hướng tại frame gối được theo dõi trong `GUIDELINE.md`, `RUBRIC.md` và biên bản nhóm.

### Phase 1 — cuboid frame 16–24

`nop_bai/p1/5.json` có 69 Shape ở frame 16–24, không có Track; bản gốc được giữ tại `nop_bai/p1/goc/5.json`. Hai tệp hiện cùng SHA-256 `3ff636be80a6ac463a8a1103b9b23b9e5a8c4978da90e9a5800a78dbc9b12e44`. Snapshot P1 của nhóm đã khóa, không sửa lại các tệp này.

Trong snapshot P1, cả 69 Shape đều có `occlusion=0`, `truncated=không` và `uncertain=không`; đây là số liệu từ file, chưa chứng minh các giá trị phù hợp hình ảnh. Các giá trị cần được rà và nếu cần xử lý trong P2, vì P1 đã khóa.

Manh kiểm chéo và sửa nhiều cuboid bị lệch cụm LiDAR trên task QC riêng; bản QC có 67 Shape ở frame 16–24. Hai box người đi bộ tại frame 20 không có điểm LiDAR trong vị trí cũ đã được bỏ trong bản QC. Tệp annotation Manh xuất được đối chiếu với backup QC: cả 67 Shape trùng toàn bộ trường; bản QC được dùng để chuẩn bị P2. Việc kiểm trực quan và chốt các thay đổi tại ranh giới vẫn cần được nhóm xác nhận.

### Kiểm chéo phần Quang

Trong lượt review P1 của STT5 tại frame 0 và 3, đã ghi nhận bốn điểm: box cyclist frame 0 cần rà độ ôm/đáy; đáy một Car gần Truck frame 0 cần xác nhận trên Side view; một Car frame 3 có box ngắn; và box frame 3 tại x≈38,4/y≈3,7 m cần đổi `Truck` sang `Car`. Nhãn ở frame 3 đã được đổi trong bản làm việc P1 của Quang, bản gốc giữ nguyên. Task review khi đó là bản ghép tạm chưa có dữ liệu STT3, nên các nhận xét chỉ phản ánh phần đã kiểm.

Kết quả rà P2 của Quang được lưu tại `report/qc/kiem_cheo_p2_thuong_quang.md`. Bản Quang hiện có `gid=4` là `Car`; cyclist `gid=6` đã cập nhật kích thước 2,351 × 0,573 × 1,926 m. So với bản Khôi sau sửa `gid=15`, frame gối 3 còn 9 cặp lệch kích thước trên 15% cần hai chủ khúc chốt. Đã xem tổng quan frame 0–3 ở bản sao task 68 và soi `gid=3` tại frame 2–3: tâm y thay đổi khoảng 0,906 m dù sổ ID mô tả xe đỗ, box thưa điểm và ảnh cho thấy xe chỉ lộ một phần trong khi `occlusion=0`. Các điểm này cần Quang xác nhận; chưa đủ căn cứ kết luận box sai hoặc đóng toàn bộ lượt kiểm trực quan.

Rà thêm Car `gid=4` frame 3 cho thấy 41 điểm LiDAR thô ở dải 0–0,4 m sát ngoài một cạnh box, trong phạm vi chiều dài và phía trên đáy ít nhất 0,2 m. Đã xem trực tiếp Track này trên các hình chiếu Top/Front tại frame 3 và so với frame 0; một số điểm ở sát ngoài cạnh box nhưng chưa đủ căn cứ xác định chúng thuộc thân xe, gương hay môi trường. Cần chủ khúc kiểm trước khi chốt tâm/kích thước; chưa sửa bài của Quang.

### Phase 2 — tracking frame 16–24

Bản QC Manh sửa được nhập vào task CVAT local 67 và tạo 10 Track nháp tự động từ 67 Shape. Sau đó Khôi cập nhật task, tạo thêm 7 Track và xác nhận chủ ý giữ các vật đó trong vùng gán. Các `gid=1, 7–12` được điền dựa trên vị trí và thứ tự ở các khúc trước; Khôi tiếp tục chọn giữ nguyên các Track khi được nêu khả năng chúng nằm ngoài ảnh. Danh tính, phạm vi camera và khoảng trống giữa các khúc vẫn cần nhóm đối chiếu; Giang đã ghi nhận bảy vật này ra ngoài khung ảnh ở frame 16.

Task đã được xuất vào `nop_bai/p2/5.json` và bản gốc `nop_bai/p2/goc/5.json`. Sau khi rà ảnh/point cloud, trạng thái `gid=13/14` tại frame 16–19 đã được cập nhật; `gid=2` được đặt Outside từ frame 20; trạng thái che khuất của `gid=3` frame 21 và `gid=18` frame 18–21 được điều chỉnh. Kích thước 10 Track `gid=2, 3, 4, 5, 13–18` được rà và ổn định theo guideline; bảy Track `gid=1, 7–12` giữ nguyên theo lựa chọn của Khôi. Với Van `gid=5`, đã dùng bộ 6,956749 × 2,703150 × 2,501463 m của P2 Khôi/Quang, giữ vị trí mặt sau và đáy từng frame; quyết định và giới hạn được ghi trong `QUYET_DINH.md`.

Tiếp tục đối chiếu với khúc Giang và Manh, kích thước `gid=13/14` được đồng bộ theo frame 11, còn `gid=16/17` được điều chỉnh theo PCD; toàn bộ điểm thô trước đó nằm trong các box còn hiện được giữ lại. Hai người `gid=16/17` có dao động dài/rộng tối đa lần lượt 0,0953 m và 0,195 m, trong ngưỡng 0,2 m cho người đi bộ. Car `gid=2` được chọn dài 4,26 m và `gid=4` rộng 1,90 m; các điểm thô trong box trước khi sửa được giữ lại. Bản làm việc mới có SHA-256 `5f2fe80fa6718244a84f6f2c2aef20622640f2358d6e7f2cd013eb82938019cd`; bản gốc giữ SHA-256 `98dd5d47e88b23d6c74e166c774dd2a0691cbb3c7f74f2028c60becaf6e9f240`. Bản xuất có 17 Track, không có Shape; mỗi frame 16–24 không có `gid` trống hoặc trùng. Trong đó 7 Track có `source=manual`, 8 `auto` và 2 `semi-auto`.

Đối chiếu bản P2 của Manh tại frame 16 cho 8 `gid` chung, cùng lớp: `2, 4, 5, 13, 14, 15, 16, 17`. Sau rà `gid=2/4/13/14/16/17`, còn một cặp lệch kích thước trên 15% (`gid=5`) và `gid=16` lệch hướng khoảng 175,3°. Đếm PCD frame 16 cho thấy box Manh `gid=13/14` đều chứa 0 điểm thô, còn box STT5 sau cập nhật lần lượt chứa 94/85 điểm; điểm thô chưa chứng minh đúng danh tính hoặc toàn bộ điểm thuộc người. Van STT5 dài 6,957 m và bản Manh khoảng 5,12 m, còn lệch 35,8%; chưa có xác nhận Manh hoặc nhóm đã đồng thuận. Số liệu và cách so sánh nằm trong `report/qc/doi_chieu_frame16_manh_thuong.md`.

Đã xem các hình chiếu Van tại frame 16 và 24: điểm thô tập trung gần một đầu box, khó xác định chiều dài thật. Rà dữ liệu frame 0–24 cũng không tìm được cụm điểm rõ ràng xác định cả hai đầu; các điểm rời không chứng minh thuộc xe. Giữ kích thước đang dùng và đặt `uncertain=có` cho Track cho đến khi chốt được chiều dài. Quyết định đặt Outside từ frame 21 theo khoảng cách từ gốc tọa độ đã được hoàn tác, vì cần xác định vị trí xe ghi hình trong hệ tọa độ cố định trước khi áp dụng ngưỡng 40 m. Cần tiếp tục đối chiếu với Manh trước khi đóng chênh lệch.

Ghép thử năm tệp trong bộ nhớ cho thấy tại frame 16 phép ghép gần tâm chọn chéo hai người `gid=13/14`; khoảng cách cùng ID cũng gần tương đương, nên đây chưa phải bằng chứng tráo ID. Nếu nối theo ID, tâm hai người dịch khoảng 1,19 m và 1,16 m từ frame 16 sang 17. Cần xác nhận đúng người và vị trí với Manh trước khi đóng kiểm tra frame gối.

### Các việc còn mở

- Rà trực quan Track và trạng thái `Occluded`/`Outside`. `gid=10` có 8 và 6 điểm LiDAR thô trong box hiện tại tại frame 23 và 24; cần xác định đúng cụm điểm và phạm vi box trước khi quyết định trạng thái.
- Chốt cùng Manh các cặp frame 16, gồm kích thước/hướng, chiều dài Van và danh tính `gid=13/14`; nhóm cần đối chiếu riêng bảy Track `gid=1, 7–12` chỉ có ở STT5. Không coi số đếm điểm thô hoặc ghép gần tâm là kết luận vật thật.
- Đối chiếu danh tính và kích thước `gid=18` khi xuất hiện lại ở frame 18 sau khoảng trống trong bản Giang/Manh. Chiều dài hai bản lần lượt là 3,76 m và 4,59 m; Track đã được đánh dấu `uncertain=có` ở frame 18–24 cho đến khi chốt. Đáy box tăng khoảng 1,93 m so với frame 10, nhưng các vật tham chiếu cũng tăng khoảng 1,85–1,93 m; không coi riêng độ cao là bằng chứng sai ID hoặc box.
- Hoàn thành kiểm chéo P2 của Quang, theo dõi xác nhận/sửa của chủ khúc và QC; sau khi xử lý, xuất lại bản làm việc nếu thay đổi và giữ nguyên bản gốc.
- Đã có bản P2 nhóm đã ghép; cần tua các frame gối để rà đổi màu hoặc đổi ID. Các kết quả cần xác nhận và việc nộp cuối chưa được ghi là hoàn thành.

## 4. Bằng chứng

- [P1 của STT5](../../nop_bai/p1/5.json) và [P1 gốc](../../nop_bai/p1/goc/5.json).
- [P2 của STT5](../../nop_bai/p2/5.json) và [P2 gốc](../../nop_bai/p2/goc/5.json); hash hai tệp được ghi ở mục Phase 2.
- [Đối chiếu frame 16 với Manh](../qc/doi_chieu_frame16_manh_thuong.md); [kiểm tra task 67](../qc/p2_5_kiem_tra_sau_cap_nhat.md); [lượt rà P2 của Quang](../qc/kiem_cheo_p2_thuong_quang.md).
- [Biên bản kiểm chéo](../../KIEM_CHEO.md), [sổ quyết định](../../QUYET_DINH.md), [sổ ID](../../SO_ID.csv) và [phiếu công việc](../../phancong/05-viewer1102.md).

## 5. Tự đánh giá và bài học rút ra

Rà cuboid cần đối chiếu đồng thời ảnh RGB, point cloud và các hình chiếu Top/Side/Front. Một số điểm LiDAR trong hộp có thể thuộc mặt đất hoặc vật che; khi dữ liệu thưa, cần ghi rõ mức độ chắc chắn thay vì dựa vào số đếm để tự chốt hình học. Ở frame gối, cùng `gid` và lớp chưa đủ: kích thước, hướng, tâm và sự hiện diện trong ảnh cũng cần được hai chủ khúc kiểm tra.

Giữ bản gốc và ghi rõ nguồn các thay đổi giúp nhóm phân biệt bài cá nhân với bản QC. Các chênh lệch frame 16 cùng lượt rà trực quan P2 vẫn cần xử lý trước khi xác nhận phần việc hoàn tất.
