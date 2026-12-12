# Báo cáo cá nhân — Triệu Hoàng Hiếu — 03294

## 1. Thông tin thành viên

- Họ tên: Triệu Hoàng Hiếu.
- MSSV: 03294, theo kế hoạch phân công nhóm.
- Email: chưa cung cấp trong phiên làm bài.
- STT trong nhóm: 1, tương ứng tệp `1.json`.
- Khúc phụ trách: frame 0–4, gồm frame gối F4 với Đỗ Thị Huyền.
- Vai trò: trưởng nhóm; phụ trách phần nhãn F0–4, phối hợp ghép tệp và kiểm tra bài nộp.
- Ngày ghi nhận kết quả: 12/12/2026.

Báo cáo ghi nhận sản phẩm hiện có của phần được phân công. Việc tạo nhãn, nối Track, rà soát và soạn báo cáo được AI hỗ trợ thực hiện trong phiên làm việc, dựa trên xác nhận của người dùng rằng coach cho phép AI thực hiện toàn bộ. Trường nguồn nhãn giữ `auto`; không ghi nhận đây là sản phẩm gán tay độc lập của thành viên. Các kết quả và giới hạn dưới đây cần được thành viên đọc, đối chiếu và giải thích khi trình bày.

## 2. Phần việc phụ trách

Phần Hiếu bao gồm cuboid Phase 1 và tracking Phase 2 trên F0–4. Với vai trò trưởng nhóm, các nhiệm vụ liên quan gồm chuẩn bị task từ backup, kiểm tra tệp xuất, phối hợp thống nhất F4, ghép đủ bốn phần và nộp mốc Phase 1. Theo vòng kiểm chéo, Hiếu kiểm khúc F4–9 của Huyền.

Trong phiên này đã chuẩn bị và xử lý hai phần Hiếu, Dũng trên CVAT local. Chưa nhận tệp của Huyền và Đại nên chưa hoàn thành ghép bốn phần, kiểm chéo phần Huyền hoặc nộp bài nhóm. TEAM.md được giữ nguyên theo yêu cầu của người dùng.

## 3. Đóng góp cụ thể và kết quả

### Hiệu chỉnh frame 0 và 12

Ảnh camera F0 và F12 đã được xem trong đợt rà soát chung với point cloud; F0 nằm trong khúc Hiếu, F12 thuộc khúc Dũng. Chưa có biên bản cả bốn thành viên gán độc lập F0/F12 và chốt đồng thuận, nên chưa ghi nhận mốc hiệu chỉnh nhóm là hoàn tất.

### Phase 1 — Cuboid

Task P1 của Hiếu có 83 cuboid Shape trên 5 frame F0–4. Bản xuất đầu và bản làm việc sau rà soát được lưu riêng.

Các sửa đổi chính gồm căn lại tâm, mép và hướng của xe đỗ; căn mặt sau xe buýt theo từng frame; điều chỉnh cao độ và kích thước khối người để giảm cắt đầu, tay hoặc chân. Xe buýt được gán `Van` theo xác nhận trực tiếp của người dùng; chiều dài xe vẫn giữ cờ `uncertain` vì không quan sát trọn thân xe. Thuộc tính `truncated` được sửa cho người cuối nhóm đi bộ sát mép phải ở F3/F4.

Phép kiểm tra điểm trong khối sử dụng LiDAR của backup bài lab, loại dải 0,1 m sát đáy khỏi phép đếm. Cả 172 khối P1 của hai phần Hiếu và Dũng đều có ít nhất 11 điểm theo phép kiểm tra này. Đây là bằng chứng hỗ trợ hình học, không tự chứng minh đã gán đủ vật hoặc đúng mọi lớp nhãn.

### Rà soát và kiểm chéo

Đã xem ảnh camera của đủ 12 frame thuộc hai khúc, dựng ba hình chiếu riêng cho 19 vật tại các frame đại diện, kiểm tra số học các khối và kiểm tra lại các sửa đổi chính trong CVAT. Bản gốc cá nhân được xác nhận không thay đổi bằng SHA-256.

