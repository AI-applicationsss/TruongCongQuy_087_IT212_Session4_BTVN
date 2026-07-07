# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## 1. Phân tích vì sao prompt thô dễ bỏ sót lỗi

Prompt chung chung như "Mã này bị lỗi gì?" rất dễ khiến AI bỏ sót lỗi logic biên vì đoạn code này không sai cú pháp và cũng không gây lỗi compile. Với dạng bài như trên, lỗi nằm ở hành vi chạy thực tế: vòng lặp bên trong bắt đầu từ `j = i`, nên phần tử tại vị trí `i` luôn tự so sánh với chính nó, làm điều kiện `arr[i] == arr[j]` đúng ngay ở lần đầu tiên. Nếu không có test case cụ thể và không yêu cầu kiểm tra hành vi mong đợi, AI rất dễ chỉ mô tả chung chung rằng đây là code tìm phần tử trùng lặp mà không phát hiện ra sai lệch logic. Nói cách khác, prompt thô thiếu ngữ cảnh kiểm thử, thiếu mục tiêu đánh giá, và không ép mô hình đối chiếu giữa kết quả thực tế với kết quả đúng.

## 2. Prompt tối ưu mới thiết kế

**Vai trò**  
Bạn là một Code Auditor chuyên phân tích lỗi logic, kiểm thử biên và tối ưu thuật toán Java.

**Ngữ cảnh**  
Tôi có đoạn mã Java sau dùng để tìm phần tử trùng lặp đầu tiên trong mảng:

```java
public class DuplicateFinder {

	// Lỗi logic: j bắt đầu từ i dẫn đến việc phần tử tự so sánh với chính nó (arr[i] == arr[i] luôn đúng)

	public static Integer findDuplicate(int[] arr) {

		for (int i = 0; i < arr.length; i++) {

			for (int j = i; j < arr.length; j++) {

				if (arr[i] == arr[j]) {

					return arr[i];

				}

			}

		}

		return null;

	}

}
```

**Kiểm thử cụ thể**  
Với input `{1, 2, 3, 4}`, mảng không có phần tử trùng lặp, nhưng code hiện tại vẫn trả về `1`. Hãy dùng test case này để chứng minh lỗi logic.

**Nhiệm vụ**  
Hãy chỉ ra lỗi logic trong mã nguồn, giải thích vì sao code hiện tại trả về sai kết quả, và viết lại hàm theo cách an toàn hơn bằng cách sử dụng `HashSet`.

**Ràng buộc**  
- Phải nêu rõ nguyên nhân gốc rễ của lỗi logic.
- Phải so sánh hành vi sai với kỳ vọng từ test case `{1, 2, 3, 4}`.
- Cần tối ưu độ phức tạp từ $O(N^2)$ xuống $O(N)$.
- Giữ mã nguồn ngắn gọn, đúng chuẩn Java, và có thể chạy được.

**Định dạng đầu ra**  
1. Phân tích vì sao prompt thô dễ bỏ sót lỗi.
2. Chỉ ra lỗi logic trong code.
3. Cung cấp phiên bản Java đã sửa bằng `HashSet` trong khối code markdown.

## 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

	public static Integer findDuplicate(int[] arr) {
		Set<Integer> seen = new HashSet<>();

		for (int value : arr) {
			if (seen.contains(value)) {
				return value;
			}
			seen.add(value);
		}

		return null;
	}

	public static void main(String[] args) {
		int[] arr = {1, 2, 3, 4};
		System.out.println(findDuplicate(arr));
	}
}
```
