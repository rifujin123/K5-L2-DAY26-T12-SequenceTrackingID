# Báo cáo nhóm — Day 26 — T12

## 1. Nhóm và phạm vi

Nhóm T12, lớp L2, 5 thành viên; repo `rifujin123/K5-L2-DAY26-T12-SequenceTrackingID`. Thông tin, MSSV và vai trò ở [TEAM.md](../../TEAM.md). Số liệu dưới phản ánh các tệp hiện tại; các thay đổi local chưa được push.

| STT | Thành viên | Khúc frame | P1 cá nhân | P2 hiện có |
|---|---|---|---:|---|
| 1 | Nguyễn Viết Quang | 0–3 | 68 Shape, có gốc | 17 Track, 0 Shape, có gốc; đã sửa Cyclist gid 6 |
| 2 | Lê Tuấn Khôi | 3–7 | 80 Shape, có gốc | 17 Track, có gốc; bản xuất còn 222 Shape ngoài đoạn 3–7 |
| 3 | Nguyễn Trường Giang | 7–11 | 72 Shape, có gốc | 16 Track + 2 Shape một-frame, có gốc |
| 4 | Phạm Đức Manh | 11–16 | 66 Shape, có gốc | 13 Track, có gốc |
| 5 | Bùi Thị Thường | 16–24 | 69 Shape, có gốc | 17 Track, 0 Shape, có gốc; còn QC danh tính/kích thước |

## 2. Quy trình và Phase 1

Chia khúc có frame gối 3/7/11/16, kiểm chéo theo vòng 1→2→3→4→5→1. Quang xác nhận đã kiểm với Khôi; Thường ghi review Quang; Giang ghi review Manh; Manh ghi review Thường và xuất bản sửa trên task QC. Các nhận xét và trạng thái cụ thể ở [KIEM_CHEO.md](../../KIEM_CHEO.md).

Đã thu đủ 5 bản làm việc và 5 bản gốc P1. Giữ frame gối cho người đứng trước, bản ghép có **303 Shape, đủ 25 frame 0–24**. Sau đổi lớp Truck→Car theo review Thường, CSV giảm **25 → 24 dòng**: 19 lệch kích thước, 4 chỉ một phía gán, 1 lệch hướng. Theo frame: 3 có 8 dòng, 7 có 5, 11 có 3, 16 có 8.

P1 đã khóa tại commit `7266d3a`/tag `phase-1`, vẫn còn 24 cảnh báo; kiểm cấu trúc đạt 0 lỗi không thay cho QC hình học. Không sửa `nop_bai/p1/` sau khóa. Các bản sửa Manh và bản QC Thường được lưu riêng làm tham khảo, chưa ghi đè snapshot. Chưa xác nhận thời gian bắt đầu để chứng minh push trước phút 130.

Theo phiếu Khôi cập nhật, nhóm chọn không gán thử frame 0/12; không ghi nhận đã hoàn thành bước hiệu chỉnh này. Đã có quyết định bus thuộc lớp Van và chọn Cyclist dài 2,351 m trong [QUYET_DINH.md](../../QUYET_DINH.md).

## 3. Phase 2 và số liệu kiểm chéo

| Phần đối chiếu | Kết quả hiện tại |
|---|---|
| Quang–Khôi, frame 3 | 17/17 gid và lớp khớp; còn 9 cặp lệch kích thước >15% theo bản hiện tại |
| Cyclist gid 6 | Quang 2,351 × 0,573 × 1,926 m; Khôi/Giang dùng số đầy đủ tương ứng, sai khác Quang do làm tròn dưới 0,1% |
| Khôi–Giang, frame 7 | 17 gid chung khớp lớp, không cặp nào lệch kích thước >15%; trong bản Giang có 15 Track hiện và 2 Shape riêng |
| P2 nhóm | Đã tạo `nop_bai/p2/nhom.json`: 18 Track, SHA-256 `cf9f153a755a9fe633aed70eda591879ce00280ed75acc442d947bce76dc8007` |
| Tự kiểm P2 toàn nhóm | 0 lỗi, 0 cảnh báo cấu trúc; chưa thay thế rà trực quan và kiểm chéo |

Bản Giang đã bổ sung Car gid 3 tại frame 7 với Occluded, chỉnh gid 16 và xác nhận gid 12/frame 9. Khôi sau đó đồng bộ gid 15 và bật Occluded cho gid 3 frame 7. Chi tiết và giới hạn kiểm tra nằm trong [tài liệu Khôi–Giang](../qc/kiem_cheo_p2_khoi_giang.md); hai Shape riêng gid 10/11 tại frame 7 cần được xét khi kiểm tính liên tục.

