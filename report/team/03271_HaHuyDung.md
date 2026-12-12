# Báo cáo cá nhân — Hà Huy Dũng — 03271

## 1. Thông tin thành viên

- Họ tên: Hà Huy Dũng.
- MSSV: 03271, theo kế hoạch phân công nhóm.
- Email: chưa cung cấp trong phiên làm bài.
- STT trong nhóm: 3, tương ứng tệp `3.json`.
- Khúc phụ trách: frame 9–15; gối F9 với Đỗ Thị Huyền và F15 với Nguyễn Văn Đại.
- Vai trò: giữ sổ ID, điều phối cấp và đối chiếu gid.
- Ngày ghi nhận kết quả: 12/12/2026.

## 2. Phần việc phụ trách

Phần Dũng gồm cuboid Phase 1 và tracking Phase 2 trên 7 frame F9–15. Với vai trò giữ sổ ID, Dũng phụ trách nhận ID từ khúc trước, theo dõi vật qua frame, ghi các ID mới và phối hợp bàn giao F15 cho Đại. Theo vòng kiểm chéo, Dũng kiểm khúc F15–24 của Đại.

Phiên làm việc đã tạo và rà phần nhãn của Dũng. Sau khi có đủ phần Huyền và Đại, nhóm đã ghép đủ bốn phần, bàn giao ID ở F9/F15 và kiểm chéo khúc Đại.

## 3. Đóng góp cụ thể và kết quả

### Hiệu chỉnh frame 0 và 12

F12 nằm trong phần phụ trách của Dũng và đã được đối chiếu ảnh camera với point cloud trong đợt rà soát. F0 cũng được xem trong phần Hiếu. Chưa có biên bản cả bốn thành viên gán độc lập F0/F12 và chốt đồng thuận, nên chưa ghi nhận bước hiệu chỉnh nhóm là hoàn tất.

### Phase 1 — Cuboid

Bản xuất đầu của Dũng có 87 Shape. Sau rà soát phát hiện xe buýt thiếu tại F9 và F10, bản làm việc đã bổ sung hai cuboid, nâng tổng số lên 89 Shape trên F9–15.

Xe buýt được gán lớp `Van` theo xác nhận trực tiếp của người dùng. Khối xe được căn lại theo mặt sau quan sát được ở từng frame; chiều dài vẫn giữ cờ `uncertain` vì không thấy trọn thân xe. Những sửa đổi khác gồm căn mép, hướng và cao độ xe Van đang tới, các xe đỗ và các khối người; điều chỉnh khối người để giảm cắt đầu, tay hoặc chân.

Đã kiểm tra điểm trong khối của toàn bộ hai phần Hiếu và Dũng: 172/172 khối P1 có ít nhất 11 điểm LiDAR khi loại dải 0,1 m sát đáy khỏi phép đếm. Kết quả này hỗ trợ kiểm tra hình học; không thay thế việc xác nhận lớp nhãn, mức che khuất hoặc tính đầy đủ của tất cả vật trong ảnh.

### Rà soát và kiểm chéo

Đợt rà đã xem ảnh camera đủ 12 frame của hai khúc, dựng ba hình chiếu riêng của 19 vật tại các frame đại diện, kiểm tra số học các khối và kiểm tra lại các sửa đổi chính trên CVAT, gồm xe buýt ở F9/F10. Các bản gốc cá nhân được xác nhận giữ nguyên bằng SHA-256.

Kiểm chéo khúc Đại F15–24 đã ghi trong `KIEM_CHEO.md`: xe gid 3 bị xe van che hẳn ở F17–20 nên không gán ở Phase 1; thêm xe mới gid 20 từ F18; người xa gid 18, 19 không gán ở các frame dưới 10 điểm. Khi ghép bốn phần, chỗ nối F9 (với Huyền) và F15 (với Đại) không còn dòng khác biệt nào. Các trường hợp thuộc F9–15 trong danh sách `can_xac_nhan.csv` vẫn giữ cờ `uncertain`; chưa tuyên bố đã xác nhận thủ công từng hình chiếu của mọi khối ở mọi frame.

### Phase 2 — Tracking và gid

Task P2 của Dũng có 15 Track và 2 Shape một frame có gid. Khi khai triển F9–15 có 90 cuboid, gồm 89 vị trí quan sát được tương ứng với P1 và 1 keyframe `Occluded` tại F9 cho gid 16. Vị trí ở frame khuất được nội suy từ các quan sát để giữ ID, thay vì kết thúc Track sớm.

