# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 01 | cam03, từ frame 8 | Hold | Frame 0–7: xe đỗ 1,4 px, xe chạy 2,9 px. Frame 8–19: xe đỗ 18,7 px, xe chạy 20,5 px (1,10° > 0,5°). Nhật ký calibration cũng đổi góc 0,9° đúng ở frame 8 | Xem 1 ảnh cam03 trước frame 8 và 1 ảnh từ frame 8. Nếu xe đỗ và xe chạy cùng lệch: Rework cam03 từ frame 8, mã `SNS`, calibration lại |
| 01 | Track 3, frame 10–19 | Hold | Box dài 4,35 m nhảy lên 5,44 m (tăng 25%) ở frame 10, trong khi LiDAR vẫn trải 4,35 m ở frame 12, 18, 19 | Xem 1 ảnh từ frame 10. Nếu hộp dài hơn xe: Rework track 3 frame 10–19, mã `LBL`, trả chiều dài về 4,35 m |
| 01 | cam01, cam05 (calibration và đồng bộ) | Hold | Trung vị xe đỗ / xe chạy: cam01 2,4 / 2,0 px; cam05 2,4 / 2,2 px; không có cờ | Xem ít nhất một ảnh mỗi camera. Nếu khớp: Release |
| 02 | cam01, cam03, cam05 (cả sequence) | Hold | 0 cờ từ 6 luật. Trung vị xe đỗ / xe chạy: cam01 1,7 / 2,3 px; cam03 1,6 / 3,1 px; cam05 2,1 / 2,5 px | Xem ít nhất một ảnh mỗi camera. Nếu khớp: Release cả sequence |
| 03 | cam05, cả sequence (cờ ở frame 0–9) | Rework (`SNS`) | Frame 0–9: xe đỗ 1,9 px, xe chạy 12,5 px. Frame 10–19: xe đỗ 2,1 px, xe chạy 5,0 px. Cùng xe chạy đó trên cam01 và cam03 chỉ lệch khoảng 2 px | Đồng bộ lại thời gian cam05, đo lại chênh xe chạy và xe đỗ không quá 6 px ở mọi frame |
| 03 | Track 2, frame 6–9 | Rework (`LBL`) | Yaw nhảy 180° ở frame 6 rồi quay lại ở frame 10, xe đang đỗ (0,5 m/s) | Trả yaw về −180° ở frame 6–9; chạy lại không còn cờ `yaw_flip` |
| 03 | Track 4 và 6, từ frame 12 | Rework (`LBL`) | Hai track đổi chỗ cho nhau giữa frame 11 và 12 (x = 23,0 m và 31,5 m), tốc độ suy ra 84 m/s; chiều dài box 4,42 m và 4,48 m cũng đổi theo | Đổi lại ID hai track từ frame 12; chạy lại không còn cờ `implied_speed` |
| 03 | cam01, cam03 (calibration và đồng bộ) | Hold | Trung vị xe đỗ / xe chạy: cam01 2,2 / 1,7 px; cam03 2,1 / 2,2 px; không có cờ | Xem ít nhất một ảnh mỗi camera. Nếu khớp: Release |
| 04 | Track 5, frame 0–19 | Rework (`LBL`) | Box dài 9,50 m, ngoài khoảng 3,0–6,0 m; điểm LiDAR ở frame 5 chỉ trải khoảng 4,8 m; xem trên CVAT thấy hộp thừa cả đầu và đuôi xe | Sửa chiều dài box theo điểm LiDAR ở cả 20 frame; chạy lại không còn cờ `size_plausible` |
| 04 | Track 90, frame 4–11 | Rework (`LBL` hoặc `MDL`) | Dưới 10 điểm LiDAR trong box suốt 8 frame, frame 9 có 0 điểm; xem trên CVAT xác nhận box ma từ frame 4 | Xóa box ở frame 4–11; chạy lại không còn cờ `no_support` |
| 04 | Track 8, từ frame 8 (chồng với track 10) | Hold | Hai nguồn trái nhau: xem trên CVAT không thấy xe của track 8 trên ảnh camera từ frame 8, nhưng trong box vẫn có 534–728 điểm LiDAR ở frame 8–19. Tâm hai box cách 0,06 m ở frame 8 | Xem frame 14 cam01: nếu xe trong ảnh khớp box track 8 (mép dưới khoảng 937 px) thì track 10 bị che, Release track 8; nếu chỉ khớp box track 10 (mép dưới khoảng 835 px) thì ảnh thiếu xe track 8, báo coach kiểm ảnh và LiDAR gốc |
| 04 | cam01, cam03, cam05 (calibration và đồng bộ) | Hold | Trung vị xe đỗ / xe chạy: cam01 2,6 / 2,1 px; cam03 1,8 / 2,9 px; cam05 3,1 / 2,3 px. Ngưỡng 0,5° ≈ 8,7 px; không có cờ `calib_step` hay `moving_only` | Xem ít nhất một ảnh mỗi camera. Nếu xe đỗ và xe chạy đều khớp: Release calibration và đồng bộ của camera đó |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
