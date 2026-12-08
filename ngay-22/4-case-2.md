# 4 · Case study 2 — Chấm bài luận bằng GPT-4o (nghiên cứu ETS)

> Đây là đánh giá thực nghiệm trên bộ dữ liệu bài luận học sinh, không phải hệ thống đã được triển khai để quyết định điểm chính thức tại một trường. Phân tích nguy cơ chấm sai và chênh lệch nhóm dựa trên kết quả thử nghiệm.

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Matthew Johnson và Mo Zhang, Educational Testing Service (ETS); thử nghiệm chấm bài luận zero-shot bằng GPT-4o qua OpenAI Batch API. |
| 2. Thời gian, địa điểm / bối cảnh | Nghiên cứu công bố ngày 03/12/2024; đánh giá bài luận tiếng Anh của học sinh lớp 8–12 trong bộ dữ liệu PERSUADE 2.0, không phải một trường hay kỳ thi cụ thể. [1] |
| 3. AI được dùng để làm gì | GPT-4o đọc bài luận và tạo điểm tổng thể theo thang/rubric chấm luận; thử nghiệm đưa hướng dẫn rubric vào system message và yêu cầu chỉ trả về điểm số. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | So với điểm người chấm trong bộ dữ liệu, GPT-4o có độ khớp thấp và điểm trung bình thấp hơn; sai khác còn thay đổi theo nhóm sắc tộc được ghi nhận. Đây là phát hiện trên thử nghiệm zero-shot, không chứng minh sản phẩm đã gây ra quyết định bất lợi ngoài đời. [1] |
| 5. Số liệu có nguồn | GPT-4o chấm 13.121 bài luận độc lập từ PERSUADE 2.0; bài thuộc tám đề, phần lớn từ lớp 8 và 11 [1]. <br> Điểm GPT-4o khớp chính xác với người chấm ở khoảng 30% bài; nằm trong một điểm ở 77% bài [1]. <br> Điểm trung bình GPT-4o là 2,79 so với 3,69 của người chấm, thấp hơn 0,9 điểm [1]. <br> Chênh lệch đã hiệu chỉnh của bài được gắn nhãn Asian/Pacific Islander là -1,16 điểm so với người chấm; nghiên cứu cảnh báo đây là bất bình đẳng trong thử nghiệm, cần diễn giải theo phương pháp của tác giả. [1] |
| 6. Nguồn | [1] Matthew Johnson & Mo Zhang, “Examining the responsible use of zero-shot AI approaches to scoring essays” · Scientific Reports · 03/12/2024 · [Bài toàn văn](https://www.nature.com/articles/s41598-024-79208-2) · [DOI](https://doi.org/10.1038/s41598-024-79208-2). |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** tác giả chấm toàn bộ 13.121 bài bằng GPT-4o và so sánh với điểm người chấm trong PERSUADE; điểm trung bình thấp hơn 0,9 và độ khớp chính xác khoảng 30%. [1] **Nhận định của tôi:** nếu dùng nguyên cách zero-shot này làm điểm chính thức mà không có người rà soát, học sinh có thể bị đánh giá thấp; nhóm học sinh bị chênh lệch thêm có thể chịu bất lợi. Đây là nguy cơ suy ra từ kết quả chấm, không phải bằng chứng rằng học sinh trong bộ dữ liệu đã mất cơ hội học tập. **Chưa có bằng chứng:** mô hình có hành vi tương tự trên rubric, ngôn ngữ, nhóm học sinh, prompt hoặc phiên bản khác; nghiên cứu không đánh giá việc dùng điểm trong quyết định trường học thực tế. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Điểm tự động được dùng thay hoặc trước người chấm để đánh giá chất lượng bài luận của học sinh. |
| 2. Stakeholder bị ảnh hưởng | Học sinh viết bài, đặc biệt nhóm bị chấm lệch; giáo viên/người chấm; nhà trường hoặc đơn vị khảo thí dùng điểm. |
| 3. Failure mode | **Thiên lệch / bias:** điểm thấp hơn đáng kể so với điểm người chấm, và tác giả báo chênh lệch đã hiệu chỉnh lớn hơn với nhóm Asian/Pacific Islander. **Tin AI quá mức:** chỉ là nguy cơ nếu người dùng coi điểm một lần là kết quả đáng tin; nghiên cứu không chứng minh điều này đã xảy ra trong tổ chức giáo dục. [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu để kết luận. **Giả thuyết: model và/hoặc system message/rubric grounding**, vì thí nghiệm dùng GPT-4o zero-shot với rubric nhưng chênh lệch điểm vẫn lớn; bài nghiên cứu không xác định nguyên nhân kỹ thuật cụ thể. [1] |
| 5. Harm xảy ra là gì? | **Đã xảy ra trong thử nghiệm:** bài luận nhận điểm thấp hơn điểm người chấm và sai khác theo nhóm. **Nguy cơ nếu triển khai:** học sinh bị điểm thấp không phản ánh năng lực, ảnh hưởng phản hồi học tập hoặc cơ hội nếu điểm được dùng cho quyết định quan trọng. |
| 6. Harm lens | Mất cơ hội; đối xử bất bình đẳng; tổn hại phẩm giá do đánh giá không công bằng. |
| 7. Severity | Chưa đủ dữ liệu để đánh giá hậu quả thực tế: bài nghiên cứu đo độ lệch điểm, không đo tác động lên học bạ, xét tuyển hay cơ hội của học sinh. [1] |
| 8. Scale | 13.121 bài luận trong bộ dữ liệu được chấm trong nghiên cứu; không đồng nghĩa 13.121 học sinh đã chịu quyết định bất lợi ngoài đời. [1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá xác suất một học sinh cụ thể bị ảnh hưởng trong môi trường sử dụng thực tế. Tỷ lệ khớp 30% là chỉ số độ khớp điểm của thử nghiệm, không phải xác suất bị chấm sai theo nghĩa phổ quát. [1] |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá tần suất trong vận hành thực tế; đây là một lần đánh giá theo thiết lập nghiên cứu. |
| 11. Vì sao? | Nghiên cứu có con số về độ khớp và chênh lệch điểm trên 13.121 bài, nhưng không theo dõi quyết định giáo dục hoặc hậu quả với học sinh. Vì vậy chỉ mô tả được sai khác đầu ra trong thử nghiệm, chưa thể chấm mức độ/tần suất tổn hại thực tế. [1] |
