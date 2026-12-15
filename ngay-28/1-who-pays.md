# Trạm 1 · Ai trả tiền (ô 1)

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot quản lý câu hỏi tuyển sinh trên Zalo OA và fanpage. | Phần mềm | Trưởng phòng CNTT | Gói chatbot đang dùng |
| Câu B · nhận một phần việc đang có người làm | Trợ lý trực tin nhắn cho trung tâm tiếng Anh, giải đáp học phí và đặt lịch học thử cả khi ca tối quá tải. | Nhân sự | Giám đốc trung tâm | Chi phí bố trí thêm ca tư vấn |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Giám đốc có thể so hóa đơn với quỹ lương trực tối ngay khi duyệt lịch ca. Trưởng phòng CNTT khó định giá phần việc giảm tải nếu chỉ nhìn số tài khoản phần mềm. Vai trò duyệt là giả định cần xác nhận khi gặp khách.

## Lần ngược 4 bước

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời phụ huynh về học phí, lịch lớp, kiểm tra đầu vào và giữ chỗ học thử. |
| 2. Hôm nay ai làm | Tư vấn viên tuyển sinh trực hộp thư, tra bảng phí rồi kiểm tra chỗ trống. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Đề A có 2 người × 9 triệu = 18 triệu đồng/tháng cho ca tối và cuối tuần. Trong 3.000 cuộc toàn tháng có 1.350 cuộc ngoài giờ (price!H15). Đây là mốc so sánh, chưa chứng minh giảm được lương. |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm ký ngân sách nhân sự sau khi trưởng tuyển sinh đối chiếu lịch trực. |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Tra phí, lịch lớp và hướng dẫn kiểm tra trình độ | Sản phẩm nhận | Chỉ dùng tài liệu còn hiệu lực của cơ sở |
| Đặt lịch học thử | Sản phẩm nhận | Chỉ xác nhận khi hệ thống trả mã giữ chỗ |
| Xếp trình độ, duyệt giảm phí, xử lý khiếu nại hoặc yêu cầu gặp người | Vẫn để người | Chuyển kèm lịch sử và lý do |

## Định nghĩa một job

- Một job là: một hội thoại có mã duy nhất được AI trả lời đủ theo nguồn duyệt hoặc hoàn tất đặt lịch, không cần người can thiệp và không mở lại cùng vấn đề trong 24 giờ sau câu trả lời cuối.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có, tư vấn viên không cần tiếp quản để tra cứu hoặc đặt lịch. |
| Đếm tự động được không? Đếm bằng gì? | Đếm mã duy nhất trong nhật ký có câu trả lời hợp lệ hoặc mã đặt chỗ, loại lỗi, chuyển người, mở lại và ca bị QA bác. Chốt phí sau thời gian chờ. |
| Viết thành câu chặt được không? | Có. Hỏi phí rồi đặt lịch trong cùng cuộc chỉ tính một lần. Giả định 24 giờ để phụ huynh có thể phản hồi vào tối hôm sau. Nếu đối soát phát hiện sai thì hoàn phí. |
