# Báo cáo gửi đội mô hình — Nhóm LeVietLong-03043

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Kết luận của đội mô hình rằng recall v2 giảm do lỗi nhãn dữ liệu là **không có cơ sở**: `85,7%` (`210/245`) lượng TP suy giảm từ v1 sang v2 tập trung ở **class 5** (`84,5% → 44,3%`), trong khi lỗi nhãn chỉ giải thích một phần nhỏ ca cục bộ. Nhóm quyết định **Rework** mô hình v2 (cùng với sửa lỗi đồng bộ sau khoảng đứt `sequence_03` ở khâu quy trình và tách vùng mù LiDAR ở khâu cảm biến) trước khi phát hành.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = `83,4% (5683/6816)`, v2 = `79,8% (5438/6816)`. Chênh lệch = `−3,6` điểm phần trăm (`−245` TP). Precision: `96,8% (5683/5869)` → `95,9% (5438/5673)`; IDSW: `49 → 94` (`--consecutive-idsw`: `51`); Frag: `207 → 225`.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | `[CHỜ HỢP NHẤT 40/40 · phần P3: 2]` | `[40]` |
| LBL | `[CHỜ HỢP NHẤT 40/40 · phần P3: 2]` | `[40]` |
| SNS | `[CHỜ HỢP NHẤT 40/40 · phần P3: 7]` | `[40]` |
| PRC | `[CHỜ HỢP NHẤT 40/40 · phần P3: 3]` | `[40]` |

**Giới hạn khi quy phần suy giảm recall:** Mẫu 40 episode được lấy ưu tiên theo loại lỗi cấu trúc (`id/cls/yaw/size` tối đa `24/40`) và các episode `miss/fp` dài `≥ 3` frame, nên phân bố nguyên nhân trong mẫu phản ánh cơ cấu lỗi trên v2 chứ không tỷ lệ tuyến tính với độ sụt recall gộp. Để quy phần suy giảm từ v1 sang v2, nhóm so trực tiếp trên cùng tập hộp nhãn giữa hai phiên bản: `210/245` (`85,7%`) hộp bị mất thêm đến từ **class 5** (`MDL`, v1 `441/522` so với v2 `231/522`), trong khi nhóm `< 8` điểm LiDAR (`SNS`: v1 `8,2% [73/888]` vs v2 `8,0% [71/888]`) và đoạn `f=22–30` của `sequence_03` (`PRC`: v1 `7,6% [9/118]` vs v2 `7,6% [9/118]`) kéo thấp recall của cả hai bản như nhau.

## Căn cứ sửa nhãn

`[CHỜ CHỐT ket-qua/fixes.csv PHÚT 110 — tối đa 30 thao tác; ghi số thứ tự thao tác, lý do và phép đo LiDAR đã kiểm]`. Ngoài danh sách thao tác hợp lệ trong `fixes.csv`, các đoạn thiếu nhãn hoàn toàn trên xe có thật (`sequence_05` với trung vị `2952,5` điểm LiDAR và `sequence_01` với trung vị `312,5` điểm LiDAR; không có thao tác `add_label`) được khuyến nghị bổ sung trong đợt sửa nhãn tiếp theo. `[Điểm chất lượng nhãn khôi phục: chờ kết quả coach]`.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | `MDL` (mô hình v2 suy giảm mạnh class 5, tăng IDSW, méo kích thước/hướng) | Recall class 5 tụt `84,5% (441/522) → 44,3% (231/522)` (−40,2 điểm; `210/245` TP mất); `IDSW` tăng `49 → 94` (+45); cắt ngắn chiều dài class 3 và lật yaw > 90° ở class 4 trên v2 trong khi v1 bình thường | Huấn luyện/hiệu chỉnh lại nhánh phát hiện class 5, khôi phục ngưỡng liên kết tracker của v1 | Cao (P1) |
| 2 | `PRC` (lệch 1 frame sau khoảng đứt dữ liệu) | Đoạn `f=22–30` sau khoảng đứt `f=21` của `sequence_03` chỉ đạt recall `7,6% (9/118)` ở cả v1 & v2; khớp chéo `P[f]` với `L[f-1]` đạt khớp 100% ở `f=24–30` | Đồng bộ lại timestamp và chỉ số frame sau khoảng đứt `ego.json = null` trong pipeline | Cao (P2) |
| 3 | `SNS` (mất điểm LiDAR theo cung góc & che khuất ở xa) | `888` hộp có `< 8` điểm LiDAR (trong đó `649` hộp `0` điểm thuộc 4 cung góc mù ở `seq01, 03, 04, 05`) có recall `8,2% (73/888)` ở v1 và `8,0% (71/888)` ở v2 | Kiểm tra log cảm biến tại 4 đoạn mất cung góc và tách vùng mù cảm biến khỏi tập đánh giá | Trung bình (P3) |
| 4 | `LBL` (thiếu nhãn cục bộ & tách/đổi ID nhãn) | Xuất hiện đoạn khuyết nhãn trên vật thể mật độ cao (`38–5043` điểm LiDAR, v1 & v2 cùng dự đoán score `0,92–0,99`) và một số ca đổi/tách ID nhãn | Áp dụng `fixes.csv` (≤ 30 thao tác có bằng chứng LiDAR) và bổ sung nhãn cho các đoạn khuyết | Thấp (P4) |

## Recall có trọng số theo class

Chọn trọng số dương ưu tiên nhóm đối tượng dễ tổn thương (VRU — class 4 và class 5): **class 1, 2, 3 = `1`**; **class 4, 5 = `2`**. Dùng cùng bộ trọng số và giao thức khớp BEV IoU ≥ `0,3` cho cả v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | `7231` | `8658` | `83,52%` |
| v2 | `6762` | `8658` | `78,10%` |

So với recall thường (`83,4% → 79,8%`, giảm `3,6` điểm phần trăm), recall có trọng số giảm mạnh hơn (`83,52% → 78,10%`, giảm **`5,42` điểm phần trăm**) do v2 suy giảm nặng ở class 5 (`−40,2` điểm). Báo riêng **IDSW**: tăng từ `49` (v1) lên `94` (v2), tức `+45` lần (+`91,8%`); nếu chỉ tính các lần khớp ở frame liền kề (`--consecutive-idsw`), v2 có `51` IDSW.

## Quyết định: Rework mô hình v2 — điều kiện: khắc phục recall class 5 ≥ 80%, IDSW ≤ 55 và đồng bộ lại `sequence_03` trước khi đánh giá lại.

Chi tiết trong [ket-qua/decision.md](../../ket-qua/decision.md).
