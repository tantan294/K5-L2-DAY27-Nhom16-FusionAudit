# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | cam03 f8–19 (`1.10 deg`): P1 đối chứng f7 (~1,2 px) vs f11 (~20,6 px, lệch ngược hướng); toàn đoạn f8–19 xe đỗ 18,8 px & xe chạy 20,4 px (`SNS`) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | cam05 f0–9 (`moving-static 9.7 px`): P3 xem f3 cam05, xe đỗ med 1,7 px vs xe chạy 15,5 px (track 10 ~92 px) (`SNS`/`PRC`) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 5 f0–19 (`l=9.50 m`): P4 xem f5 cam01, LiDAR ~4,8 m, hộp thừa đầu và đuôi (`LBL`) |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | track 3 f10–19 (`+25%`): P1 xem f12 cam01, hộp dài hơn xe và đám điểm LiDAR (`5,44 m` vs `4,35 m`, `LBL`) |
| yaw_flip *(trong `size_drift`)* | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | track 2 f6–9 (nhảy 180°): P3 xem f7 cam01, lật 180° từ f6 đến f9, f10 lật lại (`LBL`) |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | track 4 & 6 f11–12 (`84 m/s`): P3 xem f11–12 cam01, tại f12 hoán đổi ID `4↔6` (`LBL`) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 90 f4–11 (`< 10 pts`): P4 xem f9 cam01, 0 điểm LiDAR trong box, xác nhận box ma (`LBL`/`MDL`) |
| **Tổng dev (trước `lock-d27`)** | **seq01–04** | **8** | **8** | **8** | **0** | **8/8** | Dùng **13/30** lượt mở ảnh (`seq01`: 3, `seq02`: 3, `seq03`: 4, `seq04`: 3) |
| calib_step *(hold-out)* | sequence_05 | 1 | 1 | 1 | 0 | 1/1 | cam01 f12–19 (`0.75 deg`): P5 xem f11 (khớp, ~2,3 px) và f13 (xe đỗ 13,4 px & xe chạy 12,4 px, lệch cùng hướng/cùng cỡ; `SNS`) |
| implied_speed *(hold-out)* | sequence_05 | 2 | 2 | 2 | 0 | 2/2 | track 3 (`95 m/s`) & track 8 (`91 m/s`) f14–15: P5 xem f14–15 cam01, tại f15 hoán đổi ID `3↔8` (`LBL`) |
| **Tổng toàn bộ** | **seq01–05** | **11** | **11** | **11** | **0** | **11/11** | Dùng **18/30** lượt mở ảnh (`seq01`: 3, `seq02`: 3, `seq03`: 4, `seq04`: 3, `seq05`: 5; dư 12 lượt) |

**Sequence sạch (`sequence_02`, 0 cờ) và đánh giá ngưỡng:**
- `sequence_02` không có cờ nào ở bộ ngưỡng đã chốt (`ket-qua/thresholds.yaml`): trên `track_health_02.csv`, `size_cv` và `max_yaw_jump_deg` đều bằng `0`, tốc độ tối đa `13,06 m/s`, độ lệch hình chiếu trung vị `1,4–4,6 px` (theo camera: xe đỗ `1,6–2,1 px`, xe chạy `2,3–3,1 px`, chênh lệch lớn nhất `1,5 px` trên `cam03`, dưới xa `moving_px = 6.0` và `calib_deg = 0.5° ≈ 9 px`). **Giữ nguyên ngưỡng** (không cần nới hay siết thêm); tuy nhiên **không có cờ không có nghĩa là chắc chắn không có lỗi**.
- P2 đã xác nhận bằng 3 lượt mở ảnh tại `frame 10` (`cam01`, `cam03`, `cam05`): xe đỗ cùng `T9`, `T10` khớp hộp trên cả 3 camera → bộ ngưỡng không báo cờ giả và xác nhận sạch về calibration/đồng bộ. Ghi chú minh chứng cho nhận định trên: `T7` bị `T9` che trên ảnh; hộp 7 và 9 chồng `~1,3 m` trong 3D, điểm LiDAR trải ra ngoài hộp `0,46–0,48 m` ở chỗ chồng (6 luật hiện tại không bắt).

**Phân biệt đồng bộ và calibration:**
- **Calibration (`sequence_01`, `cam03`, frame 8–19):** trước mốc nhảy (`f7`, xe đỗ `track 4`) chỉ lệch rất nhẹ (`~1,2 px`); từ `f8–19`, **cả xe đỗ** (trung vị **`18,8 px`**, `17,0–19,5 px`; riêng `track 4` ở `f11` lệch `20,6 px`) **và xe chạy** (trung vị **`20,4 px`**, `18,3–22,2 px`) đều lệch cùng một bậc thang `~1,10°` (> `0,5°`) không phụ thuộc vận tốc ⇒ **calibration (`SNS`)**.
- **Calibration (`sequence_05`, `cam01`, frame 12–19, hold-out):** trước mốc nhảy (`f0–11`), xe đỗ trung vị `2,3 px` và xe chạy `2,1 px` (khớp ảnh ở `f11`); từ `f12–19`, **xe đỗ lệch trung vị `13,4 px` và xe chạy lệch trung vị `12,4 px`** (`~0,75° > 0,5°`, lệch cùng hướng và cùng cỡ trên ảnh `f13` giữa xe đỗ `track 4` và xe chạy `track 9`, trong khi `cam03`/`cam05` vẫn `~2 px`) ⇒ không phụ thuộc vận tốc ⇒ **calibration (`SNS`)**, không phải đồng bộ.
- **Đồng bộ thời gian (`sequence_03`, `cam05`, frame 0–9):** toàn đoạn f0–9 có chênh `moving - static = 9,7 px`; tại **frame 3**, xe đỗ (`track 1, 3, 4, 5, 6`) lệch trung vị **`1,7 px`** (`0,4–3,3 px`, khớp ảnh), trong khi xe chạy (`track 7, 8, 9, 10`) lệch trung vị **`15,5 px`** (`8,4–92,3 px`, riêng `track 10` lệch `92,3 px` kéo lệch theo hướng chạy) ⇒ xe đỗ khớp, chỉ xe chạy lệch theo vận tốc ⇒ **đồng bộ thời gian (`SNS`/`PRC`)**.

*(Nhóm thực hiện nhánh A — không áp dụng dòng recall nhánh C.)*
