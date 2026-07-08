# BÀI TẬP SESSION 08 - BÀI 3: THỰC HÀNH REFACTOR CLEAN CODE - REFINEMENT PROCESS

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Công Thanh
- **Mã sinh viên:** N24DTCN079
- **Lớp:** Đảm bảo chất lượng phần mềm - PTIT

---

## 1. Phân tích các điểm vi phạm Clean Code của đoạn mã thô ban đầu

Đoạn mã của lớp `LedgerBalanceCalculator` ban đầu vi phạm nghiêm trọng các quy tắc thiết kế mã nguồn sạch:

1. **Vòng lặp và điều kiện lồng nhau quá sâu (Deep Nesting / Arrow Anti-pattern):**
   - *Lỗ hổng:* Có tới 6 mức lồng nhau liên tiếp của các câu lệnh `if` (`if list != null -> for -> if a != null -> if branch matches -> if activeOnly -> if status matches -> if balance > 0`). Cấu trúc này tạo thành hình mũi tên hướng sang phải (Arrow Anti-pattern), cực kỳ khó đọc, khó debug và kiểm thử.

2. **Tên phương thức và tên biến viết tắt vô nghĩa:**
   - Tên phương thức `calc` viết tắt (nên đặt là `calculateTotalBalance`).
   - Các biến viết tắt như `list` (nên dùng `accounts`), `a` (nên dùng `account`), `total` (tốt nhưng có thể rõ nghĩa hơn là `totalBalance`).

3. **Trùng lặp logic (Code Duplication):**
   - Đoạn logic cộng số dư `if (a.getBalance() > 0) { total += a.getBalance(); }` xuất hiện lặp lại ở cả hai nhánh của `activeOnly` (khi `activeOnly = true` và `activeOnly = false`).

4. **Sử dụng kiểu dữ liệu `double` cho tiền tệ:**
   - Sử dụng kiểu dữ liệu `double` cho số dư tài khoản (`a.getBalance()`) gây ra nguy cơ sai số làm tròn khi thực hiện cộng tích lũy, tối kỵ trong tính toán sổ cái ngân hàng.

5. **Thiếu hoàn toàn Logging và Exception Handling:**
   - Không có cơ chế log thông tin quá trình duyệt qua danh sách hay cảnh báo khi gặp tài khoản bị lỗi dữ liệu (ví dụ số dư âm, hoặc thuộc tính bị null).

---

## 2. Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến

### Vòng 1: Cải thiện tính vững chắc & Mã nguồn sạch (Robustness & Clean Code)
```text
Hãy đóng vai trò là một Java Tech Lead. Nhiệm vụ của bạn là tối ưu tính vững chắc và làm sạch mã nguồn cho lớp `LedgerBalanceCalculator` dưới đây:

Mã nguồn ban đầu:
public class LedgerBalanceCalculator {
    public double calc(List<Account> list, String branch, boolean activeOnly) {
        double total = 0;
        if (list != null) {
            for (Account a : list) {
                if (a != null) {
                    if (a.getBranch().equals(branch)) {
                        if (activeOnly) {
                            if (a.getStatus().equals("ACTIVE")) {
                                if (a.getBalance() > 0) {
                                    total += a.getBalance();
                                }
                            }
                        } else {
                            if (a.getBalance() > 0) {
                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }
        return total;
    }
}

Yêu cầu thực hiện:
1. Loại bỏ hoàn toàn cấu trúc if-else lồng nhau sâu bằng kỹ thuật sử dụng các câu lệnh điều kiện bảo vệ (Guard Clauses / Return Early).
2. Đổi tên toàn bộ phương thức và biến viết tắt thành tên rõ nghĩa theo đúng quy ước Clean Code (ví dụ: calc -> calculateTotalBalance, list -> accounts, a -> account).
3. Đảo ngược phép so sánh chuỗi (ví dụ: sử dụng `branch.equals(account.getBranch())`) để tránh lỗi `NullPointerException` nếu thuộc tính của đối tượng bị null.
```

### Vòng 2: Khả năng bảo trì và nâng cấp hướng đối tượng (Maintainability & OOP)
```text
Dựa trên mã nguồn ở Vòng 1, hãy thực hiện các cải tiến nâng cao tính bảo trì:

Yêu cầu thực hiện:
1. Tối ưu hóa thuật toán lặp bằng cách sử dụng Java 17 Stream API (kết hợp filter, map, reduce) để làm mã nguồn ngắn gọn, mang phong cách lập trình khai báo (declarative programming) dễ hiểu.
2. Thay thế kiểu dữ liệu double bằng BigDecimal để tính toán số dư tài khoản ngân hàng chính xác tuyệt đối.
3. Bổ sung chú thích Spring Boot `@Transactional(readOnly = true)` trên lớp để tối ưu hóa hiệu năng đọc cơ sở dữ liệu.
```