Đây là đợt rà soát có AI hỗ trợ trên hai phần hiện có. Chưa có dữ liệu phần Huyền để Hiếu thực hiện kiểm chéo theo vòng hoặc thống nhất từng vật ở F4. Các trường hợp chưa đủ căn cứ vẫn giữ `uncertain`; chưa tuyên bố xác nhận thủ công mọi hình chiếu của mọi khối ở mọi frame.

### Phase 2 — Tracking và gid

Task P2 của Hiếu có 17 Track, tương ứng 84 cuboid khi khai triển trong F0–4, trong đó 1 cuboid là keyframe `Occluded` tại F4 cho gid 16. Keyframe này giữ Track qua đoạn khuất thay vì kết thúc sớm; không bổ sung Shape quan sát được tương ứng vào P1 vì không đủ hỗ trợ điểm.

Các gid dự kiến trong phần Hiếu là 1–17. Đã kiểm tra gid nguyên dương, không trùng trong cùng frame, kích thước mỗi Track không đổi và không có khối kéo ra ngoài khúc sau F4. Cùng gid giữa phần Hiếu và Dũng giữ lớp và kích thước nhất quán. Sổ ID vẫn là bản dự kiến, cần nhận bàn giao và đối chiếu phần Huyền trước khi chốt toàn nhóm.

### Tệp xuất và kiểm tra bài nộp

Bốn task của hai phần đã được đọc lại từ CVAT sau cập nhật và đối chiếu tọa độ, lớp, gid, trạng thái che khuất. Các tệp làm việc của Hiếu đã lưu ở `nop_bai/p1/1.json` và `nop_bai/p2/1.json`; các bản trong `goc/` giữ nguyên từ lần xuất đầu.

Lần kiểm tra nhóm trước khi đồng bộ commit `Khung nhom` của Huyền báo Phase 1 còn 8 lỗi và Phase 2 còn 17 lỗi, phản ánh trạng thái repo cục bộ lúc đó. Sau đồng bộ cần đánh giá lại theo các tệp nhóm mới nhất; các con số cũ không phải kết luận trạng thái hiện tại hoặc xác nhận bài nộp đã đạt. Sản phẩm Hiếu được tách riêng để commit/push; chưa ghi nhận nộp form Phase 1 hoặc nộp link LMS trong phiên này.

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
| Tài liệu kiểm tra chi tiết trên máy làm việc | `ban_nhap/ai_hieu_dung/RA_SOAT.md`, `quality_check_after_qc.json`, `can_xac_nhan.csv`; bộ tài liệu chung này chưa nằm trong commit riêng của Hiếu |

Các liên kết localhost chỉ dùng trên máy đang chạy CVAT. Bằng chứng có thể trao đổi qua Git là các tệp JSON và tài liệu trong repo.

## 5. Tự đánh giá và bài học rút ra

Phần Hiếu đã có sản phẩm P1/P2 và một lượt rà sửa có bằng chứng. Các kiểm tra kỹ thuật trong phạm vi hai phần đã đạt, nhưng dữ liệu còn trường hợp bị che hoặc sát biên nên chưa thể coi là bản chốt nộp của cả nhóm.

Đợt rà cho thấy một khối ước lượng theo chuyển động tuyến tính có thể lệch khỏi mặt xe dù số frame và cấu trúc JSON vẫn hợp lệ. Cần đối chiếu điểm ở từng frame, phân biệt `Occluded` với `Outside`, giữ kích thước Track ổn định và bảo toàn bản gốc để đối chiếu trước/sau sửa.

Việc còn lại của Hiếu là phối hợp rà các trường hợp còn cờ, nhận phần Huyền/Đại, kiểm chéo Huyền, thống nhất F4, ghép đủ bốn tệp mỗi phase và xử lý CSV khác biệt. Sau khi tài liệu nhóm hoàn chỉnh, cần chạy lại bộ kiểm tra, commit/push bản chốt của nhóm, nộp form và tự nộp link repo trên LMS.
