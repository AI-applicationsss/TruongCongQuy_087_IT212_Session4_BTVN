Phương án B là tối ưu nhất vì có đầy đủ 5 thành phần của một prompt hiệu quả:

Thành phần	Phân tích trong phương án B
Vai trò	“Đóng vai trò là một Java Senior Developer” giúp AI phản hồi theo góc nhìn chuyên môn, chú trọng Clean Code và bảo trì mã nguồn.
Mục tiêu	Yêu cầu rõ: tái cấu trúc logic rẽ nhánh lồng nhau thành guard clauses / return sớm.
Ngữ cảnh	Nêu rõ class cần xử lý là DiscountService, có logic rẽ nhánh lồng nhau phức tạp.
Ràng buộc	Giữ nguyên logic nghiệp vụ, không đổi kiểu dữ liệu đầu vào/đầu ra, dùng Java 11. Đây là điểm rất quan trọng để tránh AI sửa sai logic.
Định dạng	Yêu cầu xuất ra khối mã Java hoàn chỉnh và có giải thích ngắn bằng tiếng Việt.

Vì vậy, phương án B giúp AI hiểu chính xác cần làm gì, làm theo cách nào, giới hạn ra sao và trả lời theo định dạng nào.

Lý do loại trừ:

Phương án A: “Tái cấu trúc code Java trên để nó đẹp hơn.”

Phương án này quá chung chung. Nó không nói rõ cần refactor theo guard clauses, không yêu cầu giữ nguyên logic nghiệp vụ, không nêu phiên bản Java, cũng không chỉ định định dạng đầu ra. AI có thể tự ý đổi cấu trúc theo cách khác, thậm chí thay đổi logic tính chiết khấu.

Phương án C: “Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể.”

Phương án này có mục tiêu bỏ if-else, nhưng định hướng sai kỹ thuật. Bài yêu cầu dùng guard clauses, trong khi Stream API không phù hợp với logic điều kiện đơn giản như tính chiết khấu. Việc ép dùng Stream API có thể làm code khó hiểu hơn, không đúng Clean Code và dễ gây sai logic nghiệp vụ.

Kết luận: Phương án B là prompt tốt nhất vì rõ vai trò, mục tiêu, ngữ cảnh, ràng buộc và định dạng, đồng thời bám sát yêu cầu refactor bằng guard clauses mà vẫn bảo toàn nghiệp vụ cũ.