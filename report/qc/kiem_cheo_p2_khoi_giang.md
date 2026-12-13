# Đối chiếu dữ liệu Phase 2 — Khôi và Giang

Kết quả so sánh bằng JSON; chưa thay thế xác nhận vật thể trên CVAT. Giữ nguyên bản gốc cá nhân; chủ khúc xác nhận và xử lý các điểm cần sửa.

- Bản Khôi trước sửa: `nop_bai/p2/goc/2.json`, SHA-256 `fb49e80eeb9616dc71364903390286956802b69d10239b6aa254716308ed6966`.
- Bản Khôi sau sửa: `nop_bai/p2/2.json`, SHA-256 `87a7e4fac5830af6d00012a609af651f0f0adc3976655633ba2835e40e847d29`.
- Nguồn Giang sau cập nhật `gid=6`: `nop_bai/p2/3.json`, SHA-256 `2afb996f57210aef478c4c3effee89dc3f48c935144a56535109aff941598ccd`.

Bản Giang xuất lại từ CVAT khác bản trên `main` về cách tuần tự hóa: thứ tự thuộc tính, một số trường `score=1`, `elements=[]` và giá trị mặc định `outside=false`. Sau đó, theo lựa chọn của Khôi dùng chiều dài 2,351 m và box frame 7 đã xác nhận, `gid=6` tại frame 8–12 được cập nhật kích thước 2,351 × 0,573 × 1,926 m, đồng thời chỉnh tâm z để giữ cao độ đáy; frame 12 là keyframe `Outside`. Đối chiếu có chuẩn hóa cho thấy ngoài kích thước và tâm z của năm keyframe đó, không có khác biệt dữ liệu với bản trên `main`. Bản gốc của Giang vẫn được giữ nguyên.

Đã đối chiếu dữ liệu task 64 trên CVAT với bản xuất: 16 Track trùng `gid`, lớp, keyframe, tọa độ/kích thước, trạng thái và các thuộc tính mutable của từng keyframe; hai Shape đơn cũng trùng `gid`, lớp, frame, hình học và `Occluded`.

## Khúc Giang: frame 7–11

| Frame | Số vật hiện | gid trống | gid trùng trong frame |
|---:|---:|---:|---|
| 7 | 16 | 0 | Không |
| 8 | 16 | 0 | Không |
| 9 | 15 | 0 | Không |
| 10 | 14 | 0 | Không |
| 11 | 13 | 0 | Không |

Các gid trong đoạn giữ cùng lớp theo dữ liệu hiện có. Tại frame 9, gid 12 có keyframe `Occluded`; khối này không có trong P1 của Giang và cần được đối chiếu khi rà che khuất.

Toàn tệp của Giang có 16 Track và 2 Shape; 18 thành phần dùng 18 `gid` khác nhau, đều có trong `SO_ID.csv` và cùng lớp với sổ. Trong frame 7–11, không có bước nhảy tâm liên tiếp nào quá 2 m; kiểm tra này không đủ để loại trừ đổi ID giữa các vật ở gần nhau.

Kiểm tra từng cặp keyframe liền nhau trong đoạn 7–11 cũng không thấy góc hướng thay đổi quá 45° hoặc tâm dịch chuyển quá 2 m cho mỗi frame cách nhau. Ngưỡng này chỉ nhằm phát hiện bước nhảy lớn, không thay thế việc tua hình và kiểm tra ID trực quan.

Đếm điểm LiDAR thô nằm trong từng cuboid ở frame 7–11: chỉ `gid=12` ở frame 9 có dưới 10 điểm trong hộp, cụ thể là 3 điểm; Track này đã bật `Occluded` tại frame đó. Các hộp còn lại chứa ít nhất 10 điểm. Điểm trong hộp có thể thuộc mặt đất hoặc vật che, vì vậy số đếm không xác nhận được số điểm thực sự thuộc vật hay độ ôm khít.

Đối chiếu tâm theo ngưỡng 2 m giữa P1 và P2 của Giang tại frame 8–11: mọi box P1 đều có một box P2 ghép được cùng lớp; không cặp nào lệch tâm quá 0,25 m, kích thước quá 15% hoặc hướng quá 15°. P2 có thêm box `gid=12` được đánh dấu `Occluded` ở frame 9. Đây là kiểm tra hình học, không chứng minh các cặp ghép đúng cùng một vật ngoài đời.

## Kích thước Track của Giang

