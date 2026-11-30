# Báo cáo Day 16 · Buổi 1 Track 4

**Mã số:** 2A202603731 · **Seed:** 746047698 · **Lượt ghi:** 31

## 0. Kết quả

Final: **90,23% val**, **87,28% macro-F1**; train 99,27%. MLP 1812→128→43, ReLU, SGD (lr 0,01; momentum 0,5), chuẩn hóa, batch 128, 10 epoch; `seed_offset=0`. Đã lưu model, config và 12.630 dự đoán test; test không có nhãn nên chưa tính được test accuracy.

## 1. Vì sao A học kém?

Loss bước 0 **3,75**, gần `ln(43)=3,76`: đầu ra ban đầu gần ngẫu nhiên, không có dấu hiệu dự đoán tự tin bất thường. Overfit 16 ảnh: A giảm loss 3,7693→1,2239 sau 199 bước, còn bản chuẩn hóa giảm 3,8139→**0,0128**. HOG và màu có thang đo khác nhau (std tương ứng 0,047–0,205 và 0,186–0,275), nên chuẩn hóa là giả thuyết hợp lý để cải thiện học. Mean/std lấy từ train; dùng validation/test để tính sẽ gây rò rỉ thông tin.

## 2. Thí nghiệm

| Mã | Thay đổi; dự đoán → val (%) | Quan sát |
|---|---|---|
| A / B | Gốc 70→45,40; chuẩn hóa 70→88,19 | Chuẩn hóa cải thiện rõ; A còn học chưa đủ. |
| C / D | Momentum 80→90,23–90,65; LR 0,0001–0,5: 50–90→28,94–90,78 | LR rất nhỏ học chậm; 0,5 giảm kết quả; dải 0,01–0,1 tốt hơn trong các lượt thử. |
| E | SGD/Adam/AdamW/RMSProp, cùng lr; 80→90,23/85,92/85,92/88,60 | SGD cao nhất trong phép so sánh này. |
| F / F-lr | Batch 16, rồi lr 0,01/0,02; 90/80/75→90,96/90,96/91,09 | Mức cao nhất trong log là F-lr, lr 0,02. |
| G / H | Hidden 64×2/512×2; H 15 epoch; 90/82/99→89,92/90,52/90,70 | H train 99,8%, val 90,7%: khoảng cách lớn, có dấu hiệu overfit. |
| M | 6 lớp, ReLU/tanh/sigmoid; 95/90/95→31,03/76,18/4,65 | Sigmoid gần đoán lớp đông nhất; gradient đầu/cuối `5,49×10⁻⁵`, bị biến mất. |
| I/J/K/L/X | Dropout/decay/scheduler/noise; 80–90→90,18–90,52 | Các cấu hình thử chưa vượt F-lr. |
| final | Chạy lại, đoán 90→90,23 | Đạt ngưỡng val >90%. |

Sai số dự đoán trung bình hiện tại gần 0 điểm; 7/31 lượt trong ±2 điểm. Bất ngờ nhất: M sigmoid, đoán 95% nhưng đạt 4,65%.

## 2b. Ba hình trình chiếu

- **A — học chưa đủ:** val 45,40%, loss cuối còn cao; B kiểm tra tác dụng chuẩn hóa.
- **H — khoảng cách train/val:** 99,8% so với 90,70%; minh họa dấu hiệu overfit.
- **M sigmoid — gradient biến mất:** val 4,65%, gradient đầu/cuối `5,49×10⁻⁵`; hướng xử lý gồm mạng nông hơn, khởi tạo phù hợp, BatchNorm hoặc skip connection.

## 3. Cấu hình cuối

Dùng cấu hình ở mục 0. Ba lượt val cao nhất: F-lr 91,09%, D 90,78%, H 90,70%; thấp nhất: M sigmoid 4,65%, M ReLU 31,03%, A 45,40%. Final tái chạy đạt 90,23% với seed_offset=0. **Cần bổ sung lý do chọn cấu hình final:** F-lr trong log đạt 91,09%, cao hơn final; notebook hiện chưa giải thích vì sao final dùng cấu hình khác.

## 4–5. Điều chưa chắc và bước kế tiếp

Có một seed chính cho mỗi cấu hình; chênh lệch nhỏ có thể do seed. Validation chưa bảo đảm kết quả test. Confusion cho thấy lớp 37 (Go straight or left) yếu nhất (recall 0,23; F1 0,37), thường nhầm sang Ahead only; biểu đồ nêu cặp lỗi nhưng chưa xác định nguyên nhân là ảnh xấu hay hai biển giống nhau. Nếu có thêm 30 phút, tôi sẽ kiểm tra lại F-lr và confusion/macro-F1, dự đoán kết quả sẽ dao động nhẹ quanh lần chạy hiện tại.

