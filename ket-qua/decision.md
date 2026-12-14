# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 04 | Track 5, frame 0–19 | Hold | Box dài 9,50 m, ngoài khoảng 3,0–6,0 m; điểm LiDAR ở frame 5 chỉ trải khoảng 4,8 m | Xem frame 5 cam01. Nếu hộp dài hơn xe thật: Rework track 5, mã `LBL` |
| 04 | Track 90, frame 4–11 | Hold | Dưới 10 điểm LiDAR trong box suốt 8 frame; frame 9 có 0 điểm | Xem frame 9 cam01. Nếu không có xe trong hộp: Rework (xóa box), mã `LBL` hoặc `MDL` |
| 04 | Track 8 và 10, frame 0–19 | Hold | Tâm hai box cách nhau 0,06 m theo phương dọc ở frame 8, tối đa 2,4 m trong 20 frame, trong khi mỗi xe dài khoảng 4,3 m | Xem frame 8 cam01. Nếu chỉ có một xe: Rework track sai, mã `LBL` |
| 04 | cam01, cam03, cam05 (calibration và đồng bộ) | Hold | Trung vị xe đỗ / xe chạy: cam01 2,6 / 2,1 px; cam03 1,8 / 2,9 px; cam05 3,1 / 2,3 px. Ngưỡng 0,5° ≈ 8,7 px; không có cờ `calib_step` hay `moving_only` | Xem ít nhất một ảnh mỗi camera. Nếu xe đỗ và xe chạy đều khớp: Release calibration và đồng bộ của camera đó |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
