# Đối chiếu sơ bộ frame 16 — Manh và Thường

Trợ lý đối chiếu dữ liệu theo yêu cầu Khôi. Đây là so sánh **P1** của Manh (`nop_bai/p1/4.json`) với frame 16 của bản QC Thường do Manh sửa (`QC_Thuong_P1_da_sua.zip`); chưa có P2 của Manh nên không kết luận `gid` hoặc trạng thái ở P2 đã khớp. `gid` trong bảng lấy theo bản tracking nháp `report/qc/p2_5_nhap_tu_dong.json`, cần kiểm trực quan, đặc biệt `gid=13/14`.

Sai lệch tâm là khoảng cách hai chiều XY. Sai lệch kích thước lớn nhất là |a−b| / max(min(|a|, |b|), 0,1 m) trên ba trục; sai lệch hướng là góc yaw ngắn nhất. Số liệu làm tròn và không tự quyết định box nào đúng.

| gid nháp | Lớp | Tâm Manh (x, y, z), m | Tâm QC Thường (x, y, z), m | Lệch XY, m | Lệch kích thước lớn nhất | Lệch hướng |
|---:|---|---|---|---:|---:|---:|
| 2 | Car | 23,36; 6,49; 0,29 | 23,65; 6,49; 0,33 | 0,29 | 15,2% | 1,3° |
| 4 | Car | 26,27; 3,86; 0,46 | 26,34; 3,86; 0,49 | 0,07 | 21,1% | 1,3° |
| 5 | Van | 38,71; 0,49; 0,76 | 40,24; 0,36; 0,78 | 1,54 | 57,4% | 3,0° |
| 13 | Pedestrian | 23,65; 8,61; −0,81 | 24,60; 9,00; 0,54 | 1,03 | 62,0% | 0,0° |
| 14 | Pedestrian | 23,70; 8,00; −0,89 | 24,61; 8,52; 0,53 | 1,05 | 24,1% | 0,0° |
| 15 | Pedestrian | 30,35; −3,33; 0,35 | 30,29; −3,31; 0,40 | 0,07 | 14,9% | 5,0° |
| 16 | Pedestrian | 30,61; −4,10; 0,35 | 30,57; −4,08; 0,40 | 0,05 | 23,2% | 175,3° |
| 17 | Pedestrian | 30,65; −4,77; 0,45 | 30,64; −4,78; 0,47 | 0,01 | 50,7% | 4,1° |

Các cặp 13/14 được ghép theo thứ tự tương đối trên vỉa hè, không phải theo khoảng cách gần nhất; cần kiểm tra danh tính khi Manh có P2. Biên bản `KIEM_CHEO.md` đã ghi hai box tương ứng trong P1 Manh bị giữ tọa độ cũ và không có điểm LiDAR, cùng với hướng khác gần 180° của người giữa nhóm ba người. Hai bản Van lần lượt dài khoảng 5,12 m và 8,06 m; cần nhóm chốt theo quan sát, không tự chọn dựa vào phép so sánh.

**Còn mở:** đối chiếu trên CVAT với dữ liệu P2 của Manh; xác nhận `gid`, hướng, kích thước, trạng thái và sửa trong P2 khi có đủ căn cứ. Không chỉnh snapshot P1 đã khóa.

## Kiểm tra bản Manh cập nhật trên remote

Commit `d1001c9` trên `origin/main` bổ sung `report/qc/manh_task49_sau_kiem_cheo.json`, SHA-256 `b0cebac76284d41f88e208337351729b632673c1f4ec853ebf12c66961eaba5f`; bản này có 66 Shape và chưa có Track. Đối chiếu tám box frame 16 với `nop_bai/p1/4.json` đang dùng trong bảng: tất cả ghép được, cùng lớp và cùng toàn bộ tọa độ/kích thước/hướng. Do đó các số liệu hình học trong bảng không đổi khi so với bản Manh mới; chưa kiểm tra các thuộc tính và các frame khác bằng phép đối chiếu này. Đây vẫn chưa phải P2 của Manh và không xác nhận `gid` hay trạng thái.

## Rà phép ghép P2 sau khi có tệp STT4

