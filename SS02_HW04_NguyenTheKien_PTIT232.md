# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

## Đáp án: **Phương án B**

## Phân tích lý do Phương án B là đúng nhất

Phương án B thể hiện đầy đủ trách nhiệm của một **"Người gác cổng" (Gatekeeper)** theo Lesson 5:

1. **Nhận diện rủi ro:** Sinh viên không tin tưởng mù quáng vào AI mà chủ động phát hiện lỗi logic nghiệp vụ — kiểu `double` gây sai số làm tròn trong tính toán tài chính (0.1 + 0.2 = 0.30000000000000004). Đây là lỗi mà AI không cảnh báo vì code vẫn chạy đúng cú pháp.

2. **Kiểm tra chéo (Cross-referencing):** Sinh viên tự tra cứu tài liệu Java chính thức, tìm ra lớp `BigDecimal` với `RoundingMode` là giải pháp chuẩn cho tính toán tiền tệ — đúng phương pháp kiểm chứng thứ nhất trong Lesson 5.

3. **Tối ưu prompt:** Thiết kế prompt mới yêu cầu AI viết lại hàm bằng `BigDecimal`, thể hiện tư duy "Học từ AI" thay vì "Phụ thuộc vào AI".

4. **Kiểm thử độc lập (Unit Testing):** Tự viết hàm `main` kiểm thử với giá trị biên (số tiền lớn, lãi suất nhỏ, số tháng dài) — đúng phương pháp kiểm chứng thứ ba trong Lesson 5.

Quy trình này tuân thủ nguyên tắc: **"Nếu bạn không thể giải thích được đoạn mã, đoạn mã đó không thuộc về bạn."**

## Nhược điểm Phương án A

Phương án A vi phạm cả liêm chính học thuật lẫn tiêu chuẩn kỹ thuật:

- **Sao chép mù quáng:** Copy nguyên code AI mà không đọc hiểu, không kiểm chứng — vi phạm nguyên tắc "Người gác cổng". Khi giảng viên hỏi về lỗi làm tròn của `double`, sinh viên sẽ không thể giải thích.
- **Lỗi ẩn nguy hiểm:** Code chạy đúng với số nguyên đơn giản trong bài test nhưng sẽ sai khi gặp số thập phân thực tế. Trong môi trường doanh nghiệp, sai số tích lũy qua hàng triệu giao dịch sẽ gây thiệt hại tài chính nghiêm trọng.

## Nhược điểm Phương án C

Phương án C thể hiện sự thiếu trách nhiệm ở mọi khía cạnh:

- **Đổi `double` sang `float` là sai hoàn toàn:** `float` có độ chính xác thấp hơn `double` (32-bit so với 64-bit), khiến sai số làm tròn còn tồi tệ hơn. Sinh viên không hiểu bản chất vấn đề mà chỉ thay đổi bề mặt.
- **Không chịu tra cứu tài liệu:** Thái độ "chỉ là bài tập, không cần tìm hiểu thêm" vi phạm nguyên tắc làm chủ kiến thức — tước đi cơ hội rèn luyện tư duy kỹ thuật của chính mình.
