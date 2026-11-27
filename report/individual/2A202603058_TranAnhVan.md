# Báo cáo Day 13 — Trần Anh Văn, 2A202603058

## 1. Kết luận trước
- **MSSV:** `2A202603058` · **Task:** `D13-2A202603058`
- **10 frame:** `s01f14`, `s01f40`, `s02f04`, `s02f39`, `s03f18`, `s03f43`, `s04f12`, `s04f53`, `s05f05`, `s05f27`
- **Môi trường:** macOS · Chrome · CVAT `2.82.1` · **MSSV bạn ngồi cạnh:** `2A202603129`
- **Tổng kết:** Tổng cộng đã vẽ **74 cuboid** trên 10 frame. Frame có ít cuboid nhất là `s02f04` (**4 cuboid**); nhận xét che khuất ở mục 2 là quan sát đã ghi khi làm bài, không suy ra từ số hộp. `selfcheck` gắn cờ **11/74 cuboid** (7 cờ chiều rộng, 3 cờ đáy thấp và 1 cờ điểm sát mép). Phần tự tin nhất là: phân biệt class và hướng yaw khi đối chiếu camera; phần còn yếu nhất là: căn độ cao đáy chạm đường và ước lượng vật ở xa.
- **Phân bố nhãn:** 68 `Car`, 2 `Bus`, 3 `Truck`, 1 `Pedestrian`. Có 71 cuboid trong 50 m và 3 cuboid ngoài 50 m; các hộp ngoài phạm vi vẫn có trong bảng A nhưng không được chấm.
- **Cách dùng CVAT:**
  1. Đổi góc nhìn: kéo chuột trái để xoay khung 3D (nhìn từ trên xuống hoặc nhìn ngang mặt đất), kéo chuột phải để dời khung nhìn, cuộn con lăn chuột để phóng to/thu nhỏ, nháy đúp vào khoảng trống để về góc nhìn mặc định.
  2. Vẽ và chỉnh cuboid: chọn công cụ vẽ cuboid ở thanh trái → chọn label → bấm **Shape** (không dùng Track) → nháy đúp tại cụm điểm để đặt hộp; chỉnh tâm, dài/rộng và xoay yaw ở **Top**, chỉnh cao độ/chiều cao ở **Side** và **Front**.
  3. Bật mũi tên hướng & xem preview: bật **Appearance → Cuboid orientation** để căn vạch đỏ `+X` về đầu xe, bấm Save (`Cmd+S`) rồi chạy `python scripts/lab.py preview` để xem cuboid chiếu lên 7 ảnh camera.

## 2. Đọc frame (Bước 2)
Các mô tả hình ảnh ở mục 2–4 và thông tin đổi kiểm được giữ từ bản báo cáo đã ghi khi làm bài; lần rà soát này chỉ đối chiếu hai CSV và guideline, không kiểm lại nội dung ảnh.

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
| (a) xe con gần | s01f14, #1 | Car | Có | Có | Có | Có (4.416 m × 1.764 m × 1.480 m) |
| (b) xe buýt hoặc xe tải | s01f14, #5|  Bus | Có (theo quan sát đã ghi) | Ước lượng: đáy cao hơn đường quanh hộp 0.22 m | Có (theo ghi chép ban đầu) | 12.964 m × 3.234 m × 3.099 m: dài và rộng vượt khoảng xe buýt thường; cao trong khoảng. Bao gương/mép chỉ là giả thuyết, chưa đủ để kết luận hộp đúng |
| (c) người đi bộ hoặc xe hai bánh | s04f53, #9 | Pedestrian | Có | Có | Có | Có (0.445 m × 0.621 m × 1.680 m)|

