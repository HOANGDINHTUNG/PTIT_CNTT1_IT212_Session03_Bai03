### BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

**1. Phân tích lý do thất bại của prompt thô "Code này có chạy được không?":**

- **Thiếu Role:** Khi không được gán đóng vai Chuyên gia hoặc QA/Tester, AI sẽ hoạt động ở vai trò ngầm định (General Assistant) và tập trung vào việc đọc "Cú pháp" (Syntax) thay vì "Đọc hiểu nghiệp vụ" (Semantic/Logic).
- **Hành vi đáp ứng bề mặt:** Câu hỏi "có chạy được không?" quá đóng và hời hợt. AI sẽ trả lời "Có" vì code Java hoàn toàn không sai bất cứ lỗi biên dịch nào. Vòng lặp `for-each` vẫn hoạt động và tính phép toán chia hết cho kích thước mảng.
- **Không yêu cầu Code Tracing:** Prompt không buộc AI phải Trace qua các kịch bản đầu vào (Edge Cases). Hậu quả là AI bỏ qua luôn rủi ro: Nếu `numbers` là null -> `NullPointerException` tại vòng `for`. Nếu `numbers.isEmpty()` -> `numbers.size() == 0`, phép chia biến thành `0 / 0`, có thể bốc lỗi `ArithmeticException` với integer hoặc trả về `NaN` làm hỏng hệ thống ở module khác tính toán số liệu.

---

**2. Nội dung Prompt tối ưu mới:**

> Hãy đóng vai là một Chuyên gia Kiểm thử tự động và Đảm bảo chất lượng phần mềm (Senior QA/Tester) chuyên rà soát các lỗ hổng thời gian thực cho hạ tầng Backend Java.
>
> Nhiệm vụ của bạn là kiểm tra (Code Tracing) đoạn mã nguồn hàm tính giá trị trung bình sau đây. Xin lưu ý đoạn code này được viết bởi một tập sự mới và tôi nghi ngờ nó chứa các lỗi nghiêm trọng (Fatal Errors) với các dữ liệu ngoại lệ:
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
>
> **Ràng buộc xử lý:**
>
> 1. Phân tích chi tiết rủi ro khi danh sách đầu vào bị trống `isEmpty()` hoặc biến truyền vào bị `null`.
> 2. Hãy tái cấu trúc lại đoạn mã trên, viết lại hàm tính toán sao cho nó ném ra lỗi `IllegalArgumentException` một cách có ngữ nghĩa nếu dữ liệu rơi vào các trường hợp biên phi logic, thay vì để sập chương trình âm thầm.
> 3. Viết thêm một bộ kiểm thử bằng cách sử dụng `JUnit 5` test case để chứng minh đoạn code bạn viết lại đã bịt được toàn bộ mâu thuẫn biên (bắt các Exception mà bạn ném ra và assert kết quả trả về của các dữ liệu chuẩn).
>
> **Định dạng trả về:**
> Hãy để kết quả trả lời dưới dạng khối mã Code Markdown Java sạch (Clean code) kèm theo chú thích bình luận tiếng Việt đi kèm trong code.

---

**3. Phản hồi mổ phỏng từ AI (Mã Code Fix + JUnit test):**

Chào anh, trên cương vị của một Tester/QA, em xác nhận lỗ hổng cực kỳ nghiêm trọng trong code là khi list truyền vào bị null (sẽ bốc `NullPointerException` tại dòng for) và khi mảng bằng rỗng trả về kích cỡ 0 sẽ sinh ra giá trị vô định. Em xin cung cấp bản code sửa chữa và kịch bản test case an toàn phòng ngừa như sau:

**Mã nguồn Hàm tính toán đã Fix lỗi:**

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {
        // Cần rào ngay trường hợp null hoặc empty array từ ngay bước sơ khởi
        if (numbers == null || numbers.isEmpty()) {
            throw new IllegalArgumentException("Dữ liệu danh sách không được phép trống hoặc mang giá trị null.");
        }

        double sum = 0; // Sử dụng double luôn cho thân thiện với phép chia động

        for (Integer num : numbers) {
            // Đề phòng hacker hoặc dữ liệu thô nhét phần tử null vào trong list
            if (num != null) {
                sum += num;
            }
        }

        return sum / numbers.size();
    }
}
```

**Mã nguồn JUnit 5 Test Case bao phủ toàn diện:**

```java
import org.junit.jupiter.api.Test;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;

public class AverageCalculatorTest {

    @Test
    public void testCalculateAverage_SuccessFlow() {
        // Kiểm thử luồng thành công Happy Path
        List<Integer> numbers = Arrays.asList(10, 20, 30);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(20.0, result, "Giá trị trung bình phải bằng 20.0");
    }

    @Test
    public void testCalculateAverage_WithEmptyList_ThrowsException() {
        // Kiểm thử trường hợp biên rỗng
        List<Integer> emptyList = Collections.emptyList();

        IllegalArgumentException exception = assertThrows(
            IllegalArgumentException.class,
            () -> AverageCalculator.calculateAverage(emptyList)
        );
        assertEquals("Dữ liệu danh sách không được phép trống hoặc mang giá trị null.", exception.getMessage());
    }

    @Test
    public void testCalculateAverage_WithNullPointer_ThrowsException() {
        // Kiểm thử trường hợp nhận thẳng giá trị null
        IllegalArgumentException exception = assertThrows(
            IllegalArgumentException.class,
            () -> AverageCalculator.calculateAverage(null)
        );
        assertEquals("Dữ liệu danh sách không được phép trống hoặc mang giá trị null.", exception.getMessage());
    }

    @Test
    public void testCalculateAverage_WithNullElementsInside_SkipsSafely() {
        // Kiểm tra xem hệ thống có tảng lờ đi dữ liệu rác (null items) bên trong hay bị chết
        List<Integer> dirtyList = Arrays.asList(40, null, 10);
        double result = AverageCalculator.calculateAverage(dirtyList);

        // Code chỉ chia cho side = 3 nhưng tổng là 50 -> 50 / 3
        assertEquals(50.0 / 3, result, 0.0001, "Phải tảng lờ giá trị null và cộng chuẩn giá trị các điểm");
    }
}
```

Đoạn code trên đã bao quát toàn bộ logic và khỏa lấp hoàn toàn rủi ro Edge Cases tiềm ẩn của mã khởi thủy.
