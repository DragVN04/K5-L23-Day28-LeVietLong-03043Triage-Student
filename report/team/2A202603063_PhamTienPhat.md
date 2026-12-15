# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603063
- **Họ và tên:** Phạm Tiến Phát
- **Mã nhóm và vai trò:** `03043` · P3 (Báo cáo và điều phối)

## Việc đã thực hiện

- **T1 (Khởi động & chốt mã nhóm):** Chốt mã nhóm `03043`, điền đầy đủ họ tên và MSSV 3 thành viên vào [TEAM.md](../../TEAM.md), chạy `python -m evalkit --sample 03043` tạo [ket-qua/sample40.json](../../ket-qua/sample40.json) (commit `abf3d68` trên nhánh `main`) và kiểm tra quyền đọc của coach trên repo.
- **T4 (Phân loại mẫu & rà chéo):** Phân tích và gán nguyên nhân gốc kèm bằng chứng có số cho 14 episode được giao (`#27–#40`: `7 SNS`, `3 PRC`, `2 LBL`, `2 MDL`), rà chéo 13 episode (`#1–#13`) của Long (`ket-qua/cross_review_long.md`), và hoàn thiện bản hợp nhất đủ 40/40 episode trong [ket-qua/triage.json](../../ket-qua/triage.json) (`20 MDL`, `11 SNS`, `5 LBL`, `4 PRC`).
- **T5 & T6 (Sửa nhãn, báo cáo, quyết định & nộp bài):** Kiểm tra hợp lệ và nộp một lần `30` thao tác sửa nhãn có bằng chứng LiDAR trong [ket-qua/fixes.csv](../../ket-qua/fixes.csv) (tag `fixes-d28`); hoàn thiện [ket-qua/metrics_repro.md](../../ket-qua/metrics_repro.md), [ket-qua/slices.md](../../ket-qua/slices.md), báo cáo một trang [group_report.md](group_report.md), bảng quyết định [ket-qua/decision.md](../../ket-qua/decision.md), bộ 5 slide [ket-qua/present.pdf](../../ket-qua/present.pdf), và push tag cuối `nop-d28`.

## Kiểm chứng và điều đã học

- **Cách kiểm chứng:** Đối chiếu trực tiếp số liệu từ `evalkit` trên 5 sequence (`--v1` và `v2`, thử `--iou 0.5` và `--consecutive-idsw`), kiểm tra mật độ điểm LiDAR theo từng cung góc `30°` để phân biệt `SNS` (mất cung góc cảm biến) với `MDL`, kiểm tra khớp chéo `dt = ±1` frame ở `sequence_03` để xác nhận `PRC`, đồng thời rà trực quan trên trình xem BEV của `error_triage.html` để xác minh mọi gợi ý định lượng theo quy định của [RULES.md](../../RULES.md).
- **Điều đã học (số liệu tổng hợp):** Trong độ sụt recall gộp từ `83,4% (5683/6816)` xuống `79,8% (5438/6816)` (`−245` TP), riêng **class 5** sụt từ `84,5% (441/522)` xuống `44,3% (231/522)` (`−40,2` điểm, chiếm `210/245 = 85,7%` lượng TP bị mất), chứng tỏ suy giảm từ v1 sang v2 chủ yếu là lỗi mô hình `MDL` chứ không phải lỗi nhãn. Ngược lại, `649` hộp `0` điểm LiDAR (recall `7,1%` ở v1 và `6,9%` ở v2) và `118` hộp lệch 1 frame sau khoảng đứt `f=21` của `sequence_03` (`7,6%` ở cả v1 và v2) là các lỗi `SNS` và `PRC` làm giảm nền hiệu năng của cả hai phiên bản như nhau.
