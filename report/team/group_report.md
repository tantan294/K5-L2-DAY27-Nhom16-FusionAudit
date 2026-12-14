# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Nhom16 (L2), repo `K5-L2-DAY27-Nhom16-FusionAudit`
- Nhánh thực hiện: A (chỉ chỉnh ngưỡng, dùng 6 luật có sẵn)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md) — P1 Dương Trí Dũng (guideline, seq01), P2 Nguyễn Khải Hưng (chạy lệnh, seq02), P3 Trịnh Đức Hưng (nhật ký, seq03), P4 Bùi Sỹ Tùng (QC, seq04), P5 Bùi Thanh Tân (trưởng nhóm / điều phối, seq05)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27` (commit `fc823f1`): xem `ket-qua/thresholds.yaml`. `calib_deg` giữ 0,5. Các ngưỡng đặt ở đuôi phân bố của 41 track seq01–04: `size_cv: 0.05` (38/41 track bằng 0, đuôi 0,021 và 0,111), `yaw_jump_deg: 120` (40/41 track 0°, một track 180°), `moving_speed_ms: 1.0` (xe đỗ ≤ 0,75 m/s, xe chạy ≥ 6,77 m/s), `moving_px: 6.0` (độ lệch thường 1,4–6,6 px).
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`.
  - seq01–04: 8 cờ, đã xem 8, đúng 8 → **8/8**. seq02 không có cờ; đã xem 3 ảnh frame 10 để xác nhận ngưỡng không quá lỏng.
  - seq05 (hold-out): 3 cờ, đã xem 3, đúng 3 → **3/3**.
  - Calibration: seq01 cam03 từ frame 8, xe đỗ 18,8 px và xe chạy 20,4 px (1,10°), cả hai cùng lệch.
  - Đồng bộ: seq03 cam05 frame 0–9, xe đỗ 1,7 px và xe chạy 15,5 px (frame 3), chỉ xe chạy lệch.
- Quỹ lượt mở ảnh đã dùng: `18 / 30` lượt (seq01: 3, seq02: 3, seq03: 4, seq04: 3, seq05: 5; không track nào quá 3 lượt; chi tiết trong `ket-qua/audit_log.csv`).

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27` (chạy đúng một lần, ngưỡng không đổi):

| Luật | Đơn vị | Frame | Giá trị | Xác nhận trên CVAT | Kết luận |
| --- | --- | --- | --- | --- | --- |
| `calib_step` | cam01 | 12–19 | 0,75° | cam01 f11 khớp; f13 xe đỗ (track 4) và xe chạy (track 9) lệch cùng hướng, cùng cỡ. Frame 0–11: xe đỗ 2,3 / xe chạy 2,1 px; frame 12–19: 13,4 / 12,4 px; cam03, cam05 vẫn ~2 px | Đúng · calibration (`SNS`) |
| `implied_speed` | track 3 | 14–15 | 95 m/s | f14: track 3 trên xe đỗ (x ≈ 18,9 m), track 8 trên xe chạy; f15 hai ID đổi chỗ | Đúng · ID swap (`LBL`) |
| `implied_speed` | track 8 | 14–15 | 91 m/s | Cùng cặp với track 3 | Đúng · ID swap (`LBL`) |

Precision hold-out: **3/3**, 0 cờ sai. Dùng 5/10 lượt cho seq05.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

| Seq | Đơn vị | Quyết định | Mã | Điều kiện mở lại |
| --- | --- | --- | --- | --- |
| 01 | cam03, từ frame 8 | Rework | `SNS` | Calibration lại cam03, đo lại ≤ 0,5° ở mọi frame |
| 01 | Track 3, frame 10–19 | Rework | `LBL` | Trả chiều dài box về 4,35 m, chạy lại không còn `size_drift` |
| 02 | cam01, cam03, cam05 | Release | — | 0 cờ; 3 ảnh frame 10 khớp. Ghi chú: hộp track 7 và 9 chồng ~1,3 m trong 3D, 6 luật không bắt, đã báo coach |
| 03 | cam05, frame 0–9 | Rework | `SNS` | Đồng bộ lại thời gian cam05, đo lại chênh xe chạy − xe đỗ ≤ 6 px |
| 03 | Track 2, frame 6–9 | Rework | `LBL` | Sửa yaw lật 180°, chạy lại không còn `yaw_flip` |
| 03 | Track 4 và 6, từ frame 12 | Rework | `LBL` | Đổi lại ID, chạy lại không còn `implied_speed` |
| 04 | Track 5, frame 0–19 | Rework | `LBL` | Sửa chiều dài 9,50 m theo LiDAR (~4,8 m) |
| 04 | Track 90, frame 4–11 | Rework | `LBL`/`MDL` | Xóa box ma (< 10 điểm LiDAR, frame 9 có 0 điểm) |
| 04 | Track 8 (chồng track 10), từ frame 8 | Hold | — | Ảnh và LiDAR trái nhau; xem frame 14 cam01 để chốt |
| 05 | cam01, từ frame 12 | Rework | `SNS` | Calibration lại cam01, đo lại ≤ 0,5° |
| 05 | Track 3 và 8, từ frame 15 | Rework | `LBL` | Đổi lại ID, chạy lại không còn `implied_speed` |
| 01, 03, 04, 05 | Các camera còn lại (calib/đồng bộ) | Hold | — | Số đo khớp (~2–3 px) nhưng chưa mở ảnh; xem ≥ 1 ảnh mỗi camera, nếu xe đỗ và xe chạy đều khớp thì Release |

Còn 12 lượt mở ảnh chưa dùng; nếu được dùng tiếp, ưu tiên các camera đang Hold để chuyển sang Release.

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nhóm không làm phần cộng điểm Xưởng tính năng CVAT.
- Giới hạn tự nêu: nhánh A chỉ dùng 6 luật có sẵn, nên các trường hợp hộp chồng nhau (seq02 track 7/9, seq04 track 8/10) chỉ được ghi nhận bằng mắt, chưa có luật đo; recall chưa ước lượng vì không có nhãn chuẩn.
