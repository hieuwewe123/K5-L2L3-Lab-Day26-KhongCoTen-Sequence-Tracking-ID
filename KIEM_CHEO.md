# Biên bản kiểm chéo

Ghi chú: Cột "Người kiểm" ghi vai theo vòng kiểm chéo của kế hoạch.

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Hiếu → Huyền | 4–9 | gid 1, 3, 4, 5, 11, 12, 13, 14, 15 | Bản gốc của Huyền thiếu 9 vật so với khối của Hiếu (F4) và Dũng (F9): 2 Car, xe buýt, Cyclist, 5 Pedestrian | Có — bổ sung trong `nop_bai/p1/2.json` |
| 1 | Hiếu → Huyền | 4–9 | 2 người đi bộ ở x < 0 | Vật phía sau xe ghi hình, không có trong ảnh camera (QUYET_DINH #8) | Có — bỏ |
| 1 | Hiếu → Huyền | 4–9 | Car gid 2 | Hướng ngược 180° so với Hiếu (QUYET_DINH #10) | Có |
| 1 | Hiếu → Huyền | 4, 9 | Pedestrian gid 6, 7, 9, Car gid 2 | Kích thước lệch quá 15% so với người kề (Car 4,06 × 1,84 × 1,77 so với 3,7 × 1,75 × 1,6) | Có — chép bộ D × R × C của người trước |
| 1 | Hiếu → Huyền | 9 | Pedestrian gid 9, 10 | Đã ra ngoài mép khung hình (góc > 42°) nhưng vẫn gán | Có — gid 10 dừng ở F5, gid 9 dừng ở F8 |
| 1 | Huyền → Dũng | 14–15 | Pedestrian gid 18, 19 | Sát ranh 40 m (39,2–40,3 m tính từ xe ghi hình) | Không cần sửa — giữ theo QUYET_DINH #2 |
| 1 | Huyền → Dũng | 11 | Pedestrian gid 7 | Tâm khối ở góc 42,5°, sát mép phải khung hình | Không cần sửa — `truncated = có` đã đặt |
| 1 | Dũng → Đại | 17–20 | Car gid 3 | Bị xe van gid 17 che hẳn (0–2 điểm), không đủ 10 điểm | Có — không gán ở P1 các frame này |
| 1 | Dũng → Đại | 18–24 | Car mới (hatchback đen) | Chưa có khối cho vật mới vào vùng 40 m | Có — thêm gid 20 |
| 1 | Dũng → Đại | 19, 22, 24 | Pedestrian gid 18, 19 | Dưới 10 điểm | Có — bỏ ở P1 |
| 1 | Đại → Hiếu | 1–2 | Van gid 17 | Sát ranh 40 m (38,8–40,5 m) | Không cần sửa |
| 1 | Đại → Hiếu | 0–4 | Toàn khúc | Không có khối dưới 10 điểm, không có khối ngoài khung hình | Không cần sửa |
| 2 | Hiếu → Huyền | 4–9 | gid 16 | Người bị che hẳn: giữ Track, các frame F5–9 đều Occluded | Có |
| 2 | Huyền → Dũng | 9, 15 | Chỗ nối F9, F15 | Ghép `--track`: 0 dòng khác `gid`, 0 dòng lệch kích thước/hướng | Không cần sửa |
| 2 | Dũng → Đại | 21–23 | Car gid 2 | Occluded F21–22 (bị van che), Outside F23 (ra khỏi khung hình) | Có |
| 2 | Dũng → Đại | 22–23 | Van gid 17 | Xe van đi ngang qua xe ghi hình: `truncated = có` F21–22, Outside F23 | Có |
| 2 | Dũng → Đại | 18, 21 | Pedestrian gid 16, 14, 15 | Ra khỏi khung hình: Outside tại F18 (gid 16) và F21 (gid 14, 15) | Có |
| 2 | Đại → Hiếu | 4 | Chỗ nối F4 | Ghép `--track`: 0 dòng khác biệt, mỗi `gid` một Track | Không cần sửa |
