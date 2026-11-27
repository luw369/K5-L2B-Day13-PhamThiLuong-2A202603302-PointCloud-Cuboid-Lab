# Báo cáo Day 13 — Phạm Thị Lương, 2A202603302

## 1. Kết quả thực hiện

- **Thông tin thực hiện:** MSSV `2A202603302`, task `D13-2A202603302`. Tổng cộng 10 frame: `s01f06`, `s01f57`, `s02f11`, `s02f26`, `s03f07`, `s03f48`, `s04f25`, `s04f53`, `s05f07`, `s05f40`.
- **Môi trường làm việc:** Windows, trình duyệt web trên máy cá nhân, CVAT (tài khoản `luong`, server v2.82.1, SDK v2.83.0).
- **Kết quả gán nhãn:** Hoàn thành 70 cuboid. Số lượng cuboid giữa các frame khác nhau, chẳng hạn `s01f06`, `s03f07` có 9 cuboid; `s05f40` có 5 cuboid do số vật thể nhìn thấy rõ ít hơn. Sau khi kiểm tra và chỉnh sửa các hộp trùng hoặc lệch, `selfcheck` báo 0/70 cuboid có cảnh báo.
- **Tự đánh giá:** Tôi làm tương đối tốt ở phần căn hướng (`yaw_deg`) và nhận diện class khi cụm điểm đủ rõ. Khó khăn chủ yếu là các vật ở xa, vật bị che khuất một phần và việc căn chiều cao, vị trí đáy khi point cloud thưa.

### Các thao tác đã thực hiện trên CVAT

- **Thay đổi góc nhìn:** Sử dụng chuột và phím điều khiển để xoay, di chuyển khung nhìn 3D và quan sát point cloud từ nhiều hướng, bao gồm cả góc nhìn từ trên xuống.
- **Tạo và chỉnh cuboid:** Tạo hình đơn lẻ (`Shape`), chọn object để điều chỉnh vị trí, kích thước và hướng. Kiểm tra lại qua các góc nhìn Top, Side, Front.
- **Kiểm tra hướng và ảnh camera:** Bật `Cuboid orientation` để kiểm tra hướng mũi tên, đồng thời chạy `python scripts/lab.py preview` để đối chiếu cuboid trên 7 ảnh camera.

## 2. Đọc frame (Bước 2)

### 2.1. Hai frame quan sát kỹ

Tôi chọn hai frame `s01f06` và `s01f57` để quan sát kỹ hướng xe, mặt đường, khoảng cách của các vật thể và những vùng khó nhận diện.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f06` | Phía trước xe thu dữ liệu hướng về phía `-y`; `+x` chỉ sang trái, `+y` chỉ về phía sau | Tương đối phẳng, mặt đường thấp hơn LiDAR khoảng `1,7 m` (`z_bottom` quanh `-1,7 m` đến `-1,9 m`) | ~`42,71 m` (`s01f06 #9 Car`) | `Car`, `Bus` | Có xe phía sau (`+y` dương, khoảng `17,8 m`–`42,7 m`) và xe ở hai bên/chéo (`x` dương/âm) | Cụm điểm thưa hoặc bị che khuất ở tầm xa và sát biên khuất tầm nhìn |
| `s01f57` | Phía trước xe thu dữ liệu hướng về phía `-y`; `+x` chỉ sang trái, `+y` chỉ về phía sau | Tương đối phẳng, mặt đường thấp hơn LiDAR khoảng `1,7 m` (`z_bottom` quanh `-1,7 m` đến `-1,8 m`) | ~`21,28 m` (`s01f57 #8 Car`) | `Car` | Có xe phía sau (`+y` dương, khoảng `7,0 m`) và các xe phía trước/lân cận (`-y`, `x` quanh `0 m`–`5,9 m`) | Các cụm điểm xa hơn hoặc bị khuất sau xe phía trước nên không đủ rõ để vẽ |