- **Vòng hiệu chuẩn:** Làm cá nhân ngoài giờ nên không tham gia vòng hiệu chuẩn chung trên lớp.
- **Các vật bỏ qua vì không đủ cơ sở:** Các cụm điểm quá thưa ở xa hoặc bị che khuất mạnh (không đủ 15–20% thể tích để suy luận) đều bỏ qua theo guideline (`LOW_VISIBILITY`), không đoán.

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s03f18` / `t4-1-bong-che.jpg` / bài cá nhân | Giả thuyết: tia LiDAR bị vật kích thước lớn (xe buýt/xe tải/tường) ở gần chắn ngang nên không chiếu tới vùng phía sau. | Phía sau xe buýt/xe tải lớn có một vùng nón trống hoàn toàn không có điểm LiDAR dù mặt đường xung quanh dày điểm. | Bật `occluded`, cuboid vẫn bao trọn phần bị che suy luận được. |
| 2. Thưa ở xa | `s04f12` / `t4-2-thua-o-xa.jpg` / bài cá nhân | Giả thuyết: các tia LiDAR tỏa ra theo góc nên mật độ điểm trên một đơn vị diện tích giảm nhanh khi khoảng cách tăng. | Theo quan sát đã ghi, các xe xa có cụm điểm thưa. Số đo đối chiếu: `s04f12 #9` ở 41.16 m có 49 điểm trong hộp; không dùng ước lượng bằng mắt thay số `points_in`. | Vẽ nếu thấy khoảng 15–20% thể tích hoặc đủ cơ sở suy luận; không đủ cơ sở thì bỏ qua và ghi `LOW_VISIBILITY`. |
| 3. Phản xạ thấp / ít điểm bất thường | `s02f39` / `t4-3-phan-xa-thap.jpg` / bài cá nhân | Giả thuyết: bề mặt vật tối màu, kính hoặc góc chiếu xiên hấp thụ/phản xạ tia LiDAR yếu hơn bình thường. | Theo quan sát đã ghi, một xe màu tối ở tầm trung có ít điểm hơn xe sáng màu bên cạnh. Hai CSV không có intensity nên chưa xác nhận được mức phản xạ hay nguyên nhân chỉ từ bảng số. | Chỉ ghi giả thuyết, đối chiếu thêm ảnh camera để xác nhận vật thể. |
| 4. Điểm lạ | `s05f05` / `t4-4-diem-la.jpg` / bài cá nhân | Giả thuyết: nhiễu đa phản xạ (multipath), bụi hoặc lỗi phản xạ tia LiDAR. | Có một cụm điểm nhỏ lơ lửng trên cao / nằm dưới mặt đường không gắn với vật thể nào trên ảnh camera. | Không gán thành vật. |

## 5. Số từ cuboid của tôi (Bước 5)
Nguồn: `submission/D13-2A202603058-bangA.csv` và `submission/D13-2A202603058-tukiem.csv`, ghép theo `(frame, idx)`. Cả hai có 74 dòng, khớp khóa và class; mã SHA-256 trong phiếu tự kiểm khớp bảng A hiện tại.

`dist_m = √(x² + y²)` là khoảng cách ngang; `r = √(x² + y² + z²)` là khoảng cách 3D. Dùng `dist_m` hai chữ số thập phân từ bảng A; phiếu tự kiểm làm tròn cột này còn một chữ số. `r` được tính từ tọa độ đã xuất và làm tròn đến 0.001 m.

**Ba phép tính đáy:** `z_đáy = z − h/2`. Mặt đường khoảng −1.7 m chỉ là mốc tham khảo; nhận xét dùng `ground_gap_m` so với mặt đường ước lượng quanh từng hộp.

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw_deg (°) | ground_gap_m (m) | Nhận xét |
|---|---|---|---|---|---|---|---|---|
| `s01f14, #1, Car` | -0.984 | 1.480 | -1.724 | 3.38 | 3.520 | 270.6 | +0.04 | Sát mặt đường ước lượng, không có cờ đáy |
| `s03f18, #7, Car` | -1.907 | 2.170 | -2.992 | 40.47 | 40.518 | 268.5 | -0.39 | Bị cờ đáy thấp hơn mặt đường 0.39 m; cần xem lại Side/Front |
| `s04f53, #9, Pedestrian` | -0.834 | 1.680 | -1.674 | 12.03 | 12.056 | 0.0 | +0.02 | Sát mặt đường ước lượng; vẫn có cờ điểm sát mép |

Cụ thể: `−0.984 − 1.480/2 = −1.724 m`; `−1.907 − 2.170/2 = −2.992 m`; `−0.834 − 1.680/2 = −1.674 m`. Các giá trị khớp `z_bottom` trong bảng A.

- **(a) Cuboid gần nhất và xa nhất trên toàn bộ bảng A:**
  - Gần nhất: `s02f04 #1, Car`, tâm `(2.943; 0.709; −1.019) m`, `dist_m = 3.03 m`, `r = 3.194 m`.
  - Xa nhất: `s03f43 #5, Car`, tâm `(−0.431; 62.227; −0.907) m`, `dist_m = 62.23 m`, `r = 62.235 m`. Hộp này ngoài phạm vi chấm 50 m.
  - Nếu chỉ xét trong 50 m: xa nhất là `s04f12 #10, Car`, tâm `(2.892; −47.448; −0.880) m`, `dist_m = 47.54 m`, `r = 47.544 m`. Hai hộp ngoài phạm vi còn lại là `s04f12 #11` (57.09 m) và `s04f53 #5` (54.99 m).
