# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603318
Link fork GitHub: https://github.com/ThanhSon2903/K5-L2B-Lab-Day18-NguyenThanhSon-2A202603318-DomainGap-Augmentation/tree/main
Nơi train và thiết bị (CPU/GPU): gpu

## 1. Dữ liệu và rà nhãn

### 1.1. Thống kê rà nhãn

| Tập dữ liệu | Giữ | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|
| Test | 131 | 0 | 3 | 12 |
| Train | 173 | 0 | 3 | 4 |
| **Tổng** | **304** | **0** | **6** | **16** |

### 1.2. Kiểm tra nhãn

Kiểm tra hai ảnh `r054.jpg` và `r068.jpg`:

- `r054.jpg`: Có các xe ở gần và xa. Một số box lớn ở sát mép dưới ảnh cần được kiểm tra vì có thể đang bao phủ vùng xe của camera.
- `r068.jpg`: Có nhiều xe ở xa với kích thước nhỏ, khiến việc xác định ranh giới box khó khăn hơn.

### 1.3. Lỗi và trường hợp khó quyết định

- **Lỗi cần kiểm tra:** Box lớn nằm sát mép dưới ảnh, có khả năng gán nhãn nhầm cho vùng đầu xe/nắp capo của xe camera.
- **Trường hợp khó quyết định:** Những chiếc xe ở xa trong `r068.jpg` có kích thước rất nhỏ, khó xác định chính xác ranh giới bounding box.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 68.4

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 41.5 | 62.5 |20.5 |79.3 |
| synth_only | 31.4 | 46.2 | 16.6 | 99.8 |

- **Ảnh bị bỏ sót:** `r028`.
- **Giải thích:** Mô hình bỏ sót một số ô tô ở xa bên trái đường do kích thước nhỏ và nằm gần nhau.
- **Khác biệt:** Ảnh thật có ánh sáng phức tạp, bóng cây và hiện tượng che khuất nhiều hơn ảnh mô phỏng, khiến mô hình khó nhận diện đối tượng.
## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

### 3.1. Cách lọc dữ liệu

Sử dụng 30 ảnh thật làm dữ liệu nền và bổ sung ảnh mô phỏng theo từng lượt thử nghiệm.

Các lượt thử nghiệm sử dụng số lượng ảnh mô phỏng khác nhau:
- thu1: 200 ảnh mô phỏng.
- thu2: 100 ảnh mô phỏng.
- thu3: 100 ảnh mô phỏng, bổ sung lật ảnh ngang (`fliplr = 0.5`).
- thu4: 100 ảnh mô phỏng, kết hợp lật ảnh ngang (`fliplr = 0.5`) và Mosaic (`mosaic = 0.5`).

### 3.2. Kết quả các lượt thử nghiệm

| Lượt | Ảnh thật | Ảnh mô phỏng | Thay đổi | AP50 thật |
|---|---:|---:|---|---:|
| thu1 | 30 | 200 | Không augmentation | 43.9 |
| thu2 | 30 | 100 | Không augmentation | 44.6 |
| thu3 | 30 | 100 | Thêm lật ảnh ngang | 47.1 |
| thu4 | 30 | 100 | Lật ảnh ngang + Mosaic | 49.5 |

### 3.3. Giả thuyết và quyết định

- **thu1:** Giả thuyết sử dụng nhiều ảnh mô phỏng sẽ giúp mô hình học được nhiều tình huống hơn. Kết quả AP50 đạt 43.9.
- **thu2:** Giảm số ảnh mô phỏng từ 200 xuống 100 để kiểm tra ảnh hưởng của số lượng dữ liệu. AP50 tăng lên 44.6.
- **thu3:** Bổ sung lật ảnh ngang để tăng tính đa dạng của dữ liệu. AP50 tăng lên 47.1.
- **thu4:** Kết hợp lật ảnh ngang và Mosaic để tạo thêm biến thể huấn luyện. AP50 đạt 49.5, cao nhất trong bốn lượt.

**Quyết định:** Chọn cấu hình thu4 làm cấu hình tốt nhất trong các lượt đã thử nghiệm vì đạt AP50 trên ảnh thật cao nhất.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

### 4.1. Bảng kết quả

| Cấu hình | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 41.5 | 62.5 | 20.5 | 50.7 | 71.6 | 79.3 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 31.4 | 46.2 | 16.6 | 28.4 | 86.4 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 41.7 | 62.7 | 20.6 | 50.0 | 71.3 | 98.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 44.6 | 62.3 | 27.0 | 50.7 | 75.6 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 47.1 | 66.2 | 28.0 | 50.7 | 77.3 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 49.5 | 66.6 | 32.5 | 52.2 | 76.9 | 99.8 |

### 4.2. Cấu hình được lựa chọn

Chọn **thu4** với cấu hình:
- 30 ảnh thật.
- 100 ảnh mô phỏng.
- Lật ảnh ngang (`fliplr = 0.5`).
- Mosaic (`mosaic = 0.5`).
- 400 iterations, imgsz = 480, freeze = 10.

### 4.3. So sánh với baseline

AP50 trên ảnh thật của thu4 đạt 49.5, trong khi `real_only` đạt 41.5.

Chênh lệch:

**49.5 - 41.5 = +8.0 điểm AP50.**

Kết quả cho thấy việc kết hợp ảnh mô phỏng với augmentation giúp cải thiện khả năng nhận diện trên tập ảnh thật trong thử nghiệm này.

### 4.4. Giới hạn

Việc lựa chọn cấu hình được đánh giá trên cùng 24 ảnh thật nên kết quả có thể phụ thuộc vào cách lấy mẫu và đặc điểm của tập ảnh này. Chưa thể khẳng định cấu hình thu4 sẽ hoạt động tốt tương tự trên mọi dữ liệu thực tế.