Các số là khoảng dao động (max − min, mét) theo các keyframe không `Outside` trong frame 7–11; L × W × H. Guideline yêu cầu kích thước không đổi; người đi bộ có thể lệch dài/rộng tối đa 0,2 m theo bước chân. Các số chỉ ra chỗ cần rà, không tự xác định kích thước đúng.

| gid | Lớp | Frame có keyframe | Dao động L × W × H (m) |
|---:|---|---|---|
| 1 | Car | 7, 8, 9, 10, 11 | 0.050 × 0.044 × 0.002 |
| 2 | Car | 7, 8, 9, 10, 11 | 0.087 × 0.036 × 0.016 |
| 4 | Car | 7, 8, 9, 10, 11 | 0.022 × 0.013 × 0.155 |
| 5 | Van | 7, 8, 9, 10, 11 | 0.462 × 0.103 × 0.028 |
| 6 | Cyclist | 7, 8, 9, 10, 11 | 0.000 × 0.000 × 0.000 |
| 7 | Pedestrian | 7, 8, 9, 10, 11 | 0.502 × 0.220 × 0.053 |
| 8 | Pedestrian | 7, 8, 9 | 0.149 × 0.070 × 0.013 |
| 9 | Pedestrian | 7, 8 | 0.246 × 0.018 × 0.033 |
| 12 | Pedestrian | 7, 8, 9, 10, 11 | 0.087 × 0.060 × 0.197 |
| 13 | Pedestrian | 7, 8, 9, 10, 11 | 0.140 × 0.055 × 0.071 |
| 14 | Pedestrian | 7, 8, 9, 10, 11 | 0.113 × 0.026 × 0.011 |
| 15 | Pedestrian | 7, 8, 9, 10, 11 | 0.233 × 0.170 × 0.437 |
| 16 | Pedestrian | 7, 8, 9, 10, 11 | 0.220 × 0.103 × 0.407 |
| 17 | Pedestrian | 7, 8, 9, 10, 11 | 0.338 × 0.090 × 0.048 |

## Đối chiếu frame gối 7 trước sửa

Ghép bằng `gid`; sai khác kích thước tính theo `tools/ghep.py`: |a − b| / max(min(|a|, |b|), 0,1 m), lấy trục lệch nhất. Liệt kê chỗ vượt 15%, cần hai chủ khúc rà trên ảnh và point cloud.

| gid | Lớp | Kích thước Khôi L × W × H (m) | Kích thước Giang L × W × H (m) | Lệch lớn nhất |
|---:|---|---|---|---:|
| 4 | Car | 4.204 × 1.838 × 1.859 | 4.542 × 1.867 × 2.175 | 17.0% |
| 6 | Cyclist | 1.845 × 0.644 × 1.726 | 2.351 × 0.573 × 1.926 | 27.4% |
| 7 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.962 × 0.761 × 1.787 | 22.4% |
| 8 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.591 × 0.618 × 1.787 | 32.9% |
| 9 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.806 × 0.552 × 1.787 | 16.7% |
| 10 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.601 × 0.630 × 1.787 | 30.7% |
| 11 | Pedestrian | 0.857 × 0.644 × 1.706 | 0.522 × 0.523 × 1.874 | 64.2% |
| 13 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.491 × 0.635 × 1.669 | 60.1% |
| 14 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.573 × 0.634 × 1.669 | 37.1% |
| 15 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.843 × 0.760 × 1.303 | 36.4% |
| 16 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.763 × 0.457 × 1.313 | 41.0% |
| 17 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.472 × 0.628 × 1.648 | 66.3% |

- Chỉ có trong bản Khôi tại frame 7: gid 3. Không có gid nào chỉ xuất hiện trong bản Giang.
- Riêng gid 3: Track Khôi có keyframe đầu tại frame 3, chưa có `Outside` hay `Occluded` sau đó nên CVAT tiếp tục hiển thị tại frame 7; sổ ID ghi xe bị khuất ở frame 4–7. Khôi xác nhận vẫn nhìn thấy một phần xe và cho biết có ít nhất 10 điểm thuộc xe ở frame 7. Giang chưa có box `gid=3` tại frame này; cần hai người cùng kiểm tra vì phép đếm trong các hộp hiện tại cho kết quả khác.
- Trong bản gốc, Track cyclist gid 6 của Khôi thay đổi chiều dài giữa frame 5 và 6.

## Kết quả sau cập nhật phần Khôi

