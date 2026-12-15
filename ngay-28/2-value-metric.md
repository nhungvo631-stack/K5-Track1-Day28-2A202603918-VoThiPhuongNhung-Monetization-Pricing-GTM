# Trạm 2 · Đếm cái gì (ô 2)

## Chấm hai trục

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao với việc tự giải quyết, thấp với đăng ký khóa | Đề A tách được 2.100 cuộc AI xử lý và 900 cuộc chuyển. Cần kiểm từng mã với lịch sử người gửi, nguồn trả lời và sự kiện mở lại. Chưa có log thực để kiểm chứng quy tắc 24 giờ. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Cao trong phạm vi chuẩn | Eval giả định của đề A cho thấy 70% cuộc hoàn tất không cần người. Nhân viên duyệt ngoại lệ và nhận ca khó. |

## Hai sản phẩm thật để so

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin | Trả lời yêu cầu hỗ trợ | Outcome, tối đa một lần mỗi cuộc | 0,99 USD/outcome, dùng với helpdesk sẵn có có cam kết tối thiểu | [Intercom](https://www.intercom.com/pricing) | 15/12/2026 |
| Salesforce Agentforce | Hội thoại với khách | Usage, gói Conversations | 2 USD/cuộc | [Salesforce](https://www.salesforce.com/agentforce/pricing/) | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Outcome — Hội thoại AI tự xử lý xong, mỗi mã hợp lệ thu một lần.
2. Attribution và autonomy, bằng chứng: Attribution cao nhờ phân biệt được bên xử lý trong số liệu đề và autonomy cao với 70% tự hoàn tất, cần kiểm lại bằng log trước khi xuất hóa đơn.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Phù hợp ma trận vì trung tâm đối soát được phần việc đã giao cho AI như cách Fin giới hạn phí mỗi cuộc, còn quyết định đóng học phí phụ thuộc cả tư vấn viên.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid.

**Ba tình huống tranh chấp**

- Phụ huynh im lặng vì câu trả lời sai? Cho trung tâm xem nguồn theo mã và trừ phí ca sai.
- Khách nhắn nhiều lần? Gộp theo mã cuộc, mở lại trong thời gian chờ thì hoãn chốt và xét lại từ đầu.
- Toàn ca khó, ai chịu tiền API? Bên bán chịu. Theo dõi tỷ lệ chuyển và số lượt mỗi cuộc, dừng mở rộng nếu chi phí vượt sàn cho phép. Chỉ cân nhắc phí nền bù hạ tầng sau khi đo lưu lượng thật.
