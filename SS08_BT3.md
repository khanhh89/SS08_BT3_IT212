# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code của mã thô ban đầu
Đoạn code của `LedgerBalanceCalculator` vướng phải những Anti-pattern và vi phạm Clean Code sau:
1. **Naming Conventions (Tên biến/hàm vô nghĩa):** Tên hàm `calc`, biến `list`, `a` rất tối nghĩa, không phản ánh được mục đích nghiệp vụ (nên đổi thành `calculateTotalBalance`, `accounts`, `account`).
2. **Arrow Anti-pattern (Lồng ghép if-else quá sâu):** Có tới 6-7 lớp `if` lồng nhau. Điều này làm độ phức tạp vòng đo (Cyclomatic Complexity) tăng cao, luồng thực thi khó theo dõi và cực kỳ khó viết Unit Test.
3. **Code Duplication (Lặp code):** Khối lệnh `if (a.getBalance() > 0) { total += a.getBalance(); }` bị viết lặp lại ở cả hai nhánh của điều kiện `activeOnly`.
4. **Thiếu cơ chế Logging:** Tính toán tài chính với danh sách lớn nhưng không hề có dòng log nào được ghi lại, gây khó khăn lớn khi cần audit, debug hoặc giám sát trên Production.

---

## 2. Chuỗi Prompt Cải tiến đầu ra nâng cao (Refinement Chain)

Dưới đây là 3 lượt Prompt liên tiếp dùng để tinh chỉnh dần đoạn mã:

**Lượt 1 (Robustness & Clean Code):**
```markdown
Đoạn code Java tính tổng số dư dưới đây đang vi phạm nghiêm trọng quy tắc Clean Code. Hãy thực hiện **Vòng 1 (Robustness & Clean Code)** để refactor nó:
1. Sử dụng kỹ thuật "Return Early" hoặc "Guard Clauses" để loại bỏ hoàn toàn cấu trúc `if-else` lồng nhau sâu (Arrow anti-pattern).
2. Đổi tên hàm, tên biến (ví dụ: `calc`, `list`, `a`) thành những tên rõ ràng, mang tính nghiệp vụ (ví dụ: `accounts`, `account`,...).
3. Xử lý triệt để việc lặp lại code ở bước cộng dồn `balance`.

[Dán đoạn mã nguồn LedgerBalanceCalculator gốc vào đây]
```

**Lượt 2 (Maintainability & OOP):**
```markdown
Rất tốt. Bây giờ hãy bước sang **Vòng 2 (Maintainability & OOP)** dựa trên kết quả vòng 1:
1. Thay thế vòng lặp `for` truyền thống bằng **Java 17 Stream API**. Tối ưu hóa chuỗi `filter` và `mapToDouble` sao cho code ngắn gọn, mang tính khai báo (Declarative) và dễ bảo trì nhất.
2. Giả định lớp này hoạt động trong môi trường Spring Boot, hãy bổ sung annotation `@Transactional(readOnly = true)` ở cấp độ class hoặc phương thức để tối ưu hoá hiệu năng truy vấn nếu danh sách accounts là lazy-loaded từ database.
```

**Lượt 3 (Logging & Context Tuning):**
```markdown
Tuyệt vời. Cuối cùng, để đạt chuẩn Production-ready, hãy thực hiện **Vòng 3 (Logging & Context Tuning)**:
1. Tích hợp thư viện Lombok bằng cách thêm annotation `@Slf4j` vào đầu class.
2. Trước khi return tổng số tiền, hãy ghi một dòng log ở cấp độ `log.info`. Dòng log cần báo cáo rõ: [Số lượng tài khoản hợp lệ đã được duyệt qua/tổng số tài khoản đầu vào] và [Tổng số tiền tính được]. Ví dụ: "Đã tính toán thành công. Tổng số dư của 15/20 tài khoản thuộc chi nhánh HN là: 15000.0".
Lưu ý: Để log chính xác số tài khoản hợp lệ khi dùng Stream API, bạn có thể cần khéo léo kết hợp hoặc điều chỉnh lại cấu trúc Stream một chút. Hãy cung cấp mã nguồn Java hoàn chỉnh cuối cùng.
```

