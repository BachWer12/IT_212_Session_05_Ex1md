# Bài làm Exercise 1 - Session 05

## Đáp án lựa chọn
**Phương án B**

## Phân tích lý do chọn Phương án B

### 1. Áp dụng Chain-of-thought (CoT)
Prompt B강制 AI phải thực hiện quá trình suy luận từng bước trước khi viết code:
1. Phân tích cách xác định thu nhập tính thuế.
2. Liệt kê công thức thuế cho từng bậc.
3. Thực hiện dry-run với ví dụ cụ thể.
4. Sau đó sinh mã nguồn Java.
Quy trình này giúp AI tránh bỏ sót các bước logic như tính giảm trừ, xác định đúng bậc thuế, và tránh lỗi làm tròn số vì được hướng dẫn sử dụng `BigDecimal`.

### 2. Đủ 5 thành phần của Prompt
- **Vai trò**: "Java Developer chuyên nghiệp kiêm chuyên gia tài chính".
- **Mục tiêu**: Viết một class Java tính thuế thu nhập cá nhân (TNCN) lũy tiến.
- **Ngữ cảnh**: Hệ thống quản lý nhân sự Core HR, sử dụng Java 17.
- **Ràng buộc**: Sử dụng `BigDecimal` để tránh sai số làm tròn tiền tệ; liệt chi tiết các bậc thuế giả định.
- **Định dạng & Quy trình thực hiện (CoT)**: Yêu cầu phân tích, liệt kê công thức, dry-run, sau mới viết code.

## Phân tích lý do loại trừ các phương án còn lại

### Phương án A
- **Nhược điểm**: Quá mơ hồ. Không chỉ rõ biểu thuế hiện hành nào (có thể lỗi thời), không quy định kiểu dữ liệu `BigDecimal` dẫn đến sai số làm tròn khi xử lý tiền tệ. Không có hướng dẫn CoT nên AI có thể viết code ngay và bỏ qua các bước kiểm tra.

### Phương án C
- **Nhược điểm**: Tập trung sai trọng tâm (sử dụng Java Stream API song song) cho một phép tính thuế đơn lẻ là không cần thiết, làm phức tạp hóa code vô ích. Không giải quyết được yêu cầu đảm bảo tính chính xác của các bậc thuế và không đề cập đến `BigDecimal`.

## Mã nguồn Java do AI sinh ra dựa trên Prompt B
```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class TaxCalculator {

    // Các mức thuế (đơn vị: VND) và tỷ suất phần trăm
    private static final BigDecimal[] BRACKETS = {
            new BigDecimal("5000000"),   // 5 triệu
            new BigDecimal("10000000"),  // 10 triệu
            new BigDecimal("18000000"),  // 18 triệu
            new BigDecimal("32000000"),  // 32 triệu
            new BigDecimal("52000000"),  // 52 triệu
            new BigDecimal("80000000")   // 80 triệu
    };
    private static final BigDecimal[] RATES = {
            new BigDecimal("0.05"),   // 5%
            new BigDecimal("0.10"),   // 10%
            new BigDecimal("0.15"),   // 15%
            new BigDecimal("0.20"),   // 20%
            new BigDecimal("0.25"),   // 25%
            new BigDecimal("0.30"),   // 30%
            new BigDecimal("0.35")    // 35%
    };

    // Khoản giảm trừ cá nhân: 11.000.000 VND
    private static final BigDecimal PERSONAL_ALLOWANCE = new BigDecimal("11000000");
    // Khoản giảm trừ mỗi người phụ thuộc: 4.400.000 VND
    private static final BigDecimal DEPENDENT_ALLOWANCE = new BigDecimal("4400000");
    // Tỷ lệ BHYT, BHXH, BHTH (10.5% tổng thu nhập)
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");

    /**
     * Tính thuế thu nhập cá nhân lũy tiến.
     *
     * @param grossIncome   Tổng thu nhập trước khi giảm trừ (VND)
     * @param dependents    Số người phụ thuộc
     * @param insurance     Số tiền bảo hiểm bắt buộc đã thực tế trả (nếu biết) ; nếu null sẽ tính 10.5% grossIncome
     * @return Thuế TNCN phải nộp (VND)
     */
    public static BigDecimal calculateTax(BigDecimal grossIncome, int dependents, BigDecimal insurance) {
        // 1. Tính bảo hiểm (nếu không cung cấp)
        BigDecimal insuranceAmount = (insurance == null) ? grossIncome.multiply(INSURANCE_RATE) : insurance;

        // 2. Thu nhập chịu thuế = grossIncome - bản thân - người phụ thuộc - bảo hiểm
        BigDecimal taxableIncome = grossIncome
                .subtract(PERSONAL_ALLOWANCE)
                .subtract(DEPENDENT_ALLOWANCE.multiply(new BigDecimal(dependents)))
                .subtract(insuranceAmount);

        // Nếu thu nhập chịu thuế <= 0 => không chịu thuế
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        BigDecimal tax = BigDecimal.ZERO;
        BigDecimal lowerBound = BigDecimal.ZERO;

        for (int i = 0; i < BRACKETS.length; i++) {
            BigDecimal upperBound = BRACKETS[i];
            BigDecimal rate = RATES[i];

            if (taxableIncome.compareTo(lowerBound) <= 0) {
                break;
            }

            BigDecimal taxableInBracket = taxableIncome.min(upperBound).subtract(lowerBound);
            if (taxableInBracket.compareTo(BigDecimal.ZERO) > 0) {
                tax = tax.add(taxableInBracket.multiply(rate));
            }

            lowerBound = upperBound;
        }

        // Bậc trên 80 triệu (bậc cuối)
        if (taxableIncome.compareTo(lowerBound) > 0) {
            BigDecimal rate = RATES[RATES.length - 1];
            tax = tax.add(taxableIncome.subtract(lowerBound).multiply(rate));
        }

        // Làm tròn đến đơn vị VND (không có phần thập phân)
        return tax.setScale(0, RoundingMode.HALF_UP);
    }
}
```