# 3 · Case study 1 — GPT-4 tutor và kết quả học Toán ở trường phổ thông Thổ Nhĩ Kỳ

> Nghiên cứu thực địa ngẫu nhiên có đối chứng (RCT), không phải báo cáo một sự cố đơn lẻ. Các tác hại dưới đây là kết quả đo được trong nghiên cứu; không khái quát thành mọi trường học hay mọi AI tutor.

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nhóm nghiên cứu phối hợp với một trường trung học lớn tại Thổ Nhĩ Kỳ; hai công cụ nghiên cứu GPT Base và GPT Tutor, đều dùng GPT-4. |
| 2. Thời gian, địa điểm / bối cảnh | Học kỳ mùa thu năm học 2023–2024, một trường trung học ở Thổ Nhĩ Kỳ; học sinh lớp 9–11 ôn tập Toán trong các buổi học trên lớp. [1] |
| 3. AI được dùng để làm gì | Hỗ trợ học sinh giải bài tập luyện tập. GPT Base là giao diện chat thông thường; GPT Tutor được hướng dẫn đưa gợi ý thay vì đáp án và nhận lời giải, lỗi thường gặp do giáo viên cung cấp. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Trong bài kiểm tra không có AI sau phần luyện tập, nhóm GPT Base đạt kết quả thấp hơn nhóm đối chứng. Đây là tác động được quan sát trong RCT; không chứng minh rằng mọi cách dùng chatbot đều làm giảm học tập. [1] |
| 5. Số liệu có nguồn | Gần 1.000 học sinh, khoảng 50 lớp, bốn buổi học 90 phút; tổng cộng 2.848 quan sát học sinh-buổi trong phân tích chính [1]. <br> Điểm luyện tập có AI tăng 48% với GPT Base và 127% với GPT Tutor so với đối chứng [1]. <br> Điểm bài kiểm tra làm độc lập của GPT Base thấp hơn đối chứng 17%; GPT Tutor không khác biệt có ý nghĩa thống kê so với đối chứng [1]. |
| 6. Nguồn | [1] Hamsa Bastani và cộng sự, “Generative AI without guardrails can harm learning: Evidence from high school mathematics” · Proceedings of the National Academy of Sciences (PNAS) · 25/06/2025 · [DOI / bài nghiên cứu](https://doi.org/10.1073/pnas.2422633122). Bài được đính chính ngày 20/08/2025; các con số nêu ở đây lấy từ bài nghiên cứu. |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** nghiên cứu báo cáo điểm luyện tập cao hơn khi có AI và điểm bài kiểm tra độc lập giảm 17% với GPT Base; thiết kế có nhóm đối chứng và phân bổ ngẫu nhiên theo lớp. [1] **Nhận định của tôi:** giao diện đưa lời giải trực tiếp có thể khuyến khích học sinh sao chép thay vì tự luyện, làm suy yếu khả năng tự giải khi không còn công cụ; đây là diễn giải phù hợp với kết quả và phân tích tương tác của tác giả, không phải kết luận áp dụng cho mọi học sinh. **Chưa có bằng chứng:** tác động dài hạn, môn học khác, trường khác hoặc mức độ phổ biến ngoài bối cảnh nghiên cứu. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Học sinh dùng GPT Base lấy lời giải trong phần luyện tập ngay trước bài kiểm tra làm độc lập. |
| 2. Stakeholder bị ảnh hưởng | Học sinh trực tiếp dùng tutor; giáo viên thiết kế hoạt động và đánh giá; nhà trường quyết định triển khai. |
| 3. Failure mode | **Tin AI quá mức / over reliance:** tác giả ghi nhận học sinh thường yêu cầu và chép lời giải trong GPT Base, và không nhận biết rằng mình học kém hơn sau đó. [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu để xác định điểm bắt đầu lỗi trong kiến trúc. **Giả thuyết: system message và thiết kế tương tác**, vì GPT Tutor được cấu hình cho gợi ý và lời giải do giáo viên cung cấp, còn GPT Base không có các rào chắn đó. [1] |
| 5. Harm xảy ra là gì? | **Đã xảy ra trong nghiên cứu:** học sinh nhóm GPT Base có điểm trung bình thấp hơn ở bài kiểm tra không dùng tài nguyên. Giáo viên/nhà trường có nguy cơ đánh giá sai mức độ nắm bài nếu chỉ nhìn bài làm có trợ giúp. |
| 6. Harm lens | Mất cơ hội học tập / learning loss; thông tin sai có thể là yếu tố phụ vì tác giả báo GPT Base đôi khi trả lời sai. |
| 7. Severity | Chưa đủ dữ liệu để đánh giá. Nghiên cứu đo được chênh lệch điểm bài kiểm tra độc lập, nhưng không cung cấp thang quy đổi kết quả đó sang các mức severity của worksheet hay đo hậu quả dài hạn. [1] |
| 8. Scale | Gần 1.000 học sinh ở một trường; phân tích chính có 2.848 quan sát học sinh-buổi. Không suy rộng phạm vi ảnh hưởng ngoài mẫu nghiên cứu. [1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá tỷ lệ xảy ra trong triển khai thông thường; hiệu ứng 17% là chênh lệch điểm trung bình giữa các nhóm của thử nghiệm, không phải xác suất học sinh bị hại. [1] |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Bài báo đo điểm bài kiểm tra độc lập thấp hơn 17% ở nhóm GPT Base và cho biết nghiên cứu diễn ra qua bốn buổi học; nhưng không xác định mức severity theo thang worksheet, xác suất cá nhân chịu hại, hay tần suất tổn hại trong vận hành dài hạn. Quy mô mẫu được báo cáo là gần 1.000 học sinh tại một trường. [1] |
