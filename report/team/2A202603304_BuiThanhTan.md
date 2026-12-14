# Báo cáo cá nhân — BuiThanhTan-2A202603304

## 1. Thông tin thành viên

- Họ tên: Bùi Thanh Tân
- MSSV: 2A202603304
- Email: tanbtt29042004@gmail.com
- Bí danh & vai trò trong nhóm: P5 · Trưởng nhóm / Điều phối (giữ giờ, git và tag `lock-d27`, chạy hold-out `sequence_05`, 5 slide, báo cáo nhóm)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: không tự đặt ngưỡng (P1 phụ trách); tôi rà lý do của P1 trên `track_health_01..04.csv` trước khi khóa: `size_cv: 0.05` tách đúng đuôi (38/41 track bằng 0, đuôi 0,021 và 0,111), `yaw_jump_deg: 120` tách track 180° (seq03 track 2), `moving_speed_ms: 1.0` nằm giữa xe đỗ ≤ 0,75 m/s và xe chạy ≥ 6,77 m/s. Gắn tag `lock-d27` tại commit `fc823f1` sau khi `--checkpoint flags` qua.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_05`, cờ `calib_step` cam01 frame 12–19 (0,75°). Xem cam01 frame 11 (xe đỗ track 4 khớp) và frame 13 (track 4 xe đỗ và track 9 xe chạy cùng lệch, cùng hướng) → **đúng**, calibration (`SNS`) vì xe đỗ 13,4 px và xe chạy 12,4 px lệch như nhau, còn cam03/cam05 cùng đoạn vẫn ~2 px.
- Một lần đổi ý khi thấy số liệu mới: trong `track_health_05.csv`, track 1 (6,7 px) và track 10 (5,7 px) có độ lệch cao nhất nên ban đầu tôi định dành lượt xem riêng cho hai track này. Khi tách độ lệch theo camera và đoạn frame, cam01 frame 12–19 lên 13,4 px trong khi frame 0–11 chỉ 2,3 px → độ lệch cao của hai track là do lỗi calibration cam01 kéo lên, không phải lỗi riêng của track; tôi bỏ hai lượt đó, giữ quỹ cho cặp ID swap 3↔8.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so độ lệch trung vị của **xe đỗ** và **xe chạy** trên cùng camera, cùng đoạn frame. Calibration: cả hai lệch như nhau và có bậc thang từ một frame (seq05 cam01: 13,4 / 12,4 px từ f12). Đồng bộ: xe đỗ khớp, chỉ xe chạy lệch, tăng theo tốc độ (seq03 cam05: 1,7 / 15,5 px).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`):
  - `TEAM.md`: bảng thành viên, vai trò, phân máy CVAT.
  - Tag `lock-d27` → commit `fc823f1`.
  - `ket-qua/flags_holdout.csv`, `ket-qua/track_health_05.csv`: chạy một lần sau tag; điền `checked`/`correct` cho 3 cờ.
  - `ket-qua/audit_log.csv`: 5 dòng `sequence_05` reviewer `P5` (frame 11, 13, 13, 14, 15).
  - `ket-qua/present.pdf`, `report/team/group_report.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa camera và LiDAR/nhãn: xe đỗ không di chuyển nên vẫn khớp, còn xe chạy đã đi thêm một đoạn trong khoảng trễ nên hộp trượt khỏi thân xe, càng nhanh càng lệch. Nếu là calibration thì xe đỗ cũng phải lệch như vậy. Mã `SNS` (hoặc `PRC` nếu do khâu xử lý ghép timestamp). Ví dụ trong nhóm: seq03 cam05 frame 0–9, xe đỗ 1,7 px, xe chạy 15,5 px.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để sequence 05 là phép thử thật của bộ ngưỡng. Nếu được chỉnh ngưỡng sau khi thấy cờ của seq05 thì ngưỡng sẽ "khớp" vào chính dữ liệu kiểm tra, precision/recall báo ra bị lạc quan và không còn nói gì về lô dữ liệu mới. Tag `lock-d27` là bằng chứng ngưỡng có trước khi xem seq05.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (a) Hai track đổi ID cho nhau (ID swap) — hộp vẫn đúng chỗ nhưng nhãn ID nhảy sang xe khác; (b) hộp của chính track đó bị đặt sai vị trí ở một frame (nhảy/trôi vị trí, hoặc thiếu frame làm sai khoảng thời gian). Mở ảnh ở frame ngay sau bước nhảy: nếu ID đang nằm trên một xe khác và có track khác cùng nhảy ngược lại (seq05 track 3↔8 tại f15) thì là ID swap; nếu ID vẫn ở cùng xe nhưng hộp lệch khỏi xe thì là lỗi vị trí hộp.
