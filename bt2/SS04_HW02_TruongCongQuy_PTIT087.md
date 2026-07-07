# BÀI 2: Tối ưu Prompt

## Prompt sau khi tối ưu

**1. Vai trò**  
Bạn là một chuyên gia gỡ lỗi Java (Java Debugger) có kinh nghiệm phân tích Stack Trace và sửa lỗi OOP an toàn.

**2. Ngữ cảnh**  
Tôi đang chạy thử nghiệm lớp `UserManager` và chương trình bị sập với lỗi `NullPointerException`. Dưới đây là mã nguồn gây lỗi và Stack Trace thực tế:

```java
import java.util.List;

public class UserManager {

	private List<String> users; // Lỗi: Danh sách chưa được khởi tạo (null)

	public void addUser(String user) {
		users.add(user); // Dòng gây lỗi NullPointerException
	}
}
```

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
	at UserManager.addUser(UserManager.java:7)
	at Main.main(Main.java:6)
```

**3. Nhiệm vụ**  
Hãy phân tích Stack Trace, xác định nguyên nhân gốc rễ của lỗi, giải thích vì sao lỗi xảy ra tại dòng `users.add(user)`, và đề xuất cách sửa an toàn nhất cho lớp `UserManager`.

**4. Ràng buộc**  
- Phải chỉ ra Root Cause một cách rõ ràng, không suy đoán mơ hồ.
- Cách sửa phải khởi tạo danh sách bằng `ArrayList`.
- Không được phá vỡ tính bao đóng (Encapsulation): thuộc tính vẫn phải là `private`.
- Nếu cần, hãy đề xuất cách thiết kế an toàn hơn như khởi tạo trong constructor và tránh để đối tượng ở trạng thái `null`.
- Giữ mã nguồn ngắn gọn, đúng chuẩn Java, và có thể chạy được.

**5. Định dạng đầu ra**  
Trả lời theo đúng thứ tự sau:
1. Phân tích lỗi dựa trên Stack Trace.
2. Nêu Root Cause.
3. Đề xuất cách sửa an toàn nhất.
4. Cung cấp mã Java hoàn chỉnh đã sửa trong một khối code markdown.

---

## Mã nguồn Java hoàn chỉnh và an toàn

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class UserManager {

	private final List<String> users;

	public UserManager() {
		this.users = new ArrayList<>();
	}

	public void addUser(String user) {
		if (user == null || user.isBlank()) {
			throw new IllegalArgumentException("User name must not be null or blank");
		}
		users.add(user);
	}

	public List<String> getUsers() {
		return Collections.unmodifiableList(users);
	}
}

class Main {
	public static void main(String[] args) {
		UserManager userManager = new UserManager();
		userManager.addUser("Quy");
		System.out.println(userManager.getUsers());
	}
}
```
