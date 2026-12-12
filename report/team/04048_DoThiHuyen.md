# Báo cáo cá nhân — DoThiHuyen-04048

## 1. Thông tin thành viên

- Họ tên: Đỗ Thị Huyền
- MSSV: 04048
- Email: chưa cung cấp trong repo công khai
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 4–9 (gối F4 với Hiếu, F9 với Dũng)
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`); kiểm chéo khúc của Dũng (F9–15)

## 2. Phần việc phụ trách

Gán cuboid và tracking cho khúc F4–9, giữ sổ quyết định của nhóm, kiểm chéo khúc F9–15 của Dũng.

Phần tự làm tay: gán cuboid trên CVAT (task P1 trên máy cá nhân), 9 Track trải cả chuỗi 0–24, gồm 7 Pedestrian, 1 Car, 1 Van. Bản này được xuất nguyên trạng làm `nop_bai/p1/goc/2.json`.

Phần do AI thực hiện (theo sự cho phép của Coach, ghi ở mục 1 của `group_report.md`): bản sau kiểm chéo Phase 1, toàn bộ Phase 2 của khúc, các dòng trong `QUYET_DINH.md`, `KIEM_CHEO.md` và báo cáo này.

## 3. Đóng góp cụ thể

- **Phase 1 (cuboid):** bản gốc gán tay có 9 Track. Khi ghép với khối của Hiếu (F4) và Dũng (F9) thì ra 31 dòng khác biệt: thiếu 9 vật (xe đỗ gid 1, 3; xe buýt gid 4; Cyclist gid 5; 5 người gid 11–15), 2 người đi sau xe ghi hình (không có trong ảnh camera), xe gid 2 đặt ngược hướng 180°, một số khối lệch kích thước quá 15%. Bản sau sửa `nop_bai/p1/2.json` có 91 khối trên F4–9, 16 vật/frame ở F4 và giảm dần khi người ra khỏi khung hình. Khối ở F5–8 nội suy tuyến tính giữa khối F4 của Hiếu và F9 của Dũng, vì hai mốc cách nhau 5 frame và các vật đi gần như thẳng đều. Riêng gid 9, 10 (Dũng không còn gán ở F9) giữ vị trí tay của Huyền.
- **Kiểm chéo & sửa lỗi:** kiểm khúc Dũng F9–15: không có khối dưới 10 điểm; người gid 18, 19 sát ranh 40 m (39,2–40,3 m tính từ xe ghi hình) nên giữ; gid 7 ở F11 sát mép khung hình đã có `truncated = có`. Không có lỗi cần Dũng sửa.
- **Phase 2 (tracking & `gid`):** 17 Track trong F4–9, nhận `gid` 1–17 từ Hiếu ở F4, không cấp số mới. gid 16 (người bị che hẳn) giữ một Track với Occluded ở F5–9. Ghép `--track` với 3 người còn lại: 0 dòng lỗi ở chỗ nối F4 và F9.
- **Giữ guideline:** ghi 13 dòng `QUYET_DINH.md`, trong đó 6 dòng phát sinh khi ghép (người phía sau xe, ngưỡng góc 42°, hướng xe gid 2, Occluded/Outside khi xe van che, vật mới gid 20, người xa dưới 10 điểm).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json` (gán tay, xuất từ CVAT), `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/group_report.md` mục 3–4

## 5. Tự đánh giá và bài học rút ra

Bản gán tay đúng vị trí với các vật đã gán (người đi bộ gần, xe Mercedes, xe van) nhưng thiếu khá nhiều vật, nhất là xe đỗ ở xa và nhóm người bên kia đường. Lỗi lớn nhất là chưa áp dụng điều kiện "nhìn thấy trong ảnh camera": point cloud quét 360° nên vẫn thấy người phía sau xe và người đã ra khỏi mép ảnh. Lần sau cần mở ảnh camera song song ở mỗi frame và tính khoảng cách từ vị trí xe ghi hình, không từ gốc tọa độ.

Hướng xe đỗ không suy ra được từ point cloud nhìn từ trên xuống; phải chọn frame thấy rõ đầu xe trong ảnh rồi chép hướng cho các frame còn lại.
