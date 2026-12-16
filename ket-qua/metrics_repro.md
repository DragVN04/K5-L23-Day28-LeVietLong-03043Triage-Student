# Tái lập số liệu — Nhóm LeVietLong-03043

Lệnh tái lập đã chạy

```
python -X utf8 -m evalkit --metrics all --v1 --json
python -X utf8 -m evalkit --metrics all --json
```

## Gộp 5 sequence

| Chỉ số    | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --------- | --- | ------------------- | ------- | ---------- | -------------- | --------------------- |
| Recall | v1 | 83,4% | 83,4% | 0,0 điểm phần trăm | 5683/6816 | Khớp số công bố đến 1 chữ số thập phân |
| Recall | v2 | 79,8% | 79,8% | 0,0 điểm phần trăm | 5438/6816 | Khớp số công bố đến 1 chữ số thập phân |
| Precision | v1 | 96,8% | 96,8% | 0,0 điểm phần trăm | 5683/5869 | Khớp số công bố đến 1 chữ số thập phân |
| Precision | v2 | 95,9% | 95,9% | 0,0 điểm phần trăm | 5438/5673 | Khớp số công bố đến 1 chữ số thập phân |
| IDSW | v1 | 49 | 49 | 0 | 49 sự kiện | Khớp số công bố |
| IDSW | v2 | 94 | 94 | 0 | 94 sự kiện | Khớp số công bố |
| Frag | v1 | 207 | 207 | 0 | 207 sự kiện | Khớp số công bố |
| Frag | v2 | 225 | 225 | 0 | 225 sự kiện | Khớp số công bố |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW đếm số lần ID dự đoán thay đổi so với lần khớp trước của cùng track nhãn. Frag cộng số đoạn khớp liên tiếp trừ 1 trên từng track nhãn có ít nhất một lần khớp.

Từ v1 sang v2, recall giảm 3,59 điểm phần trăm và precision giảm 0,97 điểm phần trăm, tính từ các phân số gốc. V2 khớp ít hơn 245 hộp nhãn. IDSW tăng 45 lần và Frag tăng 18.

## Theo sequence (v1)

| Sequence    | Số hộp nhãn | Số hộp dự đoán | TP  | Recall | Precision | IDSW | Frag |
| ----------- | ----------- | -------------- | --- | ------ | --------- | ---- | ---- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence    | Số hộp nhãn | Số hộp dự đoán | TP  | Recall | Precision | IDSW | Frag |
| ----------- | ----------- | -------------- | --- | ------ | --------- | ---- | ---- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

## Giao thức đã kiểm

- Ngưỡng BEV IoU mặc định là 0,3. Ghép một-một trong từng frame theo thứ tự IoU giảm dần.
- Điều kiện khớp chỉ xét IoU. Chỉ số có trọng số bên dưới dùng class của hộp nhãn sau khi khớp.
- Khi gộp 5 sequence, cộng tử số và mẫu số rồi mới chia.

## Độ nhạy khi tăng ngưỡng IoU lên 0,5

```powershell
python -X utf8 -m evalkit --metrics all --v1 --iou 0.5 --json
python -X utf8 -m evalkit --metrics all --iou 0.5 --json
```

| Bản | Recall gộp (TP/hộp nhãn) | Precision gộp (TP/hộp dự đoán) | IDSW | Frag |
| --- | --- | --- | ---: | ---: |
| v1 | 82,1% (5598/6816) | 95,4% (5598/5869) | 48 | 221 |
| v2 | 78,6% (5359/6816) | 94,5% (5359/5673) | 92 | 233 |

Ở ngưỡng 0,5, recall v2 vẫn thấp hơn v1 khoảng 3,51 điểm phần trăm và IDSW vẫn tăng, từ 48 lên 92.

## Kiểm tra cách đếm IDSW

```powershell
python -X utf8 -m evalkit --metrics all --v1 --consecutive-idsw --json
python -X utf8 -m evalkit --metrics all --consecutive-idsw --json
```

Khi chỉ đếm đổi ID giữa hai frame liền kề, IDSW là 27 ở v1 và 51 ở v2. So với cách đếm mặc định, 22 lần đổi ID ở v1 và 43 ở v2 xảy ra giữa hai lần khớp cách nhau ít nhất một frame.

Precision của `sequence_03` thấp nhất trong 5 sequence ở cả hai bản, lần lượt 86,4% và 85,1%. Bảng cắt lát có kết quả kiểm độ lệch frame cho sequence này.

## Recall có trọng số theo class · kết quả bàn giao cho Phát

Dùng bộ trọng số trong ví dụ của lab, class 1–3 có trọng số 1 và class 4–5 có trọng số 2. Cách đặt này giúp đo mức suy giảm khi nhóm ưu tiên class 4–5, trong đó class 5 là lát giảm mạnh nhất. Áp dụng cùng bộ trọng số cho hai phiên bản ở BEV IoU ≥ 0,3.

| Class nhãn | Trọng số | Số hộp nhãn | Khớp v1 | Khớp v2 |
| --- | ---: | ---: | ---: | ---: |
| 1 | 1 | 4597 | 3808 | 3787 |
| 2 | 1 | 222 | 202 | 202 |
| 3 | 1 | 155 | 125 | 125 |
| 4 | 2 | 1320 | 1107 | 1093 |
| 5 | 2 | 522 | 441 | 231 |

Nhân số hộp nhãn và số hộp khớp của từng class với trọng số tương ứng rồi cộng qua 5 class. Chia tổng trọng số hộp khớp cho tổng trọng số hộp nhãn.

| Bản | Recall thường (TP/hộp nhãn) | Recall có trọng số (tử số/mẫu số) | IDSW |
| --- | --- | --- | ---: |
| v1 | 83,38% (5683/6816) | 83,52% (7231/8658) | 49 |
| v2 | 79,78% (5438/6816) | 78,10% (6762/8658) | 94 |

Recall thường giảm 3,59 điểm phần trăm và recall có trọng số giảm 5,42 điểm phần trăm, tính từ các phân số gốc.