### 2.2. Thông tin quan sát được từ camera

1. Phân biệt loại phương tiện (ví dụ xe con, xe buýt) và nhận biết hình dáng bên ngoài khi số điểm LiDAR ít.
2. Xác định đầu xe và đuôi xe để căn hướng mũi tên cuboid cho đúng chiều.
3. Quan sát mức độ che khuất thực tế của vật thể qua hình ảnh để cân nhắc bật `occluded`.

### 2.3. Thông tin quan sát được từ LiDAR

1. Xác định khoảng cách của vật thể trong không gian 3D (`dist_m` và bán kính `r` từ cảm biến LiDAR).
2. Xác định kích thước hình học theo mét (`length`, `width`, `height`) và cao độ đáy hộp so với mặt đường (`z`, `z_bottom`).
3. Quan sát hình dạng và phân bố các điểm phản xạ theo ba chiều không gian, kể cả những vùng camera thiếu ánh sáng nếu LiDAR vẫn thu được điểm.

### 2.4. Tám frame quan sát nhanh

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều đáng chú ý |
|---|---|---|
| `s02f11` | Phía trước hướng về phía `-y` | Có xe cỡ lớn (`Bus`) ở khoảng cách xa (~`53,65 m`) và xe ở nhiều làn/hướng khác nhau |
| `s02f26` | Phía trước hướng về phía `-y` | Xe phân bố từ gần (`4,80 m`) đến khoảng `34,51 m`, ở cả phía trước và phía sau |
| `s03f07` | Phía trước hướng về phía `-y` | Có `Truck` ở khoảng cách ~`19,43 m` cùng nhiều `Car` gần xe thu dữ liệu |
| `s03f48` | Phía trước hướng về phía `-y` | Khi thao tác từng xuất hiện các hộp chồng và hộp có kích thước mặc định `1,00 m`; sau khi kiểm tra đã dọn các hộp không phù hợp |
| `s04f25` | Phía trước hướng về phía `-y` | Có cả `Car` và `Cyclist` trong cùng frame, khoảng cách từ ~`10,69 m` đến `26,19 m` |
| `s04f53` | Phía trước hướng về phía `-y` | Có xe nằm ngang/chếch bên trái ở khoảng cách gần (`6,17 m`, `az_deg` `-78,0°`) |
| `s05f07` | Phía trước hướng về phía `-y` | Có `Truck` (`length` `6,984 m`) ở phía sau (`y = 16,063 m`) và `Cyclist` bên trái (`x = -10,858 m`) |
| `s05f40` | Phía trước hướng về phía `-y` | Có 5 cuboid, trong đó có `Bus` (`length` `12,439 m`) ở khoảng cách `10,30 m` |

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ảnh tham chiếu: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) Xe con gần | `s01f06`, `6` | `Car` | Có (`yaw_deg` `267,7°`, cùng chiều/hướng phù hợp) | Có (`z_bottom` `-1,745 m`, sát mặt đường chuẩn ~`-1,7 m`) | Có | Có (`5,292 m` × `1,852 m` × `1,464 m`, gần nhóm SUV/xe con) |
| (b) Xe buýt hoặc xe tải | `s05f40`, `1` | `Bus` | Có (`yaw_deg` `270,8°`, đúng hướng) | Có (`z_bottom` `-1,768 m`, khớp mặt đường) | Có | Có (`12,439 m` × `2,722 m` × `3,415 m`, nằm trong dải xe buýt thường `10,0–12,5 m`) |
| (c) Người đi bộ hoặc xe hai bánh | `s05f07`, `6` | `Cyclist` | Có (`yaw_deg` `278,1°`, phù hợp hướng di chuyển) | Có (`z_bottom` `-1,656 m`, sát mặt đường) | Có | Có (`2,159 m` × `0,621 m` × `1,458 m`, khớp xe hai bánh có người) |

