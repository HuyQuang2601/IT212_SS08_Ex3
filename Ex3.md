# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt  
## Tái cấu trúc/Tối ưu mã nguồn cũ theo Clean Code

---

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

Mã nguồn ban đầu:

```java
import java.io.*;
import java.util.*;

public class ReportGenerator {

    public void gen(String f, String out) throws Exception {

        BufferedReader r = new BufferedReader(new FileReader(f));

        String l;

        double t = 0;

        List<String> list = new ArrayList<>();

        while ((l = r.readLine()) != null) {

            String[] p = l.split(",");

            if (p[2].equals("COMPLETED")) {

                double amt = Double.parseDouble(p[1]);

                if (amt > 100) {

                    t += amt;

                    list.add(p[0]);

                }

            }

        }

        r.close();

        PrintWriter w = new PrintWriter(new FileWriter(out));

        w.println("Total: " + t);

        for (String id : list) {

            w.println("Order ID: " + id);

        }

        w.close();

        System.out.println("Done processing " + f);

    }

}
```

### Các lỗi Clean Code chính

#### 1. Đặt tên biến và tên hàm không rõ nghĩa

Các tên như `gen`, `f`, `out`, `r`, `l`, `t`, `p`, `amt`, `list` quá ngắn và khó hiểu.

Ví dụ:

```java
public void gen(String f, String out)
```

Người đọc không biết `gen` là viết tắt của gì, `f` là file gì, `out` là đầu ra kiểu gì. Trong mã nguồn doanh nghiệp, tên biến và tên hàm cần thể hiện rõ mục đích sử dụng.

Tên tốt hơn:

```java
public void generateReport(String inputFilePath, String outputFilePath)
```

---

#### 2. Vi phạm Single Responsibility Principle

Class `ReportGenerator` đang làm quá nhiều nhiệm vụ cùng lúc:

- Đọc file đầu vào.
- Parse dữ liệu đơn hàng.
- Kiểm tra trạng thái đơn hàng.
- Tính tổng tiền.
- Lưu danh sách mã đơn hàng.
- Ghi file báo cáo.
- In log ra console.

Một class hoặc method tốt nên tập trung vào một trách nhiệm chính. Code hiện tại khó mở rộng, khó test và khó bảo trì.

---

#### 3. Không xử lý ngoại lệ an toàn

Method đang khai báo:

```java
throws Exception
```

Đây là cách xử lý quá chung chung. Nếu lỗi xảy ra, chương trình có thể bị sập mà không biết rõ nguyên nhân.

Các lỗi có thể xảy ra:

- `IOException` khi đọc/ghi file.
- `NumberFormatException` khi parse số tiền.
- `ArrayIndexOutOfBoundsException` nếu dòng dữ liệu thiếu cột.
- `NullPointerException` nếu dữ liệu null.
- Lỗi dòng rỗng hoặc sai định dạng CSV.

---

#### 4. Không đóng tài nguyên an toàn

Code đang đóng file thủ công:

```java
r.close();
w.close();
```

Nếu lỗi xảy ra trước khi gọi `close()`, tài nguyên có thể không được giải phóng. Cách tốt hơn là dùng `try-with-resources`.

---

#### 5. Dữ liệu đầu vào không được kiểm tra

Code không kiểm tra:

- Đường dẫn file đầu vào có null hoặc rỗng không.
- Đường dẫn file đầu ra có null hoặc rỗng không.
- Dòng dữ liệu có đủ số cột không.
- Trạng thái đơn hàng có null không.
- Số tiền có parse được không.

---

#### 6. Vòng điều kiện lồng nhau làm code khó đọc

Code có nhiều tầng điều kiện:

```java
if (p[2].equals("COMPLETED")) {
    double amt = Double.parseDouble(p[1]);
    if (amt > 100) {
        t += amt;
        list.add(p[0]);
    }
}
```

