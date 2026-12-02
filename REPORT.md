# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603199  
Link fork GitHub: https://github.com/hungnguyen67/K5-L2-DAY18-NguyenTuanHung-2A202603199-DomainGapAugmentation  
Nơi train và thiết bị (CPU/GPU): Google Colab; T4 GPU

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Đối chiếu với nhãn gán sẵn, 24 ảnh test giữ 138 box, chỉnh 0, thêm 0 và xóa 5; 30 ảnh train giữ 146, chỉnh 1, thêm 0 và xóa 30. Các box bị bỏ ở test nằm trong r019.jpg, r028.jpg, r030.jpg và r032.jpg; nhiều box train cũ nằm sát mép dưới ảnh, không khớp vật thể nhìn thấy. Trường hợp r028.jpg khó vì nhiều xe và người đứng gần nhau, cần bám phần nhìn thấy của từng vật.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 52.8

| Baseline   | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
| ---------- | --------: | ------------------: | ---------------------: | ---------: |
| real_only  |      52.0 |                64.3 |                   39.7 |       78.0 |
| synth_only |      47.2 |                51.6 |                   42.7 |      100.0 |

Ở baseline synth_only, ảnh r028.jpg còn bỏ sót người giữa các xe đỗ. Ảnh thật có cảnh đường phố và ánh sáng tự nhiên; simulator có cảnh dựng với điều kiện sáng/tối, mưa và sương đa dạng hơn. AP50 synth cao hơn AP50 thật 52.8 điểm, cho thấy chênh lệch rõ giữa hai domain.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Các lượt đều trộn 30 ảnh thật với synthetic lấy theo seed mặc định, không đặt bộ lọc điều kiện.

thu1 dùng 200 ảnh, không augmentation; AP50 thật đạt 64.0 (+12.0 so với real_only), ủng hộ giả thuyết thêm synthetic có ích. Trong results/thu1_batch.jpg, cảnh sáng, tối và mưa vẫn có box quanh vật thể nhìn thấy, ví dụ người ở train-s-04-0058.jpg.

thu2 giảm synthetic còn 100 ảnh, không augmentation, để kiểm tra liệu ít ảnh hơn có giảm nhiễu domain; AP50 là 58.0, thấp hơn thu1 6.0 điểm nên 200 ảnh tốt hơn trong hai lượt không augmentation. Trong results/thu2_batch.jpg, box bao quanh xe nhỏ ở r059.jpg và r046.jpg.

thu3 dùng lại 200 ảnh và bật lật ngang fliplr=0.5; AP50 đạt 68.4, tăng 4.4 điểm so với thu1. Batch results/thu3_batch.jpg cho thấy ảnh lật với box theo vị trí người/xe; vẫn cần để ý vật nhỏ, một phần bị che. Đây là cấu hình có AP50 cao nhất hiện tại.

thu4 giữ 200 ảnh và thử augmentation nâng cao mosaic=1.0, mixup=0.2, cutmix=0.2. AP50 đạt 59.1, thấp hơn thu3 9.3 điểm và thu1 4.9 điểm; batch results/thu4_batch.jpg thể hiện ảnh ghép và vật thể gần đường ráp, nơi box cần được kiểm tra kỹ. Kết quả hiện tại không ủng hộ chọn tổ hợp nâng cao này; giữ thu3 làm cấu hình dẫn đầu tạm thời.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật |  car | person | Recall | Precision | AP50 synth |
| ---------- | -------------- | ---: | ----: | -----: | --------: | ---: | -----: | -----: | --------: | ---------: |
| real_only  | 30+0+0         |  400 |   480 |     10 |      52.0 | 64.3 |   39.7 |   52.9 |      76.8 |       78.0 |
| synth_only | 0+448+0        |  400 |   480 |     10 |      47.2 | 51.6 |   42.7 |   37.0 |      92.7 |      100.0 |
| thu3       | 30+200+0       |  400 |   480 |     10 |      68.4 | 71.5 |   65.3 |   60.1 |      79.0 |      100.0 |
| thu1       | 30+200+0       |  400 |   480 |     10 |      64.0 | 73.2 |   54.7 |   59.4 |      80.4 |      100.0 |
| thu4       | 30+200+0       |  400 |   480 |     10 |      59.1 | 65.8 |   52.5 |   52.2 |      80.9 |       99.8 |
| thu2       | 30+100+0       |  400 |   480 |     10 |      58.0 | 62.8 |   53.3 |   50.7 |      76.1 |       98.1 |

Cấu hình dẫn đầu là thu3 (30 ảnh thật, 200 ảnh synthetic, fliplr=0.5), AP50 thật 68.4, cao hơn real_only 16.4 điểm. Đây là kết quả trên cùng 24 ảnh dùng để so nhiều cấu hình nên có thể dao động hoặc bị chọn khớp với tập nhỏ; cần xác nhận thêm trên tập chấm riêng của Coach.
