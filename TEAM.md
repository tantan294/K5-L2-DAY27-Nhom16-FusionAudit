# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Nhom16
- Lớp / Level: L2
- Nhánh thực hiện: A
- Repo nhóm: `K5-L2-DAY27-Nhom16-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Dương Trí Dũng | 2A202603341 | duongdung04bg@gmail.com | P1 | Trưởng guideline (chốt 6 ngưỡng `ket-qua/thresholds.yaml`, ghi `# lý do:` từ phân bố `track_health_0N.csv`); giữ máy CVAT `sequence_01`, ghi mục T1 |
|   2 | Nguyễn Khải Hưng | 2A202603316 | hung1512004kh@gmail.com | P2 | Người chạy lệnh (`labkit --health`, `fusion_checks_l2.py`, điền `checked`/`correct` trong `flags_0N.csv`, giữ tên tệp); giữ máy CVAT `sequence_02` |
|   3 | Trịnh Đức Hưng | 2A202603177 | hungductrinh2004@gmail.com | P3 | Trưởng nhật ký (người duy nhất ghi `ket-qua/audit_log.csv`, giữ quỹ 30 lượt, viết precision "đúng/đã xem" trong `check_report.md`); giữ máy CVAT `sequence_03` |
|   4 | Bùi Sỹ Tùng | 2A202603323 | buisytungk25cntt@gmail.com | P4 | Trưởng QC (`qc6.csv`, `decision.md`, bảng px trung vị xe đỗ / xe chạy, kiểm mỗi nhận định có một con số); giữ máy CVAT `sequence_04` |
|   5 | Bùi Thanh Tân | 2A202603304 | tanbtt29042004@gmail.com | P5 | Trưởng nhóm / Điều phối (giữ giờ, git và tag `lock-d27`, chạy `sequence_05` hold-out, 5 slide `present.pdf`, `group_report.md`); giữ máy CVAT `sequence_05` |

Phân máy CVAT: P1 → seq01, P2 → seq02, P3 → seq03, P4 → seq04, P5 → seq05 (sau tag `lock-d27`). Một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký (P3) là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng: trước khi mở ảnh, báo P3.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 4 (speed 0,36 m/s, lệch 2,4 px)
- Xe chạy track: 10 (speed 13,36 m/s, lệch 3,6 px)
- Nhân chứng đang bất đồng (nếu có): không

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
