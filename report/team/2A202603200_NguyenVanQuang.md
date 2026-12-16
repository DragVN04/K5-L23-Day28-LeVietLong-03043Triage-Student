# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603200
- **Họ và tên:** Nguyễn Văn Quang
- **Mã nhóm và vai trò:** `03043` · P2 (Phân loại và sửa nhãn)

## Việc đã thực hiện

- **T1 & T4 (Chuẩn bị mẫu, phân loại & rà chéo):** Kiểm tra môi trường bằng `python check_setup.py` và đối chiếu mẫu cố định 40 episode theo mã `03043` tại [ket-qua/sample40.json](../../ket-qua/sample40.json) (`cls 2, fp 5, id 16, miss 11, size 3, yaw 3` trên tổng `1009` episode). Phân tích và gán nguyên nhân gốc kèm bằng chứng có số cho 13 episode được giao (`#14–#26`: `8 MDL`, `3 SNS`, `2 LBL`), rà chéo 14 episode (`#27–#40`) của Phát (`7 SNS`, `3 PRC`, `2 MDL`, `2 LBL`), và phối hợp hoàn thiện bản hợp nhất đủ `40/40` episode có bằng chứng số tại [ket-qua/triage.json](../../ket-qua/triage.json) (`20 MDL`, `11 SNS`, `5 LBL`, `4 PRC`).
- **T5 (Sửa nhãn có bằng chứng LiDAR):** Đề xuất và rà soát các thao tác sửa nhãn dựa trên điểm LiDAR và động học quỹ đạo (như nhóm `set_size` cho track phình kích thước và `set_yaw` cho các frame lật hướng `180°`), phối hợp cùng Long và Phát hoàn thiện đủ `30` thao tác trong [ket-qua/fixes.csv](../../ket-qua/fixes.csv) (nộp một lần tại tag `fixes-d28`), đồng thời ghi nhận các ca thiếu nhãn hoàn toàn vào khuyến nghị trong [group_report.md](group_report.md).

## Kiểm chứng và điều đã học

- **Cách kiểm chứng:** Đối chiếu trực tiếp từng episode giữa bản `v1` và `v2` qua `evalkit`, kiểm tra mật độ điểm LiDAR theo cung góc `30°` để phân biệt lỗi cảm biến (`SNS`) với lỗi mô hình (`MDL`), kiểm tra độ trải cụm điểm LiDAR so với kích thước hộp nhãn trước khi đề xuất sửa nhãn, và rà soát toàn bộ `40/40` mục trong `ket-qua/triage.json` (đảm bảo không trùng, khớp `sample40.json`, 100% có số đo) cũng như cú pháp `30` thao tác trong `ket-qua/fixes.csv` (không sửa nhãn cho khớp dự đoán v2).
- **Điều đã học (số liệu tổng hợp):** Trong mẫu `40` episode lỗi của v2, `MDL` chiếm tỷ lệ cao nhất (`20/40 = 50,0%`), tiếp theo là `SNS` (`11/40 = 27,5%`), `LBL` (`5/40 = 12,5%`) và `PRC` (`4/40 = 10,0%`). Không thể gán nguyên nhân hàng loạt theo loại lỗi: ví dụ trong nhóm episode `id`, có ca do v2 hoán đổi ID giữa hai xe đủ điểm (`MDL`), nhưng cũng có ca do mất sạch điểm LiDAR theo cung góc khiến cả v1 và v2 cùng đứt track (`SNS`). Việc tách rõ 4 nhóm nguyên nhân bằng bằng chứng số giúp tránh đổ lỗi nhầm cho dữ liệu nhãn và chỉ ra đúng trọng tâm cần sửa ở mô hình v2.
