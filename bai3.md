# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

## 1. Nguyên lý sinh lỗi ảo giác (Hallucination) của AI

Hiện tượng ảo giác xảy ra do một số nguyên nhân cốt lõi trong kiến trúc và cách thức huấn luyện của các mô hình ngôn ngữ lớn (LLM):

1.  **Cơ chế dự đoán token tiếp theo (Next-Token Prediction):** LLM không thực sự "hiểu" lập trình hay biên dịch mã nguồn như một máy tính. Chúng hoạt động dựa trên xác suất thống kê để tìm ra từ/ký tự tiếp theo phù hợp nhất với ngữ cảnh được cung cấp.
2.  **Sự mớm mồi và định kiến phản hồi (Prompt Bias/Compliance):** Khi prompt của lập trình viên khẳng định chắc chắn rằng *"hãy viết code sử dụng phương thức StringUtils.hasSpecialCharacters() của thư viện Apache Commons Lang"*, AI sẽ ưu tiên tối đa việc tuân thủ yêu cầu này để làm hài lòng người dùng. Nó giả định rằng thông tin người dùng đưa ra là đúng và cố gắng ghép nối các token liên quan đến tên hàm đó vào đoạn code đầu ra.
3.  **Thiếu cơ chế kiểm chứng thực tế (Lack of Grounding/Verification):** LLM khi tạo văn bản không chạy trình biên dịch (Compiler) hoặc tra cứu Javadoc của thư viện trong thời gian thực (trừ khi có công cụ hỗ trợ duyệt web/cơ sở dữ liệu được tích hợp sẵn). Do đó, nó "tự tin" bịa ra một phương thức trông rất hợp lý về mặt ngữ nghĩa tiếng Anh nhưng thực chất không hề tồn tại trong thư viện.

---

## 2. Prompt tối ưu mới thiết kế

```text
Hãy viết cho tôi một hàm Java để kiểm tra xem một chuỗi văn bản đầu vào (String) có chứa ký tự đặc biệt hay không. 
Yêu cầu cụ thể:
1. Sử dụng các API chính thống, đã được kiểm chứng và thực sự tồn tại trong thư viện chuẩn của Java (Java Standard Library) hoặc lớp StringUtils của thư viện Apache Commons Lang (phiên bản mới nhất).
2. Tuyệt đối không tự bịa ra các phương thức không tồn tại.
3. Yêu cầu giải thích rõ ràng cơ chế hoạt động của đoạn code, dẫn nguồn tài liệu hoặc giải thích tên phương thức/regex được sử dụng để chứng minh tính xác thực và tồn tại của giải pháp.
```

---

## 3. Đoạn mã nguồn Java do AI sinh ra sau khi chạy thử prompt mới

Dưới đây là mã nguồn Java sử dụng biểu thức chính quy (Regular Expression) từ thư viện chuẩn Java để kiểm tra ký tự đặc biệt một cách chính xác và an toàn:

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class CharacterValidator {

    /**
     * Kiểm tra xem chuỗi đầu vào có chứa ký tự đặc biệt hay không.
     * Định nghĩa ký tự đặc biệt: Bất kỳ ký tự nào không phải chữ cái (a-z, A-Z) và không phải chữ số (0-9).
     *
     * @param input Chuỗi văn bản cần kiểm tra
     * @return true nếu chuỗi chứa ký tự đặc biệt, ngược lại trả về false.
     */
    public static boolean hasSpecialCharacters(String input) {
        if (input == null || input.isEmpty()) {
            return false;
        }

        // Định nghĩa biểu thức chính quy (Regex):
        // [^a-zA-Z0-9] nghĩa là phủ định của tập hợp chữ cái và chữ số.
        // Bất kỳ ký tự nào nằm ngoài tập hợp này sẽ được coi là ký tự đặc biệt (bao gồm cả khoảng trắng, dấu câu, ký hiệu...).
        // Nếu bạn muốn cho phép khoảng trắng, bạn có thể thay đổi regex thành "[^a-zA-Z0-9\\s]"
        Pattern pattern = Pattern.compile("[^a-zA-Z0-9]");
        Matcher matcher = pattern.matcher(input);

        // find() trả về true nếu tìm thấy ít nhất một ký tự khớp với regex
        return matcher.find();
    }

    public static void main(String[] args) {
        // Kiểm thử các trường hợp
        String test1 = "HelloWorld123";
        String test2 = "Hello@World!";
        String test3 = "Hello World"; // Khoảng trắng cũng là ký tự đặc biệt theo regex trên

        System.out.println("test1 chứa ký tự đặc biệt? " + hasSpecialCharacters(test1)); // false
        System.out.println("test2 chứa ký tự đặc biệt? " + hasSpecialCharacters(test2)); // true
        System.out.println("test3 chứa ký tự đặc biệt? " + hasSpecialCharacters(test3)); // true
    }
}
```

### Giải thích giải pháp & Dẫn nguồn tài liệu chứng minh:
*   **Thư viện chuẩn Java (`java.util.regex`):** Lớp `Pattern` và `Matcher` là một phần cốt lõi của JDK từ phiên bản 1.4, đảm bảo chạy độc lập không phụ thuộc thư viện ngoài và cực kỳ ổn định. Tài liệu tham khảo chính thức tại Oracle Javadoc: [Pattern Java Class](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html).
*   **Giải pháp thay thế với Apache Commons Lang:** Nếu muốn dùng thư viện này, phương thức đúng và tồn tại thực tế là `StringUtils.containsAny(CharSequence cs, CharsetChars...)` hoặc kết hợp với `CharUtils`. Không tồn tại bất kỳ hàm nào tên là `hasSpecialCharacters()` trong Javadoc chính thức của Apache Commons Lang StringUtils: [Apache Commons Lang StringUtils Javadoc](https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/StringUtils.html).