- Bản P1 frame 7 của Khôi và bản P2 của Giang có cùng 16 box về lớp và tọa độ/kích thước. Theo xác nhận của Khôi rằng bản frame 7 của mình đúng, ban đầu bản P2 của Khôi được khôi phục về hình học frame 7 của bản P1; các keyframe khác dùng cùng kích thước và giữ cao độ đáy trước cập nhật.
- Hai xe `gid=1` và `gid=2` được bổ sung keyframe thiếu từ box P1 của Khôi; `goc/2.json` vẫn giữ bản trước sửa.
- Kiểm tra point cloud sau đồng bộ thấy hai Track `gid=5` và `gid=16` giảm số điểm nằm trong box đáng kể; đã khôi phục hình học hai Track này theo bản gốc P2 do Khôi gán để tránh mất dữ liệu. Các Track còn lại giữ cập nhật. Trong 16 `gid` chung tại frame 7, lớp đều khớp và còn `gid=16` lệch kích thước trên 15%; xe `gid=3` chỉ hiện trong bản Khôi và cần làm rõ.
- So với bản P1 của Khôi, 16 box mỗi frame 3–7 đều được ghép với một box P2 cùng lớp theo tâm; P2 có thêm xe `gid=3` ở cả 5 frame. Tâm Van `gid=5` trong P2 khác P1 khoảng 0,335 m ở frame 3, 0,368 m ở frame 4 và 0,397 m ở frame 5; cần rà lại vị trí theo point cloud. Ngưỡng 0,3 m chỉ là ngưỡng sàng lọc của lượt kiểm này, không phải tiêu chí chấm của guideline.
- Rà point cloud sau đồng bộ ban đầu: `gid=12` ở frame 4 có 3 điểm thô trong hộp; `gid=16` ở frame 6 có 7 điểm; `gid=3` ở frame 7 có 8 điểm. Điểm trong hộp có thể không thuộc vật; đây là cảnh báo cần xem trực tiếp, không phải kết luận số điểm thật của vật.
- `gid=16` frame 6 chứa 12 điểm thô trong bản gốc, còn 7 sau đồng bộ ban đầu. Track đã được khôi phục về bản gốc; chiều cao trở lại khoảng 1,777 m thay vì 1,313 m theo P1 frame 7 của Khôi/Giang. Cần chốt kích thước với Giang.
- `gid=5` Van ở frame 3–5 chứa 549, 539, 539 điểm thô trong bản gốc, nhưng chỉ 50, 53, 20 điểm sau đồng bộ ban đầu. Track đã được khôi phục về bản gốc; cần rà độ ôm khối và chốt kích thước với nhóm.
- Sau khi khôi phục hai Track, các hộp hiện dưới 10 điểm thô còn `gid=12` tại frame 4 (3 điểm) và `gid=3` tại frame 7 (8 điểm); tất cả hộp khác ở frame 3–7 có ít nhất 10 điểm thô. Đây là số điểm hình học trong hộp và không xác nhận điểm nào thực sự thuộc vật.
- Trong hộp xe `gid=3` cố định tại vị trí frame 3, lần lượt có 11, 17, 10 và 8 điểm LiDAR ở frame 4–7. Không điểm nào trong số này nằm đồng thời trong cuboid `gid=4` tương ứng; tuy vậy, chúng vẫn có thể thuộc vật che khác hoặc môi trường nên chưa đủ để kết luận trạng thái che khuất của xe.
- Riêng frame 7, hộp `gid=3` theo hình học của Khôi chứa 8 điểm; hộp theo hình học frame 8 của Giang chứa 9 điểm. Mở rộng hộp thêm 0,2 m mỗi phía vẫn đếm được 9 điểm ở cả hai cách. Đây là điểm thô trong hộp, không phải số điểm đã xác nhận thuộc xe; vị trí hoặc kích thước hộp chưa được kiểm chứng có thể ảnh hưởng kết quả.
- Đã kiểm tra trực tiếp frame 7 tải từ task CVAT 65: tệp point cloud gốc trùng từng byte với dữ liệu trong backup của bài, cùng SHA-256 `9db29410efe00b7e57735bc7a83bc0dc7c96e8e38146b8240b21816ea87db0a7`. Hai hộp không mở rộng chứa tổng cộng 9 điểm phân biệt: 8 điểm nằm trong cả hai hộp và 1 điểm chỉ nằm trong hộp theo hình học Giang. Điều này loại trừ việc phép đếm đang dùng nhầm file so với task; vẫn cần xác nhận có đúng xe và đúng phạm vi hộp không.
- Mở rộng hợp của hai hộp thêm 0,3 m vẫn có 9 điểm; ở 0,5 m có 12 điểm thô, trong đó có điểm có cao độ gần mặt đường. Kết quả này chưa xác định được chúng thuộc xe hay môi trường, và mâu thuẫn với xác nhận của Khôi về ít nhất 10 điểm thuộc xe. Cần đối chiếu trực tiếp cụm điểm và box trước khi đưa ra kết luận hoặc sửa `Outside`/`Occluded`.