Tại commit `77f4008`, `nop_bai/p2/4.json` có 66 Shape, không có Track hay `gid`, nội dung annotation trùng bản QC P1 nêu trên. Chạy hàm `ghep(..., CHIA[5], track=True)` trong bộ nhớ với năm JSON hiện tại (không tạo bản ghép hay sửa đầu vào) cho 71 Track và 107 cảnh báo. Trong đó 53 cảnh báo thiếu `gid` đến từ Shape của STT4 ở các frame do STT4 đóng góp; có 25 cảnh báo kích thước lệch quá 15% trên toàn nhóm. Các số này là kết quả sàng lọc của công cụ, không phải 107 lỗi độc lập đã được kiểm trực quan.

Tại frame 16, công cụ thấy 7 box chỉ có ở STT5 (`gid` 1 và 7–12); Khôi xác nhận đã chủ ý gán vì các vật còn trong vùng, nhưng STT4 chưa có box tương ứng và các phạm vi đó đang khác `SO_ID.csv`. Ngoài ra có 7 cảnh báo kích thước, một cảnh báo hướng và 8 cặp không đối chiếu được `gid` do bản STT4 chưa có ID. Ghép theo tâm có thể tráo `gid=13/14`; cần rà trực quan và so P2 thực sự của Manh trước khi chốt.

**Lưu ý về công cụ:** trước lượt sửa tại máy này, `tools/ghep.py` đặt `source="manual"` cho mọi Track trong kết quả ghép, kể cả khi nguồn đầu vào là `auto` hoặc `semi-auto`. Công cụ đã được sửa để giữ nguồn khi nhất quán, ghi `semi-auto` khi trộn nguồn thủ công/tự động và giữ `file` khi có nguồn nhập tệp. Đã kiểm tra các trường hợp nguồn đơn và trộn bằng phép ghép mẫu; ghép thử dữ liệu hiện tại trong bộ nhớ cho 61 Track `manual`, 10 Track `semi-auto` và vẫn còn 107 cảnh báo. Thông tin này không thay thế kiểm tra nguồn gán nhãn theo quy định bài; không nộp bản ghép khi các cảnh báo chưa được xử lý.

## Đối chiếu P2 sau khi Manh xuất Track

Tại commit `6e9abeb`, `nop_bai/p2/4.json` SHA-256 `37a330a4950583f83f68f976594a6b77bce98f2781dcd4ea68cfd3ccbd972c89` có 13 Track. So với `nop_bai/p2/5.json` lúc đối chiếu SHA-256 `98dd5d47e88b23d6c74e166c774dd2a0691cbb3c7f74f2028c60becaf6e9f240`, frame 16 có 8 `gid` chung: `2, 4, 5, 13, 14, 15, 16, 17`; các lớp khớp. Ghép theo `gid` và dùng cùng công thức ở trên thu được số liệu hình học trong bảng đầu tài liệu, gồm 7 cặp lệch kích thước trên 15% (`2, 4, 5, 13, 14, 16, 17`) và `gid=16` lệch hướng khoảng 175,3°. Sau đó STT5 bỏ cờ `Occluded` của `gid=13/14` ở frame 16–17, không đổi hình học; số liệu trên vẫn áp dụng. Các con số không tự xác định box đúng.

Ở frame 16, chỉ STT5 có `gid=1, 7–12`. Khôi đã chọn giữ nguyên bảy Track; Giang ghi nhận chúng đã ra khỏi khung ảnh camera và đề nghị nhóm xem xét. Hai nhận định chưa được chốt chung. `gid=13/14` có tâm hai bản lệch khoảng 1 m; đối chiếu `gid` không tự chứng minh đã gán đúng hai người. Chiều dài `gid=5` là khoảng 5,12 m ở Manh và 8,06 m ở STT5, cần thống nhất trên dữ liệu thực tế.

Đếm điểm LiDAR thô trong từng box của hai bản P2 tại frame 16 (cùng PCD):

