# BÀI 3: ĐỌC HIỂU & DÒ LỖI QUA PROMPT (CODE TRACING & AI VERIFICATION)

## 1. Phân tích lý do thất bại của Prompt thô

Prompt _"Code này có chạy được không?"_ thất bại vì những lý do sau:

- **Thiếu vai trò (Role):** AI không được giao một vai trò cụ thể (như Tester hay Senior Developer). Do đó, nó có xu hướng phản hồi như một trình biên dịch (compiler) - chỉ kiểm tra cú pháp. Về mặt cú pháp, đoạn code hoàn toàn đúng, nên AI trả lời "chạy được" là hợp lý theo cách hiểu hẹp.
- **Thiếu bối cảnh và ràng buộc (Context & Constraints):** Prompt không yêu cầu AI phải kiểm tra các trường hợp biên (edge cases). AI sẽ giả định dữ liệu đầu vào là "lý tưởng" (danh sách có phần tử) mà bỏ qua các tình huống thực tế như `null` hoặc danh sách rỗng.
- **Mục tiêu quá chung chung (Goal):** Từ "chạy được" rất mơ hồ. Nó có thể nghĩa là "không lỗi biên dịch", "không crash" hoặc "trả về kết quả đúng nghiệp vụ". Sự thiếu rõ ràng này khiến AI chọn phương án trả lời ít tốn tài nguyên nhất.

---

## 2. Thiết kế Prompt tối ưu (Áp dụng cấu trúc 5 thành phần)

> **Role:** Hãy đóng vai là một Chuyên gia Kiểm thử phần mềm (QA Engineer) sắc bén, chuyên về Unit Testing và bảo mật mã nguồn Java.
>
> **Context:** Tôi có một hàm tính giá trị trung bình của danh sách số nguyên. Hàm này sẽ được tích hợp vào hệ thống tài chính, nơi mà độ tin cậy của dữ liệu đầu vào không được đảm bảo tuyệt đối.
>
> **Task:**
>
> 1. Hãy thực hiện "Code Tracing" để tìm ra các lỗi logic biên có thể gây sập chương trình (Runtime Exceptions).
> 2. Viết lại phiên bản Java an toàn hơn (Refactored code).
> 3. Cung cấp bộ test case bằng JUnit 5 để kiểm thử các trường hợp lỗi đã tìm thấy.
>
> **Constraint:** Phải xử lý triệt để lỗi chia cho 0 và lỗi con trỏ null. Đảm bảo mã nguồn tuân thủ Clean Code.
>
> **Format:** Trình bày kết quả theo thứ tự: Danh sách lỗi tìm được -> Code đã sửa -> JUnit Test Case.
>
> **Mã nguồn đầu vào:**
>
> ```java
> public class AverageCalculator {
>     public static double calculateAverage(List<Integer> numbers) {
>         int sum = 0;
>         for (int num : numbers) {
>             sum += num;
>         }
>         return (double) sum / numbers.size();
>     }
> }
> ```

---

## 3. Phản hồi từ AI (Kết quả chạy thử Prompt tối ưu)

Chào bạn, với tư cách là một QA Engineer, tôi đã phân tích mã nguồn của bạn và phát hiện các vấn đề nghiêm trọng sau:

### 3.1. Các lỗi logic phát hiện được

1.  **NullPointerException:** Nếu biến `numbers` truyền vào là `null`, lời gọi `numbers.size()` hoặc vòng lặp for-each sẽ gây crash ứng dụng ngay lập tức.
2.  **ArithmeticException (Division by zero):** Nếu `numbers` là một danh sách rỗng (`isEmpty()`), thì `numbers.size()` bằng 0. Phép chia `sum / 0` sẽ gây ra lỗi toán học.

### 3.2. Mã nguồn Java đã sửa lỗi (Refactored Code)

```java
import java.util.List;

public class AverageCalculator {

    /**
     * Tính giá trị trung bình một cách an toàn.
     * Trả về 0.0 nếu danh sách null hoặc rỗng.
     */
    public static double calculateAverage(List<Integer> numbers) {
        // Kiểm tra trường hợp null hoặc rỗng để tránh NPE và Division by zero
        if (numbers == null || numbers.isEmpty()) {
            return 0.0;
        }

        long sum = 0; // Sử dụng long để tránh tràn số (Integer Overflow) nếu list quá lớn
        for (Integer num : numbers) {
            if (num != null) { // Phòng trường hợp phần tử trong list bị null
                sum += num;
            }
        }

        return (double) sum / numbers.size();
    }
}
```

### 3.3. JUnit 5 Test Case

```java
import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.DisplayName;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

class AverageCalculatorTest {

    @Test
    @DisplayName("Test với danh sách hợp lệ")
    void testNormalCase() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 10);
        assertEquals(4.0, AverageCalculator.calculateAverage(numbers));
    }

    @Test
    @DisplayName("Test với danh sách null hoặc rỗng - Tránh crash")
    void testEdgeCases() {
        assertAll(
            () -> assertEquals(0.0, AverageCalculator.calculateAverage(null), "Nên trả về 0 khi null"),
            () -> assertEquals(0.0, AverageCalculator.calculateAverage(Collections.emptyList()), "Nên trả về 0 khi rỗng")
        );
    }
}
```
