# Phiếu công việc — Lê Tuấn Khôi

- **Tài khoản:** `rifujin123`
- **MSSV:** `2A202603024`
- **STT:** 2
- **Khúc:** frame 3–7; frame 3 gối với STT 1, frame 7 gối với STT 3.
- **Vai trò:** giữ guideline và ghi sổ quyết định.
- **Kiểm chéo:** kiểm khúc STT 3 theo lịch vòng.
- **Báo cáo cá nhân:** `report/team/2A202603024_LeTuanKhoi.md`

## Checklist

### Chuẩn bị và hiệu chỉnh

- [x] Đọc `GUIDELINE.md`, thống nhất tiêu chí lớp, điều kiện gán, cách đặt khối và thuộc tính với cả nhóm.
Nhóm đã thống nhất cách gán và quyết định không gán thử frame 0 và 12; đây là một bước có trong hướng dẫn lab. Khi gặp ca guideline chưa nêu, đưa ra ảnh/frame để nhóm thống nhất và ghi lại; theo xác nhận của Khôi, chưa có ca khó khác phát sinh trong phần đã làm.

### Phase 1 — cuboid

- [x] Gán các vật đủ điều kiện trong frame 3–7 theo guideline; đúng lớp, khối ôm thân, đáy chạm đường, hướng mũi đúng và không co khối theo phần bị che.
- [x] Ghi thuộc tính `occlusion`, `truncated`, `uncertain` đúng nghĩa; không gán `gid` trong Phase 1.
- [x] Tự rà frame 3–7; không phát hiện vấn đề hoặc ca khó theo xác nhận của thành viên.
- [x] Đối chiếu frame 3 với Quang và báo các điểm lệch; Quang xác nhận đã sửa (xem `KIEM_CHEO.md`).
- [x] Đối chiếu frame 7 với Giang: Khôi xác nhận đủ box, đúng kích thước và đã kiểm tra đáy chạm đất (xem `KIEM_CHEO.md`).
- [x] Lưu và xuất thành `nop_bai/p1/2.json`; chép bản nguyên trạng sang `nop_bai/p1/goc/2.json` trước khi nhận sửa kiểm chéo.
- [x] Kiểm khúc STT 3: đã hoàn thành theo xác nhận của Khôi; kết quả frame 7 được ghi trong `KIEM_CHEO.md`.
- [x] Ghi quyết định phát sinh trong Phase 1 vào `QUYET_DINH.md` kèm ví dụ frame/vật: nhóm thống nhất gán xe buýt vào `Van`, ví dụ frame 03.

### Phase 2 — tracking

- [x] Dùng task P2 được tạo từ kết quả Phase 1 đã chốt; xử lý riêng frame 3–7.
- [x] Đã tạo 17 Track cho đoạn 3–7 và điền `gid`; tính đúng đắn và trạng thái của từng Track còn được kiểm tra ở các mục dưới.
- [x] Dùng `gid` nguyên dương theo sổ chung; frame 3 và frame 7 đều khớp 17/17 `gid` và lớp với bản P2 hiện tại của Quang và Giang.
- [x] Theo kết quả Giang gửi, sửa `gid=15` thành 0,786 × 0,644 × 1,777 m và đặt đáy frame 7 z=−1,75 m; bật `Occluded` cho `gid=3` frame 7. Đã xuất bản làm việc và giữ bản gốc.
- [ ] Cùng Quang chốt 9 cặp còn lệch kích thước trên 15% ở frame 3: `gid=4, 7–11, 13, 14, 17`.
- [x] Xem hình chiếu `gid=12` frame 3–5; box frame 4 chứa 3 điểm thô. Đã tạm bật `Occluded` frame 4 theo cách xử lý cùng vật ở frame 9, giữ nguyên hình học và trạng thái frame 3/5.
- [ ] Xác nhận ảnh/point cloud cho `gid=12` frame 4, gồm danh tính và nguyên nhân thưa điểm; số điểm thô không tự chứng minh mức che khuất.
- [ ] Tua `Color by → Instance` đoạn 3–7, kiểm từng vật giữ đúng ID và kiểm tra `Occluded`/`Outside` khi cần.
- [ ] Kiểm tra với Giang `gid=10/11`: ở frame 7 bản Giang lưu hai vật dưới dạng Shape riêng, cần xác nhận trạng thái và tính liên tục Track ở chỗ nối.
- [x] Đã xuất `nop_bai/p2/2.json` và bản gốc trước kiểm chéo `nop_bai/p2/goc/2.json`; sau khi sửa thêm, xuất lại bản làm việc và giữ nguyên bản gốc.

  Bản gốc `goc/2.json` giữ nguyên. Sau cập nhật, frame 7 có 17 `gid` chung với Giang, cùng lớp và không còn cặp lệch kích thước trên 15%; `gid=3` cùng bật `Occluded`. Frame 3 còn 9 cặp lệch kích thước trên 15% so với Quang. `gid=12` frame 4 đã tạm bật `Occluded`; việc xác nhận thực tế còn mở.
- [x] Kiểm chéo dữ liệu Phase 2 của Giang và ghi kết quả vào `report/qc/kiem_cheo_p2_khoi_giang.md` và `KIEM_CHEO.md`.
- [ ] Gửi các phát hiện kiểm chéo cho Giang và QC; đối chiếu thực tế, theo dõi chủ khúc xác nhận hoặc sửa.

### Hoàn tất cá nhân

- [x] Đã soạn báo cáo cá nhân theo mẫu, cập nhật đóng góp Phase 1–2, bằng chứng, bài học và các việc còn mở; ghi rõ phần trợ lý hỗ trợ.
- [ ] Khôi xem lại và xác nhận báo cáo phản ánh đúng đóng góp, bài học và tình trạng thực tế trước khi nộp.
- [ ] Sau khi xử lý kiểm chéo, xuất lại bản làm việc nếu có thay đổi, commit và push các tệp phụ trách; giữ nguyên bản gốc trong `goc/`.
- [ ] Khi nhóm hoàn tất và push bài cuối, tự nộp link repo lên LMS.

**Hoàn thành khi:** toàn bộ ô trong phiếu đã tick và có bằng chứng trong repo/CVAT cho từng mục.