Có thể giảm độ lồng bằng cách tách method hoặc dùng guard clause.

---

#### 7. Hardcode giá trị nghiệp vụ

Giá trị sau bị hardcode trực tiếp trong code:

```java
"COMPLETED"
100
"Total: "
"Order ID: "
```

Nếu nghiệp vụ thay đổi, phải sửa trực tiếp trong code. Cách tốt hơn là đưa các giá trị này thành constant hoặc truyền động qua tham số cấu hình.

---

#### 8. Sử dụng `System.out.println()` thay vì logging

Dòng:

```java
System.out.println("Done processing " + f);
```

không phù hợp với ứng dụng doanh nghiệp. Nên dùng logging framework như SLF4J. Với Lombok có thể dùng `@Slf4j`.

---

## 2. Chuỗi Prompt Cải tiến đầu ra nâng cao gồm 3 vòng

---

## Vòng 1: Robustness

### Mục tiêu

Yêu cầu AI cải thiện độ an toàn của code, bổ sung kiểm tra dữ liệu đầu vào và xử lý ngoại lệ để chương trình không bị sập khi gặp dòng dữ liệu lỗi.

### Prompt vòng 1

```markdown
Bạn hãy đóng vai trò là Java Backend Developer có kinh nghiệm xử lý mã nguồn cũ.

Tôi có class `ReportGenerator` dùng để đọc file đơn hàng dạng CSV, tính tổng tiền các đơn hàng có trạng thái `COMPLETED` và số tiền lớn hơn 100, sau đó ghi báo cáo ra file.

Mã nguồn hiện tại:

```java
import java.io.*;
import java.util.*;

public class ReportGenerator {

    public void gen(String f, String out) throws Exception {

        BufferedReader r = new BufferedReader(new FileReader(f));

        String l;

        double t = 0;

        List<String> list = new ArrayList<>();

        while ((l = r.readLine()) != null) {

            String[] p = l.split(",");

            if (p[2].equals("COMPLETED")) {

                double amt = Double.parseDouble(p[1]);

                if (amt > 100) {

                    t += amt;

                    list.add(p[0]);

                }

            }

        }

        r.close();

        PrintWriter w = new PrintWriter(new FileWriter(out));

        w.println("Total: " + t);

        for (String id : list) {

            w.println("Order ID: " + id);

        }

        w.close();

        System.out.println("Done processing " + f);

    }

}
```

Yêu cầu cải tiến ở vòng 1:
1. Bổ sung kiểm tra `null` và chuỗi rỗng cho đường dẫn file đầu vào và đầu ra.
2. Dùng `try-with-resources` để đóng `BufferedReader` và `PrintWriter` an toàn.
3. Xử lý `IOException` khi đọc/ghi file.
4. Xử lý `NumberFormatException` khi số tiền không hợp lệ.
5. Nếu một dòng CSV bị lỗi định dạng hoặc thiếu cột, hãy bỏ qua dòng đó thay vì làm sập toàn bộ chương trình.
6. Không cần tách class ở vòng này, chỉ tập trung vào robustness.
7. Trả về mã Java đã cải tiến và giải thích ngắn gọn các thay đổi.
```

---

## Vòng 2: Clean Code & SRP

### Mục tiêu

Yêu cầu AI tái cấu trúc code theo Clean Code, tách trách nhiệm rõ ràng và đặt tên biến dễ hiểu.

### Prompt vòng 2

