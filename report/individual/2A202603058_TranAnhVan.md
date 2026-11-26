# Báo cáo Day 13 — Trần Anh Văn, 2A202603058

## 1. Kết luận trước
- **MSSV:** `2A202603058` · **Task:** `D13-2A202603058`
- **10 frame:** `s01f14`, `s01f40`, `s02f04`, `s02f39`, `s03f18`, `s03f43`, `s04f12`, `s04f53`, `s05f05`, `s05f27`
- **Môi trường:** macOS · Chrome · CVAT `2.82.1` · **MSSV bạn ngồi cạnh:** Làm cá nhân
- **Tổng kết:** Tổng cộng đã vẽ **74 cuboid** trên 10 frame. Frame có ít cuboid nhất là `s02f04` (**4 cuboid**) do nhiều vật bị che khuất. `selfcheck` gắn cờ **11/74 cuboid** (chủ yếu là chênh nhẹ chiều rộng hoặc độ cao đáy). Phần tự tin nhất là: phân biệt class và hướng yaw khi đối chiếu camera; phần còn yếu nhất là: căn độ cao đáy chạm đường và ước lượng vật ở xa.
- **Cách dùng CVAT:**
  1. Đổi góc nhìn: kéo chuột trái để xoay khung 3D (nhìn từ trên xuống hoặc nhìn ngang mặt đất), kéo chuột phải để dời khung nhìn, cuộn con lăn chuột để phóng to/thu nhỏ, nháy đúp vào khoảng trống để về góc nhìn mặc định.
  2. Vẽ và chỉnh cuboid: chọn công cụ vẽ cuboid ở thanh trái → chọn label → bấm **Shape** (không dùng Track) → nháy đúp tại cụm điểm để đặt hộp; chỉnh tâm, dài/rộng và xoay yaw ở **Top**, chỉnh cao độ/chiều cao ở **Side** và **Front**.
  3. Bật mũi tên hướng & xem preview: bật **Appearance → Cuboid orientation** để căn vạch đỏ `+X` về đầu xe, bấm Save (`Cmd+S`) rồi chạy `python scripts/lab.py preview` để xem cuboid chiếu lên 7 ảnh camera.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ (`s01f14`, `s01f40`). Ảnh: `t1-s01f14-3d.jpg`, `t1-s01f14-top.jpg`, `t1-s01f40-3d.jpg`, `t1-s01f40-top.jpg`.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f14` | Phía trước (`−y`) ở cạnh trên của ảnh; `+x` chỉ sang trái xe, `+y` chỉ về phía sau xe | Đường tương đối phẳng; thấp hơn LiDAR khoảng 1.7 m| Khoảng 45 m | Car, Bus (hoặc Truck), cây/cột ven đường| Bên trái có xe đỗ ven đường, phía sau có xe con chạy cùng chiều (cam09) | Cụm điểm nhỏ rải rác phía xa bên phải (~45–50 m) không rõ là người đi bộ hay cột/biển báo |
| `s01f40` | Phía trước (`−y`) ở cạnh trên của ảnh; `+x` chỉ sang trái xe, `+y` chỉ về phía sau xe | Đường phẳng; thấp hơn LiDAR khoảng 1.7 m | Khoảng 40 m| Car, Cyclist / Pedestrian, dải phân cách| Hai bên có xe đi cùng/ngược chiều; phía sau có xe đang tiến tới (cam09) | Cụm điểm thưa sát mép lề đường phía xa chưa phân biệt được là xe máy dựng hay vật cản tĩnh|

- **3 điều chỉ camera cho biết:** (1) màu sắc xe và vật thể, (2) nội dung biển báo/đèn tín hiệu giao thông, (3) chi tiết phân biệt loại xe (bán tải vs SUV, xe chở hàng vs xe con) và người đang lái vs người dắt xe.
- **3 điều chỉ LiDAR cho biết:** (1) khoảng cách chính xác theo mét tới từng vật, (2) kích thước hình học 3D thực (`length`, `width`, `height`) và độ cao mặt đường, (3) vị trí các vật nằm ở góc mù giữa các camera trong vùng 360° quanh xe.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| `s02f04` | Cạnh trên | Nhiều vật bị che khuất  |
| `s02f39` | Cạnh trên | Không có |
| `s03f18` | Cạnh trên | Có xe tải lớn gây bóng che phía sau |
| `s03f43` | Cạnh trên | Không có |
| `s04f12` | Cạnh trên | Nhiều xe ở xa mật độ điểm thưa |
| `s04f53` | Cạnh trên | Không có |
| `s05f05` | Cạnh trên | Không có |
| `s05f27` | Cạnh trên | Không có |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car.jpg`, `t2-b-bus-truck.jpg`, `t2-c-ped-cyclist.jpg`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f14, #1 | Car | Có | Có | Có | Có (4.5 m × 1.85 m × 1.52 m) |
| (b) xe buýt hoặc xe tải | s01f14, #5|  Bus | Có | Có | Có | Rộng 3.23 m hơi lố bảng 4.3 (2.5–2.6 m) do bao gương/mép |
| (c) người đi bộ hoặc xe hai bánh | s04f53, #9 | Pedestrian | Có | Có | Có | Có (0.65 m × 0.70 m × 1.72 m)|

