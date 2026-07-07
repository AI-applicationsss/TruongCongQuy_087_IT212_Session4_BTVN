# BÀI 4: Phân tích & Lựa chọn

## Đáp án lựa chọn

**B**

## Giải thích lý do lựa chọn

Phương án B là tối ưu nhất vì nó nêu rõ vấn đề của mã hiện tại, chỉ ra hướng cải tiến cụ thể, và đặt ra ràng buộc kỹ thuật rõ ràng. Mã đệ quy cổ điển của Fibonacci có độ phức tạp thời gian rất cao do lặp lại nhiều lời gọi con, nên khi `n = 50` dễ gây treo hoặc chạy cực chậm. Phương án B yêu cầu chuyển sang **Quy hoạch động** bằng **Tabulation** hoặc **Memoization**, tức là đúng kỹ thuật cần dùng để giảm độ phức tạp thời gian xuống $O(N)$.

Điểm mạnh của phương án B là có đủ thông số để AI không suy đoán mơ hồ:

- Chỉ rõ lỗi của lời giải hiện tại là đệ quy không tối ưu.
- Nêu mục tiêu tối ưu về thời gian xuống $O(N)$.
- Cho phép lựa chọn Tabulation hoặc Memoization, giúp AI linh hoạt trong cách cài đặt.
- Giữ nguyên kiểu trả về `long`, tránh thay đổi giao diện hàm không cần thiết.
- Có thêm ràng buộc về độ phức tạp không gian là $O(1)$ hoặc $O(N)$, phù hợp với từng biến thể DP.

Đây chính là tinh thần của **Iterative Prompting**: phản hồi đủ cụ thể để tinh chỉnh đúng điểm yếu của lời giải trước, thay vì chỉ yêu cầu chung chung là "tối ưu hơn".

## Nhược điểm của hai phương án còn lại

**Phương án A** chưa đạt yêu cầu vì quá chung chung. Câu "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi" không chỉ ra thuật toán đích, không nêu độ phức tạp mong muốn, và không buộc AI phải thay từ đệ quy sang Quy hoạch động. Vì vậy AI có thể trả về nhiều hướng không đúng trọng tâm, ví dụ chỉ sửa nhỏ hoặc tối ưu hình thức mà không cải thiện bản chất.

**Phương án C** sai hướng vì dùng Java Stream API và parallel không giải quyết gốc rễ của bài toán. Fibonacci đệ quy cổ điển vốn đã có cấu trúc phụ thuộc chặt chẽ; chạy song song không làm thuật toán bớt lặp, thậm chí còn tăng chi phí quản lý luồng. Ngoài ra, Stream API không phải lựa chọn phù hợp để thay thế một bài toán DP cơ bản, nên phương án này vừa không đảm bảo hiệu năng, vừa không đáp ứng ràng buộc tối ưu $O(N)$.
