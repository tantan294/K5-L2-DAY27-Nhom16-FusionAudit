# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 04 | Track 5, frame 0–19 | Rework (`LBL`) | Box dài 9,50 m, ngoài khoảng 3,0–6,0 m; điểm LiDAR ở frame 5 chỉ trải khoảng 4,8 m; xem trên CVAT thấy hộp thừa cả đầu và đuôi xe | Sửa chiều dài box theo điểm LiDAR ở cả 20 frame; chạy lại không còn cờ `size_plausible` |
| 04 | Track 90, frame 4–11 | Rework (`LBL` hoặc `MDL`) | Dưới 10 điểm LiDAR trong box suốt 8 frame, frame 9 có 0 điểm; xem trên CVAT xác nhận box ma từ frame 4 | Xóa box ở frame 4–11; chạy lại không còn cờ `no_support` |
| 04 | Track 8 và 10, frame 0–19 | Release (kèm ghi chú) | Hai box chồng nhau, tâm cách 0,06 m ở frame 8, nhưng mỗi box có detection 2D riêng trên cam01 ở frame 0, 4, 8, 12; ở frame 0 LiDAR trải 6,1 m, dài hơn một xe (4,3 m) và khớp với hai box | Không sửa nhãn. Báo coach: hai xe đi xuyên qua nhau, có thể do dữ liệu mô phỏng |
| 04 | cam01, cam03, cam05 (calibration và đồng bộ) | Hold | Trung vị xe đỗ / xe chạy: cam01 2,6 / 2,1 px; cam03 1,8 / 2,9 px; cam05 3,1 / 2,3 px. Ngưỡng 0,5° ≈ 8,7 px; không có cờ `calib_step` hay `moving_only` | Xem ít nhất một ảnh mỗi camera. Nếu xe đỗ và xe chạy đều khớp: Release calibration và đồng bộ của camera đó |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
