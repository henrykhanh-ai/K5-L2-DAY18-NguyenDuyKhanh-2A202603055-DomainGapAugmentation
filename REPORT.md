# Báo cáo Day 18

Mã số: 2A202603055

Link fork GitHub: https://github.com/henrykhanh-ai/K5-L2-DAY18-NguyenDuyKhanh-2A202603055-DomainGapAugmentation

Nơi train và thiết bị (CPU/GPU): Máy cá nhân Alienware, Windows, Python 3.12, GPU NVIDIA RTX 3080 Laptop 16 GB VRAM.

## 1. Dữ liệu và rà nhãn

Tôi dùng 30 ảnh thật để train, 24 ảnh thật để so cấu hình, nguồn 448 ảnh synthetic và 24 ảnh test synthetic. Hai lớp là `person` và `car`. Tôi rà nhãn trên công cụ offline rồi lưu hai XML trong `results/`. Tập test_real chỉ dùng đánh giá, không dùng train, lấy màu tham chiếu hoặc cắt vật thể. Số box dưới đây là nhãn được pipeline giữ lại sau ngưỡng diện tích tối thiểu 144 pixel vuông, không phải tổng số box thô trong XML.

| Tập | Số ảnh | car | person | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|---:|---:|
| test_real | 24 | 114 | 25 | 131 | 3 | 5 | 9 |
| real_train | 30 | 144 | 13 | 149 | 0 | 8 | 28 |

Theo ghi chú lúc rà, `r031.jpg` có box car gán sai lớp; `r032.jpg` có hai box car chồng nhau và một box đè lên cây. Một ca khó là `r029.jpg`: người đứng cạnh xe nhưng chân vẫn trên bàn đạp, nên cần phân biệt người đứng với người đang đi xe theo quy tắc bài. Ở tập train, tôi đã bỏ box gán nhầm trong `r077.jpg` và không gán phần mui xe gắn camera ở `r047.jpg`.

Một hạn chế còn được ghi nhận khi soát batch là `r045.jpg` có box car ở phần mui xe sát đáy ảnh, cần đối chiếu tính nhất quán với quyết định ở `r047.jpg`. Báo cáo phản ánh bộ XML hiện tại, chưa khẳng định mọi trường hợp biên đều được xử lý hoàn hảo. Nếu sửa XML, cần xuất lại nhãn và chạy lại toàn bộ thử nghiệm để giữ kết quả đồng nhất.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 55.2

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 50.5 | 61.9 | 39.2 | 94.3 |
| synth_only | 44.8 | 48.6 | 41.0 | 100.0 |

Hai baseline dùng seed 0, cấu hình 400 bước mục tiêu, imgsz 480 và freeze 10. `synth_only` đạt AP50 100.0 trên ảnh mô phỏng nhưng chỉ 44.8 trên ảnh thật; domain gap bằng 100.0 − 44.8 = 55.2 điểm. `real_only` tốt hơn trên ảnh thật dù chỉ có 30 ảnh train, cho thấy số lượng ảnh mô phỏng lớn chưa thay thế được sự phù hợp về domain.

Trong [synth_only_misses.jpg](results/synth_only_misses.jpg), `r028.jpg` có 15 khung đỏ theo cách đếm bỏ sót của lab ở ngưỡng confidence 0.25 và IoU 0.5. Nhiều xe nhỏ ở xa bên trái ảnh bị bỏ sót; ảnh còn có xe gần bị che/cắt một phần. So với các cảnh CARLA đã xem, ảnh thật có bóng cây, nhiều vật thể chen nhau và nền đường phố phức tạp. Đây là các khác biệt có thể góp phần vào domain gap; kết quả này chưa tách riêng tác động của từng yếu tố.

## 3. Quá trình thử nghiệm

Tôi bắt đầu từ hai baseline, thay từng yếu tố để có mốc đối chiếu rồi mới kết hợp. Các lượt `thu1` đến `thu5` dùng seed 0, giữ nguyên imgsz 480, freeze 10 và iterations 400. Số augmented là bản sao offline; lật ngang online không làm tăng số file ảnh trong manifest.

| Lượt | Giả thuyết và thay đổi | AP50 thật | Quyết định tiếp theo |
|---|---|---:|---|
| thu1 | Thêm 200 ảnh synthetic vào 30 ảnh thật để tăng độ đa dạng so với real_only. | 56.5 | Tăng 6.0 điểm; thử giảm lượng synthetic để kiểm ảnh hưởng của tỉ lệ trộn. |
| thu2 | Giảm synthetic từ 200 xuống 100, kỳ vọng giảm ảnh hưởng lệch domain. | 52.0 | Thấp hơn thu1 4.5 điểm; dùng nền 200 ảnh synthetic cho các lượt tiếp theo. |
| thu3 | Từ thu1, chỉ thêm fliplr=0.5, kỳ vọng đa dạng hướng vật thể. | 54.0 | Giảm 2.5 điểm so với thu1; không đưa lật ngang vào cấu hình kết hợp. |
| thu4 | Từ thu1, thêm một bản FDA cho mỗi ảnh synthetic, mượn màu từ ảnh train thật. | 57.0 | Tăng 0.5 điểm; giữ FDA làm ứng viên, chưa coi chênh nhỏ là chắc chắn. |
| thu5 | Từ thu1, chỉ thêm danh sách loại synthetic đã rà bằng mắt. | 57.6 | Tăng 1.1 điểm; thử kết hợp lọc với FDA. |
| thu6, seed 0 | Từ thu5, thêm FDA như thu4: 30 thật + 200 synthetic + 200 bản FDA. | 59.5 | Tăng 1.9 điểm so với thu5 cùng seed; lưu bằng chứng trước khi kiểm seed khác. |
| thu6, seed 1 | Giữ cấu hình kết hợp, đổi seed để kiểm độ nhạy của kết quả. | 60.6 | Giữ thu6 làm cấu hình đề xuất; ghi rõ dao động seed và giới hạn đánh giá. |