### Kinh nghiệm trong quá trình hiệu chuẩn và xử lý vật bỏ qua

Trong quá trình làm quen với việc vẽ cuboid, tôi gặp một số lỗi như đặt nhầm hoặc chồng hộp, để kích thước mặc định `1,00 m` hoặc căn đáy hộp chưa đúng với mặt đường.

Sau khi kiểm tra và trao đổi trong nhóm, tôi chú ý hơn đến các quy tắc sau:

- Mỗi vật thể chỉ tạo một cuboid (`Shape`).
- Căn mũi tên `+X` theo đầu xe hoặc hướng di chuyển.
- Kiểm tra và điều chỉnh đáy cuboid để sát mặt đường trên các góc nhìn 3D.
- Đối chiếu ảnh camera để xác định class và hướng của vật thể.
- Không tự suy đoán khi point cloud không đủ căn cứ.

Các cụm điểm quá thưa, không đạt mức nhận diện/thể tích tối thiểu hoặc không đủ căn cứ phân loại như `UNCERTAIN_CLASS`, `UNCERTAIN_SCOPE`, `LOW_VISIBILITY` được bỏ qua thay vì cố gắng vẽ cuboid.

## 4. Bốn hiện tượng chất lượng (Bước 4)

Các nguyên nhân dưới đây là **giả thuyết** dựa trên quan sát point cloud và ảnh camera trong quá trình thực hiện.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Biểu hiện trên point cloud | Cách xử lý khi gán nhãn |
|---|---|---|---|---|
| 1. Bóng che | `s01f06` / `t4-4-bong-che` / task cá nhân `2A202603302` | Vật thể phía trước hoặc xe lớn chắn tia laser LiDAR tới vật phía sau | Mặt phía đối diện hoặc phía sau của vật bị khuyết điểm, chỉ còn một mảng điểm mỏng hoặc rỗng một phần | Bật `occluded` nếu bị che một phần; vẫn bao trọn phần có đủ căn cứ xác định, không vẽ nếu quá ít thông tin |
| 2. Thưa ở xa | `s02f11` (cuboid xa ~`53,65 m`) / `t4-1-thua-o-xa` / task cá nhân `2A202603302` | Khoảng cách giữa các tia quét tăng theo khoảng cách nên mật độ điểm trên mỗi mét vuông giảm | Cụm điểm rời rạc, ít điểm hơn rõ rệt so với vật ở khoảng `0–20 m`, khó xác định ranh giới | Chỉ vẽ khi hình dạng còn đủ rõ; nếu quá thưa hoặc khó nhận diện thì bỏ qua và ghi nhận |
| 3. Phản xạ thấp / ít điểm bất thường | `s01f57` / `t4-2-phan-xa-thap` / task cá nhân `2A202603302` | Bề mặt vật liệu có thể hấp thụ hoặc làm tia hồng ngoại phản xạ theo hướng khác với cảm biến | Ít điểm phản xạ hơn dự kiến dù vật không ở quá xa, mép vật thể không rõ | Đối chiếu thêm ảnh camera để xác nhận loại vật và hình dáng; không tự đoán kích thước khi thiếu điểm |
| 4. Điểm lạ | `s03f48` / `t4-3-diem-la` / task cá nhân `2A202603302` | Có thể do nhiễu phản xạ đa đường, vật thể nhỏ, bụi, cạnh vật khác hoặc thao tác tạo hộp nhầm | Xuất hiện điểm hoặc hộp tách rời, lệch vị trí hoặc có kích thước bất thường so với mặt đường và vật lân cận | Kiểm tra kỹ trước khi gán; xóa hộp tạo nhầm hoặc lệch và không đưa điểm nhiễu vào cuboid |

## 5. Số đo từ các cuboid của tôi (Bước 5)

Số liệu lấy từ hai file `submission/D13-2A202603302-bangA.csv` và `submission/D13-2A202603302-tukiem.csv` (bản kết quả gồm 70 cuboid, 0 cảnh báo).

