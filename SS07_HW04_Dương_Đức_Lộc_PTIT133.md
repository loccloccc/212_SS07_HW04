# Đáp án lựa chọn: **B**

Phương án **B** là prompt tốt nhất vì nó mô tả rõ **vai trò (Role)**, **mục tiêu kiểm thử**, **framework kiểm thử**, **kỹ thuật kiểm thử (Parameterized Test)** và đặc biệt là **các trường hợp biên (Edge Cases)** cần bao phủ. Đây là những yếu tố quyết định chất lượng của test case.

---

# 1. Phân tích tại sao phương án B tối ưu nhất

## A. Xác định rõ vai trò chuyên môn

Prompt B bắt đầu bằng:

> "Hãy đóng vai trò là một chuyên gia kiểm thử phần mềm (Senior QA Engineer)"

Điều này giúp AI:

* Suy nghĩ theo góc nhìn kiểm thử
* Tập trung vào độ bao phủ (Coverage)
* Tìm các trường hợp biên dễ gây lỗi

Thay vì chỉ sinh một vài test case đơn giản.

---

## B. Chỉ định rõ công nghệ kiểm thử

Prompt yêu cầu:

```java
JUnit 5
Assertions
```

và:

```java
@ParameterizedTest
@ValueSource
```

Nhờ đó AI không bị suy đoán giữa:

* JUnit 4
* JUnit 5
* TestNG
* Spock

---

## C. Bao phủ đầy đủ Edge Cases

Đây là điểm mạnh nhất của phương án B.

Prompt đã liệt kê rõ:

### Null

```java
null
```

### Chuỗi rỗng

```java
""
```

### Khoảng trắng

```java
" "
```

### Độ dài biên

```java
7 ký tự
8 ký tự
20 ký tự
21 ký tự
```

### Thiếu từng thành phần

* Thiếu chữ hoa
* Thiếu chữ thường
* Thiếu số
* Thiếu ký tự đặc biệt

Điều này giúp AI tạo test theo tư duy:

```text
Boundary Value Analysis
+
Negative Testing
+
Equivalence Partitioning
```

là các kỹ thuật kiểm thử chuẩn.

---

## D. Chỉ định định dạng đầu ra

Prompt yêu cầu:

> Mã nguồn Java JUnit 5 hoàn chỉnh kèm giải thích tiếng Việt

=> Kết quả nhất quán và dễ sử dụng.

---

# 2. Phân tích theo kỹ năng đặt Prompt kiểm thử logic

## Input

Prompt B mô tả rõ:

```text
PasswordValidator
```

và quy tắc nghiệp vụ.

---

## Testing Constraints

Prompt quy định:

```java
@ParameterizedTest
```

giúp giảm lặp code.

---

## Edge Coverage

Prompt yêu cầu kiểm thử:

```text
Boundary Values
Invalid Inputs
Missing Components
```

---

## Output

Prompt yêu cầu:

```text
Java source code hoàn chỉnh
```

---

## Verification Thinking

Prompt khiến AI suy nghĩ như QA:

```text
Không chỉ test đúng
Mà còn test sai
Và test biên
```

Đây là dấu hiệu của một prompt kiểm thử chất lượng cao.

---

# 3. Lý do loại trừ các phương án còn lại

## Loại A

Prompt:

```text
Hãy viết unit test cho class PasswordValidator của tôi, test các trường hợp mật khẩu hợp lệ và không hợp lệ.
```

### Nhược điểm

Quá mơ hồ.

Không quy định:

* JUnit phiên bản nào
* Có dùng Parameterized Test hay không
* Có test biên hay không

AI thường chỉ sinh:

```java
validPassword()
invalidPassword()
```

=> Coverage thấp.

---

### Ví dụ lỗi thường gặp

AI có thể bỏ sót:

```java
null
```

hoặc:

```java
21 ký tự
```

hoặc:

```java
chứa khoảng trắng
```

---

## Loại C

Prompt:

```text
Hãy viết lại hàm PasswordValidator sử dụng regex ngắn hơn để tôi không phải viết unit test.
```

### Nhược điểm

Hoàn toàn sai mục tiêu.

Bài toán yêu cầu:

```text
Viết unit test
```

C lại:

```text
Sửa code
```

---

### Nguy cơ

Regex ngắn hơn không đồng nghĩa:

```text
Ít bug hơn
```

Thậm chí còn cần nhiều test hơn.

---

### Vi phạm nguyên tắc QA

Không có phần mềm nào nên:

```text
Bỏ unit test vì code ngắn
```

---

# 4. Mã nguồn JUnit 5 Test Class sinh ra từ Prompt B

Giả sử lớp cần kiểm thử có API:

```java
public class PasswordValidator {
    public boolean isValid(String password)
}
```

---

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator =
            new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Password1@",
            "Strong#2024",
            "Abcdef1$",
            "ValidPass9%"
    })
    void shouldAcceptValidPasswords(String password) {
        assertTrue(validator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    void shouldRejectNullOrEmptyPassword(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            " ",
            "   ",
            "Password 1@"
    })
    void shouldRejectPasswordsContainingWhitespace(String password) {
        assertFalse(validator.isValid(password));
    }

    @Test
    void shouldRejectPasswordShorterThanEightCharacters() {
        assertFalse(
                validator.isValid("Ab1@xyz")
        ); // 7 ký tự
    }

    @Test
    void shouldAcceptPasswordWithEightCharacters() {
        assertTrue(
                validator.isValid("Abc1@def")
        ); // 8 ký tự
    }

    @Test
    void shouldAcceptPasswordWithTwentyCharacters() {
        assertTrue(
                validator.isValid("Abcd1234@Efgh5678$X")
        ); // 20 ký tự
    }

    @Test
    void shouldRejectPasswordLongerThanTwentyCharacters() {
        assertFalse(
                validator.isValid("Abcd1234@Efgh5678$XYZ")
        ); // 21 ký tự
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "password1@",
            "weakpass9#"
    })
    void shouldRejectPasswordWithoutUppercase(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD1@",
            "STRONG9#"
    })
    void shouldRejectPasswordWithoutLowercase(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@",
            "StrongPass#"
    })
    void shouldRejectPasswordWithoutDigit(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password123",
            "StrongPass9"
    })
    void shouldRejectPasswordWithoutSpecialCharacter(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "@@@@@@@@",
            "12345678",
            "ABCDEFGH",
            "abcdefgh"
    })
    void shouldRejectPasswordsMissingMultipleRequirements(
            String password
    ) {
        assertFalse(validator.isValid(password));
    }
}
```

## Độ bao phủ đạt được

Bộ test trên bao phủ:

| Trường hợp                     | Đã test |
| ------------------------------ | ------- |
| Password hợp lệ                | ✅       |
| Null                           | ✅       |
| Empty                          | ✅       |
| Khoảng trắng                   | ✅       |
| 7 ký tự                        | ✅       |
| 8 ký tự                        | ✅       |
| 20 ký tự                       | ✅       |
| 21 ký tự                       | ✅       |
| Thiếu chữ hoa                  | ✅       |
| Thiếu chữ thường               | ✅       |
| Thiếu số                       | ✅       |
| Thiếu ký tự đặc biệt           | ✅       |
| Thiếu nhiều điều kiện cùng lúc | ✅       |

=> Đây là bộ test có độ bao phủ biên (edge coverage) và kiểm thử logic cao, phù hợp với yêu cầu của phương án **B**.