- **(b) So kích thước `l, w, h` với bảng 4.3:**
  - Người đi bộ `s04f53 #9`: `l = 0.445 m`, `w = 0.621 m`, `h = 1.680 m`; cả ba nằm trong khoảng người lớn (dài 0.4–0.9 m, rộng 0.5–0.9 m, cao 1.50–1.95 m). Kích thước hợp lý chưa loại trừ khả năng hộp quá chật theo cờ sát mép.
  - Xe con `s01f40 #6`: `l = 5.419 m`, `w = 2.303 m`, `h = 1.685 m`. So với SUV/minivan (dài 4.4–5.3 m, rộng 1.80–2.10 m, cao 1.65–2.10 m), dài vượt 0.119 m, rộng vượt 0.203 m, cao nằm trong khoảng. Nếu so với sedan/hatchback thì cả ba đều vượt khoảng tham chiếu. Giả thuyết hộp bao gương hoặc dư mép cần đối chiếu lại trên CVAT; không thể khẳng định nguyên nhân từ CSV. Công cụ gắn cờ vì rộng 2.303 m vượt ngưỡng rộng hơn của selfcheck là 2.3 m, dù thông báo làm tròn thành 2.30 m.
- **(c) Góc `yaw_deg`:**
  - `s01f14 #1, Car`: `270.6°`, gần hướng `−y` (270°), phù hợp hướng cùng chiều xe thu dữ liệu; tâm có `y = −1.359 m`, nằm phía trước.
  - `s04f12 #6, Car`: `88.9°`, gần hướng `+y` (90°), thể hiện hướng ngược chiều theo nhãn hiện tại; tâm có `y = −8.609 m`, nằm phía trước. Đây là cách đọc hướng đã gán trong bảng A; xác nhận đầu/đuôi vật thực cần ảnh camera.
  - `s03f18 #7` có yaw `268.5°`, không phải `91.2°`; không dùng hộp này làm ví dụ ngược chiều.

**Số điểm theo khoảng cách** (bốn `Car`; `dist_m` lấy bảng A, `points_in` lấy phiếu tự kiểm):

| Cuboid (frame, idx, class) | dist_m (m) | Số điểm (`points_in`) |
|---|---|---|
| `s01f14, #1, Car` | 3.38 | 3035 |
| `s01f14, #2, Car` | 14.76 | 736 |
| `s01f14, #4, Car` | 26.12 | 212 |
| `s04f12, #8, Car` | 36.85 | 117 |

Trong bốn ví dụ này, khoảng cách tăng thì số điểm trong hộp giảm. Từ 14.76 m lên 26.12 m (khoảng 1.77 lần), số điểm giảm từ 736 còn 212 (khoảng 29%). Đây là xu hướng trên các hộp được chọn, không phải quy luật tuyệt đối: kích thước, mặt nhìn thấy và che khuất cũng ảnh hưởng số điểm; `points_in` là số điểm trong hộp, không phải mật độ trên một đơn vị diện tích.

**Tự kiểm và các cảnh báo còn giữ trong bản xuất hiện tại:**

Theo ghi chép ban đầu, hai cuboid đã sửa sau lần `sync` đầu là `s02f04 #4` (Car → Bus) và `s03f18 #4` (Car → Truck). Class hiện tại trong bảng A lần lượt là `Bus` và `Truck`; hai CSV hiện tại không lưu lịch sử trước khi sửa.

| Cuboid | Cảnh báo / số đo hiện tại | Nhận xét về việc còn giữ cờ |
|---|---|---|
| `s01f14 #5, Bus` | Rộng 3.234 m, vượt ngưỡng selfcheck 3.2 m | Bao gương/mép là giả thuyết đã ghi. So bảng 4.3, cả dài 12.964 m và rộng đều vượt khoảng xe buýt thường; chưa đủ căn cứ xác nhận đúng kích thước. |
| `s01f40 #6, Car` | Rộng 2.303 m, vượt ngưỡng 2.3 m | Vượt rất ít ngưỡng công cụ, nhưng vượt rõ khoảng tham chiếu SUV; cần kiểm mép hộp như phần (b). |
| `s02f39 #6, Car` | Rộng 2.594 m | Chênh 0.294 m so với ngưỡng 2.3 m; không thể coi chỉ lệch vài cm. Chưa xác nhận bao dư hay kích thước thực. |
| `s03f18 #6, Car` | Rộng 2.385 m | Có thể bao gương hoặc dư mép; cần đối chiếu điểm ở hai cạnh, không kết luận từ cờ. |
| `s03f43 #5, Car` | Rộng 2.335 m; `ground_gap_m` trống | Ngoài 50 m; không đủ số đo mặt đường để kết luận đáy chạm đường. |
| `s04f53 #5, Car` | Rộng 2.393 m; `ground_gap_m` trống | Ngoài 50 m; độ rộng và đáy còn chưa chắc. |
| `s05f27 #5, Car` | Rộng 2.343 m | Giả thuyết bao gương/mép chưa được xác nhận; cần kiểm riêng hai cạnh. |
| `s03f18 #7, Car` | `ground_gap_m = −0.39 m` | Có dấu hiệu chìm; mặt đường dốc hoặc ước lượng nền sai chỉ là giả thuyết, chưa đủ lý do khẳng định hộp đúng. |
| `s05f05 #10, Car` | `ground_gap_m = −0.31 m` | Cần kiểm lại đáy ở Side/Front với nền quanh vật. |
| `s05f27 #9, Truck` | `ground_gap_m = −0.55 m` | Lệch đáng kể, không gọi là chìm nhẹ; cần xem lại đáy và mặt đường địa phương. |
| `s04f53 #9, Pedestrian` | 169 điểm trong hộp; 83 điểm sát ngoài mép | Theo ghi chép ban đầu, giữ để tránh kéo sang vật lân cận; chưa xác nhận được 83 điểm thuộc người hay vật khác chỉ bằng CSV. |

