# Báo cáo cá nhân — Triệu Hoàng Hiếu — 03294

## 1. Thông tin thành viên

- Họ tên: Triệu Hoàng Hiếu.
- MSSV: 03294, theo kế hoạch phân công nhóm.
- Email: chưa cung cấp trong phiên làm bài.
- STT trong nhóm: 1, tương ứng tệp `1.json`.
- Khúc phụ trách: frame 0–4, gồm frame gối F4 với Đỗ Thị Huyền.
- Vai trò: trưởng nhóm; phụ trách phần nhãn F0–4, phối hợp ghép tệp và kiểm tra bài nộp.
- Ngày ghi nhận kết quả: 12/12/2026.

## 2. Phần việc phụ trách

Phần Hiếu bao gồm cuboid Phase 1 và tracking Phase 2 trên F0–4. Với vai trò trưởng nhóm, các nhiệm vụ liên quan gồm chuẩn bị task từ backup, kiểm tra tệp xuất, phối hợp thống nhất F4, ghép đủ bốn phần và nộp mốc Phase 1. Theo vòng kiểm chéo, Hiếu kiểm khúc F4–9 của Huyền.

Phần Hiếu và Dũng được xử lý trên CVAT local. Sau khi có đủ phần Huyền và Đại, nhóm đã ghép đủ bốn phần cho cả hai phase và kiểm chéo khúc Huyền.

## 3. Đóng góp cụ thể và kết quả

### Hiệu chỉnh frame 0 và 12

Ảnh camera F0 và F12 đã được xem trong đợt rà soát chung với point cloud; F0 nằm trong khúc Hiếu, F12 thuộc khúc Dũng. Chưa có biên bản cả bốn thành viên gán độc lập F0/F12 và chốt đồng thuận, nên chưa ghi nhận mốc hiệu chỉnh nhóm là hoàn tất.

### Phase 1 — Cuboid

Task P1 của Hiếu có 83 cuboid Shape trên 5 frame F0–4. Bản xuất đầu và bản làm việc sau rà soát được lưu riêng.

Các sửa đổi chính gồm căn lại tâm, mép và hướng của xe đỗ; căn mặt sau xe buýt theo từng frame; điều chỉnh cao độ và kích thước khối người để giảm cắt đầu, tay hoặc chân. Xe buýt được gán `Van` theo xác nhận trực tiếp của người dùng; chiều dài xe vẫn giữ cờ `uncertain` vì không quan sát trọn thân xe. Thuộc tính `truncated` được sửa cho người cuối nhóm đi bộ sát mép phải ở F3/F4.

Phép kiểm tra điểm trong khối sử dụng LiDAR của backup bài lab, loại dải 0,1 m sát đáy khỏi phép đếm. Cả 172 khối P1 của hai phần Hiếu và Dũng đều có ít nhất 11 điểm theo phép kiểm tra này. Đây là bằng chứng hỗ trợ hình học, không tự chứng minh đã gán đủ vật hoặc đúng mọi lớp nhãn.

### Rà soát và kiểm chéo

Đã xem ảnh camera của đủ 12 frame thuộc hai khúc, dựng ba hình chiếu riêng cho 19 vật tại các frame đại diện, kiểm tra số học các khối và kiểm tra lại các sửa đổi chính trong CVAT. Bản gốc cá nhân được xác nhận không thay đổi bằng SHA-256.

Kiểm chéo khúc Huyền F4–9 đã ghi trong `KIEM_CHEO.md`. Bản gốc gán tay của Huyền thiếu 9 vật so với F4/F9, có 2 người phía sau xe ghi hình và xe gid 2 bị ngược hướng 180°; bản sau sửa đã thống nhất với khối của Hiếu ở F4. Các trường hợp chưa đủ căn cứ vẫn giữ `uncertain`; chưa tuyên bố xác nhận thủ công mọi hình chiếu của mọi khối ở mọi frame.

### Phase 2 — Tracking và gid

