# Kiểm tra task 67 sau khi Khôi cập nhật

Khôi báo đã hoàn thành Phase 2; bản task được xuất lưu trước khi rà tại `report/qc/p2_5_task67_sau_khoi_hoan_thanh.json`, SHA-256 `790288fb00e8f2c4d64c6d5a2cb77f7d95190c8c64a744f837e7b628f484676b`. Task có 17 Track, 0 Shape. Các Track `gid=2, 3, 4, 5, 13, 14, 15, 16, 17, 18` là các Track đã có trong bản nháp, có chỉnh sửa trạng thái/điểm; 7 Track mới có `source=manual` nhưng `gid` trống.

| Thứ tự Track trong JSON (đánh số từ 0) | Lớp | Tâm frame 16 (x, y), m | `gid` |
|---:|---|---|---|
| 10 | Pedestrian | 23,54; −8,54 | trống |
| 11 | Pedestrian | 17,05; −4,82 | trống |
| 12 | Pedestrian | 16,66; −5,57 | trống |
| 13 | Pedestrian | 16,70; −6,30 | trống |
| 14 | Pedestrian | 16,80; −6,94 | trống |
| 15 | Pedestrian | 16,25; −7,91 | trống |
| 16 | Car | 15,41; 6,43 | trống |

Các Track mới có tâm cách các Track đã điền ID nhiều mét tại frame 16, nên chưa có căn cứ coi chúng là bản trùng và không tự xóa. Cần xác định vật thực tế, so với sổ ID và các khúc trước, gán đúng `gid` hoặc xử lý theo kết luận của người gán. Các Track cũ vẫn có `source=auto` hoặc `semi-auto`; cần kiểm tra phù hợp quy định của bài. Không tự ghi đè task hoặc xuất vào đường dẫn nộp bài khi còn các điểm này.

Rà thêm tâm theo các bản P2 trước đó: Track 10 cách vị trí `gid=12` ở frame 11 khoảng 1,04 m; Track 16 cách vị trí `gid=1` gần nhất trong frame 0–11 khoảng 0,35 m. Các Track Pedestrian 11–15 cũng nằm gần các vị trí trước đó của nhóm `gid=7–11`. Đây chỉ là gợi ý về vị trí, không xác nhận cùng người/vật; trước cập nhật, sổ ID ghi `gid=1` kết thúc ở frame 13 và `gid=7–12` kết thúc từ frame 7 đến 15. Khôi sau đó chọn giữ các Track như ghi dưới đây; nhóm vẫn cần đối chiếu.

## Cập nhật sau xác nhận của Khôi

Khôi xác nhận có chủ ý gán thêm cả 7 vật ở frame 16–24 sau khi kiểm tra chúng còn trong vùng gán, và sau đó chọn giữ nguyên các Track khi được nêu khả năng chúng nằm ngoài ảnh. Trợ lý đối chiếu thứ tự và vị trí ở các khúc trước, sau đó điền lần lượt cho Track 10–16 các `gid`: 12, 7, 8, 9, 10, 11, 1. Ánh xạ dựa vào vị trí và thứ tự, chưa chứng minh danh tính thực tế; cần nhóm xác nhận, nhất là nhóm năm người gần nhau. `SO_ID.csv` đã cập nhật phạm vi cuối tới frame 24 theo dữ liệu STT5 và ghi chú chờ nhóm đối chiếu; chưa coi khoảng trống giữa các khúc đã được xác nhận.

Rà thêm chuyển động: lấy các vị trí P2 trước frame 12 và không vượt quá frame cuối ghi trong sổ, khớp đường thẳng XY theo thời gian rồi ngoại suy tới frame 16. Sai lệch so với các tâm mới lần lượt là `gid=1`: 0,56 m; `7`: 0,63 m; `8`: 0,74 m; `9`: 0,58 m; `10`: 0,70 m; `11`: 0,60 m; `12`: 0,67 m. Các sai số phù hợp một giả thuyết về thứ tự chuyển động, nhưng phép ngoại suy không chứng minh danh tính, sự hiện diện trong ảnh hay việc vật còn trong vùng gán.

