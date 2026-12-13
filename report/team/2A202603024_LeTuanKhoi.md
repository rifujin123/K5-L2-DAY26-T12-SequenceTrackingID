# Báo cáo cá nhân — Lê Tuấn Khôi — 2A202603024

## 1. Thông tin thành viên

- Họ tên: Lê Tuấn Khôi
- MSSV: 2A202603024
- Email: Không cung cấp theo thống nhất trong `TEAM.md`
- Nhóm / level: T12 / L2
- STT trong nhóm: 2, tương ứng các tệp cá nhân `2.json`
- Khúc phụ trách: frame 3–7; frame 3 gối với Quang và frame 7 gối với Giang.
- Vai trò: giữ guideline, ghi quyết định phát sinh; kiểm chéo khúc của Giang theo vòng kiểm nhóm.

## 2. Phần việc phụ trách

Phụ trách gán cuboid 3D cho frame 3–7 ở Phase 1 và nối Track, điền `gid` ở Phase 2; đối chiếu các vật tại hai frame gối. Tham gia thống nhất cách gán, ghi các trường hợp guideline chưa nêu rõ, kiểm dữ liệu của Giang và theo dõi các phát hiện với các chủ khúc liên quan.

## 3. Đóng góp cụ thể

### Hiệu chỉnh và thống nhất cách gán

Nhóm thống nhất cách gán và quyết định không gán thử frame 0 và 12; đây là bước được nêu trong hướng dẫn lab, không ghi nhận là đã thực hiện. Với trường hợp xe buýt mà guideline chưa nêu rõ, nhóm thống nhất gán lớp `Van`, ví dụ ở frame 03; quyết định được ghi trong `QUYET_DINH.md`.

### Phase 1 — cuboid frame 3–7

Bản cá nhân `nop_bai/p1/2.json` có 80 Shape: mỗi frame 3, 4, 5, 6 và 7 có 16 Shape; không có Track. Bản gốc được lưu tại `nop_bai/p1/goc/2.json`. Khôi xác nhận đã tự rà frame 3–7 và không phát hiện thêm ca khó trong phần của mình.

Tại frame 3, Khôi kiểm bài Quang và báo thiếu hai người đi bộ ở bên trái cùng một người đi xe đạp bị gán nhầm `Pedestrian`; theo xác nhận của Khôi, Quang đã kiểm tra và sửa. Với frame gối 7, Khôi đã đối chiếu với Giang và xác nhận đủ box, đúng kích thước và đáy chạm đất ở lần kiểm Phase 1. Các nhận xét phát sinh và kết quả đối chiếu sau đó vẫn được lưu trong `KIEM_CHEO.md`, không xóa lịch sử khi khóa P1.

### Phase 2 — tracking, `gid` và kiểm chéo

Task P2 của Khôi giữ toàn bộ 25 frame để có ngữ cảnh, phần được giao là frame 3–7. Bản `nop_bai/p2/2.json` có 17 Track với `gid` trong đoạn này; mỗi frame 3–7 có 17 vật theo dữ liệu Track hiện tại. Tệp backup cũng chứa 222 Shape ở các frame ngoài đoạn phụ trách; không tính các Shape đó là phần Khôi gán trong khúc của mình. Bản gốc P2 trước kiểm chéo được giữ tại `nop_bai/p2/goc/2.json`.

Khôi chọn chiều dài cyclist `gid=6` là 2,351 m và ghi quyết định trong `QUYET_DINH.md`. Bản Quang sau đó đã đồng bộ kích thước cyclist; bản Giang giữ bộ 2,351 × 0,573 × 1,926 m trong phần đã cập nhật. Các số liệu so sánh và lịch sử sửa được ghi trong biên bản kiểm chéo.

Khi rà P2 của Giang, phần đối chiếu theo `gid`, lớp và kích thước đã ghi nhận các Track thay đổi kích thước và những điểm cần xem lại ở frame 7. Giang xác nhận đã xử lý các phản hồi, bổ sung xe `gid=3` với `Occluded` tại frame 7 và chỉnh chiều cao các người đi bộ `gid=15/16`; bản làm việc của Giang giữ SHA-256 `4fa24362450b7c15c9ac58c17441b0a76e7c36cd1816d250dd198e7cbac4558f`.

Theo kết quả Giang gửi, task CVAT của Khôi đã được cập nhật: đặt `gid=15` về 0,785605 × 0,643979 × 1,777236 m trên toàn Track, đáy frame 7 tại z=−1,75 m; bật `Occluded` cho `gid=3` tại frame 7. Bản làm việc đã được xuất lại, còn bản gốc P2 của Khôi và bản Giang giữ nguyên. Chi tiết thao tác và kết quả đối chiếu được lưu trong biên bản kiểm chéo.

