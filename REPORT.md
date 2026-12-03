# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (COCO). Mỗi vòng train khởi tạo từ cùng weight và dùng nhãn tích lũy. Cấu hình giữ 50 epoch, ảnh 640, batch 8, freeze 23 và seed train 19.
- **Bộ test** gồm 30 ảnh, tổng 100 box (85 `car`, 7 `truck`, 8 `pedestrian`). Baseline và cả bốn vòng có cùng SHA-256 của bộ nhãn test.
- **Chọn 20 ảnh vòng 0** theo danh sách `selections/round0.txt` để xây dựng bộ train ban đầu. Seed lấy mẫu và lý do chọn từng ảnh chưa được ghi trong dữ liệu đã commit.
- **Quy ước khi gán nhãn**. Ở `d19_084.jpg`, tôi gán riêng xe trắng phía xa dù box của nó nằm trong box xe phía trước. Hai box tương ứng với hai xe phân biệt được. Mỗi box ôm phần nhìn thấy và áp dụng ngưỡng chiều cao 16 px trên ảnh gốc như guideline.

## 2. Kết quả từng phase

Đơn vị là %. AP50 đo chất lượng phát hiện ở IoU 0,50. mAP50 là trung bình AP50 của ba lớp có nhãn test.

| Phase | Ảnh train tích lũy | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 66.93 | 80.61 | 79.00 | 79.80 | 87.03 | 26.27 | 87.50 |
| round0 | 20 | 78.93 | 84.85 | 84.00 | 84.42 | 93.50 | 64.42 | 78.87 |
| round1 | 35 | 82.05 | 89.80 | 88.00 | 88.89 | 94.68 | 67.09 | 84.38 |
| round2 | 50 | 83.86 | 87.76 | 86.00 | 86.87 | 94.59 | 75.16 | 81.85 |
| round3 | 65 | 83.71 | 83.18 | 89.00 | 85.99 | 96.52 | 68.39 | 86.22 |

## 3. Từng vòng active learning

| Vòng | Ảnh đã duyệt / được chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | Ảnh bất định tiêu biểu |
|---|---:|---|---|
| round1 | 15/15 | 48 / 8 / 2 / 14 / 10 | `d19_238.jpg`, điểm 0,9530, 10 box ở ngưỡng confidence 0,05. Điểm gần 1 cho thấy các box đóng góp nhiều nhất có confidence gần 0,5. |
| round2 | 15/15 | 37 / 4 / 2 / 2 / 4 | `d19_121.jpg`, điểm 0,9271, 6 box ở ngưỡng 0,05. Các box bất định nhất tiếp tục đẩy điểm ảnh lên cao. |
| round3 | 15/15 | 29 / 2 / 1 / 5 / 1 | `d19_166.jpg`, điểm 0,5683, 3 box ở ngưỡng 0,05. Model vẫn ưu tiên ảnh này sau lọc, với điểm bất định thấp hơn hai ví dụ trên. |

Số thao tác trên nhãn (chỉnh, đổi lớp, thêm và xóa) giảm từ **34 → 12 → 9** trên 15 ảnh mỗi vòng. Round 3 chỉ cần chỉnh 2 box và đổi lớp 1 box, nhưng vẫn phải thêm 5 box thiếu so với 2 ở Round 2. Mỗi vòng rà một nhóm ảnh khác nhau. Số thao tác phản ánh khối lượng rà của từng nhóm.

## 4. Phân tích

- **So với baseline COCO**, Round 3 tăng mAP50 **16,77 điểm phần trăm** và recall **10,00 điểm phần trăm**. `truck` cải thiện AP50 nhiều nhất, từ 26,27% lên 68,39% (+42,11 điểm phần trăm, tính trước khi làm tròn). Số nhận nhầm truck giảm từ 11 xuống 6 và số phát hiện đúng tăng từ 4 lên 5. Truck vẫn có AP50 thấp nhất ở Round 3. Bộ test chỉ có 7 box truck, nên vài dự đoán sai ảnh hưởng đáng kể đến kết quả.
- **Round 2 có mAP50 cao nhất (83,86%)**, còn Round 1 có F1 cao nhất (88,89%). Round 3 đạt recall cao nhất (89,00%) và AP50 car cao nhất (96,52%). So với Round 2, AP50 của car và pedestrian tăng, nhưng AP50 truck giảm từ 75,16% xuống 68,39%. Truck giữ nguyên 5 phát hiện đúng trong khi số nhận nhầm tăng từ 2 lên 6. Vì vậy mAP50 toàn bộ giảm nhẹ 0,16 điểm phần trăm.
- **Pedestrian** là lớp duy nhất có AP50 Round 3 thấp hơn baseline (86,22% so với 87,50%). Cả hai cùng phát hiện đúng 6/8 người ở ngưỡng confidence 0,25, nhưng Round 3 nhận nhầm 4 box so với 2 của baseline. Người nhỏ, đứng sát nhau là một giả thuyết cho lỗi tách từng người, như các box nhãn gần nhau trong `d19_253.jpg`.
- **Bỏ sót** — `d19_084.jpg`: với ngưỡng confidence 0,25, Round 3 phát hiện xe gần bên phải nhưng thiếu box riêng của xe trắng phía sau. Box xe gần trùng vùng chứa xe xa, IoU với nhãn của xe xa chỉ khoảng 0,10. Xe xa bị che một phần nên model có thể bỏ qua phần còn nhìn thấy.
- **Nhận nhầm** — `d19_024.jpg`: Round 3 dự đoán thêm một `car` (confidence 0,6594) ở phần dưới của xe được gán `truck`. Box car này không khớp nhãn car nào ở IoU 0,50. Model có thể đã nhận phần đầu xe tải thành một xe con riêng.
- **Cách chọn ảnh**. Round 0 dùng 20 ảnh khởi đầu và gán từ đầu. Các vòng sau dùng điểm bất định do model vòng trước tính trên pool, kết hợp lọc ảnh gần trùng và ảnh quá sát thời điểm trong cùng đoạn ghi. Danh sách ghi nhận 15 ảnh mới mỗi vòng. Thí nghiệm chưa có một nhánh lấy mẫu ngẫu nhiên với cùng số ảnh tích lũy để đo riêng lợi ích của cách chọn theo bất định.

## 5. Giới hạn

- Bộ test gồm 30 ảnh từ ba đoạn ghi, với 85% số box thuộc lớp car. Các frame trong cùng đoạn có chung bối cảnh, còn truck và pedestrian chỉ có 7 và 8 box. Kết quả mô tả hiệu năng trên bộ test này. Khả năng tổng quát sang đoạn đường, thời tiết hoặc ánh sáng khác cần thêm dữ liệu đánh giá.
- Tôi dừng ở Round 3, vòng tự chọn cuối của lab, sau khi train với 65 ảnh. Nếu có thêm hai giờ, tôi sẽ rà các lỗi truck và pedestrian, bổ sung ảnh hai lớp này từ đoạn ghi khác và so sánh lấy mẫu bất định với lấy mẫu ngẫu nhiên ở cùng ngân sách gán nhãn. Tôi sẽ giữ nguyên bộ test hiện tại để đối chiếu và đánh giá thêm trên một đoạn ghi độc lập.