Đã xuất task 67 vào `nop_bai/p2/5.json` và `nop_bai/p2/goc/5.json`; hai tệp cùng SHA-256 `98dd5d47e88b23d6c74e166c774dd2a0691cbb3c7f74f2028c60becaf6e9f240`. Mỗi frame 16–24 không có `gid` trống hoặc trùng. Task có 7 Track `source=manual`, 8 `auto`, 2 `semi-auto`; quy định bài yêu cầu thành viên tự gán, vì vậy nguồn các Track tự động vẫn phải được xử lý và xác nhận. Bản xuất không có nghĩa nhóm đã chốt khúc gối hoặc hoàn tất bài.

### Sửa cờ Occluded của `gid=13/14` ở frame 16–17

Rà ảnh RGB frame 16–17 cho thấy hai người ở mép trái ảnh còn thấy một phần. Trong các box `gid=13/14`, lần lượt có 90/74 điểm LiDAR thô ở frame 16 và 87/46 điểm ở frame 17; các điểm này đều cao hơn đáy box ít nhất 0,3 m. Điểm trong box có thể thuộc vật khác, nên đây là bằng chứng kết hợp ảnh/PCD, không tự chứng minh danh tính từng điểm. Trước sửa cờ Track `Occluded=true` ở cả bốn keyframe trong khi thuộc tính `occlusion=0`.

Theo yêu cầu Khôi hoàn tất phần STT5, trợ lý đã đặt `Occluded=false` cho đúng bốn keyframe (`gid=13/14`, frame 16–17), giữ nguyên hình học và các thuộc tính khác; không thay đổi bảy Track `gid=1, 7–12` Khôi yêu cầu giữ. Task 67 đã xuất lại bản làm việc `nop_bai/p2/5.json`, SHA-256 `a43a7884d95615baec91bd2af28b38fb34f5556a210eafbb0dcd8399758aed78`; bản gốc `goc/5.json` giữ SHA-256 `98dd5d47e88b23d6c74e166c774dd2a0691cbb3c7f74f2028c60becaf6e9f240`. So sánh dữ liệu sau chuẩn hóa thứ tự thuộc tính xác nhận chỉ bốn cờ này thay đổi. Frame 18–20 giữ nguyên và còn cần rà trạng thái.

### Rà point cloud và kích thước trên bản xuất

Đếm các điểm LiDAR thô nằm trong từng cuboid ở frame 16–24: `gid=10` có 8 điểm tại frame 23 và 6 điểm tại frame 24; các box còn lại có ít nhất 10 điểm thô. Một điểm trong hộp chưa chắc thuộc vật và hộp hiện tại có thể chưa ôm đúng cụm; cần xem trực tiếp trước khi quyết định có đủ 10 điểm thực sự thuộc vật hoặc cần dùng trạng thái nào.

Rà hình chiếu từ PCD của `gid=10`: box chứa lần lượt 53, 8 và 6 điểm thô tại frame 22, 23 và 24. Ở frame 23–24 nhiều điểm lân cận nằm ngoài box và có thể thuộc vật khác hoặc mặt đường; không tự mở rộng box để đạt ngưỡng. Bản hiện tại giữ nguyên theo lựa chọn của Khôi đối với bảy Track, còn cần nhóm đối chiếu ảnh và xác nhận trạng thái.

Kích thước thay đổi theo keyframe ở nhiều Track. Một số khoảng dao động dài × rộng × cao lớn nhất (m): `gid=2` 0,63 × 0,11 × 0,07; `gid=3` 0,82 × 0,22 × 0,03; `gid=4` 0,20 × 0,37 × 0,08; `gid=7` 0,53 × 0 × 0,09; `gid=12` 0,34 × 0,12 × 0,12; `gid=18` 1,44 × 0,06 × 0,09. Guideline yêu cầu kích thước ổn định, với ngoại lệ dài/rộng người đi bộ tối đa 0,2 m do bước chân. Không tự lấy kích thước trung vị làm đáp án: cần xác định khung thấy rõ và rà độ ôm, mặt đất trước khi sửa.

### Bản Manh vừa có trên main

