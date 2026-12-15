# Thành viên và phân công · Day 28

- Tên nhóm: LeVietLong-03043
- Mã nhóm dùng cho evalkit và giao diện: 03043

| Thành viên | MSSV | Mã vai |
| --- | --- | --- |
| [Lê Việt Long](phan-cong/Long.md) | 2A202603043 | P1 |
| [Nguyễn Văn Quang](phan-cong/Quang.md) | 2A202603200 | P2 |
| [Phạm Tiến Phát](phan-cong/Phat.md) | 2A202603063 | P3 |

Hướng dẫn lab quy định nhóm 4–5 người. Phân công trên áp dụng khi coach chấp thuận nhóm 3 người.

Nguồn dữ liệu chung là `student_pack.zip`. Cả nhóm dùng cùng mã nhóm và cùng thứ tự trong `ket-qua/sample40.json` để chia episode.

## Long · Đánh giá và phân tích

- Phút 10–30 · Kiểm tra cài đặt bằng `python check_setup.py` trước khi chạy evalkit. Tái lập chỉ số v1/v2 gộp và theo sequence, ghi tử số và mẫu số vào `ket-qua/metrics_repro.md`.
- Phút 30–45 · Phân tích ít nhất 4 lát trong `ket-qua/slices.md`. Ghi a/b cho từng ô và xem xét vị trí trong sequence, khoảng đứt dữ liệu.
- Phút 45–90 · Phân loại episode 1–13, rà chéo ít nhất 5 episode của Quang và gửi kết quả cho Quang trước phút 90.
- Trước phút 110 · Hỗ trợ Quang kiểm bằng chứng LiDAR cho các đề xuất sửa nhãn. Bàn giao cho Phát kết quả recall có trọng số theo class của cả hai phiên bản và so sánh với recall thường.

## Quang · Phân loại và sửa nhãn

- Trước phút 45 · Tạo `ket-qua/sample40.json` theo mã nhóm và gửi cùng một mẫu cho Long và Phát.
- Phút 45–90 · Phân loại episode 14–26, rà chéo ít nhất 5 episode của Phát. Hợp nhất `ket-qua/triage.json`, rà mục trùng và kiểm 40/40 episode đều có bằng chứng bằng số. Gửi `triage.json` và `sample40.json` qua kênh coach chỉ định ở phút 90.
- Phút 90–110 · Chuẩn bị `ket-qua/fixes.csv` với tối đa 30 thao tác có bằng chứng LiDAR. Kiểm các thao tác theo thứ tự và bàn giao Phát để nộp một lần ở phút 110.

## Phát · Báo cáo và điều phối

- Phút 0–10 · Chốt mã nhóm, cập nhật `TEAM.md` và đưa mã cho Quang để tạo mẫu. Kiểm quyền đọc của coach trước phút 110.
- Phút 45–90 · Phân loại episode 27–40, rà chéo ít nhất 5 episode của Long và gửi kết quả cho Quang trước phút 90.
- Phút 110 · Nhận `fixes.csv` từ Quang và phụ trách nộp một lần bằng tag `fixes-d28`.
- Phút 135 · Nộp báo cáo nhóm một trang tại `report/team/group_report.md`, quyết định Release / Hold / Rework kèm điều kiện tại `ket-qua/decision.md` và 5 slide tại `ket-qua/present.pdf`. Kiểm hồ sơ, tạo và push tag `nop-d28`, rồi push nhánh nộp.

## Việc chung

Mỗi thành viên hoàn thành báo cáo cá nhân trước phút 135, tham gia trình bày và chất vấn, gửi exit ticket ở phút 175–180 và nộp URL repo nhóm trên LMS.

## Vai trò theo hướng dẫn gốc cho nhóm 4–5 người

| Mã | Vai trò | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2–T3 (10–45′) | Chạy `evalkit`, giữ `metrics_repro.md` và `slices.md`; mọi số đều có tử số và mẫu số |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`, `present.pdf` |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag, giữ quy tắc bảo mật dữ liệu |

Trưởng đánh giá dẫn cả T2 và T3. Nhóm 5 người có Điều phối riêng. Nhóm 4 người giao Trưởng sửa nhãn kiêm Điều phối. Ở T4, chia 40 episode cho cả nhóm và phản biện chéo ít nhất 5 episode của người khác mỗi người.

Điền tệp này trước phút 10. Dùng mã nhóm 2–24 ký tự gồm chữ in hoa không dấu, số, dấu - hoặc _. Giữ nguyên mã đến lúc nộp. Từng thành viên ghi phần đóng góp và điều đã học vào [mẫu báo cáo cá nhân](templates/individual_report.md).