## Rà sơ bộ frame gối 11 với Manh

Đối chiếu P2 của Giang với **P1** của Manh (`nop_bai/p1/4.json`), vì chưa có bản P2 của Manh trong repo tại thời điểm kiểm tra. Thuật toán ghép theo tâm trong bán kính 2 m ghép được 13/13 box và không báo khác lớp. Đây chưa phải xác nhận danh tính hay `gid` P2 của Manh.

Theo công thức ngưỡng của `tools/ghep.py`, ba cặp có kích thước lệch trên 15%: `gid=17` (17,2%), `gid=4` (18,1%) và `gid=15` (15,4%). Cần Giang và Manh đối chiếu trực tiếp trước khi sửa.

## Đối chiếu frame gối 3 với Quang sau khi có P2

Nguồn Quang: `nop_bai/p2/1.json`, SHA-256 `02d417934d78623ea7527e1cbc840654181db376bf0f30fb008fd4f4024a9056`. Ghép theo tâm với ngưỡng 2 m được 17/17 cặp; tất cả cặp có cùng lớp và `gid`. Tuy nhiên, 12 cặp lệch kích thước quá 15% theo `tools/ghep.py`:

| gid | Lớp | Quang L × W × H (m) | Khôi L × W × H (m) | Lệch lớn nhất |
|---:|---|---|---|---:|
| 4 | Car | 4.204 × 1.838 × 1.859 | 4.542 × 1.867 × 2.175 | 17.0% |
| 6 | Cyclist | 1.269 × 0.644 × 1.814 | 2.351 × 0.573 × 1.926 | 85.2% |
| 7 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.962 × 0.761 × 1.787 | 22.4% |
| 8 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.591 × 0.618 × 1.787 | 32.9% |
| 9 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.806 × 0.552 × 1.787 | 16.7% |
| 10 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.601 × 0.630 × 1.787 | 30.7% |
| 11 | Pedestrian | 0.857 × 0.644 × 1.706 | 0.522 × 0.523 × 1.874 | 64.2% |
| 13 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.491 × 0.635 × 1.669 | 60.1% |
| 14 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.573 × 0.634 × 1.669 | 37.1% |
| 15 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.843 × 0.760 × 1.303 | 36.4% |
| 16 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.763 × 0.457 × 1.313 | 41.0% |
| 17 | Pedestrian | 0.786 × 0.644 × 1.777 | 0.472 × 0.628 × 1.648 | 66.3% |

Tại lần đối chiếu trong bảng, kích thước Khôi theo bản frame 7 trước khi khôi phục `gid=16`. Sau khi trả `gid=16` về bản gốc, frame 3 còn 11 cặp lệch quá 15%; hàng `gid=16` trong bảng chỉ lưu số liệu lịch sử. Khôi chọn chiều dài `gid=6` là 2,351 m; Quang vẫn cần đối chiếu và cập nhật phần của mình nếu thống nhất. Các chênh lệch còn lại cũng cần Quang và Khôi chốt; chưa có xác nhận Quang đã sửa.

Với `gid=6` của Giang, sau khi đồng bộ đủ ba kích thước theo frame 7, số điểm thô nằm trong box ở frame 7–11 lần lượt là 108, 153, 197, 255 và 336; trước cập nhật là 108, 152, 198, 259 và 338. Đây là kiểm tra thay đổi phạm vi box, không chứng minh tất cả điểm thuộc cyclist; Giang vẫn cần xem lại độ ôm khối.

### Số điểm thô trong hai box ở frame 3

Đếm điểm nằm trong cuboid 3D của từng bản sau khi khôi phục `gid=16`. Cột chung là số điểm nằm đồng thời trong cả hai box; điểm có thể thuộc môi trường hoặc vật khác nên không dùng riêng số điểm để quyết định box nào đúng.

