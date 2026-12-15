# Trạm 3 · Chi phí và giá (ô 2, phần số)

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ/cuộc | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ/cuộc | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000 đ/cuộc | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.500 đ/cuộc | price, B6 |
| Biên lãi gộp | 66,90% | price, B21 |
| Ngưỡng sống còn | 57,93% | price, B34 |
| Eval hiện tại | 70% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm có quyền duyệt ngoại lệ nên tự nhận 900 ca chuyển, bên bán chỉ trả QA nội bộ và tránh phát sinh 5.400.000 đ xử lý thay (cost!B36).

## Giá trần: chọn cách nào

- Lý do chọn: Bảng lương kiểm được ngay nên chọn trần nhân công 9–12,6 triệu đ/tháng, lấy mức cao chia 2.100 cuộc. Theo giá trị, 180 lịch × 30% × 6 triệu = 324 triệu đồng học phí kỳ vọng, cho trần 32,4–81 triệu. Hai mức cao lệch 68,4 triệu (price!H10). Chưa thể quy toàn bộ học phí cho AI.

## Ngưỡng sống còn

- Một câu: Để giữ biên 60% cần tự xử lý ít nhất 57,93% (1.738 cuộc), eval 70% cao hơn khoảng 12,07 điểm phần trăm.

## Kiểm tra phép tính

- Mỗi cuộc ghi cache một lần, đọc bảy lần, vẫn tính đầu vào mới và đầu ra cả tám lượt. Tính phí cả ca chuyển vì đã gọi mô hình.
- API 2.012.400 đ + retry 160.992 đ + hạ tầng 1.200.000 đ + QA 450.000 đ. QA lấy 5% của 3.000 cuộc, mỗi cuộc 3 phút với giá 60.000 đ/giờ. Chia tổng cho 3.000 thay vì 2.100 sẽ đánh giá thấp chi phí 30%.
- Lấy ba lần chi phí chưa làm tròn rồi làm tròn lên bội 500 đ để báo giá. Lãi gộp 3.679 đ/cuộc, tương đương 7.726.608 đ/tháng. Giá sát sàn nên cần đo thêm phí lưu log và chạy eval trước khi giảm giá.
- Với biến thể A và lưu lượng cố định, giải 1 − 3.823.392 / (5.500 × 3.000 × tỷ lệ tự xử lý) ≥ 60%. Mốc này chỉ giữ biên mục tiêu. Khi tỷ lệ giảm còn 60%, biên vẫn đạt nhưng giá đã dưới ba lần chi phí mỗi cuộc xong.

| Tỷ lệ tự xử lý | 50% | 60% | 70% | 80% | 90% |
|---|---|---|---|---|---|
| Biên gộp (price!H4:H8) | 53,66% | 61,38% | 66,90% | 71,03% | 74,25% |

Nếu đơn giá mô hình tăng gấp đôi, cả API và retry tăng theo, biên còn 48,08% (price!H18). Tạm dừng báo giá mới và thử mô hình rẻ hơn trên cùng bộ câu hỏi trước khi đổi.