```markdown
Dựa trên phiên bản đã cải tiến robustness ở vòng 1, hãy tiếp tục refactor code theo chuẩn Clean Code và nguyên tắc Single Responsibility Principle.

Yêu cầu cải tiến ở vòng 2:
1. Đổi tên method `gen` thành `generateReport`.
2. Đổi tên các biến viết tắt như `f`, `out`, `r`, `l`, `t`, `p`, `amt`, `list` thành tên rõ nghĩa theo quy ước camelCase.
3. Tách logic thành các method hoặc class riêng biệt với trách nhiệm đơn nhất:
   - Đọc file đơn hàng.
   - Parse từng dòng CSV thành object dữ liệu.
   - Lọc đơn hàng hợp lệ.
   - Tính tổng tiền.
   - Ghi file báo cáo.
4. Tạo class/domain object phù hợp, ví dụ `OrderRecord` và `ReportResult`.
5. Giảm if-else lồng nhau bằng guard clause hoặc method riêng.
6. Mã nguồn cần dễ đọc, dễ unit test, dễ mở rộng.
7. Vẫn giữ hành vi nghiệp vụ:
   - Chỉ lấy đơn hàng có trạng thái `COMPLETED`.
   - Chỉ tính đơn hàng có amount lớn hơn ngưỡng tối thiểu.
   - Dòng lỗi bị bỏ qua, không làm sập chương trình.
8. Trả về mã Java hoàn chỉnh sau refactor và giải thích vì sao code mới tuân thủ SRP tốt hơn.
```

---

## Vòng 3: Logging & Context Tuning

### Mục tiêu

Yêu cầu AI hoàn thiện mã nguồn theo chuẩn doanh nghiệp hơn, dùng Lombok `@Slf4j`, loại bỏ `System.out.println()` và trích xuất hardcode.

### Prompt vòng 3

```markdown
Tiếp tục tối ưu phiên bản ở vòng 2 để đạt chuẩn mã nguồn doanh nghiệp trong dự án Spring Boot.

Yêu cầu cải tiến ở vòng 3:
1. Tích hợp Lombok và annotation `@Slf4j`.
2. Thay toàn bộ `System.out.println()` bằng logging phù hợp:
   - `log.info()` khi bắt đầu và hoàn thành xử lý.
   - `log.warn()` khi bỏ qua dòng CSV lỗi.
   - `log.error()` khi xảy ra lỗi đọc/ghi file nghiêm trọng.
3. Trích xuất các giá trị hardcode ra constant hoặc truyền động qua constructor/tham số:
   - Trạng thái đơn hàng hợp lệ: `COMPLETED`.
   - Ngưỡng số tiền tối thiểu: `100`.
   - Prefix dòng tổng tiền: `Total:`.
   - Prefix dòng mã đơn hàng: `Order ID:`.
4. Không hardcode đường dẫn file trong class. Đường dẫn input/output phải được truyền vào method `generateReport`.
5. Giữ tính đóng gói OOP, không public dữ liệu nội bộ nếu không cần thiết.
6. Mã nguồn cuối cùng cần bao gồm các class:
   - `ReportGenerator`
   - `OrderRecord`
   - `ReportResult`
7. Trả về mã Java hoàn chỉnh nằm trong một khối code markdown và giải thích ngắn gọn các điểm đã tối ưu.
```

---

## 3. Mã nguồn Java hoàn chỉnh sau tối ưu do AI sinh ra

```markdown
```java
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.math.BigDecimal;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Optional;

@Slf4j
public class ReportGenerator {

    private static final String DEFAULT_COMPLETED_STATUS = "COMPLETED";
    private static final BigDecimal DEFAULT_MINIMUM_AMOUNT = BigDecimal.valueOf(100);
    private static final String DEFAULT_TOTAL_PREFIX = "Total: ";
    private static final String DEFAULT_ORDER_ID_PREFIX = "Order ID: ";

    private final String completedStatus;
    private final BigDecimal minimumAmount;
    private final String totalPrefix;
    private final String orderIdPrefix;

    public ReportGenerator() {
        this(
                DEFAULT_COMPLETED_STATUS,
                DEFAULT_MINIMUM_AMOUNT,
                DEFAULT_TOTAL_PREFIX,
                DEFAULT_ORDER_ID_PREFIX
        );
    }