### 5.1. Kiểm tra vị trí và hướng cuboid

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| `s01f57`, `2`, `Car` | `-0,954 m` | `1,534 m` | `-1,721 m` | `3,80 m` | `3,80 m` | `269,0°` | Chạm đường (lệch so với `-1,7 m` chỉ `0,021 m`) |
| `s01f06`, `6`, `Car` | `-1,013 m` | `1,464 m` | `-1,745 m` | `4,54 m` | `4,54 m` | `267,7°` | Chạm đường (lệch so với `-1,7 m` chỉ `0,045 m`) |
| `s02f11`, `7`, `Bus` | `-0,698 m` | `3,282 m` | `-2,339 m` | `53,65 m` | `53,65 m` | `87,4°` | Đáy thấp hơn `-1,7 m`, có thể do độ dốc hoặc mặt đường ở xa và chiều cao hộp lớn |

### 5.2. Vật gần nhất và xa nhất

- **Gần nhất:** `s01f57`, idx `2` (`Car`):
  - `dist_m = 3,80 m`.
  - `r = √(2,979² + 2,355² + (-0,954)²) ≈ 3,80 m`.

- **Xa nhất:** `s02f11`, idx `7` (`Bus`):
  - `dist_m = 53,65 m`.
  - `r = √(13,680² + 51,879² + (-0,698)²) ≈ 53,65 m`.

### 5.3. So sánh kích thước l, w, h với bảng 4.3

- **Xe hai bánh có người (`s05f07`, idx `6`, `Cyclist`):**
  - `length = 2,159 m`.
  - `width = 0,621 m`.
  - `height = 1,458 m`.
  - Kích thước nằm trong dải tham chiếu của xe máy/hai bánh có người: chiều dài `1,8–2,3 m`, chiều rộng `0,70–0,95 m` đối với xe máy hoặc `0,50–0,70 m` đối với xe đạp, chiều cao `1,40–1,80 m`.

- **Xe con (`s01f06`, idx `6`, `Car`):**
  - `length = 5,292 m`.
  - `width = 1,852 m`.
  - `height = 1,464 m`.
  - Chiều rộng và chiều cao nằm trong khoảng xe con/SUV. Chiều dài nhỉnh hơn một chút so với `5,0 m`, có thể do cuboid bao trọn phần thân và cản trước, sau của xe.

### 5.4. Kiểm tra hướng `yaw_deg`

- **Xe hướng về phía trước (`-y`, cùng chiều tiến của xe):**
  - Ví dụ `s01f57`, idx `4` (`Car`, `y = -15,937 m`) có `yaw_deg = 271,6°`, khá sát `270°`.

- **Xe ngược chiều hoặc hướng về phía sau (`+y`):**
  - Ví dụ `s01f06`, idx `3` (`Car`, `y = 17,816 m`) có `yaw_deg = 270,1°`.
  - Một số xe khác có `yaw_deg` quanh `87°–94°`, chẳng hạn `s01f06`, idx `2` có `yaw_deg = 88,0°`.

Qua các trường hợp này, tôi nhận thấy cần kiểm tra hướng mũi tên cuboid trên point cloud và đối chiếu đầu xe trên ảnh camera, không nên chỉ dựa vào giá trị góc `yaw_deg`.

### 5.5. Mật độ điểm theo khoảng cách

Dữ liệu lấy từ cột `points_in` trong file `tukiem.csv`, chọn 4 cuboid ở các khoảng cách khác nhau.

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| `s01f57`, `2`, `Car` | `3,80 m` | Chưa điền |
| `s01f06`, `1`, `Car` | `17,53 m` | Chưa điền |
| `s04f25`, `8`, `Car` | `26,19 m` | Chưa điền |
| `s01f06`, `9`, `Car` | `42,71 m` | Chưa điền |

