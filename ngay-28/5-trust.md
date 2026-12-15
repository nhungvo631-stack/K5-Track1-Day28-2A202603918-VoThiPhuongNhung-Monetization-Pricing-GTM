# Trạm 5 · Vì sao họ tin (ô 4)

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai khi bảng phí hết hạn hoặc lớp vừa đầy. Quy trình đề xuất chỉ cho phép báo phí từ bảng đã duyệt đúng cơ sở và xác nhận chỗ khi có mã đặt lịch. Thiếu nguồn hoặc khách muốn gặp người thì chuyển ngay. Nếu báo sai phí, trưởng ca tắt trả lời tự động, liên hệ đính chính và yêu cầu trừ phí cuộc đó. Nhóm kỹ thuật lưu phiên bản gây lỗi, khôi phục bản đã duyệt và chạy lại ca lỗi trước khi trưởng ca mở lại.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Đề xuất hợp đồng cấm dùng tin nhắn, tên, số liên hệ và lịch học để huấn luyện. Trung tâm giữ thông tin liên hệ trong hệ thống đặt chỗ. Chỉ chuyển câu hỏi đã che định danh cho mô hình. QA chỉ xem bản đã che và có phân quyền. Chưa có xác nhận từ nhà cung cấp về lưu giữ và huấn luyện, nên chỉ chạy dữ liệu giả đến khi hai bên ký phụ lục và kiểm tra luồng gửi.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Theo phương án đề xuất, trung tâm giữ quyền quản trị Zalo OA, fanpage và lịch gốc. Mỗi đêm xuất CSV gồm mã cuộc, trạng thái, mã lịch và phí sang kho do trung tâm kiểm soát. Khi dừng dịch vụ, quản trị viên thu hồi quyền tích hợp, tiếp quản hộp thư và đối chiếu bản xuất cuối với lịch gốc. Yêu cầu nhà cung cấp xác nhận xóa bản lưu. Cần thử khôi phục trước khi ký.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Trưởng QA · 18/12/2026 · kiểm đúng phí, mở lại và chuyển người trên tập ca mẫu. Mốc 70% của đề chỉ đo tự xử lý. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Phụ trách dữ liệu · 19/12/2026 · chốt quyền dừng, trách nhiệm đính chính và phụ lục không huấn luyện. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Trưởng kỹ thuật · 20/12/2026 · diễn tập ngắt gửi, quay lui và phục hồi CSV. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | [Mô hình giả định](3-cost-price.xlsx) với chi phí, ngưỡng và kịch bản tăng phí API. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Phụ trách vận hành · 22/12/2026 · dựng cảnh báo mở lại, tự xử lý dưới ngưỡng và biên theo trung tâm. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản mẫu bên dưới theo đề A, dùng đối soát cuối tháng. |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Hội thoại AI giải quyết | 2.100 | Kiểm số ca thu phí theo mã |
| Cuộc chuyển nhân viên | 900 | Dự trù lịch trực còn cần |
| Lịch học thử qua trợ lý | 180 | Theo dõi đầu vào tuyển sinh, chưa tính là học viên đóng tiền |
| Hóa đơn | 11.550.000 đ | So với công trực thực sự giảm trước khi gia hạn |
