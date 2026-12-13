# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Lê Tuấn Khôi → Nguyễn Viết Quang | 3 | Hai người đi bộ bên trái | Thiếu hai cuboid `Pedestrian`. | Quang đã kiểm tra và sửa theo xác nhận của Khôi |
| 1 | Lê Tuấn Khôi → Nguyễn Viết Quang | 3 | Người đi xe đạp | Gán nhầm `Pedestrian`; Khôi báo cần là `Cyclist`. | Quang đã kiểm tra và sửa theo xác nhận của Khôi |
| 1 | Lê Tuấn Khôi ↔ Nguyễn Trường Giang | 7 | Các cuboid tại frame gối | Khôi đã kiểm tra và xác nhận đủ box, đúng kích thước, đáy chạm đất. | Giang có các nhận xét khác ở bảng bên dưới; cần đối chiếu lại |

## Kiểm chéo dữ liệu Phase 2 — Khôi → Giang

Trước cập nhật Giang `cd81d0d`, đã đối chiếu `nop_bai/p2/2.json` và `nop_bai/p2/3.json` theo `gid`, lớp, frame và kích thước. Tại frame 7–11, bản Giang không có `gid` trống hoặc trùng trong cùng frame. Sau khi cập nhật kích thước theo P1 frame 7 và trả hai Track về bản gốc do giảm số điểm trong hộp, 16 `gid` chung ở frame 7 khớp lớp, còn `gid=16` lệch kích thước quá 15%. Bản Khôi còn hiển thị thêm xe `gid=3`; Khôi xác nhận xe vẫn nhìn thấy một phần và có ít nhất 10 điểm thuộc xe, nhưng phép đếm thô trong các hộp hiện có cho kết quả khác; cần đối chiếu trực tiếp.

Chi tiết từng `gid`, frame và kích thước cùng hash nguồn nằm ở [kiểm chéo P2 Khôi – Giang](report/qc/kiem_cheo_p2_khoi_giang.md). Đây là kết quả rà JSON; cần xác nhận bằng hình ảnh/point cloud và trao đổi với Giang, QC trước khi kết luận hoặc đóng lỗi. Chưa ghi nhận chủ khúc đã sửa.

Sau khi nhận P2 của Quang, đã đối chiếu frame 3 với Khôi: 17/17 cặp cùng lớp và `gid`; trước sửa Cyclist Quang có 11 cặp lệch kích thước quá 15%, sau sửa còn 10. Số liệu mới ở phần cập nhật Quang cuối biên bản; tài liệu Khôi giữ lịch sử trước lần sửa này.

Khôi chọn chiều dài cyclist `gid=6` là 2,351 m. Bản làm việc P2 của Giang đã đồng bộ kích thước theo frame 7 tại frame 8–12, giữ nguyên bản gốc; Quang đã cập nhật Cyclist thành 2,351 × 0,573 × 1,926 m trên toàn Track và xuất lại bản làm việc; bản gốc giữ nguyên.

### Phản hồi & cập nhật sau kiểm chéo P2 — Giang (STT 3) và rà soát sổ ID (`SO_ID.csv`)