Đối chiếu thêm `gid=12` qua frame 3–5: box frame 4 chỉ có 3 điểm thô, trong khi hình chiếu hai frame kề có nhiều điểm hơn. Đã tạm bật `Occluded` tại frame 4, theo cách xử lý cùng vật ở frame 9 trong bản Giang; frame 3 và 5 giữ tắt. Việc xác định đúng người và nguyên nhân thưa điểm vẫn cần xác nhận, vì số điểm trong box không chứng minh mức che khuất.

Sau cập nhật, đối chiếu dữ liệu frame 7 giữa Khôi và Giang có 17 `gid` chung, cùng lớp, không có cặp lệch kích thước quá 15%; cả hai bản bật `Occluded` cho `gid=3`. Trong bản Giang, 15 vật là Track đang hiện và `gid=10/11` là Shape riêng tại frame 7; việc cùng `gid` chưa xác nhận tính liên tục Track. Riêng `gid=15`, kích thước hai bản gần nhau nhưng không trùng tuyệt đối. Tại frame 3, Khôi và Quang có 17 `gid` chung, cùng lớp; còn 9 cặp lệch kích thước trên 15% cần hai chủ khúc chốt: `gid=4, 7, 8, 9, 10, 11, 13, 14, 17`.

### Các việc còn mở

- Xác nhận đúng vật, phạm vi box và nguyên nhân thưa điểm của `gid=12` ở frame 4; trạng thái `Occluded` hiện là quyết định tạm.
- Tua lại đoạn 3–7 bằng `Color by → Instance`, kiểm trực quan sự liên tục ID và trạng thái `Occluded`/`Outside`; không coi phép so sánh JSON là bằng chứng đã hoàn thành lượt tua này.
- Kiểm tra cùng Giang việc `gid=10/11` được lưu là Shape riêng ở frame 7 và trạng thái tiếp theo, trước khi chốt tính liên tục Track ở chỗ nối.
- Cùng Quang chốt 9 chênh lệch kích thước frame 3; tiếp tục theo dõi xác nhận của các chủ khúc và QC. Nếu sửa P2, xuất lại bản làm việc và giữ nguyên bản gốc.
- Sau khi nhóm hoàn tất bài cuối và push, Khôi tự nộp link repo bằng tài khoản LMS cá nhân. Chưa có bằng chứng việc này đã thực hiện.

## 4. Bằng chứng

- [P1 cá nhân](../../nop_bai/p1/2.json) và [P1 gốc](../../nop_bai/p1/goc/2.json); bản gốc SHA-256 `c11c645ef02ff5b552038c18f8511d5f2a33a3e09aab4c0cc02cc39d3d72502a`.
- [P2 cá nhân sau cập nhật](../../nop_bai/p2/2.json), SHA-256 `cd2f2ef2d1ef232a753f74e5be6a9c8f02dcc143ac6c26d2714d265655af2c19`; [P2 gốc trước kiểm chéo](../../nop_bai/p2/goc/2.json), SHA-256 `fb49e80eeb9616dc71364903390286956802b69d10239b6aa254716308ed6966`.
- [Biên bản kiểm chéo](../../KIEM_CHEO.md), [đối chiếu P2 Khôi–Giang](../qc/kiem_cheo_p2_khoi_giang.md) và [sổ quyết định](../../QUYET_DINH.md).
- [Sổ ID](../../SO_ID.csv) và [phiếu công việc của Khôi](../../phancong/02-rifujin123.md).

## 5. Tự đánh giá và bài học rút ra

Các frame gối cho thấy kiểm cùng lớp và cùng `gid` chưa đủ: cần so thêm kích thước, hướng, đáy và tình trạng che khuất trên ảnh lẫn point cloud. Trường hợp `gid=15` cho thấy chiều cao box thấp có thể làm đáy nổi dù tâm và ID trông hợp lý; cần dùng frame thấy rõ hơn và mặt vỉa hè để đối chiếu. Với `gid=3`, số điểm trong box phụ thuộc vị trí và phạm vi box, còn điểm thô có thể thuộc mặt đường hoặc vật khác; vì vậy cần xác định điểm thuộc xe trước khi chốt `Occluded`.

Giữ bản gốc trước kiểm chéo giúp truy lại các thay đổi và khôi phục khi một cách đồng bộ làm mất nhiều điểm. Phần còn cần cải thiện là hoàn tất lượt xem trực quan từng Track và xử lý các chênh lệch chưa chốt cùng Quang, thay vì coi kết quả so sánh tự động là xác nhận cuối cùng.