Tại commit `77f4008`, `nop_bai/p2/4.json` có 66 Shape, 0 Track và không có `gid`; nội dung JSON trùng `report/qc/manh_task49_sau_kiem_cheo.json` (bản P1 sau kiểm chéo). Do đó chưa thể đối chiếu Track/ID của Manh ở frame 16 dù tên đường dẫn là P2. Không tự chuyển Shape của Manh thành Track hoặc ghi đè bài của Manh.

## Cập nhật sau khi Khôi giao trợ lý tự quyết

- Xem ảnh RGB frame 16–20: `gid=13` áo tối và `gid=14` áo sáng còn lộ một phần đến frame 18; frame 19 người áo tối ra khỏi ảnh còn người áo sáng còn một phần ở mép trái. Trên task 67 đã đặt `Outside` cho `gid=13` từ frame 19; giữ `gid=14` hiện frame 19 và `Outside` từ frame 20. Cờ `Occluded`, thuộc tính `occlusion` và `truncated` của hai Track được cập nhật theo phần nhìn thấy; không đổi bảy Track `gid=1, 7–12` Khôi yêu cầu giữ.
- Ảnh cho thấy Car `gid=2` đã ra khỏi ảnh ở frame 20; đặt `Outside` từ frame 20. Xe SLK `gid=3` còn thấy một phần frame 21 và xe `gid=18` còn thấy ở frame 18–21; bỏ cờ Track `Occluded` ở các frame này và đặt thuộc tính `occlusion` tương ứng. Đây là quyết định của trợ lý theo yêu cầu Khôi, không phải xác nhận độc lập của các thành viên khác.
- Ổn định kích thước 10 Track `gid=2, 3, 4, 5, 13–18` theo các keyframe được chọn trong bản đang làm; giữ đáy từng keyframe. Với `gid=3`, chọn kích thước frame 22, nơi box có 352 điểm thô. Với `gid=15/16`, chọn frame 24 thấy rõ hơn trên RGB. Với `gid=5`, chọn bộ 6,956749 × 2,703150 × 2,501463 m đang dùng ở P2 Khôi/Quang; điều chỉnh tâm XY theo hướng để giữ vị trí mặt sau và giữ đáy. Số điểm thô trong box Van frame 16–24 trước sửa là 562, 553, 528, 544, 511, 527, 525, 504, 502; sau sửa là 548, 553, 529, 545, 510, 525, 523, 482, 500. Điểm thô có thể thuộc môi trường, nên kết quả này không chứng minh toàn bộ hình học đã đúng.
- Bản làm việc `nop_bai/p2/5.json` xuất từ task 67 có SHA-256 `ef2aae0164969d3523e01985bb2f19cbdd8122d9f20cf216801c23f70d1c062a`; bản gốc `goc/5.json` giữ SHA-256 `98dd5d47e88b23d6c74e166c774dd2a0691cbb3c7f74f2028c60becaf6e9f240`. Backup task trước lượt thay đổi này được lưu cục bộ; kiểm tra dữ liệu sau chuẩn hóa xác nhận bảy Track được bảo vệ không đổi.
- Sau cập nhật, 10 Track đã sửa có kích thước không đổi. Hai Track được yêu cầu giữ nguyên vẫn có dao động: `gid=7` dài 0,528 m/cao 0,089 m và `gid=12` dài 0,342 m/rộng 0,117 m/cao 0,118 m; vượt tiêu chí ổn định nếu không có giải thích phù hợp. `gid=10` vẫn chỉ có 8 và 6 điểm thô trong box ở frame 23–24. Cần nhóm đối chiếu bảy Track này và nguồn Track; không coi việc giữ nguyên là chứng minh đạt guideline.
- Frame 16 so với P2 Manh còn 7 cặp lệch kích thước trên 15% (`gid=2, 4, 5, 13, 14, 16, 17`); `gid=5` lệch 35,8% và `gid=16` lệch hướng 175,3°. Các sửa ở STT5 không thay đổi file của Manh hoặc chứng minh các bên đã đồng thuận.

### Đồng bộ kích thước `gid=13/14` theo khúc trước

