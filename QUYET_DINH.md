# Sổ quyết định

Ghi chú: Dòng 8 trở đi là các ca phát sinh khi ghép và kiểm chéo.

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | F0, F12 — Pedestrian | Kích thước chuẩn D × R × C dùng chung (ngưỡng 15% trên 0,6 m chỉ ~9 cm) | Mỗi người đi bộ giữ một bộ D × R × C cố định theo `gid` từ frame đầu tiên được gán (lấy theo khúc người trước), không dùng một cỡ chung cho mọi người; người sau chép đúng số của người trước ở frame gối | Huyền |
| 2 | F0, F12 — vật sát ranh 40 m | Đo khoảng cách từ đâu, gán hay bỏ vật sát ranh | Đo từ vị trí xe ghi hình **ở chính frame đó** (point cloud của bài nằm trong hệ tọa độ cố định, xe ghi hình đi tới khoảng 0,8 m/frame), không đo từ gốc tọa độ. Tâm khối ≤ 40,5 m thì giữ (ví dụ gid 17 ở F1, gid 18 ở F14) | Huyền |
| 3 | F0, F12 — vật quanh 10 điểm | Đếm điểm thế nào, gán hay bỏ khi lưng chừng | Đếm điểm nằm trong khối, bỏ dải 0,1 m sát đáy. Dưới 10 điểm: không gán ở Phase 1; ở Phase 2 nếu vật vẫn trong khung hình thì giữ khối trong Track và bật Occluded | Huyền |
| 4 | F0, F12 — Car / Van | Tiêu chí phân biệt MPV (Car) và minibus nhỏ (Van) | Theo guideline. Xe buýt phía trước (gid 4) không có lớp Bus nên chốt `Van` + `uncertain = có` (đã thống nhất từ phần Hiếu/Dũng); xe van xanh ngọc (gid 17) là `Van` | Huyền |
| 5 | F0, F12 — Pedestrian / Cyclist | Người dắt xe / ngồi trên xe đứng yên | Theo guideline: đang ngồi trên xe là Cyclist (gid 5), dắt xe là Pedestrian. Xe đạp dựng không người không gán | Huyền |
| 6 | F0, F12 — xe đỗ yên | Không rõ đầu xe thì lấy hướng theo hình dáng nào | Xem ảnh camera: thấy lưới tản nhiệt/đèn pha hướng về xe ghi hình thì mũi khối hướng −x (≈ π). Các xe đỗ bên trái (gid 2, 3, 20) đều hướng π | Huyền |
| 7 | F0, F12 — `occlusion` | Ước lượng mức 1/2 bằng ảnh camera hay point cloud | Dùng ảnh camera để ước lượng phần bị che; point cloud chỉ dùng để kiểm số điểm (≥ 10) | Huyền |
| 8 | F4–F9, người đi bộ phía sau xe (x < 0) | Bản gốc của Huyền có 2 người đi bộ phía sau xe ghi hình: gán hay bỏ? | Bỏ. Guideline chỉ gán vật nhìn thấy trong ảnh camera (camera nhìn về +x); hai người này không có trong ảnh | Huyền |
| 9 | F4–F15, người ra khỏi mép khung hình | Khi nào coi vật đã rời vùng gán? | Góc từ xe ghi hình tới tâm khối > 42° (nửa trường nhìn camera) thì coi là ra khỏi khung hình: Phase 1 không gán, Phase 2 bật Outside. Từ 37° đến 42° đặt `truncated = có` | Huyền |
| 10 | F4, Car gid 2 | Hiếu đặt hướng π, bản gốc của Huyền đặt hướng 0 (lệch 180°) | Hướng π. Ảnh F15–F17 thấy rõ đầu xe Mercedes quay về phía xe ghi hình | Huyền |
| 11 | F17–F22, Car gid 2 và 3 | Xe đỗ bị xe van gid 17 đi ngang che hẳn (0 điểm): Occluded hay Outside? | Vẫn trong khung hình nên giữ Track, bật Occluded (gid 3: F17–20; gid 2: F21–22). gid 2 ra khỏi khung hình từ F23 (góc > 42°) nên bật Outside tại F23 | Huyền |
| 12 | F18–F24, xe hatchback đen đỗ trái (~39 m, 6,5 m) | Vật mới xuất hiện ở khúc Đại | Cấp gid mới 20, lớp Car, `uncertain = có` vì chỉ thấy đuôi và hông trái; F18–19 `occlusion = 1` do bị xe van che một phần | Huyền |
| 13 | F15–F24, người đi bộ xa gid 18, 19 | Ở ~40 m, có frame dưới 10 điểm | Giữ cùng gid; frame dưới 10 điểm không gán ở Phase 1, ở Phase 2 bật Occluded (gid 18: F19; gid 19: F22, F24) | Huyền |
