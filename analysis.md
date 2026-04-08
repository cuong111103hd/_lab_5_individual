# UX exercise 

## Sản phẩm: Vietnam Airlines — Chatbot NEO 	Chatbot hỗ trợ khách hàng, tra cứu chuyến bay

## 4 paths

### 1. AI đúng
- User thấy gì? 

User nhận được thông tin cấu trúc rõ ràng: Giá vé khởi điểm, link trực tiếp đến luồng đặt vé (Deep link), quy định chi tiết (về thú cưng) kèm danh mục file PDF.
- Confirm thế nào?	

Hệ thống phản hồi bằng các câu khẳng định: "Việc mang chó mèo... hoàn toàn khả thi", "Quý khách có thể xem chi tiết...". Nó xác nhận ý định của user bằng cách cung cấp ngay giải pháp.
### 2. AI không chắc

- Hệ thống xử lý thế nào?	

Phân loại & Gợi ý: Khi user hỏi chung chung "Tra cho tôi chuyến bay", AI không tự ý liệt kê mà đưa ra các option để hẹp phạm vi (ví dụ: Tra theo số hiệu).
- Từ chối khéo (Out-of-scope): 

Khi hỏi về Bamboo Airways, AI thừa nhận "chưa có thông tin" và khéo léo lái user về việc liên hệ tổng đài VNA.

### 3. AI sai
- User biết bằng cách nào?	

Hệ thống báo lỗi hệ thống ("NEO rất tiếc... đang gặp lỗi") hoặc báo thông tin "không hợp lệ" (dù user đã nhập đúng định dạng VU639). User nhận ra ngay vì không có kết quả trả về.
- Sửa bằng cách nào?

User phải tự "mày mò" sửa format (Vu 639 -> VU 639 -> VU639). Qua đoạn chat, việc sửa này mất 3-4 bước nhưng vẫn không thành công do lỗi hệ thống (System Error).

### 4. User mất niềm tin
- Có Exit/Fallback không?	

Có. Hệ thống liên tục đẩy ra các kênh hỗ trợ truyền thống: Số Hotline (1900 1100), Email, và link website chính thức.
- Dễ tìm không?	

Rất dễ. Thông tin fallback xuất hiện ngay sau khi AI báo lỗi hoặc không trả lời được câu hỏi về đối thủ.

## Path yếu nhất: Path 3    
- Vòng lặp vô tận: Khi user nhập mã chuyến bay của hãng khác (VU639) hoặc khi hệ thống backend lỗi, AI chỉ biết lặp lại một mẫu câu duy nhất: "NEO rất tiếc... hệ thống đang gặp lỗi".
- Thiếu khả năng tự sửa (Self-correction): Ở câu đầu tiên, khi viết sai chính tả "vế máy bay", AI lập tức báo lỗi hệ thống thay vì hiểu đó là "vé". Một AI hiện đại (LLM-based) thường xử lý typo cực tốt, nhưng NEO có vẻ đang dựa trên các quy tắc (rules) quá cứng nhắc.
- Thiếu giải thích: Nó không nói cho user biết tại sao sai (Do sai format? Do không có chuyến bay? Hay do server sập?). User bị bỏ rơi trong sự mơ hồ.
## Gap marketing vs thực tế

| Tiêu chí | Kỳ vọng (Marketing) | Thực tế (Reality) |
| :--- | :---: | ---: |
|Độ thông minh|Hiểu mọi    yêu cầu, ngôn ngữ tự nhiên.|"Dị ứng" với lỗi chính tả, dễ bị treo khi gặp tình huống lạ.|
|Tính liền mạch|Giải quyết vấn đề từ A-Z ngay trong chat.|Chỉ là bộ lọc thông tin (FAQ). Bước cuối cùng vẫn là: "Mời bạn click link" hoặc "Gọi hotline".|
|Độ tin cậy|Luôn sẵn sàng hỗ trợ.|Thông báo "Lỗi hệ thống" xuất hiện quá dày đặc (3-4 lần trong một đoạn hội thoại ngắn).|

