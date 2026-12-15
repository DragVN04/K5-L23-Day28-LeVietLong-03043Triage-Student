# Tái lập số liệu — Nhóm LeVietLong-03043

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --consecutive-idsw
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0,0 điểm | `5683 / 6816` (83,38%) | Khớp hoàn toàn với giao thức gộp tử/mẫu cả 5 sequence |
| Recall | v2 | 79,8% | 79,8% | 0,0 điểm | `5438 / 6816` (79,78%) | Khớp hoàn toàn (`−3,6` điểm, giảm `245` TP so với v1) |
| Precision | v1 | 96,8% | 96,8% | 0,0 điểm | `5683 / 5869` (96,83%) | Khớp hoàn toàn |
| Precision | v2 | 95,9% | 95,9% | 0,0 điểm | `5438 / 5673` (95,86%) | Khớp hoàn toàn (`−1,0` điểm) |
| IDSW | v1 | 49 | 49 | 0 | Đếm `49` sự kiện | Đếm trên mỗi track nhãn số lần pred ID khớp khác pred ID của lần khớp gần nhất trước đó (kể cả khi có khoảng hở frame) |
| IDSW | v2 | 94 | 94 | 0 | Đếm `94` sự kiện | Khớp hoàn toàn (`+45`, tăng `91,8%`; nếu chỉ đếm frame liền kề `--consecutive-idsw` thì còn `51`) |
| Frag | v1 | 207 | 207 | 0 | Đếm `207` sự kiện | Tổng `(số đoạn khớp liên tiếp − 1)` trên các track nhãn có ít nhất 1 lần khớp |
| Frag | v2 | 225 | 225 | 0 | Đếm `225` sự kiện | Khớp hoàn toàn (`+18`, tăng `8,7%`) |

Recall = `TP / số hộp nhãn`. Precision = `TP / số hộp dự đoán`.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

## Giao thức đã kiểm

- **Ngưỡng IoU:** BEV IoU ≥ `0,3` (mặc định).
- **Cách khớp:** Khớp tham lam (greedy) theo cặp có IoU BEV cao nhất trước trong từng frame.
- **Có xét class không:** Không (`class-agnostic`).
- **Cách gộp sequence:** Cộng tử số (`TP`, `IDSW`, `Frag`) và mẫu số (`GT`, `Pred`) qua 5 sequence rồi mới chia.
- **Kiểm tra độ nhạy giao thức:**
  - Khi nâng ngưỡng lên `--iou 0.5`: bản v2 đạt Recall `78,6% (5359/6816)`, Precision `94,5% (5359/5673)`, IDSW `92`, Frag `233` (chỉ giảm nhẹ `1,2` điểm so với `0,3` → kết luận không phụ thuộc ngưỡng IoU).
  - Khi dùng `--consecutive-idsw`: IDSW của v2 giảm từ `94` xuống `51`, cho thấy `43` ca đổi ID xảy ra sau ít nhất 1 frame bị đứt dấu (`miss` rồi nối lại ID mới).
  - Điểm bất thường theo sequence: `sequence_03` có Precision thấp hơn hẳn 4 sequence còn lại ở cả v1 (`86,4%`) lẫn v2 (`85,1%`), là dấu hiệu của lỗi quy trình/lệch frame không riêng của v2.
