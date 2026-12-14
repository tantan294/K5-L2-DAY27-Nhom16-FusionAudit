# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 04 | Track 5, frame 0–19 | Rework (`LBL`) | Box dài 9,50 m, ngoài khoảng 3,0–6,0 m; điểm LiDAR ở frame 5 chỉ trải khoảng 4,8 m; xem trên CVAT thấy hộp thừa cả đầu và đuôi xe | Sửa chiều dài box theo điểm LiDAR ở cả 20 frame; chạy lại không còn cờ `size_plausible` |
| 04 | Track 90, frame 4–11 | Rework (`LBL` hoặc `MDL`) | Dưới 10 điểm LiDAR trong box suốt 8 frame, frame 9 có 0 điểm; xem trên CVAT xác nhận box ma từ frame 4 | Xóa box ở frame 4–11; chạy lại không còn cờ `no_support` |
| 04 | Track 8, từ frame 8 (chồng với track 10) | Hold | Hai nguồn trái nhau: xem trên CVAT không thấy xe của track 8 trên ảnh camera từ frame 8, nhưng trong box vẫn có 534–728 điểm LiDAR ở frame 8–19. Tâm hai box cách 0,06 m ở frame 8 | Xem frame 14 cam01: nếu xe trong ảnh khớp box track 8 (mép dưới khoảng 937 px) thì track 10 bị che, Release track 8; nếu chỉ khớp box track 10 (mép dưới khoảng 835 px) thì ảnh thiếu xe track 8, báo coach kiểm ảnh và LiDAR gốc |
| 04 | cam01, cam03, cam05 (calibration và đồng bộ) | Hold | Trung vị xe đỗ / xe chạy: cam01 2,6 / 2,1 px; cam03 1,8 / 2,9 px; cam05 3,1 / 2,3 px. Ngưỡng 0,5° ≈ 8,7 px; không có cờ `calib_step` hay `moving_only` | Xem ít nhất một ảnh mỗi camera. Nếu xe đỗ và xe chạy đều khớp: Release calibration và đồng bộ của camera đó |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
