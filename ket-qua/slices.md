# Cắt lát — Nhóm LeVietLong-03043

Kết quả gộp 5 sequence, dùng cùng điều kiện lọc hộp nhãn cho v1 và v2. Tử số đếm các hộp nhãn có `lab_match >= 0` ở ngưỡng BEV IoU ≥ 0,3. Mẫu số là số hộp nhãn trong lát. Mỗi lát có ít nhất 30 hộp nhãn.

| Lát                    | Định nghĩa                                                                      | Recall v1 (a/b)   | Recall v2 (a/b)   | Nhận xét                                    |
| ---------------------- | ------------------------------------------------------------------------------- | ----------------- | ----------------- | ------------------------------------------- |
| Khoảng cách dưới 10 m  | Khoảng cách BEV từ tâm hộp nhãn đến xe dưới 10 m                                | 92,3% (492/533)   | 91,2% (486/533)   | Khớp ít hơn 6 hộp                           |
| Dưới 8 điểm LiDAR      | Hộp nhãn có từ 0 đến 7 điểm theo `n_points` với `src=label` trong `support.csv` | 8,2% (73/888)     | 8,0% (71/888)     | Recall thấp ở cả hai bản                    |
| Gần khoảng đứt dữ liệu | Cách mốc đứt tối đa 2 frame                                                     | 88,5% (1127/1274) | 84,8% (1080/1274) | Khớp ít hơn 47 hộp                          |
| Đầu sequence           | Một phần ba đầu của mỗi sequence                                                | 88,0% (2427/2758) | 83,8% (2310/2758) | Giảm mạnh nhất trong ba đoạn                |
| Giữa sequence          | Một phần ba giữa của mỗi sequence                                               | 83,2% (1808/2174) | 79,2% (1722/2174) | Khớp ít hơn 86 hộp                          |
| Cuối sequence          | Một phần ba cuối của mỗi sequence                                               | 76,9% (1448/1884) | 74,6% (1406/1884) | Recall thấp nhất trong ba đoạn ở cả hai bản |
| Class 1                | Hộp nhãn thuộc class 1                                                          | 82,8% (3808/4597) | 82,4% (3787/4597) | Khớp ít hơn 21 hộp                          |
| Class 2                | Hộp nhãn thuộc class 2                                                          | 91,0% (202/222)   | 91,0% (202/222)   | Recall bằng nhau                            |
| Class 3                | Hộp nhãn thuộc class 3                                                          | 80,6% (125/155)   | 80,6% (125/155)   | Recall bằng nhau                            |
| Class 4                | Hộp nhãn thuộc class 4                                                          | 83,9% (1107/1320) | 82,8% (1093/1320) | Khớp ít hơn 14 hộp                          |
| Class 5                | Hộp nhãn thuộc class 5                                                          | 84,5% (441/522)   | 44,3% (231/522)   | Giảm mạnh nhất trong các lát                |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Class 5 giảm mạnh nhất, từ 84,5% (441/522) xuống 44,3% (231/522), tức giảm 40,2 điểm phần trăm. V2 khớp ít hơn 210 hộp nhãn trong lát này. Ưu tiên xem các episode class 5 để kiểm tra nguyên nhân.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

Lát dưới 8 điểm LiDAR có recall thấp ở cả v1 và v2, lần lượt 8,2% (73/888) và 8,0% (71/888). Khi phân loại episode trong lát này, kiểm tra thêm khoảng cách, mức che khuất và số điểm LiDAR ở các frame lân cận.

## Phân tích theo thời gian

Cuối sequence có recall thấp nhất trong ba đoạn ở cả v1 và v2, lần lượt 76,9% và 74,6%. Đầu sequence giảm mạnh nhất, từ 88,0% xuống 83,8%. Gần khoảng đứt dữ liệu, recall giảm từ 88,5% xuống 84,8%. Dùng bản đồ nhiệt để kiểm tra liệu lỗi có xuất hiện đồng thời trên nhiều track trong các frame quanh khoảng đứt hay tập trung ở vài track.
