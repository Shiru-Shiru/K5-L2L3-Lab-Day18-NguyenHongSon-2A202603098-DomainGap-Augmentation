# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603098
Link fork GitHub: https://github.com/Shiru-Shiru/K5-L2L3-Lab-Day18-NguyenHongSon-2A202603098-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, hệ điều hành: Windows, NVIDIA GeForce RTX 3050 4GB VRAM GPU

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Kết quả chạy `python scripts/lab.py labels` cho thấy ở tập `test_real` (24 ảnh) có 111 `car` và 22 `person` (so với gán sẵn: giữ nguyên 133, chỉnh 0, thêm 0, xóa 10); ở tập `real_train` (30 ảnh) có 166 `car` và 14 `person` (giữ nguyên 177, chỉnh 0, thêm 3, xóa 0). Lỗi phổ biến của nhãn gán sẵn là gán nhầm người đang đi xe đạp hoặc xe máy thành `person`, hoặc bỏ sót một số xe bị che khuất một phần như trên `r011.jpg` (xóa 4 box sai/nhiễu), `r014.jpg` (xóa 1 box) và `r058.jpg` (thêm 3 box bị sót). Trường hợp khó quyết định là các xe đỗ ở rất xa với kích thước xấp xỉ ngưỡng 12×12 pixel hoặc bị che gần hết thân xe, cần phóng to để ước lượng kích thước phần nhìn thấy trước khi giữ hoặc bỏ.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 55.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 42.9 | 63.5 | 22.2 | 89.7 |
| synth_only | 44.5 | 50.7 | 38.2 | 100.0 |

Model `synth_only` đạt 100.0 AP50 trên ảnh mô phỏng nhưng giảm xuống 44.5 trên ảnh thật (domain gap 55.5 điểm), với Recall chỉ 31.6%. Quan sát `results/synth_only_misses.jpg`, ở ảnh `r028.jpg` model chỉ nhận được xe SUV lớn ở gần nhưng bỏ sót nhiều ô tô đỗ trong vùng tối và người đi bộ ở xa (khung đỏ); ở `r020.jpg` cũng bỏ sót xe van trắng và các xe ở xa bên trái. Khác biệt chính giữa hai miền là ảnh thật có bóng đổ gắt, phản xạ kính lái, nhiều xe tải/xe van và vật thể nhỏ bị che khuất, trong khi ảnh CARLA có ánh sáng sạch và kết cấu đồng nhất hơn.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Trong các thử nghiệm trộn dữ liệu, giữ nguyên ảnh mô phỏng gốc (không dùng file loại trừ) và thử nghiệm hai mức số lượng 200 và 100 ảnh synthetic để tìm tỷ lệ phù hợp trước khi áp dụng augmentation.

- **Lượt 1 (`thu1`):** Giả thuyết thêm 200 ảnh mô phỏng vào 30 ảnh thật sẽ giúp bổ sung đa dạng góc nhìn cho `car` và `person`. Kết quả AP50 thật tăng từ 42.9 (`real_only`) lên **53.5** (`car` 67.1, `person` 40.0). Quyết định giữ mức 200 làm nền và thử giảm xuống 100 ở lượt sau.
- **Lượt 2 (`thu2`):** Giả thuyết giảm `synth.count` từ 200 xuống 100 để cân bằng hơn với 30 ảnh thật. Kết quả AP50 thật tụt xuống **44.5** (`person` giảm mạnh từ 40.0 xuống 23.8), chứng tỏ 100 ảnh mô phỏng chưa đủ đa dạng cho lớp `person`. Quyết định quay lại mức 200 ảnh mô phỏng.
- **Lượt 3 (`thu3`):** Giả thuyết bật augmentation đơn giản `fliplr: 0.5` trên nền `thu1` sẽ tăng khả năng tổng quát hướng xe/người. Kết quả đạt **53.2** AP50 (`car` tăng nhẹ lên 68.1, `person` 38.4), gần như tương đương `thu1` (-0.3 điểm). Quyết định thử augmentation nâng cao ở lượt kế tiếp.
- **Lượt 4 (`thu4`):** Giả thuyết dùng augmentation nâng cao `offline` với `copies: 1`, `apply_to: "synth"`, `style: "fda"` để mượn phân bố màu từ `real_train` sang 200 ảnh synthetic, giúp giảm domain gap. Kết quả đạt **53.6** AP50 (cao nhất, `Precision` tăng từ 70.4 lên 74.0, `Recall` 57.9). Soát `results/thu4_augmented.jpg` và `results/thu4_batch.jpg` thấy hình dạng vật thể và vị trí box vẫn khớp chính xác sau FDA, tuy nhiên một số ảnh synthetic ban đêm/trời mưa xuất hiện vùng sáng gắt do ép tần số thấp từ ảnh ban ngày.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| synth_only | 0+448+0 | 400 | 480 | 10 | 44.5 | 50.7 | 38.2 | 31.6 | 87.5 | 100.0 |
| real_only | 30+0+0 | 400 | 480 | 10 | 42.9 | 63.5 | 22.2 | 57.9 | 69.4 | 89.7 |
| thu4 | 30+200+200 | 400 | 480 | 10 | 53.6 | 68.0 | 39.2 | 57.9 | 74.0 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 53.5 | 67.1 | 40.0 | 57.1 | 70.4 | 100.0 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 53.2 | 68.1 | 38.4 | 55.6 | 71.2 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 44.5 | 65.3 | 23.8 | 56.4 | 63.6 | 99.8 |

Cấu hình đã chọn là **`thu4`** (`real: 1`, `synth.count: 200`, `offline.style: "fda"` với `copies: 1` áp dụng cho `synth`), đạt **53.6 AP50 thật**, tăng **+10.7 điểm AP50** so với `real_only` (42.9). Kết hợp ảnh thật, 200 ảnh mô phỏng và chuyển phong cách FDA giúp cải thiện đồng đều cả `car` (+4.5) lẫn `person` (+17.0). Giới hạn của kết luận này là việc so sánh và chọn cấu hình đều thực hiện trên cùng tập `test_real` chỉ có 24 ảnh với một seed cố định (`seed=0`), nên mức chênh lệch vài phần mười điểm (như 53.6 so với 53.5 của `thu1`) có thể chịu ảnh hưởng của phương sai lấy mẫu và nguy cơ quá khớp nhẹ vào 24 ảnh đánh giá khi thử nhiều cấu hình liên tiếp.