Theo yêu cầu Khôi chọn đa số, bản nhóm dùng kích thước `gid=5` 6,956749 × 2,703150 × 2,501463 m của STT1/2/5 và `gid=6` 2,351 × 0,573 × 1,926 m của STT1/2/3; giữ đáy và với `gid=5` giữ mặt sau. Riêng `gid=1, 7–12`, giữ dữ liệu STT5 frame 16–24 theo lựa chọn Khôi, gồm bổ sung frame 16 vào bản nhóm vì công cụ ghép mặc định lấy frame gối từ STT4. Bản ghép có 8 Track `manual` và 10 `semi-auto`; các tệp cá nhân không bị sửa bởi phép ghép này.

Lệnh ghép tạo 27 cảnh báo đầu vào: 9 kích thước frame 3, 6 kích thước frame 11, 7 vật chỉ STT5 gán ở frame 16, 2 kích thước, 1 hướng và 2 cặp khác ID khi ghép gần tâm frame 16. [CSV](../qc/khac_biet_p2_hien_tai.csv) phản ánh bản cá nhân trước điều chỉnh bản nhóm. Các nhóm kích thước gần nhau và rủi ro mất điểm thô khi đồng bộ được ghi trong [phân tích đa số](../qc/phan_tich_da_so_p2.md); các Track khác giữ hình học theo khúc, chưa coi mọi chênh lệch đã xử lý. `gid=13/14` còn dấu hiệu dịch tâm tại frame 16–17; cần rà trực quan.

## 4. Ba trường hợp và cách xử lý

1. **Nhầm lớp Truck/Car tại frame 3:** Thường xác định vật là Car; Quang đổi lớp ở bản làm việc P1 trước khóa và Track gid 4 ở P2. Bản gốc giữ nguyên; chênh lớp đã hết, hình học Car vẫn cần chốt.
2. **Cyclist gid 6 dài không thống nhất:** Khôi chọn dài 2,351 m. Khôi/Giang cập nhật theo frame 7; Quang áp dụng bộ 2,351 × 0,573 × 1,926 m cho toàn Track, giữ đáy. Đối chiếu lại frame 3 cho sai khác kích thước khoảng 0,078%; chưa dùng kết quả này để tự đóng nhận xét cao độ.
3. **Xe bị che tạm:** Car gid 3 ở frame 7 ban đầu chỉ có trong Khôi, phép đếm hộp cho 8–9 điểm thô. Sau rà camera/point cloud, Giang bổ sung keyframe với Occluded theo điều kiện che tạm trong guideline; biên hiện có cùng gid/lớp. Phần xử lý và số điểm do Giang xác nhận được lưu trong KIEM_CHEO.md, không dùng số đếm thô thay cho kiểm hình học.

Van còn khác chiều dài giữa các đoạn; Car gid 4 và các Pedestrian ở biên cũng cần nhóm chốt trực quan trước khi đóng QC.

## 5. Đóng góp, bằng chứng và phần còn lại

- Quang: P1 0–3, giữ gốc, thu/ghép P1 và tự kiểm; tạo 17 Track P2, điền gid, sửa Cyclist theo QC và cập nhật hồ sơ.
- Khôi: P1/P2 3–7, ghi quyết định bus/Cyclist, đối chiếu Quang/Giang, lưu kết quả và giữ gốc.
- Giang: P1/P2 7–11, sổ chung 18 ID, review Manh; đã xử lý phản hồi P2 Khôi, giữ kích thước trong giới hạn và cập nhật trường hợp xe che tạm.
- Manh: P1/P2 11–16, sửa theo Giang trên task riêng, kiểm Thường và xuất bản QC; P2 hiện có 13 Track và bản gốc.
- Thường: P1/P2 16–24, 17 Track đủ gid, có gốc; có kết quả sàng lọc Quang, còn các nhận xét trực quan và tính nhất quán ID cần nhóm chốt.

Có đủ 5 báo cáo cá nhân trong `report/team/`; các báo cáo khác giữ nội dung do thành viên phụ trách, không tự xác nhận trải nghiệm hoặc đóng QC thay họ. Bằng chứng số liệu: [CSV P1 đầu](../qc/khac_biet_p1_lan_dau.csv), [CSV P1 mốc khóa](../qc/khac_biet_p1_hien_tai.csv), [đối chiếu Quang–Khôi mới](../qc/khoi_preview/RA_SOAT_P2_KHOI.md), [trạng thái hồ sơ P2](../qc/TRANG_THAI_P2.md).

Còn cần rà bản ghép trên CVAT, kiểm ID/hình học qua 25 frame và xử lý các chênh lệch còn mở. Sau khi chốt, cập nhật báo cáo nếu có thay đổi, commit/push và từng thành viên tự nộp link repo trên LMS. Báo cáo chưa xác nhận việc nộp LMS.