Theo yêu cầu Khôi tự quyết, chọn kích thước P2 Giang frame 11: `gid=13` 0,44 × 0,59 × 1,74 m và `gid=14` 0,48 × 0,66 × 1,68 m; giữ đáy của từng keyframe và không đổi tâm XY/hướng, cờ hoặc thuộc tính. Tại các frame `gid=13` còn hiện (16–18), số điểm thô trong box trước → sau là 90→94, 81→87, 64→66; `gid=14` frame 16–19 là 74→85, 48→57, 32→35, 28→34. Kiểm riêng từng điểm xác nhận không có điểm thô đang nằm trong box cũ bị loại khỏi box mới. Điều này không chứng minh tất cả điểm thuộc người.

Đối chiếu frame 16 với P2 Manh sau thay đổi: `gid=13/14` lệch kích thước lần lượt 11,5% và 14,0%, dưới ngưỡng 15%; vị trí và danh tính vẫn cần xác nhận. Còn 5 cặp kích thước vượt ngưỡng (`gid=2, 4, 5, 16, 17`) và hướng `gid=16` lệch khoảng 175,3°.

Đã cân nhắc bộ kích thước Manh cho `gid=17`: thử trên PCD frame 18 sẽ loại 13 điểm thô khỏi box hiện tại, trong đó 7 điểm cao hơn đáy ít nhất 0,3 m; ở frame 24 loại 9 điểm, trong đó 5 điểm cao hơn đáy ít nhất 0,3 m. Chưa xác định được các điểm đó thuộc người hay môi trường nên chưa thu nhỏ box chỉ để hết cảnh báo. Với Car `gid=2`, thử bộ Manh ở cùng tâm làm mất lần lượt 307, 5, 270, 338 điểm thô trong frame 16–19; không tự thu nhỏ khi chưa xác định được điểm thuộc xe.

Bản làm việc sau sửa là `nop_bai/p2/5.json`, SHA-256 `9cbd5acc825e88af6e3b5d5b68650fb2c3efb61a23efd90423eddcb425eb750d`; bản gốc giữ SHA-256 `98dd5d47e88b23d6c74e166c774dd2a0691cbb3c7f74f2028c60becaf6e9f240`. So sánh bản xuất trước/sau đã xác nhận chỉ kích thước và tâm z của hai Track thay đổi; giữ nguyên bảy Track Khôi yêu cầu không sửa.

### Rà kích thước `gid=16/17` theo điểm thô trong box

Với `gid=16` frame 16, phạm vi các điểm thô đang nằm trong box cần tối thiểu khoảng 0,811 m theo chiều dài và 0,535 m theo chiều rộng nếu giữ nguyên tâm/hướng. Đã chọn 0,840 × 0,600 m ở frame 16 và giữ rộng/dài các frame 17–24; chiều cao giữ 1,780 m. So với Manh tại frame 16, sai lệch kích thước lớn nhất còn 12,4%.

Với `gid=17`, phạm vi điểm thô trong box frame 16 cần tối thiểu khoảng 0,584 m chiều dài; ở frame 17–24, giá trị lớn nhất khoảng 0,873 m. Đã chọn dài 0,705 m tại frame 16 và 0,900 m tại frame 17–24; giữ rộng và cao. Sai lệch kích thước với Manh tại frame 16 còn 13,3%; dao động chiều dài 0,195 m, không vượt mức 0,2 m cho người đi bộ.

Kiểm tra từng điểm trong PCD frame 16–24 trước/sau xác nhận không điểm thô nào đang nằm trong các box `gid=16/17` bị loại. Điểm thô có thể thuộc vật khác; phạm vi điểm không chứng minh box thật đã ôm đúng toàn bộ người. Tâm, hướng, cờ/thuộc tính và bảy Track Khôi yêu cầu giữ không thay đổi. Bản làm việc mới SHA-256 `05a04023e8921ee77e2cc25575a7092d7a65f3f6cba5c752cf000ac623487d7f`; bản gốc vẫn giữ SHA-256 `98dd5d47e88b23d6c74e166c774dd2a0691cbb3c7f74f2028c60becaf6e9f240`.

### Rà kích thước Car `gid=2/4`