Task P2 của Hiếu có 17 Track, tương ứng 84 cuboid khi khai triển trong F0–4, trong đó 1 cuboid là keyframe `Occluded` tại F4 cho gid 16. Keyframe này giữ Track qua đoạn khuất thay vì kết thúc sớm; không bổ sung Shape quan sát được tương ứng vào P1 vì không đủ hỗ trợ điểm.

Các gid dự kiến trong phần Hiếu là 1–17. Đã kiểm tra gid nguyên dương, không trùng trong cùng frame, kích thước mỗi Track không đổi và không có khối kéo ra ngoài khúc sau F4. Cùng gid giữa phần Hiếu và Dũng giữ lớp và kích thước nhất quán. Huyền nhận đủ gid 1–17 ở F4; sổ ID cuối của nhóm là `SO_ID.csv` (20 gid).

### Tệp xuất và kiểm tra bài nộp

Bốn task của hai phần đã được đọc lại từ CVAT sau cập nhật và đối chiếu tọa độ, lớp, gid, trạng thái che khuất. Các tệp làm việc của Hiếu đã lưu ở `nop_bai/p1/1.json` và `nop_bai/p2/1.json`; các bản trong `goc/` giữ nguyên từ lần xuất đầu.

Lần kiểm tra trước khi có đủ bốn phần báo Phase 1 còn 8 lỗi và Phase 2 còn 17 lỗi. Sau khi ghép đủ bốn phần: `khac_biet_p1.csv` từ 31 dòng (lần ghép đầu với bản gốc của Huyền) còn 0, `khac_biet_p2.csv` 0 dòng, và `kiem_tra.py --phase 1/--phase 2 --so-nguoi 4` đều báo 0 lỗi. Form Phase 1 và link LMS do Hiếu tự nộp.

## 4. Bằng chứng

| Nội dung | Tệp hoặc task |
| --- | --- |
| P1 bản gốc | [nop_bai/p1/goc/1.json](../../nop_bai/p1/goc/1.json) |
| P1 sau rà soát | [nop_bai/p1/1.json](../../nop_bai/p1/1.json) |
| P2 bản gốc | [nop_bai/p2/goc/1.json](../../nop_bai/p2/goc/1.json) |
| P2 sau rà soát | [nop_bai/p2/1.json](../../nop_bai/p2/1.json) |
| CVAT P1 | [Task 72 / Job 83](http://localhost:8080/tasks/72/jobs/83) |
| CVAT P2 | [Task 74 / Job 85](http://localhost:8080/tasks/74/jobs/85) |
| Ghi nhận rà soát và giới hạn | Mục 3 và mục 5 của báo cáo này |
| Bản ghép nhóm | [nop_bai/p1/nhom.json](../../nop_bai/p1/nhom.json), [nop_bai/p2/nhom.json](../../nop_bai/p2/nhom.json) |
| Biên bản kiểm chéo | [KIEM_CHEO.md](../../KIEM_CHEO.md) |

Các liên kết localhost chỉ dùng trên máy đang chạy CVAT. Bằng chứng có thể trao đổi qua Git là các tệp JSON và tài liệu trong repo.

## 5. Tự đánh giá và bài học rút ra

Phần Hiếu đã có sản phẩm P1/P2 và một lượt rà sửa có bằng chứng; bản ghép nhóm đã qua bộ kiểm tra. Dữ liệu vẫn còn trường hợp bị che hoặc sát biên đang giữ cờ `uncertain`.

Đợt rà cho thấy một khối ước lượng theo chuyển động tuyến tính có thể lệch khỏi mặt xe dù số frame và cấu trúc JSON vẫn hợp lệ. Cần đối chiếu điểm ở từng frame, phân biệt `Occluded` với `Outside`, giữ kích thước Track ổn định và bảo toàn bản gốc để đối chiếu trước/sau sửa.

Ghép bốn phần, kiểm chéo Huyền, thống nhất F4 và xử lý CSV khác biệt đã xong. Việc còn lại của Hiếu là nộp form Phase 1 (kèm mã commit `Phase 1` và `nop_bai/p1/nhom.json`) và tự nộp link repo trên LMS.