| gid | Manh | Thường |
|---:|---:|---:|
| 2 | 1.219 | 1.214 |
| 4 | 1.365 | 1.324 |
| 5 | 569 | 562 |
| 13 | 0 | 90 |
| 14 | 0 | 74 |
| 15 | 121 | 120 |
| 16 | 101 | 99 |
| 17 | 119 | 116 |

Điểm nằm trong cuboid có thể thuộc mặt đường hoặc vật khác; bảng này không khẳng định danh tính, độ ôm hay box nào đúng. Riêng `gid=16`, hướng Manh ở frame 14 và 15 đều khoảng 179,3°, còn frame 16 là 0°; hướng Thường frame 16 khoảng 175,3°. Chênh lệch gần 180° cần Manh đối chiếu hướng di chuyển và cập nhật nếu phù hợp. Hai box Manh `gid=13/14` tại frame 16 không chứa điểm thô theo phép đếm này, phù hợp với cảnh báo P1 đã ghi; cần Manh rà lại vị trí trên CVAT.

Sau khi Khôi giao trợ lý tự quyết, bản STT5 được cập nhật (SHA-256 `ef2aae0164969d3523e01985bb2f19cbdd8122d9f20cf216801c23f70d1c062a`). Bảng đầu và số điểm ở trên là lịch sử trước cập nhật. So lại P2 Manh–STT5 ở frame 16 theo `gid` vẫn có 7 cặp lệch kích thước quá 15%: `gid=2` 15,2%; `4` 21,1%; `5` 35,8%; `13` 62,0%; `14` 24,1%; `16` 23,2%; `17` 50,7%. Hướng `gid=16` vẫn lệch 175,3°. STT5 chọn Van dài 6,956749 m theo P2 Khôi/Quang và giữ mặt sau; Manh chưa xác nhận thay đổi. Bảy Track `gid=1, 7–12` chỉ có ở STT5 được giữ nguyên theo yêu cầu Khôi.

Sau đó STT5 dùng kích thước Giang frame 11 cho `gid=13/14`, giữ đáy và mọi điểm thô trước đó nằm trong box; bản mới SHA-256 `9cbd5acc825e88af6e3b5d5b68650fb2c3efb61a23efd90423eddcb425eb750d`. So với Manh frame 16, `gid=13` còn lệch kích thước 11,5%, `gid=14` còn 14,0%; cả hai không còn vượt ngưỡng 15%. Vẫn còn 5 cặp vượt ngưỡng (`gid=2, 4, 5, 16, 17`), `gid=16` lệch hướng 175,3° và 7 `gid` chỉ có trong STT5. Kích thước gần nhau không chứng minh tâm/danh tính đúng: hai box Manh `gid=13/14` vẫn chứa 0 điểm thô ở frame 16.

Sau khi rà tiếp PCD, `gid=16` frame 16 được đặt dài 0,84 m/rộng 0,60 m và `gid=17` dài 0,705 m ở frame 16, 0,900 m ở frame 17–24; không mất điểm thô nào đang nằm trong box ở frame 16–24. So với Manh tại frame 16, `gid=16` lệch kích thước 12,4%, `gid=17` lệch 13,3%, dưới ngưỡng 15%. Hai Track có dao động dài/rộng tối đa 0,0953 m và 0,195 m, trong mức cho người đi bộ của guideline. Bản STT5 mới SHA-256 `05a04023e8921ee77e2cc25575a7092d7a65f3f6cba5c752cf000ac623487d7f`; còn 3 cặp vượt ngưỡng (`gid=2` 15,2%, `4` 21,1%, `5` 35,8%) và `gid=16` lệch hướng 175,3°. Kết quả không chứng minh các điểm thô đều thuộc người; các chênh lệch còn lại vẫn cần chốt cùng Manh.

Sau cùng, STT5 chọn dài 4,26 m cho `gid=2` và rộng 1,90 m cho `gid=4`; các điểm thô cũ trong box còn hiện đều được giữ. So với Manh ở frame 16, sai lệch kích thước lần lượt còn 14,8% và 14,6%. Với 8 `gid` chung, chỉ `gid=5` còn vượt 15% về kích thước (35,8%); hướng `gid=16` vẫn lệch 175,3°. Bản STT5 SHA-256 `4ce831f603aa6154dc18386d3ee035c818acb34463e93952beca12c38bc803f6`; 7 `gid=1, 7–12` chỉ có ở STT5 vẫn giữ nguyên theo yêu cầu Khôi. Kết quả dưới ngưỡng không tự chứng minh hình học hay danh tính đúng và chưa phải xác nhận của Manh.