| gid | Lớp | Trong box Quang | Trong box Khôi | Nằm trong cả hai |
|---:|---|---:|---:|---:|
| 4 | Car | 89 | 136 | 89 |
| 6 | Cyclist | 55 | 56 | 55 |
| 7 | Pedestrian | 209 | 216 | 209 |
| 8 | Pedestrian | 222 | 208 | 208 |
| 9 | Pedestrian | 201 | 200 | 200 |
| 10 | Pedestrian | 185 | 179 | 179 |
| 11 | Pedestrian | 159 | 134 | 134 |
| 13 | Pedestrian | 32 | 31 | 31 |
| 14 | Pedestrian | 40 | 38 | 38 |
| 15 | Pedestrian | 33 | 29 | 28 |
| 17 | Pedestrian | 38 | 30 | 30 |

Riêng `gid=4`, đáy box Quang ở z≈−1,570 m, đáy box Khôi ở z≈−1,751 m. Các điểm thấp trong vùng bán kính 4–6 m quanh xe có phân vị 5% khoảng −1,722 đến −1,730 m; điểm mặt đường thưa nên đây chỉ là gợi ý rà Side view, không phải phép đo mặt đường chắc chắn.

**Trạng thái:** đã rà dữ liệu và cập nhật phần Khôi như trên; các Track của Giang có dao động kích thước vẫn cần Giang/QC xác nhận và xử lý. Chưa có xác nhận đã chuyển kết quả cho Giang/QC.

## Cập nhật sau kết quả Giang và yêu cầu của Khôi

Giang xác nhận bản `nop_bai/p2/3.json` SHA-256 `4fa24362450b7c15c9ac58c17441b0a76e7c36cd1816d250dd198e7cbac4558f` đã sửa các Track và cho biết `gid=3` tại frame 7 chỉ có 9 điểm thuộc xe. Theo yêu cầu, task Khôi đã đặt `Occluded=true` tại frame 7; thêm keyframe frame 8 để không kéo trạng thái này sang các frame sau trong task. Không thay đổi hình học xe.

`gid=15` của Khôi được đặt 0,785605 × 0,643979 × 1,777236 m cho mọi keyframe. Frame 3–6 giữ cao độ đáy cũ; frame 7 đặt đáy z=−1,75 m theo kết quả Giang. Đếm điểm thô trong box mới ở frame 3–7 lần lượt là 33, 37, 36, 41 và 47; số điểm thô không xác nhận chúng đều thuộc người.

Bản Khôi sau cập nhật là `nop_bai/p2/2.json`, SHA-256 `67a67f3a33a531f26a0dacfc1e5e83479fd415006c3415d0bab313d067cbdf61`. Giữ nguyên bản gốc và P2 của Giang. Đối chiếu frame 7: 17 `gid` chung, cùng lớp, không có cặp lệch kích thước quá 15%; `gid=3` của cả hai bật `Occluded`. Kích thước `gid=15` Giang là 0,780 × 0,660 × 1,740 m và Khôi là 0,786 × 0,644 × 1,777 m; hai box không trùng kích thước tuyệt đối. Frame 3 với Quang còn 9 cặp lệch quá 15%: `gid=4, 7, 8, 9, 10, 11, 13, 14, 17`.

Kiểm tra lại cấu trúc bản Giang tại frame 7: 15 vật chung nằm trong Track đang hiện, còn `gid=10/11` là hai Shape riêng. Do đó 17 `gid` chung bao gồm cả Shape; chưa thể suy ra cả 17 vật có Track liên tục qua frame 7. Cần đối chiếu trạng thái hai vật với Giang trước khi đóng kiểm tra tracking.

### Cập nhật `gid=12` frame 4

Đã xem Track 233 (`gid=12`) trên task 65 tại frame 3, 4 và 5: hình chiếu frame 4 thưa hơn nhiều so với hai frame kề; phép đếm trước đó cho 3 điểm thô trong box. Theo yêu cầu Khôi tự quyết, tạm bật cờ Track `Occluded` tại frame 4, theo cách Giang xử lý cùng `gid` có 3 điểm thô ở frame 9. Frame 3/5 vẫn tắt cờ; hình học và các thuộc tính giữ nguyên. Chưa kết luận nguyên nhân thưa điểm hoặc chắc chắn toàn bộ 3 điểm thuộc người.

Bản làm việc xuất lại SHA-256 `cd2f2ef2d1ef232a753f74e5be6a9c8f02dcc143ac6c26d2714d265655af2c19`; so sánh ngữ nghĩa với bản trước xác nhận chỉ cờ này thay đổi (thứ tự thuộc tính trong bản xuất có thể khác). Bản gốc `goc/2.json` vẫn có SHA-256 `fb49e80eeb9616dc71364903390286956802b69d10239b6aa254716308ed6966`.
