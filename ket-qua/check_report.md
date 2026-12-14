# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | [chờ P1] | [chờ P1] | [chờ P1] | [chờ P1] | cam03 f8–19 (`1.10 deg`), chờ P1 xác nhận CVAT |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | cam05 f0–9 (`moving-static 9.7 px`); tại f3 xe đỗ med 1,7 px vs xe chạy 15,5 px (track 10 ~92 px) → đồng bộ (`SNS`/`PRC`) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 5 f0–19 (`l=9.50 m`), LiDAR ~4,8 m, hộp thừa đầu và đuôi (`LBL`) |
| size_drift | sequence_01 | 1 | [chờ P1] | [chờ P1] | [chờ P1] | [chờ P1] | track 3 f10–19 (`+25%`), chờ P1 xác nhận CVAT |
| yaw_flip *(trong `size_drift`)* | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | track 2 f6–9 (nhảy 180°, đến f10 lật lại; `LBL`) |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | track 4 & 6 f11–12 (`84 m/s`), tại f12 hoán đổi ID `4↔6` (`LBL`) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 90 f4–11 (`< 10 pts`, f9 có 0 điểm LiDAR), box ma (`LBL`/`MDL`) |

**Sequence sạch (`sequence_02`, 0 cờ) và đánh giá ngưỡng:**
- `sequence_02` không phát sinh cờ nào ở bộ ngưỡng đã chốt trong `ket-qua/thresholds.yaml`. Độ lệch hình chiếu trung vị trên cả 3 camera chỉ `1,6–2,1 px` (xe đỗ) và `2,3–3,1 px` (xe chạy), chênh lệch lớn nhất `1,5 px` (`cam03`, dưới xa ngưỡng `moving_px = 6.0` và `calib_deg = 0.5° ≈ 9 px`).
- P2 đã xác nhận bằng 3 lượt mở ảnh tại `frame 10` (`cam01`, `cam03`, `cam05`): hình chiếu khớp thân xe cả xe đỗ lẫn xe chạy → bộ ngưỡng **không bị quá lỏng** và cũng **không báo cờ giả** trên sequence sạch (không cần chỉnh lại ngưỡng). Ghi chú: trong 3D có hiện tượng chồng hộp nhẹ giữa `track 7` và `track 9` (tương tự `track 8` và `10` ở `seq04` do dữ liệu mô phỏng, 6 luật không bắt).

**Phân biệt đồng bộ và calibration:**
- **Lỗi đồng bộ (`sequence_03`, `cam05`, frame 0–9):** trên `cam05` toàn đoạn f0–9 có chênh `moving - static = 9,7 px`; riêng tại **frame 3**, xe đỗ (`track 1, 3, 4, 5, 6`) lệch trung vị **`1,7 px`** (`0,4–3,3 px`, khớp ảnh), còn xe chạy (`track 7, 8, 9, 10`) lệch trung vị **`15,5 px`** (`8,4–92,3 px`, riêng `track 10` lệch `92,3 px` kéo lên khỏi thân xe theo hướng chạy) → xe đỗ khớp, chỉ xe chạy lệch theo vận tốc ⇒ **đồng bộ thời gian (`SNS`/`PRC`)**.
- **Lỗi calibration (`sequence_01`, `cam03`, frame 8–19):** trên `cam03` từ frame 8–19, cả xe đỗ (trung vị **`18,8 px`**, `17,0–19,5 px`) và xe chạy (trung vị **`20,4 px`**, `18,3–22,2 px`) đều lệch cùng một bậc thang `~1,10°` (> `0,5°`) không phụ thuộc vận tốc ⇒ **calibration (`SNS`)** *(chờ P1 xác nhận ảnh CVAT f7–8 để chốt)*.

*(Nhóm thực hiện nhánh A — không áp dụng dòng recall nhánh C.)*
