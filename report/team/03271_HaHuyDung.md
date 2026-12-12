# Báo cáo cá nhân — Hà Huy Dũng — 03271

## 1. Thông tin thành viên

- Họ tên: Hà Huy Dũng.
- MSSV: 03271, theo kế hoạch phân công nhóm.
- Email: chưa cung cấp trong phiên làm bài.
- STT trong nhóm: 3, tương ứng tệp `3.json`.
- Khúc phụ trách: frame 9–15; gối F9 với Đỗ Thị Huyền và F15 với Nguyễn Văn Đại.
- Vai trò: giữ sổ ID, điều phối cấp và đối chiếu gid.
- Ngày ghi nhận kết quả: 12/12/2026.

Báo cáo ghi nhận sản phẩm hiện có của phần được phân công. Việc tạo nhãn, nối Track, rà soát và soạn báo cáo được AI hỗ trợ thực hiện trong phiên làm việc, dựa trên xác nhận của người dùng rằng coach cho phép AI thực hiện toàn bộ. Trường nguồn nhãn giữ `auto`; không ghi nhận đây là sản phẩm gán tay độc lập của thành viên. Thành viên cần đọc, đối chiếu và giải thích được các kết quả trước khi trình bày.

## 2. Phần việc phụ trách

Phần Dũng gồm cuboid Phase 1 và tracking Phase 2 trên 7 frame F9–15. Với vai trò giữ sổ ID, Dũng phụ trách nhận ID từ khúc trước, theo dõi vật qua frame, ghi các ID mới và phối hợp bàn giao F15 cho Đại. Theo vòng kiểm chéo, Dũng kiểm khúc F15–24 của Đại.

Phiên làm việc đã tạo và rà phần nhãn của Dũng, đồng thời chuẩn bị sổ ID dự kiến dùng chung với phần Hiếu. Chưa nhận dữ liệu của Huyền và Đại nên chưa hoàn thành bàn giao ID ở F9/F15 hoặc kiểm chéo khúc Đại.

## 3. Đóng góp cụ thể và kết quả

### Hiệu chỉnh frame 0 và 12

F12 nằm trong phần phụ trách của Dũng và đã được đối chiếu ảnh camera với point cloud trong đợt rà soát. F0 cũng được xem trong phần Hiếu. Chưa có biên bản cả bốn thành viên gán độc lập F0/F12 và chốt đồng thuận, nên chưa ghi nhận bước hiệu chỉnh nhóm là hoàn tất.

### Phase 1 — Cuboid

Bản xuất đầu của Dũng có 87 Shape. Sau rà soát phát hiện xe buýt thiếu tại F9 và F10, bản làm việc đã bổ sung hai cuboid, nâng tổng số lên 89 Shape trên F9–15.

Xe buýt được gán lớp `Van` theo xác nhận trực tiếp của người dùng. Khối xe được căn lại theo mặt sau quan sát được ở từng frame; chiều dài vẫn giữ cờ `uncertain` vì không thấy trọn thân xe. Những sửa đổi khác gồm căn mép, hướng và cao độ xe Van đang tới, các xe đỗ và các khối người; điều chỉnh khối người để giảm cắt đầu, tay hoặc chân.

Đã kiểm tra điểm trong khối của toàn bộ hai phần Hiếu và Dũng: 172/172 khối P1 có ít nhất 11 điểm LiDAR khi loại dải 0,1 m sát đáy khỏi phép đếm. Kết quả này hỗ trợ kiểm tra hình học; không thay thế việc xác nhận lớp nhãn, mức che khuất hoặc tính đầy đủ của tất cả vật trong ảnh.

### Rà soát và kiểm chéo

Đợt rà đã xem ảnh camera đủ 12 frame của hai khúc, dựng ba hình chiếu riêng của 19 vật tại các frame đại diện, kiểm tra số học các khối và kiểm tra lại các sửa đổi chính trên CVAT, gồm xe buýt ở F9/F10. Các bản gốc cá nhân được xác nhận giữ nguyên bằng SHA-256.

Chưa có tệp phần Đại để thực hiện kiểm chéo F15–24. Việc so từng vật tại F9 với Huyền và F15 với Đại còn chờ dữ liệu. Các trường hợp thuộc F9–15 trong danh sách `can_xac_nhan.csv` vẫn giữ cờ `uncertain`; chưa tuyên bố đã xác nhận thủ công từng hình chiếu của mọi khối ở mọi frame.

### Phase 2 — Tracking và gid

Task P2 của Dũng có 15 Track và 2 Shape một frame có gid. Khi khai triển F9–15 có 90 cuboid, gồm 89 vị trí quan sát được tương ứng với P1 và 1 keyframe `Occluded` tại F9 cho gid 16. Vị trí ở frame khuất được nội suy từ các quan sát để giữ ID, thay vì kết thúc Track sớm.