`gid=2` được chọn dài 4,26 m thay cho khoảng 4,277 m; tâm frame 18–19 dịch 0,005 m theo trục dài để giữ các điểm sát mép. Trong frame 16–19, số điểm thô trước và sau lần lượt giữ nguyên ở 1.214, 1.313, 1.312 và 1.157; kiểm từng điểm xác nhận không điểm nào trong box cũ bị loại. Kích thước frame 16 so với Manh còn lệch 14,8%.

`gid=4` được chọn rộng 1,90 m thay cho khoảng 1,798 m, trong khoảng 1,84–1,90 m đã được Giang đề xuất khi rà xe VW T4 ở P1. Frame 16–22 giữ toàn bộ điểm thô trong box cũ và thu thêm lần lượt 7, 5, 12, 14, 24, 32 và 73 điểm thô; điểm thêm có thể thuộc gương, mặt đất hoặc vật khác, cần đối chiếu hình ảnh và point cloud, không coi số điểm là xác nhận tự động. Kích thước frame 16 so với Manh còn lệch 14,6%.

Ở frame 16, chỉ `gid=5` còn lệch kích thước quá 15% so với Manh (35,8%); hướng `gid=16` vẫn lệch 175,3°. Các giá trị dưới ngưỡng không chứng minh hình học đã đúng hay nhóm đã thống nhất. Bản làm việc sau sửa SHA-256 `4ce831f603aa6154dc18386d3ee035c818acb34463e93952beca12c38bc803f6`; bản gốc vẫn là `98dd5d47e88b23d6c74e166c774dd2a0691cbb3c7f74f2028c60becaf6e9f240`.

### Đánh dấu kích thước Van chưa chắc

Sau khi rà ảnh và phân bố điểm thô các frame 0–24, chưa xác định chắc hai đầu thân xe `gid=5`. Đã đặt `uncertain=có` ở frame 16–24 trên task 67, giữ hình học và các trạng thái/thuộc tính khác. Bản xuất mới SHA-256 `8b64a4e4a84c0038dee08448263d9f9196550ee74cbfb7647bf1795c8b66ee16`; so sánh ngữ nghĩa xác nhận chỉ chín giá trị `uncertain` của `gid=5` thay đổi. Bản gốc và bảy Track Khôi yêu cầu giữ nguyên. Cần đối chiếu với Manh để chốt chiều dài.

### Giới hạn 40 m của `gid=5`

Tính khoảng cách ngang ngắn nhất từ gốc LiDAR đến hình chữ nhật đáy box `gid=5`: frame 20 là 39,896 m, frame 21 là 40,860 m, frame 22–24 lần lượt là 41,902; 42,988; 44,061 m. Đếm điểm thô trong box có bán kính ngang không quá 40 m cho frame 19–21 lần lượt 520, 4, 0 điểm; điểm thô chưa được phân loại là điểm thuộc xe. Theo ngưỡng 40 m, giữ box ở frame 20 vì còn giao vùng, đặt `Outside` từ frame 21 và giữ Outside ở các keyframe 22–24 để Track không hiện lại.

Đã lưu task 67 và xuất lại bản làm việc SHA-256 `1d222bad3874c99a44dcc98cd3f09a34bf1e4f271972767705f3c9287152870d`. So sánh ngữ nghĩa với bản trước xác nhận chỉ bốn cờ Outside của `gid=5` thay đổi. Giới hạn 40 m ở frame 20 sát mép và còn phụ thuộc độ chính xác box/điểm; phần kích thước xe vẫn cần đối chiếu với Manh. Bản gốc và bảy Track được yêu cầu giữ không thay đổi.

**Đính chính:** các khoảng cách trên đo từ gốc tọa độ, không chứng minh khoảng cách đến xe ghi hình. `data/NOTICE.md` cho biết PCD đã được chuyển sang hệ tọa độ cố định; chưa tìm thấy vị trí xe ghi hình theo frame để xác định mốc 40 m. Đã khôi phục bốn cờ Outside frame 21–24 về `false` trên task 67 và xuất lại bản làm việc SHA-256 `b9b2742a29b35958250b702a3958b54c67e6af75fbf3e0fccf0213a2722ba915`. So sánh ngữ nghĩa chỉ thay đổi bốn cờ này so với bản ngay trước; bản gốc và bảy Track được yêu cầu giữ không đổi. Cần rà lại ngưỡng 40 m với tọa độ xe ghi hình.