- **Nhận xét về mật độ điểm:** Khi khoảng cách đến LiDAR tăng, số điểm nằm trong cuboid có xu hướng giảm. Điều này thể hiện rõ hơn ở các vật thể xa, khi cụm điểm thưa và ranh giới vật thể khó xác định hơn. Xu hướng này tương ứng với đường cong tham chiếu trên slide, từ khoảng `0–10 m` đến `30–50+ m`.

### 5.6. Kết quả tự kiểm tra và chỉnh sửa

- Đã kiểm tra và dọn các hộp bị chồng hoặc có kích thước mặc định `1,00 m` ở frame `s03f48`, từ 10 cuboid ban đầu còn 5 cuboid sau khi dọn.
- Chỉnh lại các hộp bị lơ lửng hoặc chìm do vị trí đáy `z_bottom` chưa phù hợp.
- Kiểm tra và điều chỉnh kích thước, class ở các frame `s02f11`, `s01f06`, `s01f57`, `s03f07`.
- Đối chiếu lại với ảnh camera và point cloud, giữ những cuboid có vị trí, kích thước và hướng phù hợp với vật thể thực tế.
- Sau khi hoàn thành các bước kiểm tra, file `tukiem.csv` ghi nhận tổng cộng **70 cuboid, 0 cảnh báo**.

### 5.7. Đối chiếu kết quả

Đã trao đổi và đối chiếu chéo số lượng cuboid cùng các thông số trong bảng A với bạn cùng nhóm. Kết quả tổng số cuboid và các thông số được xác nhận khớp với bảng A hiện tại.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

### 6.1. Ý nghĩa của nhãn đối với mô hình

Nhãn 3D được đo bằng mét giúp mô hình học được kích thước thực tế và vị trí của vật thể trong không gian 3D, không phụ thuộc trực tiếp vào độ phân giải ảnh hay góc nhìn camera.

Thông tin này có thể được sử dụng trong các bài toán nhận diện khoảng cách, xác định vị trí và lập kế hoạch chuyển động.

Đối với những vật thể có point cloud thưa, cần có quy tắc gán nhãn phù hợp. Nếu cố gắng vẽ các hộp không đủ căn cứ, mô hình có thể học từ những dữ liệu sai về kích thước và vị trí, dẫn đến nhận diện nhầm hoặc xác định vị trí không chính xác.

### 6.2. Cách sử dụng AI

- **Công cụ sử dụng:** Trợ lý AI để hỗ trợ giải thích output từ `sync` và `tukiem`, hướng dẫn các thao tác kiểm tra trên CVAT và hỗ trợ sắp xếp nội dung báo cáo.
- **Nội dung trao đổi chính:** Cách nhận biết nguyên nhân cảnh báo như hộp bị chồng, đáy `z_bottom` bị lệch, kích thước cuboid chưa phù hợp và cách xử lý theo guideline Day 13.
- **Cách sử dụng kết quả:** Các câu trả lời của AI được dùng để tham khảo. Tôi tự kiểm tra lại trên CVAT, `preview`, `bangA.csv` và `tukiem.csv` trước khi chỉnh sửa và chốt kết quả.

### 6.3. Những điểm còn chưa chắc

Trong quá trình thực hiện, tôi vẫn còn gặp khó khăn ở một số trường hợp:

- Các vật thể ở xa có cụm điểm thưa, ranh giới không rõ nên khó xác định chính xác kích thước cuboid.
- Vật thể bị che khuất một phần khiến việc xác định đầy đủ hình dạng và class khó hơn.
- Chưa hoàn toàn chắc chắn về cao độ mặt đường ở một số đoạn có độ dốc hoặc gồ ghề nhẹ, đặc biệt khi kiểm tra các vật thể ở xa.

Đây là những phần tôi cần tiếp tục quan sát và luyện tập thêm trong các buổi thực hành tiếp theo.