# Báo cáo cá nhân — Nguyễn Khải Hưng · 2A202603316

## 1. Thông tin thành viên

- Họ tên: Nguyễn Khải Hưng
- MSSV: 2A202603316
- Email: hung1512004kh@gmail.com
- Bí danh & vai trò trong nhóm: P2, người chạy lệnh. Giữ máy CVAT seq02.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: tôi chạy bảng sức khỏe track cho seq01–04 và gửi cho P1. Thấy rõ nhất là tốc độ: xe đỗ không quá 0,75 m/s, xe chạy từ 6,77 m/s trở lên, nên ngưỡng `moving_speed_ms: 1.0` tách được hai nhóm.
- Một cờ đã xem trên CVAT: seq02 không có cờ nào, nên tôi mở frame 10 trên cả 3 camera để kiểm. Xe đỗ và xe chạy (track 9, 10) đều khớp hộp, nên seq02 không lỗi calib hay đồng bộ. Track 7 không thấy trên ảnh vì bị track 9 che. Tôi thấy hộp 7 và 9 bị trùng nhau; kiểm lại thì hai hộp chồng lên nhau trong 3D, 6 luật không bắt được lỗi này.
- Một lần đổi ý khi thấy số liệu mới: lúc đầu tôi tưởng chỉ track 7 và 9 đang chạy. Xem bảng tốc độ mới biết track 8 và 10 cũng chạy, chỉ là chạy ngược chiều.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so xe đỗ với xe chạy. Cả hai cùng lệch là calibration (seq01 cam03). Chỉ xe chạy lệch là đồng bộ (seq03 cam05).

## 3. Bằng chứng

- `ket-qua/track_health_01..04.csv`, `ket-qua/flags_01..04.csv`, cột `checked`/`correct` của 8 cờ, và 3 lượt seq02 frame 10 trong `audit_log.csv`.
- Dùng AI (Claude) để chạy lệnh, tính số liệu và soạn nháp báo cáo. Tôi kiểm lại bằng cách đối chiếu với `track_health_02.csv` và tự xem seq02 frame 10 trên CVAT.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian. Xe đỗ đứng yên nên lệch thời gian không ảnh hưởng, còn xe chạy đã đi thêm một đoạn nên hộp bị trượt. Mã `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để seq05 là bài kiểm tra thật. Nếu xem kết quả seq05 rồi mới chỉnh ngưỡng thì kết quả đẹp nhưng không chứng minh được ngưỡng dùng được trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có thể do nhầm ID giữa hai xe (ID swap), hoặc do hộp bị đặt sai chỗ ở một frame. Mở ảnh frame ngay sau chỗ nhảy: nếu hộp nằm trên một xe khác thì là ID swap, nếu hộp nằm chỗ không có xe thì là đặt sai hộp.