Hai Shape một frame vẫn được giữ đúng dạng Shape và điền gid, không tạo Track giả từ một khối. Sổ ID dự kiến hiện có 19 gid cho hai khúc đã làm; hai ID dự kiến mới ở phần Dũng là 18 và 19, tương ứng hai người xa xuất hiện trong các frame cuối khúc.

Đã kiểm tra gid nguyên dương, không trùng trong cùng frame, không đổi lớp hoặc kích thước của cùng gid giữa hai phần. Bước dịch tâm giữa keyframe liên tiếp dưới 2 m/frame và thay đổi hướng dưới 15°. Các ngưỡng này chỉ giúp phát hiện bất thường, không tự chứng minh mọi ID ngoài đời là đúng. Outside dừng phần Dũng sau F15.

Sổ `SO_ID_DRAFT.csv` chưa thay thế sổ ID cuối của nhóm. Cần nhận bàn giao từ Huyền trước khi chốt các số mới và đối chiếu với Đại để bảo đảm không đụng ID hoặc đổi ID ở chỗ nối.

### Tệp xuất và tình trạng nộp

Bản làm việc sau sửa được lưu tại `nop_bai/p1/3.json` và `nop_bai/p2/3.json`. Hai tệp trong `goc/` là bản xuất đầu, được giữ nguyên; vì vậy số Shape P1 trong bản gốc và bản đã sửa khác nhau là có chủ đích.

Đã đọc lại dữ liệu từ CVAT sau cập nhật và đối chiếu tọa độ, lớp, gid, trạng thái che khuất. Chưa ghi nhận Dũng commit/push các sản phẩm hoặc tự nộp link LMS trong phiên này. Bài nhóm còn thiếu tệp của hai thành viên khác và các tài liệu chung, nên chưa có kết luận toàn repo đạt yêu cầu nộp.

## 4. Bằng chứng

| Nội dung | Tệp hoặc task |
| --- | --- |
| P1 bản gốc, 87 Shape | [nop_bai/p1/goc/3.json](../../nop_bai/p1/goc/3.json) |
| P1 sau sửa, 89 Shape | [nop_bai/p1/3.json](../../nop_bai/p1/3.json) |
| P2 bản gốc | [nop_bai/p2/goc/3.json](../../nop_bai/p2/goc/3.json) |
| P2 sau sửa | [nop_bai/p2/3.json](../../nop_bai/p2/3.json) |
| CVAT P1 | [Task 73 / Job 84](http://localhost:8080/tasks/73/jobs/84) |
| CVAT P2 | [Task 75 / Job 86](http://localhost:8080/tasks/75/jobs/86) |
| Sổ ID dự kiến | [SO_ID_DRAFT.csv](../../ban_nhap/ai_hieu_dung/SO_ID_DRAFT.csv) |
| Ghi nhận rà soát | [RA_SOAT.md](../../ban_nhap/ai_hieu_dung/RA_SOAT.md) |
| Kiểm tra sau sửa và SHA-256 bản gốc | [quality_check_after_qc.json](../../ban_nhap/ai_hieu_dung/quality_check_after_qc.json) |
| Các ca còn cờ | [can_xac_nhan.csv](../../ban_nhap/ai_hieu_dung/can_xac_nhan.csv) |

Các liên kết localhost chỉ dùng trên máy đang chạy CVAT. Khi chuyển sang máy khác, dùng các tệp JSON và tài liệu trong repo làm bằng chứng; có thể tạo lại backup theo hướng dẫn của bài để mở trong CVAT.

## 5. Tự đánh giá và bài học rút ra

Phần Dũng đã có sản phẩm P1/P2 và một lượt rà sửa có bằng chứng. Lỗi thiếu xe buýt F9/F10 cho thấy khối có thể lệch khỏi điểm của vật khi chỉ dựa vào vị trí ước lượng. Cần rà theo từng frame, so ảnh camera với ba hình chiếu, đồng thời kiểm tra đủ vật thay vì chỉ kiểm tra cú pháp tệp.

Trong tracking, gid chung của nhóm khác với ID nội bộ CVAT. Vật bị che cần được xem xét giữ Track bằng Occluded; Outside dùng khi vật thực sự rời phạm vi hoặc kết thúc phần xuất. Vật chỉ có một frame vẫn phải có gid để nối với khúc bên cạnh. Giữ nguyên bản gốc giúp thể hiện rõ thay đổi sau rà soát.

Việc còn lại của Dũng là chốt các ca còn cờ, nhận ID từ Huyền ở F9, đối chiếu và bàn giao với Đại ở F15, kiểm chéo phần Đại và hoàn thiện SO_ID.csv của nhóm. Sau khi nhóm ghép và kiểm tra đủ bốn phần, Dũng cần tự commit/push đúng các tệp của mình và tự nộp link repo nhóm lên LMS.
