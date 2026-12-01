# Báo cáo Day 17 – Neural Network Architectures

## Họ tên: Bùi Nguyên Dũng
Mã học viên : 2A202603587

## 1. So sánh MLP và CNN

| Model | Params | Val Acc (%) |
|---|---:|---:|
| Raw MLP | 50.890 | 95,23 ± 0,41 |
| CNN gốc | 9.098 | 98,09 ± 0,12 |

Qua ba seed, CNN giảm 82,12% số tham số nhưng tăng Val Accuracy 2,86 điểm phần trăm so với MLP.

CNN sử dụng chung kernel tại nhiều vị trí trên ảnh (weight sharing), giúp giảm số tham số và học các đặc trưng cục bộ như cạnh, nét và hình dạng chữ số. Trong khi đó, MLP duỗi ảnh thành vector và không trực tiếp khai thác cấu trúc không gian.

## 2. Ảnh hưởng của việc xáo pixel

Kết quả tại seed 0:

| Model | Val gốc (%) | Val xáo (%) | Test gốc (%) | Test xáo (%) |
|---|---:|---:|---:|---:|
| Raw MLP | 94,82 | 95,28 | 95,52 | 95,86 |
| CNN | 98,18 | 94,56 | 98,48 | 94,92 |

Sau khi xáo pixel, Test Accuracy của CNN giảm 3,56 điểm phần trăm, trong khi MLP tăng nhẹ 0,34 điểm phần trăm.

CNN phụ thuộc vào vị trí tương đối giữa các pixel để nhận diện đặc trưng cục bộ. Việc xáo pixel phá vỡ cấu trúc này. MLP ít bị ảnh hưởng vì không có giả định về quan hệ không gian giữa các pixel. Tuy nhiên, kết quả tại một seed chưa đủ để kết luận xáo pixel giúp MLP cải thiện độ chính xác.

## 3. Thực nghiệm các thay đổi tại seed 0

| Model / Config | val_acc (%) | val_shift4 (%) | params | p95_ms | train_s |
|---|---:|---:|---:|---:|---:|
| CNN gốc | 98,18 | 61,40 | 9.098 | 0,177 | 11,3 |
| CNN + Augment 2 | 97,96 | 90,64 | 9.098 | 0,157 | 12,3 |
| CNN + BatchNorm | 98,16 | 64,16 | 9.146 | 0,205 | 12,1 |
| LSTM | 96,98 | 49,82 | 24.714 | 0,161 | 4,4 |

- **Augmentation:** Tăng Val Shift 4 thêm 29,24 điểm phần trăm, không tăng số tham số nhưng tăng thời gian huấn luyện.
- **BatchNorm:** Cải thiện nhẹ khả năng chịu dịch chuyển, đổi lại tăng số tham số và độ trễ đo được.
- **LSTM:** Xử lý ảnh theo chuỗi hàng, huấn luyện nhanh hơn CNN gốc nhưng có nhiều tham số hơn, độ chính xác và khả năng chịu dịch chuyển thấp hơn.

## 4. Lựa chọn cấu hình cuối cùng

- Model: `cnn`
- Config: `w8-flatten-aug2`

Ngưỡng Val Accuracy tại seed 0 là 98,18% − 0,50% = 97,68%. CNN + Augment 2 đạt 97,96% và có Val Shift 4 cao nhất (90,64%) trong các cấu hình đạt ngưỡng. Việc lựa chọn chỉ sử dụng tập validation, không sử dụng tập test.

Kết quả qua ba seed:

| Seed | Val Acc (%) | Val Shift 4 (%) | Test Acc (%) |
|---|---:|---:|---:|
| 0 | 97,96 | 90,64 | 98,49 |
| 1 | 98,06 | 90,44 | 98,48 |
| 2 | 97,92 | 88,16 | 98,56 |

| Chỉ số | CNN gốc | CNN + Augment 2 |
|---|---:|---:|
| Val Acc (%) | 98,09 ± 0,12 | 97,98 ± 0,07 |
| Val Shift 4 (%) | 60,33 ± 1,40 | 89,75 ± 1,38 |
| Test Acc (%) | 98,47 | 98,51 |
| Params | 9.098 | 9.098 |
| P95 (ms) | 0,177 | 0,268 |
| Train (s) | 11,1 | 12,3 |

Cấu hình được chọn cải thiện Val Shift 4 thêm 29,42 điểm phần trăm, trong khi Val Accuracy chỉ giảm 0,11 điểm phần trăm và không tăng số tham số. Độ trễ đo được và thời gian huấn luyện cao hơn CNN gốc.

**Rủi ro:** Model mới chỉ được đánh giá trên MNIST, chưa đảm bảo khả năng nhận dạng tốt với ảnh thực tế bị xoay, mờ, nhiễu hoặc dịch chuyển lớn hơn.

---

## Bonus – Diffusion

Đã hoàn thành TODO-A, TODO-M, TODO-D1 và TODO-D2. Toàn bộ 14/14 unit test bắt buộc và nâng cao đều PASS.

TinyUNet có 349.633 tham số, được huấn luyện trên RTX 4050 Laptop GPU với 55.000 ảnh trong 3 epoch, mất 37,9 giây. Training Loss giảm từ 0,1311 xuống 0,0362.

| Network calls | Thời gian / 64 ảnh (s) | Speedup |
|---:|---:|---:|
| 200 | 0,81 | 1× |
| 20 | 0,12 | 6,75× |
| 5 | 0,03 | 27× |

Giảm số lần gọi mạng giúp tăng đáng kể tốc độ sinh ảnh, nhưng có thể làm giảm chất lượng khử nhiễu. Các hệ số tăng tốc được tính từ thời gian đã làm tròn.

| 200 calls | 20 calls | 5 calls |
|---|---|---|
| ![200 calls](samples_200.png) | ![20 calls](samples_20.png) | ![5 calls](samples_5.png) |

Chưa có đánh giá định lượng chất lượng ảnh sinh. Cần đối chiếu trực quan ba kết quả để xác định sự đánh đổi giữa tốc độ và chất lượng.

**Bằng chứng:** `results.csv` (13 lượt thực nghiệm), `diffusion.csv` (3 lượt thực nghiệm).

**Sử dụng AI:** ChatGPT hỗ trợ triển khai TODO, giải thích kiến trúc, hướng dẫn thực nghiệm và tổng hợp báo cáo. Các số liệu được lấy từ kết quả chạy thực tế trên máy cá nhân.
