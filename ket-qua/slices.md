# Cắt lát — Nhóm LeVietLong-03043

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số (`a/b`), dùng cùng tập hộp nhãn cho v1 và v2 (`BEV IoU ≥ 0,3`). Mọi lát trong bảng dưới đây có mẫu số từ 118 trở lên.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe ego `< 10 m` | `92,3% (492/533)` | `91,2% (486/533)` | Sụt nhẹ `−1,1` điểm |
| Khoảng cách 10–25 m | khoảng cách BEV `[10, 25) m` | `87,7% (1594/1818)` | `79,8% (1451/1818)` | Sụt mạnh `−7,9` điểm (−143 TP), nơi tập trung đối tượng nhỏ gần |
| Khoảng cách 25–50 m | khoảng cách BEV `[25, 50) m` | `83,5% (2512/3009)` | `80,4% (2418/3009)` | Sụt `−3,1` điểm (−94 TP) |
| Khoảng cách ≥ 50 m | khoảng cách BEV `≥ 50 m` | `74,5% (1085/1456)` | `74,4% (1083/1456)` | Gần như không đổi (`−0,1` điểm) |
| Class 1 | hộp nhãn `cls = 1` (xe con) | `82,8% (3808/4597)` | `82,4% (3787/4597)` | Ổn định (`−0,5` điểm) |
| Class 2 | hộp nhãn `cls = 2` (van/bán tải) | `91,0% (202/222)` | `91,0% (202/222)` | Không đổi (`+0,0` điểm) |
| Class 3 | hộp nhãn `cls = 3` (xe tải/buýt lớn) | `80,6% (125/155)` | `80,6% (125/155)` | Không đổi (`+0,0` điểm; v2 vẫn lỗi cắt ngắn kích thước trên một số track) |
| Class 4 | hộp nhãn `cls = 4` (xe máy/xe đạp) | `83,9% (1107/1320)` | `82,8% (1093/1320)` | Sụt nhẹ `−1,1` điểm |
| **Class 5** | hộp nhãn `cls = 5` (người đi bộ / đối tượng nhỏ) | **`84,5% (441/522)`** | **`44,3% (231/522)`** | **Đảo ngược kết luận: sụt `−40,2` điểm (`−210/245 = 85,7%` tổng TP mất)** |
| `0` điểm LiDAR | `n_points = 0` (`src=label` trong `support.csv`) | `7,1% (46/649)` | `6,9% (45/649)` | Rất thấp ở cả v1 lẫn v2 (phần lớn do 4 cung góc mù cảm biến) |
| `< 8` điểm LiDAR | `n_points < 8` (`src=label`) | `8,2% (73/888)` | `8,0% (71/888)` | Thấp đồng đều ở cả hai bản (`−0,2` điểm) |
| `8–49` điểm LiDAR | `8 ≤ n_points < 50` (`src=label`) | `92,4% (2363/2556)` | `87,9% (2247/2556)` | Sụt `−4,5` điểm (chủ yếu do v2 bỏ sót class 5 dù có 8–49 điểm) |
| ≥ 50 điểm LiDAR | `n_points ≥ 50` (`src=label`) | 96,3% (3247/3372) | 92,5% (3120/3372) | Giảm 3,8 điểm phần trăm |
| Gần khoảng đứt (±1 frame) | Cách mốc đứt tối đa 1 frame | 88,8% (757/852) | 85,2% (726/852) | V2 khớp ít hơn 31 hộp |
| Gần khoảng đứt (±2 frame) | Cách mốc đứt tối đa 2 frame | 88,5% (1127/1274) | 84,8% (1080/1274) | V2 khớp ít hơn 47 hộp |
| `sequence_03`, frame 22–30 | Đoạn sau mốc đứt ở frame 21 | 7,6% (9/118) | 7,6% (9/118) | Recall thấp ở cả hai bản |
| Vị trí `f=0–19` | 1/3 đầu sequence | `88,0% (2427/2758)` | `83,8% (2310/2758)` | Sụt `−4,2` điểm |
| Vị trí `f=20–39` | 1/3 giữa sequence | `83,2% (1808/2174)` | `79,2% (1722/2174)` | Sụt `−4,0` điểm |
| Vị trí `f=40–59` | Một phần ba cuối sequence | 76,9% (1448/1884) | 74,6% (1406/1884) | Recall thấp nhất trong ba đoạn ở cả hai bản |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

- **Lát Class 5** suy giảm đột biến nhất: từ **`84,5% (441/522)`** xuống **`44,3% (231/522)`** (**`−40,2` điểm phần trăm**). Riêng class 5 chiếm tới **`210 / 245` (`85,7%`)** toàn bộ lượng True Positive bị mất thêm khi nâng cấp từ v1 lên v2, trong khi class 1–4 chỉ giảm `0,0%` đến `1,1%`.
- Trong các dải khoảng cách, vùng 10–25 m giảm mạnh nhất, từ 87,7% xuống 79,8%. Hai lát có từ 8 điểm LiDAR trở lên giảm 3,8–4,5 điểm phần trăm. Có thể kiểm tra các ca bỏ sót của v2 trong hai lát này để phân biệt lỗi mô hình với lỗi nhãn.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **Lát `< 8` điểm LiDAR (`v1: 8,2% [73/888]`, `v2: 8,0% [71/888]`):** riêng nhóm `0` điểm có `649` hộp (recall `7,1%` và `6,9%`). Kiểm tra phân bố góc phương vị cho thấy đa số nằm trong **4 đoạn mất cung góc LiDAR (`SNS`)**: `sequence_01` (`f=40–54`), `sequence_03` (`f=38–50`), `sequence_04` (`f=10–24`) và `sequence_05` (`f=38–52`), nơi nhiều track cùng bị mất dấu đồng thời theo vùng quét.

## Phân tích theo thời gian

Cuối sequence có recall thấp nhất trong ba đoạn ở cả hai bản, còn đầu sequence giảm mạnh nhất từ v1 sang v2. Hai cửa sổ sát khoảng đứt (±1 và ±2 frame) đều cho thấy recall v2 giảm.

Ở `sequence_03`, cả hai bản đạt 7,6% (9/118) trong frame 22–30. Để kiểm tra đồng bộ, lấy dự đoán ở frame 24–30 và đối chiếu nhãn cùng frame, lùi một frame và tiến một frame. Cả hai bản khớp 6/59 hộp ở cùng frame, 68/72 hộp khi dùng nhãn lùi một frame và 1/54 hộp khi dùng nhãn tiến một frame. Mẫu số thay đổi theo tập nhãn của từng phép thử. Kết quả ủng hộ giả thuyết lệch đồng bộ sau khoảng đứt.