### Vòng 3: Tích hợp Logging và Cấu hình ngữ cảnh (Logging & Context Tuning)
```text
Dựa trên mã nguồn ở Vòng 2, hãy thực hiện tối ưu hóa cấu hình và tích hợp ghi log chuyên nghiệp:

Yêu cầu thực hiện:
1. Tích hợp thư viện Lombok bằng annotation `@Slf4j` và `@Service`.
2. Thực hiện ghi nhật ký ở mức độ `log.info` để ghi nhận: số lượng tài khoản thực tế được duyệt qua, số lượng tài khoản thỏa mãn điều kiện lọc, và tổng số tiền số dư sổ cái tính toán được.
3. Trình bày mã nguồn Java hoàn chỉnh của lớp `LedgerBalanceCalculator` và lớp `Account` (dưới dạng Java Record hoặc Class đơn giản) dưới dạng khối code markdown có chú thích chi tiết bằng tiếng Việt.
```

---

## 3. Minh chứng chạy thực tế (Text log phản hồi ở lượt chat cuối cùng)

Chào bạn, tôi xin gửi bạn mã nguồn doanh nghiệp của lớp `LedgerBalanceCalculator` đã được tối ưu hóa toàn diện theo đúng quy trình 3 vòng refactor.

### 3.1 Định nghĩa thực thể tài khoản DTO (`Account.java`)

```java
package session8.bai3.entity;

import java.math.BigDecimal;

public record Account(
        String id,
        String branch,
        String status,
        BigDecimal balance
) {}
```

### 3.2 Lớp dịch vụ tính toán sổ cái tối ưu (`LedgerBalanceCalculator.java`)

```java
package session8.bai3.service;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import session8.bai3.entity.Account;

import java.math.BigDecimal;
import java.util.List;
import java.util.Objects;

/**
 * Lớp dịch vụ tính toán tổng số dư sổ cái theo chi nhánh ngân hàng.
 * Đảm bảo tối ưu hóa truy vấn chỉ đọc thông qua @Transactional(readOnly = true).
 */
@Slf4j
@Service
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    /**
     * Tính toán tổng số dư của tất cả các tài khoản thuộc chi nhánh được chỉ định.
     * Sử dụng Java 17 Stream API và BigDecimal để đảm bảo hiệu năng và độ chính xác tài chính.
     *
     * @param accounts   Danh sách tài khoản đầu vào
     * @param branch     Tên chi nhánh cần lọc
     * @param activeOnly true nếu chỉ tính các tài khoản đang hoạt động (ACTIVE)
     * @return Tổng số dư chính xác của chi nhánh
     */
    public BigDecimal calculateTotalBalance(List<Account> accounts, String branch, boolean activeOnly) {
        // Guard Clause: Tránh NullPointerException cho danh sách và tên chi nhánh
        if (accounts == null || accounts.isEmpty()) {
            log.warn("Danh sách tài khoản đầu vào trống hoặc null. Trả về 0.");
            return BigDecimal.ZERO;
        }

        if (branch == null || branch.trim().isEmpty()) {
            log.warn("Tên chi nhánh tìm kiếm bị trống. Trả về 0.");
            return BigDecimal.ZERO;
        }

        log.info("Bắt đầu tính tổng số dư sổ cái cho chi nhánh: {}. Tổng số tài khoản cần duyệt: {}", 
                 branch, accounts.size());

        // Sử dụng Java 17 Stream API để lọc và tính tổng số dư
        List<Account> filteredAccounts = accounts.stream()
                .filter(Objects::nonNull) // Loại bỏ các phần tử null trong danh sách
                // 1. Kiểm tra chi nhánh (Đảo chuỗi equals để tránh NPE nếu account.getBranch() null)
                .filter(account -> branch.equalsIgnoreCase(account.branch()))
                // 2. Lọc theo trạng thái tài khoản hoạt động nếu được yêu cầu
                .filter(account -> !activeOnly || ACTIVE_STATUS.equalsIgnoreCase(account.status()))
                // 3. Chỉ tính các tài khoản có số dư dương (> 0)
                .filter(account -> account.balance() != null && account.balance().compareTo(BigDecimal.ZERO) > 0)
                .toList();

        // 4. Cộng dồn số dư tài khoản
        BigDecimal totalBalance = filteredAccounts.stream()
                .map(Account::balance)
                .reduce(BigDecimal.ZERO, BigDecimal::add);

        log.info("Tính toán hoàn tất. Có {}/{} tài khoản thỏa mãn điều kiện lọc. Tổng số dư: {} VND",
                 filteredAccounts.size(), accounts.size(), totalBalance);

        return totalBalance;
    }
}
```