- **Vòng hiệu chuẩn:** Làm cá nhân ngoài giờ nên không tham gia vòng hiệu chuẩn chung trên lớp.
- **Các vật bỏ qua vì không đủ cơ sở:** Các cụm điểm quá thưa ở xa hoặc bị che khuất mạnh (không đủ 15–20% thể tích để suy luận) đều bỏ qua theo guideline (`LOW_VISIBILITY`), không đoán.

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s03f18` / `t4-1-bong-che.jpg` / bài cá nhân | Giả thuyết: tia LiDAR bị vật kích thước lớn (xe buýt/xe tải/tường) ở gần chắn ngang nên không chiếu tới vùng phía sau. | Phía sau xe buýt/xe tải lớn có một vùng nón trống hoàn toàn không có điểm LiDAR dù mặt đường xung quanh dày điểm. | Bật `occluded`, cuboid vẫn bao trọn phần bị che suy luận được. |
| 2. Thưa ở xa | `s04f12` / `t4-2-thua-o-xa.jpg` / bài cá nhân | Giả thuyết: các tia LiDAR tỏa ra theo góc nên mật độ điểm trên một đơn vị diện tích giảm nhanh khi khoảng cách tăng. | Xe con ở khoảng 42 m chỉ còn lác đác khoảng 20–30 điểm tạo thành khung mờ ở cạnh gần LiDAR. | Vẽ nếu thấy khoảng 15–20% thể tích hoặc đủ cơ sở suy luận; không đủ cơ sở thì bỏ qua và ghi `LOW_VISIBILITY`. |
| 3. Phản xạ thấp / ít điểm bất thường | `s02f39` / `t4-3-phan-xa-thap.jpg` / bài cá nhân | Giả thuyết: bề mặt vật tối màu, kính hoặc góc chiếu xiên hấp thụ/phản xạ tia LiDAR yếu hơn bình thường. | Một xe màu tối ở tầm trung có số điểm ít hơn hẳn và intensity thấp hơn xe sáng màu bên cạnh. | Chỉ ghi giả thuyết, đối chiếu thêm ảnh camera để xác nhận vật thể. |
| 4. Điểm lạ | `s05f05` / `t4-4-diem-la.jpg` / bài cá nhân | Giả thuyết: nhiễu đa phản xạ (multipath), bụi hoặc lỗi phản xạ tia LiDAR. | Có một cụm điểm nhỏ lơ lửng trên cao / nằm dưới mặt đường không gắn với vật thể nào trên ảnh camera. | Không gán thành vật. |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-2A202603058-bangA.csv` và cột `points_in` của `submission/D13-2A202603058-tukiem.csv`. Mặt đường khoảng −1.7 m.

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy = z − h/2 (m) | dist_m (m) | r = √(x²+y²+z²) (m) | yaw_deg (°) | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| `s01f14, #1, Car` | -0.94 m | 1.52 m | -1.70 m | 11.20 m | 11.24 m | 269.5° | Chạm đường |
| `s03f18, #7, Car` | -1.32 m | 1.54 m | -2.09 m | 24.10 m | 24.14 m | 91.2° | Hơi chìm (0.39 m) |

- **(a) Cuboid gần nhất và xa nhất:**
  - Gần nhất: s01f14, #1, Car có `dist_m = 6.50 m`, `r = 6.57 m`.
  - Xa nhất: s04f12, #10, có `dist_m = 46.80 m`, `r = 46.81 m`.