Hai Shape một frame vẫn được giữ đúng dạng Shape và điền gid, không tạo Track giả từ một khối. Hai ID mới ở phần Dũng là 18 và 19, tương ứng hai người xa xuất hiện trong các frame cuối khúc.

Đã kiểm tra gid nguyên dương, không trùng trong cùng frame, không đổi lớp hoặc kích thước của cùng gid giữa hai phần. Bước dịch tâm giữa keyframe liên tiếp dưới 2 m/frame và thay đổi hướng dưới 15°. Các ngưỡng này chỉ giúp phát hiện bất thường, không tự chứng minh mọi ID ngoài đời là đúng. Outside dừng phần Dũng sau F15.

Sổ ID cuối của nhóm là `SO_ID.csv` (20 gid). Huyền nhận gid 1–17 từ Hiếu, không cấp số mới; Đại nhận gid từ Dũng ở F15 và cấp thêm gid 20. Ghép `--track` không có lỗi khác gid, và `frame_dau`/`frame_cuoi` trong sổ khớp với `nop_bai/p2/nhom.json`.

### Tệp xuất và tình trạng nộp

Bản làm việc sau sửa được lưu tại `nop_bai/p1/3.json` và `nop_bai/p2/3.json`. Hai tệp trong `goc/` là bản xuất đầu, được giữ nguyên; vì vậy số Shape P1 trong bản gốc và bản đã sửa khác nhau là có chủ đích.

Đã đọc lại dữ liệu từ CVAT sau cập nhật và đối chiếu tọa độ, lớp, gid, trạng thái che khuất. Các tệp của Dũng đã được push lên repo nhóm. Sau khi ghép đủ bốn phần, `kiem_tra.py --phase 2 --so-nguoi 4` báo 0 lỗi. Dũng vẫn cần tự nộp link repo nhóm lên LMS.

## 4. Bằng chứng

| Nội dung | Tệp hoặc task |
| --- | --- |
| P1 bản gốc, 87 Shape | [nop_bai/p1/goc/3.json](../../nop_bai/p1/goc/3.json) |
| P1 sau sửa, 89 Shape | [nop_bai/p1/3.json](../../nop_bai/p1/3.json) |
| P2 bản gốc | [nop_bai/p2/goc/3.json](../../nop_bai/p2/goc/3.json) |
| P2 sau sửa | [nop_bai/p2/3.json](../../nop_bai/p2/3.json) |
| CVAT P1 | [Task 73 / Job 84](http://localhost:8080/tasks/73/jobs/84) |
| CVAT P2 | [Task 75 / Job 86](http://localhost:8080/tasks/75/jobs/86) |
| Sổ ID nhóm | [SO_ID.csv](../../SO_ID.csv) |
| Biên bản kiểm chéo | [KIEM_CHEO.md](../../KIEM_CHEO.md) |
| Bản ghép nhóm | [nop_bai/p1/nhom.json](../../nop_bai/p1/nhom.json), [nop_bai/p2/nhom.json](../../nop_bai/p2/nhom.json) |

Các liên kết localhost chỉ dùng trên máy đang chạy CVAT. Khi chuyển sang máy khác, dùng các tệp JSON và tài liệu trong repo làm bằng chứng; có thể tạo lại backup theo hướng dẫn của bài để mở trong CVAT.

## 5. Tự đánh giá và bài học rút ra

Phần Dũng đã có sản phẩm P1/P2 và một lượt rà sửa có bằng chứng. Lỗi thiếu xe buýt F9/F10 cho thấy khối có thể lệch khỏi điểm của vật khi chỉ dựa vào vị trí ước lượng. Cần rà theo từng frame, so ảnh camera với ba hình chiếu, đồng thời kiểm tra đủ vật thay vì chỉ kiểm tra cú pháp tệp.

Trong tracking, gid chung của nhóm khác với ID nội bộ CVAT. Vật bị che cần được xem xét giữ Track bằng Occluded; Outside dùng khi vật thực sự rời phạm vi hoặc kết thúc phần xuất. Vật chỉ có một frame vẫn phải có gid để nối với khúc bên cạnh. Giữ nguyên bản gốc giúp thể hiện rõ thay đổi sau rà soát.

Bàn giao ID ở F9/F15, kiểm chéo phần Đại và `SO_ID.csv` đã hoàn tất. Các khối còn cờ `uncertain` (xe buýt, người ở xa hoặc bị che) cần Dũng tự mở lại trên CVAT để giải thích được khi Coach hỏi. Việc còn lại của Dũng là tự nộp link repo nhóm lên LMS.