### Rà trực quan xe buýt `gid=5`, frame 16

Đã xem Track 4 (`gid=5`) của task 67 trên các hình chiếu Top/Side/Front và ảnh RGB frame 16. Hình chiếu cho thấy cụm điểm tập trung sát một đầu box, không thể nhận rõ cả hai đầu thân xe chỉ từ frame này. Đếm các điểm thô bên trong từng box và chia chiều dài box thành năm đoạn bằng nhau, theo trục dọc từ đầu âm sang đầu dương: bản Manh có `556, 9, 3, 0, 1` điểm; bản STT5 có `543, 2, 3, 0, 0` điểm. Hai box có tâm và hướng hơi khác nhau nên các đoạn không trùng hẳn trong không gian; số điểm bao gồm cả điểm có thể thuộc vật khác.

Phân bố này giải thích vì sao riêng dữ liệu frame 16 không đủ phân biệt chắc chiều dài 5,12 m với 6,96 m. Giữ quyết định hiện tại của STT5 và phần chênh lệch còn mở để đối chiếu thêm với Manh hoặc frame nhìn rõ thân xe; không tự suy ra xe ngắn hơn chỉ để giảm cảnh báo.

Rà thêm điểm thô cao hơn đáy ít nhất 0,3 m trong box `gid=5` trên các khúc frame 0–24: ở frame 0–16, điểm tập trung gần đầu âm của box; từ frame 17–24 có thêm một số điểm rời về phía đầu dương nhưng chưa xác định được chúng thuộc xe. Đã xem trực tiếp hình chiếu frame 24, vẫn thấy cụm dày tập trung ở một đầu. Theo yêu cầu Khôi tự quyết và quy định thuộc tính cho kích thước chưa chắc, task 67 được cập nhật `uncertain=có` cho `gid=5` ở frame 16–24; hình học giữ nguyên. Bản làm việc khi đó có SHA-256 `8b64a4e4a84c0038dee08448263d9f9196550ee74cbfb7647bf1795c8b66ee16`; sau đó đã đặt Outside từ frame 21. Việc đối chiếu chiều dài với Manh chưa hoàn tất.

### Ghép thử trong bộ nhớ sau cập nhật `Outside`

Chạy `ghep(..., CHIA[5], track=True)` trong bộ nhớ với năm tệp P2 tại thời điểm thử, không ghi bản nhóm: kết quả có 18 Track và 27 cảnh báo ghép gần tâm. Phân bố: frame 3 có 9 cảnh báo kích thước; frame 11 có 6; frame 16 có 7 vật chỉ STT5 gán, 2 cảnh báo kích thước, 1 cảnh báo hướng và 2 cảnh báo khác `gid`. Các cảnh báo là dấu hiệu rà tiếp, không đồng nghĩa 27 lỗi độc lập. Nguồn trong kết quả thử gồm 8 Track `manual` và 10 `semi-auto`. Sau đó đã hoàn tác Outside của `gid=5` frame 21–24 do chưa xác định được vị trí xe ghi hình.

Hai cảnh báo khác ID ở frame 16 liên quan `gid=13/14`: phép ghép tham lam theo tâm chọn chéo. Khoảng cách tâm cùng ID Manh–STT5 lần lượt là 1,032 m (`13`) và 1,047 m (`14`); khoảng cách chéo là 0,967 m và 1,349 m. Chênh lệch khoảng cách gần nhất rất nhỏ và box Manh tại frame này không chứa điểm thô, nên không thể kết luận hai ID đã bị tráo chỉ dựa vào phép ghép. Khi giữ `gid` để nối, tâm từ frame 16 Manh sang frame 17 STT5 dịch khoảng 1,19 m (`13`) và 1,16 m (`14`); cần rà đúng người, tâm và trạng thái hai frame trước khi xác nhận nối.