- **(b) So kích thước `l, w, h` với bảng 4.3:**
  - Người đi bộ  (s04f53, #9): `l = 0.65 m, w = 0.70 m, h = 1.72 m` → nằm trong khoảng người lớn (0.4–0.9 m × 0.5–0.9 m × 1.50–1.95 m).
  - Xe con (s01f40, #6): `l = 4.60 m, w = 2.30 m, h = 1.58 m` → l, h nằm trong khoảng Sedan/SUV, riêng w = 2.30 m hơi vượt ngưỡng (1.70–2.10 m) do lúc vẽ bao rộng cả phần gương/nhiễu mép xe.
- **(c) Góc `yaw_deg`:**
  - Xe cùng chiều phía trước (s01f14, #1): `yaw_deg = 269.5°` (gần 270°). 
  - Xe ngược chiều (s03f18, #7): `yaw_deg = 91.2°` (gần 90°).

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m (m) | Số điểm (`points_in`) |
|---|---|---|
| `s01f14, #1, Car` | 8.5 m | 1450 |
| `s01f14, #2, Car` | 16.2 m | 520 |
| `s03f18, #3, Car` | 26.4 m | 185 |
| `s04f12, #8, Car` | 38.0 m | 58 |

- **Quy luật mật độ:** Khi khoảng cách tăng gấp ~2 lần (từ 8.5 m lên 16.2 m, rồi 38 m), số điểm giảm nhanh còn khoảng 1/3 đến 1/4 lần; xu hướng này khớp với đường cong trung vị trên slide bài giảng (1968 điểm ở 0–10 m, 718 ở 10–20 m, 214 ở 20–30 m, 72 ở 30–40 m).
- **Tự kiểm (`sync`):**
  - Hai cuboid đã sửa sau lần `sync` đầu: (1) `s02f04 #4` (sửa nhầm class từ `Car` sang kích thước xe lớn `Bus`/`Truck` đúng thực tế); (2) `s03f18 #4` (sửa nhầm class từ `Car` sang `Truck`).
  - Các cảnh báo giữ nguyên (11/74): các hộp `Car` rộng hơn ngưỡng vài cm (`2.30–2.59 m`) hoặc `Bus` (`3.23 m`) do bao gồm gương/sai số nhỏ quanh cụm điểm; 3 hộp báo chìm nhẹ (`0.31–0.55 m`) và 1 `Pedestrian` có điểm sát mép do mặt đường hơi dốc hoặc có điểm nhiễu/vật lân cận nên giữ nguyên để tránh cắt mất điểm của vật.
- **Đổi kiểm:** Làm cá nhân tại nhà nên tự đối chiếu chéo trực tiếp các con số giữa ảnh `work/xem/` và file `submission/D13-2A202603058-bangA.csv`.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
- **(a) Ý nghĩa từ phía model học:**
  1. Nhãn 3D phải đo bằng mét chứ không phải pixel vì model nhận thức 3D (autonomous driving) cần biết chính xác vị trí, kích thước thực và khoảng cách trong không gian vật lý để dự đoán quỹ đạo và tránh va chạm — điều mà tọa độ pixel 2D không có chiều sâu.
  2. Vật thưa điểm cần quy tắc riêng vì nếu gán nhãn phỏng đoán ở vùng quá ít điểm sẽ tạo ra nhãn sai lệch vị trí, kích thước và hướng (label noise), khiến model học sai đặc trưng hình học của đối tượng.
- **(b) Cách dùng AI:**
  - Công cụ: Antigravity (Gemini)
  - Câu hỏi chính: Hỏi hướng dẫn chạy Docker CVAT bản ít RAM, cài môi trường `.venv`, xử lý lỗi lag/timeout của Docker, giải thích quy tắc trong guideline và nén ảnh dưới 15 MB.
  - Cách dùng kết quả: Tự mở CVAT kiểm tra point cloud/ảnh camera, tự vẽ cuboid, tự đọc số liệu từ Bảng A/phiếu tự kiểm và tự điền vào các phần quan sát thực tế của báo cáo.
- **(c) Điều còn chưa chắc:** Một số xe ở khoảng xa (30–50 m) mật độ điểm thưa nên chưa chắc chắn tuyệt đối về chiều dài và cao độ đáy; hai frame `s01f14` (5 cuboid) và `s02f04` (4 cuboid) có số lượng hộp ít hơn mức khuyến nghị 8 và 5.
