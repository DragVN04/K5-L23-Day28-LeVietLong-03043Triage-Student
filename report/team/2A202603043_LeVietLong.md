# Báo cáo cá nhân · Day 28

- **MSSV** 2A202603043
- **Họ và tên** Lê Việt Long
- **Mã nhóm và vai trò** `03043` · P1, đánh giá và phân tích

## Việc đã thực hiện

- **T2 · Tái lập chỉ số.** Chạy `evalkit` cho v1 và v2 trên từng sequence và gộp cả 5 sequence. Ở ngưỡng BEV IoU 0,3, recall giảm từ **83,38% (5683/6816)** xuống **79,78% (5438/6816)**, còn số lần đổi ID tăng từ **49 lên 94**. Khi tăng ngưỡng IoU lên 0,5, recall v2 vẫn thấp hơn v1 khoảng 3,51 điểm phần trăm. [Bảng tái lập số liệu](../../ket-qua/metrics_repro.md)
- **T3 · Cắt lát.** So sánh recall của hai bản trên cùng tập hộp nhãn trong 11 lát theo khoảng cách, số điểm LiDAR, class, vị trí trong sequence và khoảng đứt dữ liệu. Class 5 giảm mạnh nhất, từ **84,5% (441/522)** xuống **44,3% (231/522)**. Lát dưới 8 điểm LiDAR có recall thấp ở cả hai bản, lần lượt **8,2% (73/888)** và **8,0% (71/888)**. [Bảng cắt lát](../../ket-qua/slices.md)
- **T4 · Phân loại và rà chéo.** Phần P1 gồm 13 episode đầu của mẫu nhóm. Kết quả gán gồm **9 MDL, 2 SNS, 1 PRC và 1 LBL**. Cả 13 mục đều có bằng chứng bằng số. Những mục còn phân vân có ghi phép kiểm tiếp theo. Phần rà chéo ghi nhận xét cho 5 episode của Quang. [Kết quả phân loại](../../ket-qua/triage_long.json) · [Ghi chú rà chéo](../../ket-qua/ra-cheo-long.md)
- **T6 · Chuẩn bị số liệu bàn giao cho Phát.** Tính recall có trọng số bằng cùng một bộ trọng số cho cả hai bản, với class 1–3 có trọng số 1 và class 4–5 có trọng số 2 theo ví dụ trong lab. Recall có trọng số giảm từ **83,52% (7231/8658)** xuống **78,10% (6762/8658)**, tức giảm 5,42 điểm phần trăm. [Bảng recall có trọng số](../../ket-qua/metrics_repro.md#recall-có-trọng-số-theo-class--kết-quả-bàn-giao-cho-phát)

## Kiểm chứng và điều đã học

Tôi kiểm lại kết quả của class 5 bằng cách chia số hộp khớp của mỗi bản cho cùng mẫu số 522. Chênh lệch là 210 hộp khớp, tương đương 40,2 điểm phần trăm. Tôi cũng đối chiếu thứ tự của 13 mục phân loại với mẫu nhóm và kiểm tra mỗi mục đều có ít nhất một số đo làm bằng chứng.

Qua bài này, tôi thấy chỉ số gộp có thể che khuất mức suy giảm ở một class. Recall thường của cả tập chỉ giảm 3,59 điểm phần trăm, trong khi class 5 giảm 40,2 điểm. Khi tìm nguyên nhân, tôi cần xem thêm số điểm LiDAR, độ ổn định của nhãn và các frame lân cận. Các mã nguyên nhân trong báo cáo phản ánh phạm vi 13 episode được giao.

ChatGPT hỗ trợ soạn báo cáo và ghi phần phân loại. Số liệu tổng hợp trong báo cáo được đối chiếu với kết quả `evalkit` và bảng cắt lát. Với các mã tạm, phép kiểm ghi trong tệp triage giúp nhóm rà lại kết luận.