    public ReportGenerator(
            String completedStatus,
            BigDecimal minimumAmount,
            String totalPrefix,
            String orderIdPrefix
    ) {
        this.completedStatus = validateText(completedStatus, "completedStatus");
        this.minimumAmount = validateMinimumAmount(minimumAmount);
        this.totalPrefix = validateText(totalPrefix, "totalPrefix");
        this.orderIdPrefix = validateText(orderIdPrefix, "orderIdPrefix");
    }

    public void generateReport(String inputFilePath, String outputFilePath) {
        Path inputPath = validatePath(inputFilePath, "inputFilePath");
        Path outputPath = validatePath(outputFilePath, "outputFilePath");

        log.info("Start generating report from input file: {}", inputPath);

        try {
            List<OrderRecord> orderRecords = readOrderRecords(inputPath);
            ReportResult reportResult = calculateReport(orderRecords);
            writeReport(outputPath, reportResult);

            log.info("Report generated successfully. Input file: {}, Output file: {}",
                    inputPath, outputPath);
        } catch (IOException exception) {
            log.error("Failed to generate report. Input file: {}, Output file: {}",
                    inputPath, outputPath, exception);
        }
    }

    private List<OrderRecord> readOrderRecords(Path inputPath) throws IOException {
        List<OrderRecord> orderRecords = new ArrayList<>();

        try (BufferedReader reader = Files.newBufferedReader(inputPath)) {
            String line;
            int lineNumber = 0;

            while ((line = reader.readLine()) != null) {
                lineNumber++;

                Optional<OrderRecord> orderRecord = parseOrderRecord(line, lineNumber);
                orderRecord.ifPresent(orderRecords::add);
            }
        }

        return orderRecords;
    }

    private Optional<OrderRecord> parseOrderRecord(String line, int lineNumber) {
        if (line == null || line.isBlank()) {
            log.warn("Skipping blank line at line number {}", lineNumber);
            return Optional.empty();
        }

        String[] columns = line.split(",");

        if (columns.length < 3) {
            log.warn("Skipping invalid CSV line at line number {}. Reason: expected at least 3 columns. Line: {}",
                    lineNumber, line);
            return Optional.empty();
        }

        String orderId = columns[0].trim();
        String amountText = columns[1].trim();
        String status = columns[2].trim();

        if (orderId.isBlank()) {
            log.warn("Skipping line at line number {}. Reason: orderId is blank. Line: {}",
                    lineNumber, line);
            return Optional.empty();
        }

        try {
            BigDecimal amount = new BigDecimal(amountText);
            return Optional.of(new OrderRecord(orderId, amount, status));
        } catch (NumberFormatException exception) {
            log.warn("Skipping line at line number {}. Reason: invalid amount '{}'. Line: {}",
                    lineNumber, amountText, line);
            return Optional.empty();
        }
    }

    private ReportResult calculateReport(List<OrderRecord> orderRecords) {
        BigDecimal totalAmount = BigDecimal.ZERO;
        List<String> completedOrderIds = new ArrayList<>();

        for (OrderRecord orderRecord : orderRecords) {
            if (!isEligibleOrder(orderRecord)) {
                continue;
            }

            totalAmount = totalAmount.add(orderRecord.getAmount());
            completedOrderIds.add(orderRecord.getOrderId());
        }

        return new ReportResult(totalAmount, completedOrderIds);
    }

    private boolean isEligibleOrder(OrderRecord orderRecord) {
        return completedStatus.equals(orderRecord.getStatus())
                && orderRecord.getAmount().compareTo(minimumAmount) > 0;
    }

    private void writeReport(Path outputPath, ReportResult reportResult) throws IOException {
        try (BufferedWriter writer = Files.newBufferedWriter(outputPath)) {
            writer.write(totalPrefix + reportResult.getTotalAmount());
            writer.newLine();

            for (String orderId : reportResult.getOrderIds()) {
                writer.write(orderIdPrefix + orderId);
                writer.newLine();
            }
        }
    }

