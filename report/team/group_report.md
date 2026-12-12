# BÁO CÁO NHÓM — DAY 26

## 1. Thông tin nhóm

- **Tên nhóm:** KhongCoTen
- **Số thành viên:** 4
- **Thành viên:** Triệu Hoàng Hiếu, Đỗ Thị Huyền, Hà Huy Dũng, Nguyễn Văn Đại.
- **Thông tin MSSV, khúc frame và vai trò:** Xem tại [TEAM.md](../../TEAM.md).

Nhóm đã thống nhất phân chia công việc theo từng khoảng frame, thực hiện annotation, kiểm tra chéo và tổng hợp kết quả theo quy ước chung. Các thành viên có trách nhiệm rà soát và nắm rõ kết quả annotation thuộc phần công việc của mình để giải thích khi cần thiết.

## 2. Quy trình phối hợp và hiệu chỉnh

Các quy ước annotation được thống nhất trong quá trình rà soát và ghép dữ liệu, ghi nhận tại `QUYET_DINH.md` (13 quyết định).

Những quy ước quan trọng gồm:

- **Khoảng cách và vùng quan sát:** Khoảng cách 40 m và vùng nhìn thấy được tính từ vị trí xe ghi hình tại từng frame. Point cloud của bài lab nằm trong hệ tọa độ cố định, trong khi xe ghi hình di chuyển từ x ≈ −0,7 m (F0) đến x ≈ 19 m (F24). Do đó, không sử dụng gốc tọa độ cố định làm vị trí tham chiếu cho toàn bộ chuỗi.
- **Giới hạn khung hình camera:** Vật thể có góc nhìn từ xe ghi hình lớn hơn 42° được xem là nằm ngoài khung hình camera. Phase 1 không tiếp tục annotation vật thể này; Phase 2 sử dụng trạng thái Outside.
- **Kích thước Track:** Mỗi `gid` duy trì một bộ kích thước thống nhất trong toàn bộ chuỗi frame.
- **Trạng thái Occluded:** Vật thể bị che khuất hoàn toàn nhưng vẫn nằm trong phạm vi khung hình được giữ Track và bật Occluded, không xóa cuboid.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 31 | 0 | Thiếu vật thể trong annotation (24/31 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | Không phát sinh bất đồng về `gid` |

### Chi tiết bất đồng Phase 1

Các bất đồng được ghi nhận khi đối chiếu kết quả giữa các cặp thành viên:

- **Cặp 1–2 tại F4:** Có 9 dòng thiếu vật thể, 2 dòng liên quan đến người đi bộ phía sau xe ghi hình, 2 dòng sai lệch kích thước và 1 dòng sai lệch hướng cuboid.
- **Cặp 2–3 tại F9:** Có 9 dòng thiếu vật thể, 4 dòng annotation thừa (2 người phía sau xe ghi hình và 2 người đã ra khỏi mép khung hình), 3 dòng sai lệch kích thước và 1 dòng sai lệch hướng.
- **Cặp 3–4 tại F15:** Không phát sinh bất đồng.

Sau quá trình kiểm tra và hiệu chỉnh, các bất đồng được xử lý theo bộ quy ước chung của nhóm.

### Kết quả cuối cùng

- **Phase 1:** Hoàn thành 320 cuboid trên 25 frame.
- **Phase 2:** Hoàn thành 20 Track, tương ứng với 20 `gid` từ 1 đến 20.
- Tất cả Track đều có `gid` đầy đủ.
- Không còn dòng bất đồng trong các tệp kiểm tra cuối cùng.

## 4. Ba trường hợp khó nhất

### 4.1. F4–F9: Car gid 2 bị ngược hướng 180°

Trong quá trình đối chiếu, hướng của Car gid 2 có sự khác biệt: một kết quả đặt hướng π, kết quả còn lại đặt hướng 0.

Nguyên nhân là khi quan sát point cloud từ trên xuống, thân xe đỗ có hình dạng gần đối xứng, gây khó khăn trong việc xác định chính xác đầu và đuôi xe.

Nhóm quyết định sử dụng ảnh camera tại F15–F17 để xác định hướng. Hình ảnh cho thấy lưới tản nhiệt và đèn pha Mercedes hướng về phía xe ghi hình. Vì vậy, nhóm thống nhất chọn hướng π. Các xe đỗ cùng phía như gid 3 và gid 20 cũng được áp dụng quy ước tương tự.

(Tham chiếu: `QUYET_DINH.md` #10)

### 4.2. F4–F15: Người đi bộ ở mép khung hình và phía sau xe

Một số người đi bộ vẫn xuất hiện trong point cloud dù đã nằm ngoài phạm vi quan sát của camera. Đặc biệt, các đối tượng có số lượng điểm LiDAR khoảng 100–300 điểm vẫn khá rõ, dễ dẫn đến việc tiếp tục duy trì Track không chính xác.

Nhóm thống nhất lấy khả năng quan sát trên ảnh camera làm căn cứ xác định phạm vi annotation:

- Đối tượng có góc nhìn lớn hơn 42° được xác định là nằm ngoài khung hình.
- Người đi bộ phía sau xe ghi hình không tiếp tục được gán.
- Các Track được kết thúc theo cùng một quy ước để đảm bảo tính nhất quán giữa các thành viên.

(Tham chiếu: `QUYET_DINH.md` #8, #9)

### 4.3. F17–F23: Xe van gid 17 che khuất các xe đỗ gid 2 và gid 3

Khi xe van di chuyển ngược chiều qua các xe đang đỗ, số lượng điểm LiDAR của gid 3 giảm xuống còn 0–2 điểm tại F17–F20. Gid 2 không còn điểm tại F21–F22.

Nhóm cần phân biệt hai trạng thái Occluded và Outside:

- Nếu vật thể vẫn nằm trong khung hình nhưng bị phương tiện khác che khuất, tiếp tục giữ Track và bật Occluded.
- Nếu vật thể đã ra khỏi phạm vi khung hình camera, sử dụng trạng thái Outside.
- Trong Phase 1, các frame có dưới 10 điểm không tiếp tục gán cuboid cho đối tượng.

Riêng gid 2 được xác định đã ra khỏi khung hình từ F23 với góc quan sát khoảng 45°. Vì vậy, nhóm thống nhất bật Outside tại F23 mặc dù LiDAR vẫn ghi nhận được một số điểm của xe.

(Tham chiếu: `QUYET_DINH.md` #11)

## 5. Tổng hợp đóng góp

Bốn thành viên tham gia vào quá trình thực hiện bài lab theo các khoảng frame được phân công.

Các công việc chính bao gồm:

- Annotation cuboid trên point cloud.
- Theo dõi và duy trì Track giữa các frame.
- Gán và kiểm tra `gid`.
- Xác định trạng thái Occluded và Outside.
- Đối chiếu ảnh camera để xác nhận lớp, hướng và mức độ che khuất.
- Kiểm tra chéo kết quả giữa các thành viên.
- Tổng hợp dữ liệu Phase 1 và Phase 2.
- Hoàn thiện tài liệu quyết định, bảng đối chiếu và báo cáo.

Chi tiết phân công và kết quả từng thành viên được trình bày trong `TEAM.md` và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Bài học kinh nghiệm và đề xuất bổ sung guideline

Qua quá trình thực hiện Day 26, nhóm nhận thấy một số nội dung cần được quy định rõ hơn trong guideline để hạn chế bất đồng khi annotation:

1. **Hệ tọa độ:** Cần ghi rõ point cloud sử dụng hệ tọa độ cố định trong khi xe ghi hình di chuyển. Khoảng cách 40 m và vùng quan sát camera phải được tính từ vị trí xe tại từng frame.
2. **Giới hạn góc camera:** Nên đưa ra ngưỡng góc cụ thể, ví dụ 42° mỗi bên, để các thành viên thống nhất thời điểm dừng Track.
3. **Hướng phương tiện:** Cần bổ sung quy định kiểm tra hướng đầu xe bằng ảnh camera tại frame có thể quan sát rõ, tránh nhầm lẫn 180° khi chỉ sử dụng point cloud.
4. **Phân loại xe:** Cần bổ sung lớp riêng cho xe buýt hoặc quy định rõ cách phân loại xe buýt vào các lớp hiện có.
5. **Occluded và Outside:** Nên bổ sung ví dụ minh họa trường hợp xe bị phương tiện khác che khuất và trường hợp xe thực sự ra khỏi khung hình để phân biệt hai trạng thái.

**Kết luận:** Nhóm đã hoàn thành việc annotation và tổng hợp dữ liệu Day 26 cho cả Phase 1 và Phase 2. Các bất đồng được rà soát, xử lý theo quy ước thống nhất. Kết quả cuối cùng gồm 320 cuboid trên 25 frame và 20 Track có `gid` đầy đủ.