Tổng cộng **11/74 cuboid có cờ**: 7 cờ chiều rộng, 3 cờ đáy thấp, 1 cờ sát mép. Cờ được giữ trong bản xuất vì chưa có căn cứ hình ảnh mới để sửa; đây là các điểm còn chưa chắc, không phải xác nhận cuboid đúng. Cờ không tính điểm và không nên chỉnh hộp chỉ để tắt cờ.

**Thuộc tính che khuất:** Cả 74 dòng hiện có `occluded = 0`. Mô tả bóng che ở mục 4 không tự chứng minh một cuboid cụ thể bị che; nếu vật được gán nhãn thực sự bị vật khác che một phần thì cần bật `occluded` trên CVAT, Save rồi chạy lại `sync`.

**Đổi kiểm chéo với `2A202603129`:** Theo biên bản đổi kiểm được cung cấp, kết quả hai chiều như sau:

| Người kiểm | Bài được kiểm | Cuboid | Số đo đối chiếu | Kết quả ghi nhận |
|---|---|---|---|---|
| Tôi (`2A202603058`) | `2A202603129` | `s01f17 #6` | Dài 4.400 m; cao 1.560 m | Cả hai khớp bảng A theo biên bản đổi kiểm |
| `2A202603129` | Tôi (`2A202603058`) | `s01f14 #1` | Dài 4.416 m; rộng 1.764 m; cao 1.480 m | Cả ba khớp bảng A; đã đối chiếu lại với CSV của tôi |

**Rà soát bổ sung bằng Codex:** Đã đọc dòng `s01f14 #1` trong bảng A của tôi và xác nhận `length = 4.416 m`, `width = 1.764 m`, `height = 1.480 m`. Chuẩn hóa lỗi ghi chiều cao “1480 m” trong nội dung gửi thành “1.480 m” theo CSV. Kết quả `s01f17 #6` của bạn được ghi theo biên bản cung cấp, không được Codex xác minh độc lập. Phần rà soát bằng công cụ bổ sung cho biên bản, không thay thế việc hai người đổi kiểm trên màn hình.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
- **(a) Ý nghĩa từ phía model học:**
  1. Nhãn 3D phải đo bằng mét chứ không phải pixel vì model nhận thức 3D (autonomous driving) cần biết chính xác vị trí, kích thước thực và khoảng cách trong không gian vật lý để dự đoán quỹ đạo và tránh va chạm — điều mà tọa độ pixel 2D không có chiều sâu.
  2. Vật thưa điểm cần quy tắc riêng vì nếu gán nhãn phỏng đoán ở vùng quá ít điểm sẽ tạo ra nhãn sai lệch vị trí, kích thước và hướng (label noise), khiến model học sai đặc trưng hình học của đối tượng.
- **(b) Cách dùng AI:**
  - Công cụ: Antigravity (Gemini)
  - Câu hỏi chính: Hỏi hướng dẫn chạy Docker CVAT bản ít RAM, cài môi trường `.venv`, xử lý lỗi lag/timeout của Docker, giải thích quy tắc trong guideline và nén ảnh dưới 15 MB;
  - Cách dùng kết quả: Tự mở CVAT kiểm tra point cloud/ảnh camera và vẽ cuboid;
- **(c) Điều còn chưa chắc:** Một số xe xa (30–50 m) có ít điểm nên chiều dài, đầu/đuôi và đáy còn chưa chắc. Ba cờ đáy thấp, bảy cờ chiều rộng, cờ sát mép người đi bộ và thuộc tính `occluded` được nêu cụ thể ở mục 5. Hai frame `s01f14` (5 cuboid) và `s02f04` (4 cuboid) ít hơn mức khuyến nghị 8 và 5. Những câu mô tả hình ảnh ở mục 2–4 chưa được xác minh lại trong lần đối chiếu CSV này; số liệu khớp nhau không chứng minh nhãn đúng với vật thực.