Việc lọc được thực hiện thủ công trên `offline/synth.html`, lưu 163 ID loại vào `experiments/synth_exclude.txt`. Còn 285/448 ảnh trong nguồn, từ đó `thu5` và `thu6` chọn 200 ảnh theo seed; kiểm tra không có ID đã loại lọt vào danh sách chọn. Nhật ký chưa ghi lý do riêng cho từng ảnh bị loại, nên tôi không quy toàn bộ danh sách loại cho một điều kiện như đêm hay sương. Batch sau lọc vẫn có cả cảnh ngày, đêm và sương. Các file `datasets/<tên>/train.txt` lưu chính xác ảnh của từng lượt.

Ảnh [thu3_batch.jpg](results/thu3_batch.jpg) minh họa box còn bám vật thể sau lật ngang. Với FDA, các cặp gốc/biến đổi trong [thu6_augmented.jpg](results/thu6_augmented.jpg) giữ vị trí người và xe, nhưng có quầng màu, vùng sáng gắt và mất chi tiết cục bộ. Trong [thu6_batch.jpg](results/thu6_batch.jpg), các ảnh `train-s-01-0048_c1.jpg` và `m048_c1.jpg` vẫn nhận ra người/xe và box tương ứng. Kiểm này chỉ áp dụng cho ảnh minh họa đã xem, không chứng minh mọi bản FDA đều tốt. FDA lấy tham chiếu từ `data/images/real_train`; không sửa `scripts/augment.py` trong quá trình thử.

## 4. Kết quả và kết luận

Bảng dưới lấy từ `python scripts/lab.py compare`. Hàng `thu6` là kết quả hiện tại của seed 1; các hàng khác dùng seed 0. Kết quả seed 0 của thu6 được ghi riêng ở mục 3 và lưu bằng chứng trên máy trong `work/t10_seed0`, không nằm trong bộ file nộp.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 50.5 | 61.9 | 39.2 | 53.2 | 73.3 | 94.3 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 44.8 | 48.6 | 41.0 | 34.5 | 87.3 | 100.0 |
| thu6 | 30+200+200 | 400 | 480 | 10 | 60.6 | 69.1 | 52.1 | 55.4 | 75.5 | 100.0 |
| thu5 | 30+200+0 | 400 | 480 | 10 | 57.6 | 69.8 | 45.5 | 53.2 | 75.5 | 100.0 |
| thu4 | 30+200+200 | 400 | 480 | 10 | 57.0 | 70.2 | 43.9 | 58.3 | 73.6 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 56.5 | 67.8 | 45.2 | 56.1 | 75.7 | 100.0 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 54.0 | 62.1 | 45.8 | 53.2 | 74.0 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 52.0 | 65.2 | 38.8 | 57.6 | 70.2 | 100.0 |

Tôi chọn cấu hình **thu6**, kết quả nộp dùng **seed 1**: AP50 thật 60.6, cao hơn `real_only` 10.1 điểm. Cấu hình kết hợp lọc synthetic với FDA, không dùng fliplr. Ở seed 0, thu6 đạt 59.5, cao hơn baseline cùng seed 9.0 điểm. Seed 1 cao hơn seed 0 1.1 điểm; đổi seed có thể đổi cả tập synthetic được chọn và quá trình tối ưu, nên chưa thể quy dao động chỉ cho training.

Giới hạn chính là cùng 24 ảnh thật được dùng để so nhiều cấu hình và chọn kết quả. Việc lựa chọn có thể quá khớp tập so sánh; hai seed chưa đủ đánh giá độ ổn định hay ý nghĩa thống kê. Chưa có kết quả trên tập chấm độc lập của Coach, vì vậy mức tăng 10.1 điểm chỉ là kết quả trên tập công khai hiện tại. Tập nhãn còn trường hợp cần đối chiếu ở mục 1, cũng có thể ảnh hưởng đánh giá.

**Khai báo AI hỗ trợ:** Tôi thực hiện rà nhãn và lọc synthetic bằng công cụ offline. AI hỗ trợ cài môi trường, viết script QC chỉ đọc, tạo cấu hình và chạy lệnh train, đối chiếu số liệu, kiểm ảnh minh họa, tổng hợp và soạn báo cáo này từ kết quả cùng ghi chú đã lưu theo yêu cầu của tôi. AI không sửa hai XML nhãn, nhãn simulator, hai baseline hoặc `scripts/lab.py`.