    private Path validatePath(String filePath, String fieldName) {
        if (filePath == null || filePath.isBlank()) {
            throw new IllegalArgumentException(fieldName + " must not be null or blank");
        }

        return Path.of(filePath);
    }

    private static String validateText(String value, String fieldName) {
        if (value == null || value.isBlank()) {
            throw new IllegalArgumentException(fieldName + " must not be null or blank");
        }

        return value;
    }

    private static BigDecimal validateMinimumAmount(BigDecimal minimumAmount) {
        if (minimumAmount == null || minimumAmount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("minimumAmount must not be null or negative");
        }

        return minimumAmount;
    }
}

class OrderRecord {

    private final String orderId;
    private final BigDecimal amount;
    private final String status;

    public OrderRecord(String orderId, BigDecimal amount, String status) {
        this.orderId = orderId;
        this.amount = amount;
        this.status = status;
    }

    public String getOrderId() {
        return orderId;
    }

    public BigDecimal getAmount() {
        return amount;
    }

    public String getStatus() {
        return status;
    }
}

class ReportResult {

    private final BigDecimal totalAmount;
    private final List<String> orderIds;

    public ReportResult(BigDecimal totalAmount, List<String> orderIds) {
        this.totalAmount = totalAmount;
        this.orderIds = new ArrayList<>(orderIds);
    }

    public BigDecimal getTotalAmount() {
        return totalAmount;
    }

    public List<String> getOrderIds() {
        return Collections.unmodifiableList(orderIds);
    }
}
```
```

---

## 4. Giải thích mã nguồn sau tối ưu

Mã nguồn sau tối ưu đã cải thiện các vấn đề chính của phiên bản cũ.

Thứ nhất, code đã đổi tên method và biến rõ nghĩa hơn. Method `gen` được đổi thành `generateReport`, biến `f` thành `inputFilePath`, biến `out` thành `outputFilePath`, biến `t` thành `totalAmount`. Điều này giúp code dễ đọc và dễ bảo trì hơn.

Thứ hai, class đã được tách logic theo từng nhiệm vụ riêng:

- `readOrderRecords()` chịu trách nhiệm đọc file.
- `parseOrderRecord()` chịu trách nhiệm parse từng dòng CSV.
- `calculateReport()` chịu trách nhiệm tính toán báo cáo.
- `writeReport()` chịu trách nhiệm ghi file.
- `isEligibleOrder()` chịu trách nhiệm kiểm tra điều kiện nghiệp vụ.

Cách tách này giúp code tuân thủ tốt hơn nguyên tắc Single Responsibility Principle.

Thứ ba, code đã xử lý dữ liệu lỗi an toàn hơn. Nếu một dòng CSV bị rỗng, thiếu cột hoặc có số tiền sai định dạng, chương trình sẽ ghi log cảnh báo và bỏ qua dòng đó thay vì làm sập toàn bộ luồng xử lý.

Thứ tư, code đã dùng `try-with-resources` khi đọc và ghi file, giúp tự động đóng tài nguyên sau khi xử lý xong.

Thứ năm, code đã thay `System.out.println()` bằng Lombok `@Slf4j`, phù hợp hơn với chuẩn dự án Spring Boot hoặc Java doanh nghiệp.

Thứ sáu, các giá trị hardcode như `COMPLETED`, `100`, `Total:` và `Order ID:` đã được đưa thành constant mặc định và có thể truyền động thông qua constructor. Điều này giúp class linh hoạt hơn khi nghiệp vụ thay đổi.

Thứ bảy, code sử dụng `BigDecimal` thay vì `double` để xử lý số tiền, giúp tránh sai số khi tính toán tài chính.

Nhìn chung, phiên bản mới rõ ràng hơn, an toàn hơn, dễ test hơn và phù hợp hơn với tiêu chuẩn mã nguồn doanh nghiệp.