---

## 3. Minh chứng chạy thực tế (AI Response Text Log - Lượt cuối cùng)

*Dưới đây là phản hồi của AI ở lượt thứ 3 (vòng cải tiến cuối cùng), chứa mã nguồn đạt chuẩn doanh nghiệp:*

**AI Response:**
Dưới đây là phiên bản mã nguồn hoàn chỉnh của `LedgerBalanceCalculator` sau 3 vòng cải tiến. Tôi đã sử dụng Stream API kết hợp với `@Slf4j` để log thông tin, đồng thời tối ưu logic đếm số tài khoản hợp lệ bằng cách áp dụng bộ lọc trước rồi mới thực hiện phép thống kê (hoặc có thể trích xuất ra một danh sách hợp lệ trước khi tính tổng nhằm phục vụ cho việc đếm size chính xác). 

Để tính toán chuẩn xác và log ra thông tin đầy đủ, chúng ta có thể lọc danh sách trước, sau đó vừa tính tổng vừa lấy số lượng (Count).

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;
import java.util.function.Predicate;

@Slf4j
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts, String targetBranch, boolean activeOnly) {
        // Guard clause: xử lý ngay lập tức nếu danh sách null hoặc rỗng
        if (accounts == null || accounts.isEmpty()) {
            log.info("Danh sách tài khoản đầu vào trống. Tổng số dư = 0.0");
            return 0.0;
        }

        // Xây dựng các điều kiện lọc (Predicates) rõ ràng, dễ bảo trì
        Predicate<Account> isNotNull = Objects::nonNull;
        Predicate<Account> belongsToBranch = acc -> acc.getBranch() != null && acc.getBranch().equals(targetBranch);
        Predicate<Account> isActiveIfRequired = acc -> !activeOnly || "ACTIVE".equals(acc.getStatus());
        Predicate<Account> hasPositiveBalance = acc -> acc.getBalance() > 0;

        // Lọc ra danh sách các tài khoản hợp lệ đáp ứng mọi điều kiện
        List<Account> validAccounts = accounts.stream()
                .filter(isNotNull)
                .filter(belongsToBranch)
                .filter(isActiveIfRequired)
                .filter(hasPositiveBalance)
                .toList(); // Java 16+ toList()

        // Tính tổng sử dụng Stream trên danh sách đã lọc
        double totalBalance = validAccounts.stream()
                .mapToDouble(Account::getBalance)
                .sum();

        // Ghi log báo cáo (Context Tuning)
        log.info("Đã tính toán thành công. Tổng số dư của {}/{} tài khoản hợp lệ thuộc chi nhánh '{}' là: {}",
                validAccounts.size(), accounts.size(), targetBranch, totalBalance);

        return totalBalance;
    }
}
```

**Những thay đổi cốt lõi đạt chuẩn Production:**
1. **Clean Code & Robustness:** Không còn bất kỳ cấu trúc `if-else` lồng nhau nào. Tên biến mang đúng ý nghĩa nghiệp vụ (`accounts`, `targetBranch`, `validAccounts`, `totalBalance`). Guard Clause trả về ngay khi `accounts` rỗng.
2. **Maintainability & OOP:** Sử dụng `Predicate` giúp tách bạch rõ ràng các rule nghiệp vụ, cực kỳ dễ đọc và sửa chữa (ví dụ: rule `hasPositiveBalance`). Tận dụng Stream API của Java 17 với `toList()` và `mapToDouble().sum()`. Annotation `@Transactional(readOnly = true)` được gắn để hỗ trợ performance trên Spring Boot.
3. **Logging:** Áp dụng `@Slf4j`, cung cấp log chi tiết về quy mô dữ liệu và kết quả nghiệp vụ, rất hữu ích cho hệ thống giám sát.