Đã kiểm tra metadata trong backup: cả 25 header PCD đều ghi `VIEWPOINT 0 0 0 1 0 0 0`; `data/manifest.jsonl` liệt kê tên frame và ảnh liên quan, còn `task.json` mô tả task và nhãn. Trong backup không có tệp riêng ghi pose/calibration theo frame. Vì chưa có tài liệu xác nhận trường `VIEWPOINT` được cập nhật theo pose thực sau phép chuyển tọa độ, không thể chỉ từ giá trị mặc định giống hệt này kết luận gốc là vị trí xe ở mọi frame. Cần nguồn pose hoặc xác nhận quy ước của bộ dữ liệu trước khi chốt ngưỡng.

### Kiểm tra `gid=18` khi xuất hiện lại

Track Giang có `gid=18` hiện tại frame 8–10, đánh dấu Outside ở frame 11; bản Manh không có Track `gid=18`, còn bản STT5 cho xe hiện từ frame 18–24. Tâm box Giang ở frame 10 xấp xỉ `(39,98; 6,15; −1,07)` m, còn box STT5 frame 18 là `(40,08; 6,27; 0,84)` m. Khoảng trống frame và chênh lệch z gần 1,91 m cần được kiểm tra trước khi xem đây chắc chắn là cùng xe; tọa độ ở hai frame chưa được bù chuyển động cảm biến.

Đã xem Track 10 của task 67, chi tiết xác nhận `gid=18`, tại frame 18: box có cụm điểm thưa và thuộc tính `occlusion=2`. Rà điểm thô quanh box tại frame 18 cho thấy phân vị 5% độ cao của các điểm trong vành lân cận khoảng z=0,04 m, gần đáy box z=0,15 m; frame 24 tương ứng khoảng z=0,53 m và đáy z=0,61 m. Điểm lân cận có thể thuộc vỉa hè, xe hoặc vật khác, không phải phép đo mặt đường được gắn nhãn. Vì vậy chưa có căn cứ dịch toàn bộ box xuống theo độ cao Giang hay khẳng định ID đúng; cần đối chiếu ảnh/PCD các frame 10–18 và xác nhận cách nối với người giữ sổ ID. Khối STT5 chưa được sửa trong lượt kiểm này.

**Đối chiếu độ cao với các vật khác:** so đáy box ở frame 10 bản Giang và frame 18 bản STT5 cho `gid=2, 4, 5, 15, 16, 17` thấy mức tăng lần lượt khoảng 1,889; 1,847; 1,929; 1,889; 1,904; 1,866 m. `gid=18` tăng khoảng 1,927 m, nằm trong khoảng tương tự. Như vậy sự thay đổi z là hiện tượng chung trong dữ liệu/annotation qua hai frame; chênh lệch z riêng nó không đủ coi `gid=18` là box sai hoặc xe khác. Phép so sánh chưa xác định nguyên nhân biến đổi và chưa chứng minh danh tính của xe sau khoảng trống 11–17. Giữ nguyên box STT5.

Kích thước `gid=18` của Giang ở frame 10 là 3,760 × 1,660 × 1,420 m; của STT5 ở frame 18–24 là 4,593 × 1,564 × 1,382 m. Chiều dài chênh khoảng 22,2% so với giá trị nhỏ hơn. Do khoảng trống và danh tính chưa được xác nhận, đây là dấu hiệu cần kiểm tra, không chứng minh box nào đúng. Theo yêu cầu Khôi tự quyết và guideline cho kích thước chưa chắc, đã đặt `uncertain=có` ở frame 18–24, giữ hình học, `Occluded`, `Outside` và các thuộc tính khác. Bản xuất sau sửa có SHA-256 `5f2fe80fa6718244a84f6f2c2aef20622640f2358d6e7f2cd013eb82938019cd`; so sánh ngữ nghĩa xác nhận chỉ bảy giá trị `uncertain` thay đổi. Bản gốc và bảy Track được yêu cầu giữ nguyên không đổi.
