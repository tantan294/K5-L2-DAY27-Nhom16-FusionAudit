# Báo cáo cá nhân — Dương Trí Dũng · 2A202603341

## 1. Thông tin thành viên

- Họ tên: Dương Trí Dũng
- MSSV: 2A202603341
- Email: duongdung04bg@gmail.com
- Bí danh & vai trò trong nhóm: P1, Trưởng guideline. Giữ máy CVAT seq01.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: chốt `ket-qua/thresholds.yaml`. Ví dụ `size_cv: 0.05` vì 38/41 track bằng 0, hai track 0,021 và một track 0,111 (seq01 track 3); ngưỡng này tách đúng phần đuôi. `moving_speed_ms: 1.0` vì xe đỗ tối đa 0,75 m/s, xe chạy tối thiểu 6,77 m/s.
- Một cờ đã xem trên CVAT: seq01, frame 12, track 3, cam01, cờ `size_drift` đúng. Hộp dài hơn xe và đám điểm LiDAR; chiều dài trong nhãn nhảy từ 4,35 m lên 5,44 m ở frame 10 (mã `LBL`).
- Một lần đổi ý khi thấy số liệu mới: nhìn `track_health_01.csv`, xe đỗ track 4 lệch trung vị chỉ 2,4 px nên tưởng là khớp. Khi tách theo camera và frame thì trên cam03 nó lệch khoảng 20,6 px ở frame 11. Số trung vị gộp cả camera và frame đã che mất lỗi.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so xe đỗ với xe chạy trên cùng camera. Ở seq01 cam03 frame 8–19, xe đỗ lệch trung vị 18,8 px và xe chạy 20,4 px, lệch như nhau nên là calibration (`SNS`).

## 3. Bằng chứng

- `ket-qua/thresholds.yaml`, mục T1 trong `TEAM.md`, và 3 lượt seq01 của P1 trong `ket-qua/audit_log.csv` (frame 7 và 11 cam03 track 4, frame 12 cam01 track 3).
- Chạy lệnh, tính số liệu, đề xuất ngưỡng và soạn nháp báo cáo. Tôi kiểm lại bằng cách đối chiếu với các bảng `track_health_0N.csv` và tự xem 3 lượt ảnh seq01 trên CVAT.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi đồng bộ thời gian giữa camera và LiDAR, không phải calibration, vì calibration sai thì xe đỗ cũng lệch. Mã `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để seq05 là phép kiểm trên dữ liệu chưa dùng để chỉnh. Nếu chỉnh ngưỡng sau khi thấy kết quả thì không biết ngưỡng có còn đúng trên dữ liệu mới hay không.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai xe bị hoán đổi ID, hoặc hộp bị đặt sai vị trí ở một frame. Mở frame ngay sau cú nhảy: hộp nằm trên một xe khác đã có ID trước đó là hoán đổi ID; hộp nằm chỗ không có xe là đặt sai hộp.