Đã rà trực tiếp trên point cloud `.pcd`, ảnh camera `frame_07.jpg`–`frame_11.jpg` của `cvat/d26_nhom_backup.zip` và đối chiếu tự động bằng `tools/ghep.py --track` giữa `nop_bai/p2/1.json`, `nop_bai/p2/2.json`, `nop_bai/p2/3.json`. Giữ nguyên bản gốc `nop_bai/p2/goc/3.json` (SHA-256 `76909cbc2a73882f2d54a350a14669c7a5994654f5b39f816a4444cbf82b2763`); bản làm việc sau xử lý kiểm chéo `nop_bai/p2/3.json` có SHA-256 `4fa24362450b7c15c9ac58c17441b0a76e7c36cd1816d250dd198e7cbac4558f`.

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 2 | 2 → 3 (phản hồi kiểm chéo Khôi) | 7–11 | Toàn bộ 16 Track trong `p2/3.json` | Dao động kích thước giữa frame 7 và 8–11 (`gid=5` lệch dài 0,462 m; `gid=7,9,15,16,17` lệch dài >0,2 m; `gid=12,15,16` lệch cao 0,197–0,437 m). | Đã chuẩn hóa toàn bộ 7 Track xe (`gid=1–6, 18`) đạt dao động 0,000 × 0,000 × 0,000 m; 9 Track `Pedestrian` đạt dao động cao 0,000 m và dài/rộng ≤ 0,198 m đúng `GUIDELINE.md`, không làm giảm điểm LiDAR; giữ nguyên `p2/goc/3.json`. |
| 2 | 2 → 3 (phản hồi kiểm chéo Khôi) | 7 | Car `gid=3` (SLK tại x≈31.65, y≈6.30 m) | Chỉ Khôi hiển thị tại frame 7; kiểm point cloud xác nhận F4–F6 có 12, 18, 11 điểm; F7 có 9 điểm LiDAR (<10 điểm) và thấy một phần đầu xe sau cyclist trên RGB; F8 có 28 điểm. | Đã bổ sung keyframe frame 7 vào Track `gid=3` với `occluded=true` (đúng `GUIDELINE.md` §4 cho vật bị che tạm dưới 10 điểm) và cập nhật mô tả `SO_ID.csv`; hết lỗi `chỉ người 2 gán` tại frame 7. |
| 2 | 2 → 3 (phản hồi kiểm chéo Khôi) | 7 | Pedestrian `gid=16` tại x≈33.96, y≈−4.64 m | Lệch kích thước >15% với Khôi ở frame 7 do bản P1 frame 7 chỉ cao 1,313 m (nổi đáy). | Đã chỉnh `gid=16` về chiều cao ổn định 1,730 m (0,690 × 0,580 × 1,730 m tại F7, đáy chạm vỉa hè z=−1,75 m, 19 điểm LiDAR); lệch so với Khôi (0,786 × 0,644 × 1,777 m) còn ≤ 13,9% → hết cảnh báo frame 7. |
| 2 | 2 → 3 (phản hồi kiểm chéo Khôi) | 7–11 | Cyclist `gid=6` và Pedestrian `gid=12` | Cần xác nhận độ ôm khối `gid=6` (2,351 × 0,573 × 1,926 m theo `QUYET_DINH.md` #6) và trạng thái `Occluded` của `gid=12` ở frame 9. | Đã kiểm LiDAR: giữ đúng kích thước `2,351 × 0,573 × 1,926 m` cho `gid=6`, chỉnh đáy frame 7 từ z=−1,928 m lên mặt đường z=−1,800 m (giữ nguyên 108 điểm); xác nhận `gid=12` có 11, 11, 3 (`occluded=true` sau thân cây), 105, 98 điểm ở F7–11 với kích thước ổn định 0,660 × 0,560 × 1,840 m. |
| 2 | 3 → 2 (đối chiếu frame gối 7 & rà `gid`) | 7 | Pedestrian `gid=15` tại x≈33.63, y≈−3.81 m | Bản Giang đã chuẩn hóa về chiều cao thực 1,740 m chạm vỉa hè (z=−1,75 m, khớp Quang 1,777 m), nhưng `p2/2.json` của Khôi vẫn giữ chiều cao 1,303 m (đáy nổi z=−1,392 m), gây cảnh báo >15% ở cả frame 3 (với Quang) và frame 7 (với Giang). | Đề nghị Khôi khôi phục `gid=15` trong `p2/2.json` về 0,786 × 0,644 × 1,777 m tương tự cách đã xử lý `gid=16`. |
| 2 | 3 (Giữ sổ ID) → nhóm | 0–11 | Rà soát nhất quán `gid` trên `p2/1.json`, `p2/2.json`, `p2/3.json` | Kiểm khớp toàn bộ `gid` và lớp với `SO_ID.csv` (18 vật thể). | `p2/1.json` (Quang, F0–3): 17/17 `gid` và lớp khớp `SO_ID.csv` (đã xác nhận `gid=4` đổi xong sang `Car` cả F0–3; chỉ còn `gid=6` dài 1,269 m cần đồng bộ). `p2/2.json` (Khôi, F3–7): 17/17 `gid` và lớp trong F3–7 khớp `SO_ID.csv`; lưu ý còn 222 Shape P1 rỗng `gid` nằm ngoài khúc (F0–2, F8–24), các Track chưa có keyframe `Outside` tại F8 và `gid=12` tại F4 chỉ có 3 điểm thô (xem xét đặt `occluded=true`). Chờ `p2/4.json` và `p2/5.json` để rà đủ 5 thành viên và thực hiện kiểm chéo `3 → 4`. |
| 2 | 3 → 2 (chốt frame gối 7) | 7 | Pedestrian `gid=15` và Car `gid=3` | Khôi đề nghị chốt chiều cao `gid=15` (`1,303 m` vs `1,740 m`) và cờ `Occluded` của `gid=3` tại frame 7. | **Chốt `gid=15`:** giữ chiều cao thật chạm vỉa hè (`1,740 m`, đáy `z=−1,750 m`) vì mặt vỉa hè F7 tại `(32.32,−3.63)`/`(34.64,−3.68)` ở `z=−1,72..−1,75 m`, F8 có 6 điểm (`−1,68..−1,51 m`) và F10 có 10 điểm (`−1,74..−1,42 m`) dưới đáy `−1,392 m` của Khôi; đề nghị Khôi khôi phục `gid=15` về `0,786 × 0,644 × 1,777 m` (đóng cả F3 và F7). **Chốt `gid=3`:** giữ `Occluded=true` tại F7 vì toàn vùng rộng quanh xe (`x∈[29.0,34.5], y∈[4.8,7.8]`) chỉ có 14 điểm gồm 5 điểm mặt đường (`y≤5.34, z≤−1.74`) và đúng **9 điểm thuộc xe SLK** (`<10` điểm); đề nghị Khôi bật `Occluded=true` tại F7. **Bản `nop_bai/p2/3.json` (SHA-256 `4fa24362...`) đã khớp kết quả chốt, không cần xuất lại.** |
| 2 | 3 → 4 (kiểm lại bản sửa Mạnh) | 11–16 | `report/qc/manh_task49_sau_kiem_cheo.json` và `nop_bai/p2/4.json` | Kiểm tra lại 9 phát hiện P1 và trạng thái P2 của STT 4 sau commit `d1001c9` & `bcc5be6`. | Hai tệp giống hệt nhau (**66 Shape, 0 Track, toàn bộ `gid=""`**, thiếu `nop_bai/p2/goc/4.json`). Trong 9 phát hiện P1: đã đóng 1 mục (`Car gid=1` F11–12 đặt `truncated=có`, F11 `occlusion=0`); 8 mục còn lại vẫn mở (F16 2 Pedestrian vỉa hè trái vẫn 0 điểm LiDAR ở `z=−0.81/−0.89`; F16 Pedestrian giữa vẫn `yaw=0°`; F11 3 Pedestrian vẫn nổi đáy `−1.54/−1.58`; VW T4 vẫn rộng `2,14–2,22 m`; F14–16 Car đen vẫn `occlusion=1`; F15 Pedestrian vẫn cao `1,37 m`; F16 SLK vẫn thiếu). Chờ Mạnh tạo Track + điền `gid` cho `p2/4.json` và lưu `p2/goc/4.json`. |
| 2 | 3 (Giữ sổ ID) → nhóm | 16–24 | Rà soát `gid` và RGB trên `nop_bai/p2/5.json` (Thường, `QUYET_DINH.md` #7) | Kiểm khớp 17 Track của STT 5 với `SO_ID.csv` và kiểm điều kiện nhìn thấy trên camera RGB đối với 7 Track bổ sung (`gid=1`, `gid=7–12`). | 17/17 Track trong `p2/5.json` khớp `gid` và lớp trong `SO_ID.csv`, không trùng `gid`. Tuy nhiên kiểm trực tiếp ảnh camera `frame_16.jpg` cho thấy cả **7 vật `gid=1`, `gid=7–12` đã đi ra sau/ngoài khung hình RGB** (chỉ còn `gid=2, 3, 4, 5, 13, 14, 15, 16, 17` và `gid=18` từ F18 trong góc nhìn camera); chuyển nhóm & Khôi xem xét theo `GUIDELINE.md` §1 (*gán vật nhìn thấy trong ảnh camera*). |

## Đối chiếu tệp P1 Quang – Khôi

Quang đã xác nhận kiểm chéo với Khôi trong trao đổi. Các nhận xét Khôi báo và Quang đã sửa được ghi ở bảng trên; các phát hiện khác bên dưới giữ nguyên trạng thái riêng.

Các dòng dưới do hàm `so_sanh` trong `tools/ghep.py` phát hiện trên `nop_bai/p1/1.json` và `nop_bai/p1/2.json` ở lần đối chiếu ban đầu, trước khi sửa lớp theo review STT5. Cần Quang/Khôi xem camera và point cloud, xác nhận cách xử lý rồi cập nhật trạng thái.

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | 1 → 2 (đối chiếu tệp bằng script) | 3 | Car tại x=31.9, y=6.3 m | chỉ người 1 gán | Chờ Quang/Khôi xác nhận trên CVAT |
| 1 | 1 → 2 (đối chiếu tệp bằng script) | 3 | Pedestrian tại x=12.9, y=-5.0 m | kích thước lệch quá 15% | Chờ Quang/Khôi xác nhận trên CVAT |
| 1 | 1 → 2 (đối chiếu tệp bằng script) | 3 | Pedestrian tại x=35.2, y=-5.3 m | kích thước lệch quá 15% | Chờ Quang/Khôi xác nhận trên CVAT |
| 1 | 1 → 2 (đối chiếu tệp bằng script) | 3 | Pedestrian tại x=12.7, y=-6.0 m | kích thước lệch quá 15% | Chờ Quang/Khôi xác nhận trên CVAT |
| 1 | 1 → 2 (đối chiếu tệp bằng script) | 3 | Pedestrian tại x=35.1, y=-4.6 m | kích thước lệch quá 15% | Chờ Quang/Khôi xác nhận trên CVAT |
| 1 | 1 → 2 (đối chiếu tệp bằng script) | 3 | Pedestrian tại x=21.5, y=8.0 m | kích thước lệch quá 15% | Chờ Quang/Khôi xác nhận trên CVAT |
| 1 | 1 → 2 (đối chiếu tệp bằng script) | 3 | Pedestrian tại x=21.5, y=8.7 m | kích thước lệch quá 15% | Chờ Quang/Khôi xác nhận trên CVAT |
| 1 | 1 → 2 (đối chiếu tệp bằng script) | 3 | Pedestrian tại x=35.1, y=-3.8 m | kích thước lệch quá 15% | Chờ Quang/Khôi xác nhận trên CVAT |
| 1 | 1 → 2 (đối chiếu tệp bằng script) | 3 | Truck tại x=38.4, y=3.7 m | khác lớp: Truck / Car | Đã đổi label frame 3 trong `p1/1.json` thành Car theo review STT5; giữ nguyên `goc/1.json` |

Nguồn: `1.json` SHA-256 `38b3723cf6ca76554b8e006d7ba3e91bc34951c2947948ef3912c12cca5b6abf`; `2.json` SHA-256 `9bd155a8948e3f0cf3b9528415ad7252de16f2d50b781cb152fcc9f0b42bdab8`. CSV chi tiết tạm: `khac_biet_p1_quang_khoi.csv` (được Git bỏ qua).

## Đối chiếu P1 Quang (STT1) – Thường (STT5)

Các nhận xét dưới đây được kiểm tra trên task review CVAT, frames 0 và 3. Chờ STT1 xác nhận và cập nhật annotation; giữ nguyên bản gốc `goc/1.json`.

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | 5 → 1 (review CVAT) | 0 | Cyclist tại x=29.56, y=4.29 m | Box chưa đúng kích thước/vị trí: đáy cao hơn mặt đường và còn điểm LiDAR phía dưới; phần trên dư nhiều so với đỉnh đầu. Kích thước hiện tại 1.269 × 0.644 × 1.814 m, cần căn lại để ôm vật thể theo guideline. | Chờ STT1 chỉnh annotation |
| 1 | 5 → 1 (review CVAT) | 0 | Car gần Truck nhất, Car tại x=31.87, y=6.39 m | Đáy box ước tính z=−1.712 m, thấp hơn nhẹ so với các điểm LiDAR mặt đường gần nhất (khoảng z=−1.67 đến −1.70 m; chênh khoảng 1–4 cm). Điểm mặt đường thưa nên cần STT1 xác nhận trên Side view. | Chờ STT1 xác nhận/chỉnh nếu cần |
| 1 | 5 → 1 (review CVAT) | 3 | Car được chỉ trong ảnh kiểm tra | Box ngắn, chưa bao hết phần đuôi xe theo quan sát RGB và point cloud; cần kéo dài theo thân xe để bao hết vật thể. | Chờ STT1 chỉnh annotation |
| 1 | 5 → 1 (review CVAT) | 3 | Box tại x=38.4, y=3.7 m | Đang gán class Truck nhưng vật thể là Car; đổi class Truck → Car. | Đã đổi label tại frame 3 trong `p1/1.json` thành Car theo review này; giữ nguyên `goc/1.json` |

## Kiểm chéo P1 Giang (STT3) → Manh (STT4) và đối chiếu frame gối 7, 11

Các phát hiện dưới đây được rà soát trực tiếp trên point cloud `.pcd`, ảnh camera RGB các frame 7–16 của `cvat/d26_nhom_backup.zip` và đối chiếu tự động bằng `tools/ghep.py` với `nop_bai/p1/2.json`, `nop_bai/p1/3.json`, `nop_bai/p1/4.json`, `nop_bai/p1/5.json`. Giữ nguyên bản gốc trong `nop_bai/p1/goc/`.

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | 3 → 4 (review LiDAR & RGB) | 16 | 2 Pedestrian vỉa hè trái tại x=23.65, y=8.61 m và x=23.70, y=8.00 m | Cả 2 khối bị giữ nguyên tọa độ từ frame 11 (z=−0.81/−0.89 m, chứa 0 điểm LiDAR), trong khi đám điểm thực tế ở frame 16 ở x≈24.5–24.7, y≈8.5–9.0 m và mặt vỉa hè đã nâng lên z≈−0.4 m (đỉnh đầu z≈1.23–1.33 m). Cần dời khối ôm đúng đám điểm và hạ đáy chạm vỉa hè. | Chờ STT4 chỉnh annotation |
| 1 | 3 → 4 (review LiDAR & RGB) | 16 | Pedestrian giữa nhóm 3 người vỉa hè phải tại x=30.61, y=−4.10 m | Hướng khối đang đặt yaw≈0° (hướng +x), ngược 180° so với hướng di chuyển thực tế (−x, yaw≈±180°) và ngược với frame 11–15 cũng như `5.json`. Cần xoay lại hướng mũi về −x. | Chờ STT4 chỉnh hướng |
| 1 | 3 → 4 (review LiDAR & RGB + ghep.py) | 11 | 3 Pedestrian nhóm đi ngược chiều vỉa hè phải tại x=32.37, y=−3.79; x=32.73, y=−4.57; x=32.55, y=−5.28 m | Đáy cả 3 khối nổi cao khoảng 22–24 cm so với mặt vỉa hè (đáy −1.54 đến −1.58 m so với mặt vỉa hè z≈−1.78..−1.80 m), khiến chiều cao bị ngắn (1.51 / 1.53 / 1.36 m) và lệch kích thước >15% tại frame gối 11. Cần hạ đáy chạm mặt vỉa hè. | Chờ STT4 chỉnh cao độ/kích thước |
| 1 | 3 → 4 (review LiDAR & RGB + ghep.py) | 11–16 | Car xanh đi ngược chiều (VW T4) tại y≈3.5–3.9 m | Chiều rộng khối 2.14–2.22 m rộng hơn thân xe thực tế không tính gương (~1.77–1.85 m theo point cloud dưới tầm gương), gây lệch kích thước >15% tại cả frame gối 11 (với STT3) và frame gối 16 (với STT5). Cần thu gọn chiều rộng ôm sát thân xe (~1.84–1.90 m). | Chờ STT4 chỉnh kích thước |
| 1 | 3 → 4 (review RGB) | 11–12 | Car đỗ đầu lề trái tại x=15.75, y=6.07 m | Tại frame 12 xe bị cắt hơn nửa thân ở mép trái ảnh RGB nhưng đang đặt `truncated=không` (cần đổi thành `có`); tại frame 11 xe chỉ bị cắt mép ảnh, không bị vật khác che nên xem xét đổi `occlusion=1` → `0`. | Chờ STT4 chỉnh thuộc tính |
| 1 | 3 → 4 (review RGB) | 14–16 | Car đen đỗ lề trái tại x≈23.4–23.7, y≈6.1–6.5 m | Đang đặt `occlusion=1` ở frame 14–16 dù người đi xe đạp đã đi qua và thân xe thấy rõ hoàn toàn trên RGB. Cần đổi `occlusion=0` (đồng bộ với `5.json` ở frame 16). | Chờ STT4 chỉnh thuộc tính |
| 1 | 3 → 4 (review LiDAR) | 15 | Pedestrian bên phải cặp vỉa hè trái tại x=24.51, y=8.33 m | Chiều cao khối giảm đột ngột xuống 1.37 m (lệch so với 1.66–1.68 m ở frame 12–14), đáy nổi cao ~20 cm so với vỉa hè (đáy −0.61 m, vỉa hè z≈−0.82 m). Cần hạ đáy chạm vỉa hè. | Chờ STT4 chỉnh cao độ/kích thước |
| 1 | 3 → 4 (review LiDAR & RGB) | 16 | Car đen đỗ thứ 3 lề trái (SLK) tại x≈31.5, y≈6.7 m | Chưa được gán ở frame 16 (cả `4.json` và `5.json` đều bỏ trống), trong khi point cloud vẫn còn 34 điểm (`x=29.48..31.79`, cách ~20 m) và mũi xe vẫn thấy trên RGB sau xe VW T4 (`occlusion=2`). Đề nghị STT4 và STT5 xác nhận trên CVAT. | Chờ STT4/STT5 xác nhận |
| 1 | 3 → 4 (đối chiếu nhóm) | 11–16 | Van (xe buýt/van phía trước) tại y≈0.3–0.5 m | Chiều dài khối đang đặt 5.06–5.14 m, lệch >15% so với `5.json` ở frame 16 (8.06 m) do chỉ thấy mặt sau. Đề nghị nhóm chốt một chiều dài ước lượng chuẩn vào `QUYET_DINH.md`. | Chờ nhóm thống nhất |
| 1 | 3 → 2 (đối chiếu frame gối 7) | 7 | 2 Pedestrian vỉa hè phải tại x=13.7, y=−8.3 m và x=14.2, y=−7.5 m | Chỉ người 2 gán; kiểm ảnh RGB frame 7 cho thấy cả 2 người đã ra ngoài mép phải ảnh camera. Đề nghị STT2 kiểm lại và gỡ khỏi frame 7 theo guideline. | Chờ STT2 xác nhận trên CVAT |
| 1 | 3 → 2 (đối chiếu frame gối 7) | 7 | Car đỗ thứ 4 lề trái tại x=40.0, y=6.2 m | Chỉ người 3 gán; tại frame 7 xe cách xe ghi hình ~35.5 m (≤ 40 m), có 36 điểm LiDAR và thấy rõ phần đuôi trên RGB giữa xe SLK và xe VW T4 (`occlusion=2`). Đề nghị STT2 xác nhận trên CVAT. | Chờ STT2 xác nhận trên CVAT |
| 1 | 3 → 2 (đối chiếu frame gối 7) | 7 | 2 Pedestrian nhóm vỉa hè phải tại x=33.6, y=−3.8 m và x=33.8, y=−4.6 m | Lệch kích thước >15% tại frame 7: `2.json` đặt chiều cao 1.30 m và 1.31 m (đáy nổi cao ~27–36 cm trên vỉa hè), trong khi `3.json` hạ đáy chạm vỉa hè với chiều cao 1.74 m và 1.72 m. | Chờ STT2/STT3 chốt trên CVAT |

Nguồn đối chiếu: `3.json` SHA-256 `2cfa478528578a62a0b81b1acc13f88b3390b0ca68c3110604aadc3c3183ed17`; `4.json` SHA-256 `e757d072e304825ad878eedaebc06f4a70c373aca12d29202a8639747813ffbd`; `2.json` SHA-256 `9bd155a8948e3f0cf3b9528415ad7252de16f2d50b781cb152fcc9f0b42bdab8`.

### Cập nhật bản làm việc Quang theo review STT5

Đã áp dụng đúng một thay đổi nhãn được STT5 yêu cầu: frame 3, tâm x≈38.4 m/y≈3.7 m, `Truck` → `Car`. Tọa độ, kích thước, hướng và các thuộc tính khác không đổi. Bản gốc `nop_bai/p1/goc/1.json` giữ nguyên SHA-256 `38b3723cf6ca76554b8e006d7ba3e91bc34951c2947948ef3912c12cca5b6abf`. Các nhận xét hình học khác vẫn chờ chỉnh trên CVAT.

## Tổng hợp lần ghép P1 đủ 5 thành viên

Đã ghép đủ 5 bản làm việc, giữ frame gối cho người đứng trước: **303 Shape, đủ 0–24**. Lần đầu có **25** dòng CSV; sau khi áp dụng đúng một sửa lớp theo review STT5 còn **24** dòng. Chưa chốt QC/Phase 1.

| Frame gối | Chủ khúc phối hợp | Cảnh báo CSV còn mở |
|---|---|---:|
| 3 | Quang / Khôi | 8 |
| 7 | Khôi / Giang | 5 |
| 11 | Giang / Manh | 3 |
| 16 | Manh / Thường | 8 |

Chi tiết tại [CSV hiện tại](report/qc/khac_biet_p1_hien_tai.csv), số liệu ban đầu tại [CSV lần đầu](report/qc/khac_biet_p1_lan_dau.csv). Các nhận xét kiểm chéo trực quan ngoài CSV (đáy, điểm LiDAR, thuộc tính) vẫn phải xử lý riêng theo các bảng phía trên.

## Khóa snapshot P1 theo yêu cầu Quang

Mốc `Phase 1`/tag `phase-1` giữ nguyên bản ghép 303 Shape và **24 dòng CSV còn mở**. Các dòng đang chờ xác nhận phía trên không được tự đóng khi khóa. Từ đây giữ nguyên `nop_bai/p1/`; nếu tiếp tục chỉnh khi làm P2, ghi nhận ở Phase 2 và lưu `nop_bai/p2/`. Chưa xác nhận được mốc push trước phút 130.

## Kiểm chéo P1 Manh (STT4) → Thường (STT5)

Theo xác nhận của Phạm Đức Manh, đã kiểm tra task P1 của Thường trong frame 16–24, phát hiện nhiều cuboid bị lệch so với cụm điểm LiDAR và đã chỉnh sửa trên task QC riêng.

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | 4 → 5 (Manh → Thường; review CVAT) | 16–24 | Nhiều cuboid trong bài của Thường | Nhiều cuboid bị lệch so với cụm điểm LiDAR. | Manh đã sửa trên task `QC_Thuong_P1` (task 50/job 53) và xuất ZIP sau kiểm chéo; chờ Thường xác nhận bản sửa. |

Bằng chứng: bản backup `QC_Thuong_P1_da_sua.zip` đã xuất và đối chiếu khớp dữ liệu đang lưu trên task 50/job 53, có 67 Shape tại frame 16–24, SHA-256 `e5142f421484b7c018b7c167024435bfb3b8b755bb395998eb8b30fbd604e5d5`. Bản sửa nằm trong ZIP QC; snapshot `nop_bai/p1/` đã khóa của nhóm được giữ nguyên.

## Bản sửa Manh theo kiểm chéo Giang — task 49/job 52

Manh xác nhận đã chỉnh sửa phần frame 11–16 trên CVAT theo các góp ý kiểm chéo của Giang. Bản đang lưu đã được xuất và đối chiếu khớp dữ liệu task 49/job 52.

| Phase | Người kiểm → chủ khúc | Frame | Nội dung cập nhật | Trạng thái |
|---|---|---|---|---|
| 1 — bản sửa sau mốc khóa | 3 → 4 (Giang → Manh) | 11–16 | Manh đã chỉnh sửa trên CVAT theo góp ý của Giang và xuất bản sửa mới. | Đã xuất bản sửa; chờ Giang kiểm tra lại trước khi đóng từng nhận xét. |

Bản sửa: [report/qc/manh_task49_sau_kiem_cheo.json](report/qc/manh_task49_sau_kiem_cheo.json), có **66 Shape, 0 Track**, SHA-256 `b0cebac76284d41f88e208337351729b632673c1f4ec853ebf12c66961eaba5f`. JSON được giữ nguyên nội dung xuất từ CVAT. ZIP backup `Manh_task49_sau_kiem_cheo_20261212_223023.zip` được lưu cục bộ, không đưa lên Git.

Snapshot P1 đã khóa và các bản `goc/` được giữ nguyên. Bản JSON sửa sau kiểm chéo này là dữ liệu tham khảo để chuyển các chỉnh sửa sang P2; chưa phải bài tracking P2 hoàn chỉnh. Các nhận xét Giang ghi trước đó vẫn giữ lịch sử và chờ xác nhận lại.

## P2 Khôi đối chiếu Quang tại frame gối 3

Khôi gửi kết quả 17 cặp khớp lớp/gid, 11 cặp lệch kích thước. Lần đầu kiểm cột Quang từ JSON; sau đồng bộ main `bcc5be6`, đã đối chiếu trực tiếp cả hai JSON: 17/17 gid/lớp khớp, cảnh báo kích thước giảm 11 → 10 sau sửa Cyclist. Các kích thước Quang trong bảng là số trước sửa để giữ lịch sử.

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 4 / Car | Quang 4.204 × 1.838 × 1.859 m; Khôi đề xuất 4.542 × 1.867 × 2.175 m; lệch >15% ít nhất một chiều | Chờ chốt kích thước sau rà camera/point cloud |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 6 / Cyclist | Quang 1.269 × 0.644 × 1.814 m; Khôi đề xuất 2.351 × 0.573 × 1.926 m; lệch >15% ít nhất một chiều | Đã sửa toàn Track thành 2,351 × 0,573 × 1,926 m, giữ đáy; bản xuất khớp working, gốc giữ nguyên |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 7 / Pedestrian | Quang 0.786 × 0.644 × 1.777 m; Khôi đề xuất 0.962 × 0.761 × 1.787 m; lệch >15% ít nhất một chiều | Chờ chốt kích thước sau rà camera/point cloud |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 8 / Pedestrian | Quang 0.786 × 0.644 × 1.777 m; Khôi đề xuất 0.591 × 0.618 × 1.787 m; lệch >15% ít nhất một chiều | Chờ chốt kích thước sau rà camera/point cloud |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 9 / Pedestrian | Quang 0.786 × 0.644 × 1.777 m; Khôi đề xuất 0.806 × 0.552 × 1.787 m; lệch >15% ít nhất một chiều | Chờ chốt kích thước sau rà camera/point cloud |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 10 / Pedestrian | Quang 0.786 × 0.644 × 1.777 m; Khôi đề xuất 0.601 × 0.630 × 1.787 m; lệch >15% ít nhất một chiều | Chờ chốt kích thước sau rà camera/point cloud |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 11 / Pedestrian | Quang 0.857 × 0.644 × 1.706 m; Khôi đề xuất 0.522 × 0.523 × 1.874 m; lệch >15% ít nhất một chiều | Chờ chốt kích thước sau rà camera/point cloud |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 13 / Pedestrian | Quang 0.786 × 0.644 × 1.777 m; Khôi đề xuất 0.491 × 0.635 × 1.669 m; lệch >15% ít nhất một chiều | Chờ chốt kích thước sau rà camera/point cloud |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 14 / Pedestrian | Quang 0.786 × 0.644 × 1.777 m; Khôi đề xuất 0.573 × 0.634 × 1.669 m; lệch >15% ít nhất một chiều | Chờ chốt kích thước sau rà camera/point cloud |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 15 / Pedestrian | Quang 0.786 × 0.644 × 1.777 m; trước sửa Khôi 0.843 × 0.760 × 1.303 m | Khôi đã khôi phục 0.786 × 0.644 × 1.777 m theo chốt với Giang; hai bản không còn lệch kích thước ở frame 3 |
| 2 | 2 → 1 (bảng Khôi gửi) | 3 | gid 17 / Pedestrian | Quang 0.786 × 0.644 × 1.777 m; Khôi đề xuất 0.472 × 0.628 × 1.648 m; lệch >15% ít nhất một chiều | Chờ chốt kích thước sau rà camera/point cloud |

Car gid=4: đáy Quang frame 3 tính từ dữ liệu là −1,569841 m; Khôi báo −1,751 m. Không tự dùng số phía Khôi làm mặt đường. Cyclist gid=6 đã dùng bộ 2,351 × 0,573 × 1,926 m trong bản làm việc, giữ đáy từng keyframe. Sai khác kích thước lớn nhất so với số đầy đủ của Khôi khoảng 0,078%; chưa coi là đã sửa đúng cao độ.

Chi tiết: [rà soát](report/qc/HUONG_DAN_SUA_KHOI_P2.md), [so sánh số liệu](report/qc/khoi_preview/RA_SOAT_P2_KHOI.md). Bản Giang mới `cd81d0d` đã xử lý biến thiên kích thước và bổ sung Car gid 3/frame 7 Occluded; lần cập nhật Quang không sửa dữ liệu Giang/goc hoặc cờ Occluded.

## Xác minh bản xuất Quang sau sửa kích thước

Backup cục bộ `Quang_P2_sua_khoi_20261212_231032_751283.zip` khớp từng byte với `nop_bai/p2/1.json`, SHA-256 `978eff35fcfb51c608d36c167c18c6efa6d947697da14ad003f55a6d9c046ef2`. So với gốc chỉ đổi kích thước/tâm z của gid 6 tại keyframe 0–4, gồm Outside frame 4; các Track khác và trạng thái giữ nguyên. P1 và toàn bộ goc giữ nguyên. Chưa đóng 10 chênh lệch hình học còn lại hoặc xác nhận nộp LMS.

Sau đồng bộ main `77f4008`, kiểm lại JSON Khôi–Giang tại frame 7 có 17 gid chung, cùng lớp; gid 16 đã hết cảnh báo >15%, còn gid 15 lệch kích thước khoảng 33,5%. Các thông tin Quang còn dùng Cyclist dài 1,269 m trong nhận xét Giang ở trên là lịch sử trước commit `8e9abaa`; bản Quang sau sửa đã dài 2,351 m.
## Sàng lọc dữ liệu P2 Quang cho lượt kiểm chéo STT5

Theo yêu cầu Khôi, trợ lý đã rà dữ liệu P2 của Quang và ghi kết quả tại `report/qc/kiem_cheo_p2_thuong_quang.md`. Cần Quang xác nhận lớp của `gid=4` ở frame 0–2 và cùng Khôi đối chiếu 11 chênh lệch kích thước ở frame gối 3. Chưa có xác nhận đã thông báo hoặc đã sửa; lượt rà dữ liệu không thay thế kiểm trực quan của thành viên.

Cập nhật sau khi nhận sàng lọc STT5: các nhận xét dùng hash `02d417...` là trước sửa Cyclist Quang. Bản Quang hiện tại hash `978eff...` đã dài 2,351 m cho gid 6 và còn 10 chênh lệch kích thước với Khôi; lớp gid 4 ở toàn Track vẫn là Car theo lần sửa ID/lớp đã ghi nhận. Phần xác nhận trực quan cuối giữ trạng thái riêng.

Sàng lọc dữ liệu bổ sung trên bản Quang hash `978eff...` thấy tâm y Car `gid=3` thay đổi từ 5,376 m ở frame 2 sang 6,282 m ở frame 3, dù sổ ID mô tả xe đỗ. Đã quan sát task 68 và ảnh RGB: xe phía sau xe đỗ gần hơn chỉ lộ một phần, trong khi `occlusion=0`; cần Quang rà lại tâm, điểm thuộc xe và mức che khuất. Chưa kết luận box sai hoặc thay đổi annotation. Chi tiết và giới hạn phép đếm tại [rà P2 Quang](report/qc/kiem_cheo_p2_thuong_quang.md).

Rà thêm Car `gid=4` tại frame 3: có 41 điểm LiDAR thô trong dải rộng 0–0,4 m sát ngoài một cạnh rộng box Quang, trong cùng phạm vi chiều dài và phía trên đáy ít nhất 0,2 m. Điểm có thể thuộc môi trường/vật khác; cần Quang và Khôi xác nhận trên ảnh, Top/Front và Side trước khi quyết định chỉnh tâm hay kích thước. Chi tiết phép đếm trong cùng biên bản.

## P2 Khôi cập nhật theo kết quả Giang — frame 7

Theo xác nhận Giang gửi và yêu cầu của Khôi, task CVAT 65 đã được cập nhật và xuất lại `nop_bai/p2/2.json` SHA-256 `67a67f3a33a531f26a0dacfc1e5e83479fd415006c3415d0bab313d067cbdf61`:

- `gid=15`: cả Track có kích thước 0,785605 × 0,643979 × 1,777236 m; giữ đáy cũ ở frame 3–6 và đặt đáy frame 7 bằng −1,75 m theo kết quả Giang. Frame 3 không còn lệch kích thước quá 15% với Quang.
- `gid=3`: bật `Occluded` tại frame 7. Đã tạo keyframe frame 8 trả cờ về trạng thái trước sửa, tránh kéo cờ mới sang các frame sau trong task Khôi.
- Tại frame 7, hai bản Khôi/Giang có 17 `gid` chung, cùng lớp, không có cặp lệch kích thước quá 15%; cả hai bật `Occluded` cho `gid=3`. `gid=15` của Giang vẫn có kích thước 0,780 × 0,660 × 1,740 m, gần với bản Khôi chứ không trùng tuyệt đối; đáy hai bản đều z=−1,75 m.
- Frame 3 còn 9 cặp lệch kích thước trên 15% với bản Quang: `gid=4, 7, 8, 9, 10, 11, 13, 14, 17`. Bản gốc `nop_bai/p2/goc/2.json` giữ nguyên SHA-256 `fb49e80eeb9616dc71364903390286956802b69d10239b6aa254716308ed6966`; `nop_bai/p2/3.json` giữ nguyên SHA-256 `4fa24362450b7c15c9ac58c17441b0a76e7c36cd1816d250dd198e7cbac4558f`.

## P2 STT5 — rà cờ che khuất frame 16–17

Theo yêu cầu Khôi hoàn tất phần Thường, trợ lý đối chiếu ảnh RGB và PCD frame 16–17: hai người ở mép trái còn thấy một phần; box `gid=13/14` chứa lần lượt 90/74 điểm thô ở frame 16 và 87/46 điểm ở frame 17. Trước sửa cả bốn keyframe bật cờ Track `Occluded`, dù thuộc tính `occlusion=0`.

Đã bỏ cờ Track `Occluded` tại bốn keyframe trên task 67 và xuất lại `nop_bai/p2/5.json` SHA-256 `a43a7884d95615baec91bd2af28b38fb34f5556a210eafbb0dcd8399758aed78`. Hình học, các thuộc tính khác và bảy Track Khôi yêu cầu giữ không đổi; bản gốc `goc/5.json` giữ nguyên. Frame 18–20 và các chênh lệch frame gối vẫn cần nhóm xác nhận; chi tiết tại [biên bản task 67](report/qc/p2_5_kiem_tra_sau_cap_nhat.md).

Theo chỉ dẫn tiếp theo của Khôi giao trợ lý tự quyết, task 67 tiếp tục được rà frame 18–20 và ổn định kích thước 10 Track; bảy Track `gid=1, 7–12` Khôi yêu cầu giữ nguyên không thay đổi. Bản làm việc mới SHA-256 `ef2aae0164969d3523e01985bb2f19cbdd8122d9f20cf216801c23f70d1c062a`, bản gốc giữ nguyên. Van `gid=5` của STT5 được chọn theo kích thước Khôi/Quang, nhưng vẫn lệch 35,8% với Manh tại frame 16; các kết quả và giới hạn được ghi trong [biên bản task 67](report/qc/p2_5_kiem_tra_sau_cap_nhat.md), chưa coi là xác nhận của Manh hay nhóm.

Tiếp theo, `gid=13/14` của STT5 được đặt theo kích thước P2 Giang ở frame 11, giữ đáy từng keyframe và không mất điểm thô nào đã nằm trong các box còn hiện. Kích thước frame 16 lệch với Manh lần lượt 11,5% và 14,0%, dưới ngưỡng 15%; vị trí/danh tính vẫn cần xác nhận vì box Manh có 0 điểm thô. Bản làm việc STT5 mới SHA-256 `9cbd5acc825e88af6e3b5d5b68650fb2c3efb61a23efd90423eddcb425eb750d`; gốc và bảy Track Khôi yêu cầu giữ không đổi.

Sau rà tiếp PCD, kích thước `gid=16/17` của STT5 đã được điều chỉnh, không làm mất điểm thô đang nằm trong box ở frame 16–24; sai lệch kích thước frame 16 với Manh còn 12,4%/13,3%. Còn 3 cặp lệch kích thước quá 15% (`gid=2, 4, 5`) và hướng `gid=16` lệch 175,3°; các kết quả vẫn cần Manh xác nhận. Bản STT5 mới SHA-256 `05a04023e8921ee77e2cc25575a7092d7a65f3f6cba5c752cf000ac623487d7f`; bản gốc và bảy Track Khôi yêu cầu giữ không đổi.

Tiếp tục rà Car `gid=2/4`: STT5 dùng dài 4,26 m cho `gid=2`, rộng 1,90 m cho `gid=4`; không mất điểm thô đang nằm trong các box còn hiện. Sai lệch kích thước frame 16 với Manh lần lượt là 14,8% và 14,6%. Còn `gid=5` lệch 35,8% về kích thước và `gid=16` lệch 175,3° về hướng; cần Manh đối chiếu. Bản STT5 mới SHA-256 `4ce831f603aa6154dc18386d3ee035c818acb34463e93952beca12c38bc803f6`; bản gốc và 7 Track Khôi yêu cầu giữ không đổi.

### Ghép P2 theo yêu cầu chọn đa số

Đã ghép năm bản P2 thành `nop_bai/p2/nhom.json` gồm 18 Track. Chọn bộ kích thước `gid=5` của STT1/2/5 và `gid=6` của STT1/2/3; bản cá nhân giữ nguyên. Bảy Track `gid=1, 7–12` giữ dữ liệu STT5 ở frame 16–24 theo lựa chọn Khôi. CSV so sánh đầu vào có 27 cảnh báo; các Track còn lại chưa được coi đã chốt đồng loạt vì thử kích thước đại diện làm mất điểm thô trong box. Xem [phân tích và giới hạn](report/qc/phan_tich_da_so_p2.md). Tự kiểm cấu trúc P2 báo 0 lỗi, 0 cảnh báo; cần tiếp tục rà ID và hình học trong CVAT.
