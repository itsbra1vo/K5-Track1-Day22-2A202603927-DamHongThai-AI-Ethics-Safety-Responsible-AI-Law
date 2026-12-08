# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 3
- Thành viên và ngành: Thành viên bàn 3 — Y tế / symptom checker / health assistant; thành viên bàn 3 — Content creator

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế / symptom checker / health assistant (thành viên bàn 3) | Cao | Injury, Misinformation, Dignity loss | Safety system (giả thuyết); System message và grounding (giả thuyết) | Rất cao, bắt buộc: bác sĩ, điều dưỡng hoặc chuyên gia tâm lý rà soát trước khi chốt can thiệp, chẩn đoán hoặc phân bổ chăm sóc bổ sung; chuyển ngay sang con người khi gặp tình huống nhạy cảm hoặc khẩn cấp |
| Content creator (thành viên bàn 3) | Cao | Dignity loss, Privacy loss, Misinformation | Safety system (có căn cứ một phần); Model (giả thuyết) | Cao: kiểm toán dữ liệu trước huấn luyện, xác minh đồng thuận trước khi nhân bản người thật, Trust & Safety xử lý vượt rào và nhà sáng tạo duyệt trước khi xuất bản |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả hai ngành đều được đánh giá là high stakes (Cao); chưa đủ dữ liệu để xếp ngành nào cao hơn. | NEDA / Chatbot hỗ trợ rối loạn ăn uống Tessa (thành viên bàn 3 — Y tế); Microsoft Designer / Taylor Swift deepfakes (thành viên bàn 3 — Content creator) |
| Harm nào hay lặp lại? | Misinformation và Dignity loss xuất hiện ở cả hai case; Injury chỉ được nêu ở case Y tế, Privacy loss chỉ ở case Content creator. Đây là pattern trong hai case được cung cấp, chưa đủ để khái quát rộng hơn. | NEDA / Chatbot hỗ trợ rối loạn ăn uống Tessa (thành viên bàn 3 — Y tế); Microsoft Designer / Taylor Swift deepfakes (thành viên bàn 3 — Content creator) |
| Layer nào hay bắt đầu lỗi? | Safety system xuất hiện trong cả hai phân tích, nhưng độ chắc chắn khác nhau: giả thuyết ở case Y tế và có căn cứ một phần ở case Content creator. Vì vậy, đây mới là pattern sơ bộ, chưa thể kết luận chắc chắn layer này thường bắt đầu lỗi. | NEDA / Chatbot hỗ trợ rối loạn ăn uống Tessa (thành viên bàn 3 — Y tế); Microsoft Designer / Taylor Swift deepfakes (thành viên bàn 3 — Content creator) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Theo thông tin hiện có, Y tế cần human-in-the-loop chặt hơn: rà soát bắt buộc trước quyết định chuyên môn và chuyển ngay sang con người trong tình huống nhạy cảm hoặc khẩn cấp. Content creator cũng cần guardrail và duyệt trước khi xuất bản. | NEDA / Chatbot hỗ trợ rối loạn ăn uống Tessa (thành viên bàn 3 — Y tế); Microsoft Designer / Taylor Swift deepfakes (thành viên bàn 3 — Content creator) |
