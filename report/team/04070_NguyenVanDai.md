# Báo cáo cá nhân — NguyenVanDai-04070

## 1. Thông tin thành viên

- Họ tên: Nguyễn Văn Đại
- MSSV: 04070
- Email: chưa cung cấp trong repo công khai
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 15–24 (gối F15 với Dũng)
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`, kiểm hướng/kích thước, tổng hợp `group_report.md`); kiểm chéo khúc của Hiếu (F0–4)

## 2. Phần việc phụ trách

Gán cuboid và tracking cho khúc F15–24, giữ biên bản kiểm chéo, tổng hợp số liệu bất đồng và báo cáo nhóm.

## 3. Đóng góp cụ thể

- **Phase 1 (cuboid):** 99 khối trên F15–24, 7–12 vật/frame. Khối F15 chép đúng khối của Dũng (0 dòng khác biệt ở chỗ nối). Từ F16, mỗi vật được bám theo point cloud: xe đỗ giữ nguyên vị trí và đặt lại cao độ theo mặt đường; xe buýt gid 4 căn theo mặt sau quan sát được; người đi bộ dịch tâm theo đám điểm, mỗi điểm chỉ gán cho người gần nhất để hai người đi sát nhau không nhập làm một; xe van gid 17 lấy vị trí theo bản gán tay của Huyền. Frame có dưới 10 điểm hoặc vật đã ra khỏi khung hình (góc > 42°) thì không gán. Thêm vật mới gid 20 (hatchback đen đỗ trái) từ F18.
- **Kiểm chéo & sửa lỗi:** kiểm khúc Hiếu F0–4: không có khối dưới 10 điểm hoặc ngoài khung hình; xe van gid 17 ở F1–2 sát ranh 40 m (38,8–40,5 m) nên giữ. Ghi biên bản `KIEM_CHEO.md` (18 dòng cho cả hai phase).
- **Phase 2 (tracking & `gid`):** 13 Track (gid 2, 3, 4, 11–20). Xe gid 3 Occluded F17–20 và gid 2 Occluded F21–22 do xe van chạy ngang che; Outside khi vật ra khỏi khung hình: gid 16 tại F18, gid 14, 15 tại F21, gid 2 và 17 tại F23. Người xa gid 18, 19 Occluded ở các frame dưới 10 điểm. Ghép `--track`: 0 dòng lỗi ở chỗ nối F15.
- **Tổng hợp báo cáo nhóm:** số liệu `khac_biet_p1.csv` (31 dòng lần đầu, 0 sau sửa) và `khac_biet_p2.csv` (0/0), ba ca khó và đề xuất guideline trong `group_report.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json` (giống bản gốc vì kiểm chéo không phát hiện lỗi phải sửa sau lần xuất đầu)
- Ghi nhận khác: `KIEM_CHEO.md`, `SO_ID.csv` (gid 20), `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

Khúc cuối có nhiều chỗ khó vì xe ghi hình đi nhanh hơn ở nửa sau chuỗi, nhiều vật ra khỏi khung hình và có xe van chạy ngang che các xe đỗ. Cần phân biệt rõ bị che hẳn nhưng vẫn trong khung hình (Occluded) với đã ra khỏi khung hình (Outside), và luôn tính khoảng cách, góc nhìn từ vị trí xe ghi hình ở từng frame.
