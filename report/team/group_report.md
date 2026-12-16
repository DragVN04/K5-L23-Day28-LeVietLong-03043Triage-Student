# Báo cáo gửi đội mô hình — Nhóm LeVietLong-03043

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Kết luận của đội mô hình rằng recall v2 giảm do lỗi nhãn dữ liệu là **không có cơ sở**: `85,7%` (`210/245`) lượng TP suy giảm từ v1 sang v2 tập trung ở **class 5** (`84,5% → 44,3%`), trong khi lỗi nhãn chỉ giải thích một phần nhỏ ca cục bộ. Nhóm quyết định **Rework** mô hình v2 (cùng với sửa lỗi đồng bộ sau khoảng đứt `sequence_03` ở khâu quy trình và tách vùng mù LiDAR ở khâu cảm biến) trước khi phát hành.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = `83,4% (5683/6816)`, v2 = `79,8% (5438/6816)`. Chênh lệch = `−3,6` điểm phần trăm (`−245` TP). Precision: `96,8% (5683/5869)` → `95,9% (5438/5673)`; IDSW: `49 → 94` (`--consecutive-idsw`: `51`); Frag: `207 → 225`.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | `20` (50,0%) | `40` |
| LBL | `5` (12,5%) | `40` |
| SNS | `11` (27,5%) | `40` |
| PRC | `4` (10,0%) | `40` |

**Giới hạn khi quy phần suy giảm recall:** Mẫu 40 episode được lấy ưu tiên theo loại lỗi cấu trúc (`id/cls/yaw/size` tối đa `24/40`) và các episode `miss/fp` dài `≥ 3` frame, nên phân bố nguyên nhân trong mẫu phản ánh cơ cấu lỗi trên v2 chứ không tỷ lệ tuyến tính với độ sụt recall gộp. Để quy phần suy giảm từ v1 sang v2, nhóm so trực tiếp trên cùng tập hộp nhãn giữa hai phiên bản: `210/245` (`85,7%`) hộp bị mất thêm đến từ **class 5** (`MDL`, v1 `441/522` so với v2 `231/522`), trong khi nhóm `< 8` điểm LiDAR (`SNS`: v1 `8,2% [73/888]` vs v2 `8,0% [71/888]`) và đoạn `f=22–30` của `sequence_03` (`PRC`: v1 `7,6% [9/118]` vs v2 `7,6% [9/118]`) kéo thấp recall của cả hai bản như nhau.

## Căn cứ sửa nhãn

Nhóm nộp đủ **30 thao tác** trong [ket-qua/fixes.csv](../../ket-qua/fixes.csv) (tag `fixes-d28`), tất cả đều dựa trên bằng chứng LiDAR và động học quỹ đạo bù chuyển động xe thu (`ego.json`):
- **Dòng 1–9 (`delete_label`):** Xóa `9` track nhãn ma (`45` hộp `0–1` điểm LiDAR trong khi cùng cung góc `30°` ở frame đó có `117–430` điểm bình thường — ngoài vùng mù cảm biến): `seq01` (`1174, 1291, 1414`), `seq04` (`1201, 1347, 1365`), `seq05` (`1215, 1223, 1582`).
- **Dòng 10–15 (`set_size`):** Khôi phục kích thước gốc (theo frame đầu chưa phình & độ trải cụm điểm LiDAR thực tế `3,7–4,2 × 1,5–1,8 m`) cho `6` track nhãn xe con bị phình bất thường lên `5,3–6,4 × 2,3–2,8 m`: `seq01` (`1111, 1294`), `seq04` (`1348, 1351`), `seq05` (`1305, 1420`).
- **Dòng 16–18 (`set_class`):** Sửa về `cls = 1` cho `3` track xe con kích thước thực `4,19–4,44 × 1,69–1,80 × 1,40–1,58 m` bị gắn nhầm `cls 2`: `seq01` (`1116, 1196`), `seq05` (`1199`).
- **Dòng 19–23 (`merge` / `split`):** Gộp track đứt `seq01: 1225 + 1233` (tiến trình mượt `f=18–21`), và tách/hoán trả ID cho cặp xe đổi làn tại `f=33` ở `seq05` (`L1423 ↔ L1427`: `split` tạo `30020`, `30021` rồi `merge` chéo đúng làn).
- **Dòng 24–30 (`set_yaw`):** Sửa `7` frame nhãn bị lật hướng `180°` ngược hẳn hướng vận tốc quỹ đạo (`seq01 L1244` tại `f=23–27` về `1,58–1,63 rad`; `seq04 L1378` tại `f=46–47` về `1,51–1,58 rad`).

Ngoài `30` thao tác trong `fixes.csv`, các đoạn thiếu nhãn hoàn toàn trên vật thật (`seq05 L1141` khuyết `f=7–11` với trung vị `2952,5` điểm và `seq01 L1163` khuyết `f=0–5` với trung vị `312,5` điểm; không có thao tác `add_label`) được khuyến nghị bổ sung trong đợt gán nhãn tiếp theo. Điểm chất lượng nhãn khôi phục sau khi coach chấm sẽ cập nhật bổ sung khi công bố cuối buổi.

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
