# Báo cáo cá nhân — Trịnh Đức Hưng (2A202603177)

## 1. Thông tin thành viên

- Họ tên: Trịnh Đức Hưng
- MSSV: 2A202603177
- Email: hungductrinh2004@gmail.com
- Bí danh & vai trò trong nhóm: `P3` — Trưởng nhật ký (ghi và quản lý `ket-qua/audit_log.csv`, giữ quỹ 30 lượt mở ảnh toàn nhóm; viết bảng precision dạng `đúng/đã xem` trong `ket-qua/check_report.md`; giữ máy CVAT `sequence_03`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: đọc phân bố 41 track từ `ket-qua/track_health_01..04.csv` để đối chiếu và chốt bộ ngưỡng cùng P1:
  - `size_cv: 0.05` (38/41 track bằng `0`, 2 track `seq03` `track 4, 6` là `0,021`, riêng `seq01 track 3` vọt lên `0,111`);
  - `yaw_jump_deg: 120` (40/41 track bằng `0°`, riêng `seq03 track 2` nhảy `180°`);
  - `moving_speed_ms: 1.0` (xe đỗ tối đa `0,75 m/s`, xe chạy tối thiểu `6,77 m/s`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):
  - `sequence_03`, `frame 3`, `track 10`, `cam05` (cờ `moving_only` f0–9, `moving-static = 9,7 px`): **cờ ĐÚNG (`SNS`/`PRC`)**. Trên ảnh `cam05` tại frame 3, các xe đỗ (`track 1, 3, 4, 5, 6`) khớp hoặc lệch rất ít (`0,4–3,3 px`, trung vị `1,7 px`), trong khi các xe chạy (`track 7, 8, 9, 10`) lệch rõ theo hướng di chuyển (trung vị `15,5 px`, riêng `track 10` khung chiếu kéo lệch hẳn lên khỏi thân xe/mặt đường `~92,3 px`).
  - Ngoài ra đã xem và xác nhận đúng 3 cờ còn lại của `sequence_03`: `yaw_flip` (`f7 cam01 track 2`: lật `180°` từ frame 6 đến hết frame 9, đến frame 10 lật lại bình thường, `LBL`) và cặp `implied_speed` (`f11–12 cam01 track 4 & 6`: tại frame 12 hai track hoán đổi ID `4↔6`, `LBL`).
- Một lần đổi ý khi thấy số liệu mới: ban đầu định mở `cam05` để kiểm chung các cờ của `seq03` và dự kiến ghi `track_id=7` cho 2 lượt `seq02` của P2. Sau khi đối chiếu tầm nhìn camera và số liệu từng frame, tôi điều chỉnh: (1) không mở `cam05` cho `track 2` vì `track 2` không xuất hiện trong `cam05`, đổi sang `cam01 f7`; (2) chọn `cam05 f3` (chênh `13,8 px`, `track 10` lệch `92,3 px`) thay vì `f5` để xác nhận lệch đồng bộ rõ nhất chỉ trong 1 lượt; (3) sửa `track_id` của `seq02 f10` (`cam01`, `cam03`) từ `7` sang `10` sau khi P2 phản hồi `T7` bị `T9` che trên ảnh.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so sánh độ lệch trung vị giữa **xe đỗ** và **xe chạy** trên cùng một camera và cùng đoạn frame. Khi **cả xe đỗ và xe chạy cùng lệch bậc thang** tương đương nhau, không phụ thuộc vận tốc → **calibration (`SNS`)** (như `seq01 cam03 f8–19`: xe đỗ `18,8 px` vs xe chạy `20,4 px`; `seq05 cam01 f12–19`: xe đỗ `13,4 px` vs xe chạy `12,4 px`). Khi **xe đỗ khớp còn chỉ xe chạy lệch** theo hướng chạy và tăng theo vận tốc → **đồng bộ thời gian (`SNS`/`PRC`)** (như `seq03 cam05 f3`: xe đỗ `1,7 px` vs xe chạy `15,5 px`).

## 3. Bằng chứng

- `ket-qua/audit_log.csv`: khởi tạo, ghi nhận và đối soát ngân sách mở ảnh toàn nhóm — chốt **18/30 lượt** (`seq01`: 3, `seq02`: 3, `seq03`: 4, `seq04`: 3, `seq05`: 5; mọi track ≤ 2/3, mọi sequence ≤ 5/10), trong đó trực tiếp xem trên CVAT local `v2.85.0` và ghi 4 lượt của `sequence_03` (dòng 5–8).
- `ket-qua/check_report.md`: lập và cập nhật bảng precision dạng `đúng/đã xem` cho toàn bộ **8/8 cờ** trước tag `lock-d27` (`seq01–04`) và bổ sung **3/3 cờ** hold-out `seq05` (tổng **11/11 cờ đúng**), kèm mục đánh giá `seq02` sạch và đối chiếu calibration vs đồng bộ cho `seq01`, `seq03`, `seq05`.
- Sử dụng công cụ AI và kiểm chứng: có dùng AI trên số liệu CSV/JSON và mã nguồn script để đối chiếu phân bố `track_health`, kiểm tra tầm nhìn camera, soát định dạng CSV và tổng hợp báo cáo; không đưa ảnh dữ liệu vào AI, tự kiểm chứng lại bằng cách mở trực tiếp `sequence_03` trên CVAT local và chạy `python -m labkit --checkpoint flags` / `holdout`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng do lệch đồng bộ thời gian (Δt) giữa camera và LiDAR, mã nguyên nhân gốc là SNS (Sensor). Calibration hỏng thì xe đỗ cũng lệch, vì phép chiếu hình học không phụ thuộc vận tốc của vật. Ở đây vật đứng yên sạch, chỉ vật đang chạy bị lệch. Đó đúng là chữ ký của Δt: độ lệch bằng v × Δt, ví dụ xe 10 m/s với Δt = 0,2 s lệch 2 m. Lỗi thường rõ nhất ở camera nhìn ngang. Để có bằng chứng bằng số, hồi quy residual theo tốc độ track (residual = a × tốc độ + b). Hệ số a lớn và b nhỏ thì xác nhận lệch đồng bộ, và a chính là Δt ngầm định. Hành động: Hold đoạn đó và báo đội hiệu chuẩn.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 là chuỗi hold-out, chỉ được dùng một lần sau khi luật đã chốt, để có số đo trung thực về luật trên dữ liệu chưa thấy. Nếu chỉnh ngưỡng theo kết quả trên 05, dù chỉ chỉnh nhẹ, thì 05 sẽ thành chuỗi dev. Khi đó con số đo được chỉ là con số đã khớp sẵn, không còn cho biết luật hoạt động thế nào ngoài thực tế. Trong ví dụ của bài, ngưỡng τ = 3,75 cho recall 11/12 = 92% trên dev (01, 04) nhưng chỉ 11/32 = 34% trên 05. Khoảng cách này cho thấy luật chưa phủ họ lỗi lệch đồng bộ, vốn không có trong dev. Đây là thông tin cần ghi lại cùng cả hai số đếm, không phải thứ để chỉnh cho đẹp.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: 80 m/s (khoảng 288 km/h) là không khả thi với xe con, nên tâm cuboid đã nhảy bất thường giữa hai frame. Hai nguyên nhân có thể:
      1. ID switch: ID này bị gán sang một xe khác ở frame nhảy, nên tâm "dịch" sang vị trí của xe kia. Thường kèm theo l, w, h nhảy tại cùng frame, và có một track khác cũng nhảy theo chiều ngược lại (trong bài, hai ID đổi chỗ cho vận tốc suy ra 42,2 và 15,2 m/s).
      2. Lỗi vị trí nhãn ở một frame (LBL): Vẫn đúng xe đó nhưng người gán đặt cuboid lệch khỏi vật ở frame này, có thể kèm số điểm LiDAR trong box tụt xuống. Cũng có thể là ghép nhầm hai track qua một khoảng trống, vì quãng đường cần đi vượt khả năng của lớp.
   - Một lượt mở ảnh để phân biệt: Mở ảnh camera ở frame trước và frame có bước nhảy, có chiếu cuboid của ID đó lên ảnh, rồi xem box nằm trên chiếc xe nào:
      - Nếu box chuyển sang một xe khác (khác màu, khác dáng, xe cũ vẫn ở chỗ cũ và đang mang ID khác) thì đó là ID switch.
      - Nếu box vẫn ở cùng chiếc xe nhưng lệch khỏi thân xe, còn xe thật không di chuyển xa như vậy, thì đó là lỗi đặt vị trí nhãn.
