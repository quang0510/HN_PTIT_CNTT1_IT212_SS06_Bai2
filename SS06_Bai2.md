1. Phần giải thích của bạn về tầm quan trọng của thứ tự ưu tiên tính toán trong các nghiệp vụ kế toán/tài chính.
   Trong các hệ thống E-commerce và Kế toán, thứ tự ưu tiên áp dụng các khoản chiết khấu, thuế và phí không chỉ đơn thuần là bài toán lập trình mà là logic nghiệp vụ cốt lõi ảnh hưởng trực tiếp đến pháp lý và lợi nhuận:
   Thất thoát tài chính hoặc Gây hại cho khách hàng: Nếu áp dụng chiết khấu thành viên trước khi áp dụng mã giảm giá cố định (Coupon), giá trị đơn hàng có thể bị đẩy xuống dưới ngưỡng tối thiểu của Coupon, làm khách hàng mất quyền lợi. Ngược lại, nếu tính thuế VAT trên tổng tiền gốc thay vì tổng tiền sau giảm giá, doanh nghiệp sẽ thu thừa thuế của khách hàng và vi phạm luật thuế.
   Sai số làm tròn (Rounding Errors): Tiền tệ không bao giờ được phép tính bằng kiểu số thực dấu phẩy động (double, float) vì lỗi làm tròn nhị phân ($0.1 + 0.2 = 0.30000000000000004$). Việc áp dụng sai thứ tự kết hợp sai kiểu dữ liệu sẽ làm lệch lệch sổ sách kế toán khi khớp toán cuối tháng.
2. Nội dung Prompt CoT do bạn thiết kế.
   Bạn là một Chuyên gia Phát triển Backend kiêm Chuyên gia Phân tích Nghiệp vụ Tài chính (Financial BA) trong lĩnh vực E-commerce. Bạn có nhiệm vụ thiết kế công thức và viết mã nguồn cho module tính tổng tiền đơn hàng của hệ thống "SpeedyCart".
   Hãy sử dụng kỹ thuật suy luận từng bước (Chain-of-Thought) để phân tích, xác định thứ tự ưu tiên chuẩn xác của các quy tắc khuyến mãi, thực hiện tính toán thử nghiệm (Dry-run), và chuyển đổi logic đó thành mã nguồn Java hoàn chỉnh.
   Thứ tự & Công thức (Chain-of-Thought): Phân tích từng bước logic và xác định thứ tự thực hiện đúng của các quy tắc sau: Tổng tiền gốc, Giảm giá sản phẩm, Mã giảm giá (Coupon), Chiết khấu thành viên (Loyalty), Thuế VAT, và Phí vận chuyển (Shipping). Giải thích ngắn gọn tại sao bước này phải làm trước bước kia theo logic tài chính. Viết rõ công thức toán học cho từng bước.
   Kịch bản Dry-run: Thực hiện tính toán bằng tay (ghi rõ kết quả trung gian của từng bước) với dữ liệu thử nghiệm sau:
   Giỏ hàng: 2 sản phẩm A (giá gốc 400,000 VND/sp, giảm trực tiếp 10%) và 1 sản phẩm B (giá gốc 300,000 VND/sp, không giảm).
   Mã coupon: Giảm 50,000 VND (Điều kiện: Giá trị đơn hàng sau khi giảm giá sản phẩm phải đạt tối thiểu 500,000 VND).
   Hạng thành viên: Gold (Giảm 5% trên tổng tiền đã trừ coupon).
   Vận chuyển: Khoảng cách giao hàng là 12km. Quy tắc phí: Mặc định 30,000 VND cho < 10km, mỗi km tiếp theo + 5,000 VND. Miễn phí vận chuyển nếu tổng tiền đơn hàng sau tất cả chiết khấu và TRƯỚC thuế lớn hơn 1,000,000 VND.
   Thuế VAT: 10% tính trên tổng tiền sau khi đã trừ toàn bộ chiết khấu.
   Implementation: Tạo class Java đặt tên là OrderCalculator chứa phương thức calculateTotal(Order order).
   Bắt buộc sử dụng kiểu dữ liệu BigDecimal cho tất cả các phép tính tiền tệ.
   Quy định chế độ làm tròn là RoundingMode.HALF_UP (làm tròn số gần nhất, kết quả cuối cùng làm tròn về số nguyên vì đơn vị là VND).
   Hãy trình bày tường minh các bước suy luận 1, 2, 3, 4... rõ ràng trước khi viết code.
   Code Java phải viết theo chuẩn Spring Boot 3.x / Java 17+, sạch sẽ, phân tách phương thức rõ ràng (Clean Code) để dễ bảo trì và viết Unit Test.

3. Minh chứng chạy thực tế
   Chào bạn, với tư cách là một Principal Backend Engineer kiêm Financial BA trong mảng E-commerce, tôi xin đưa ra lời giải phân tích kiến trúc tính toán dòng tiền và mã nguồn triển khai chuẩn hóa cho hệ thống **SpeedyCart** như sau:

---

## 1. Thứ tự & Công thức toán học (Chain-of-Thought)

Trong nghiệp vụ tài chính và kế toán e-commerce, việc áp dụng sai thứ tự ưu tiên (Priority Order) sẽ dẫn đến việc tính sai nghĩa vụ Thuế (Tax Liability) của doanh nghiệp đối với cơ quan nhà nước, hoặc gây thất thoát biên lợi nhuận (Margin Leakage).

Dưới đây là chuỗi suy luận logic thiết lập quy trình tính toán:

### Bước 1: Tính tổng tiền gốc (Gross Subtotal) & Giảm giá trực tiếp trên sản phẩm (Item Discount)

- **Logic tài chính:** Thao tác này xác định giá trị ròng của từng dòng sản phẩm (_Line Item Net Amount_) sau khi áp dụng các chương trình Markdown/Flash Sale tại cửa hàng. Đây là cơ sở pháp lý để cấu thành giá trị thực tế của giỏ hàng trước khi xét các điều kiện giảm giá cấp đơn hàng (Order-level discounts).
- **Công thức:**

$$Subtotal_{Item} = \sum_{i=1}^{n} \left[ Price_{Original, i} \times (1 - \%Discount_{Product, i}) \times Quantity_i \right]$$

### Bước 2: Áp dụng Mã giảm giá cấp đơn hàng (Order Coupon)

- **Logic tài chính:** Coupon là một cam kết thương mại áp dụng trên _giá trị hàng hóa thực tế giao dịch_ ($Subtotal_{Item}$). Vì vậy, ta phải kiểm tra điều kiện kích hoạt ($Subtotal_{Item} \ge Threshold_{Coupon}$) trước khi trừ tiền. Do coupon cấu thành từ các chiến dịch Marketing tổng, nó cần được ưu tiên xử lý trước khi tính quyền lợi riêng tư của tập khách hàng trung thành.
- **Công thức:** Nếu $Subtotal_{Item} \ge Threshold_{Coupon}$:

$$Subtotal_{Coupon} = Subtotal_{Item} - Amount_{Coupon}$$

### Bước 3: Áp dụng Chiết khấu thành viên (Loyalty Discount)

- **Logic tài chính:** Quyền lợi khách hàng trung thành (Loyalty Tier: Gold/Platinum) luôn được tính dựa trên số tiền thực tế khách hàng _còn phải trả_ sau khi đã vét cạn các khuyến mãi đại trà (như Coupon). Nếu tính Loyalty trước Coupon, doanh nghiệp sẽ chịu thiệt thòi vì khấu hao tỷ lệ phần trăm trên một con số lớn hơn.
- **Công thức:**

$$Subtotal_{Final} = Subtotal_{Coupon} \times (1 - \%Discount_{Loyalty})$$

### Bước 4: Đánh giá Phí vận chuyển (Shipping Fee) & Điều kiện Miễn phí (Free Shipping)

- **Logic tài chính:** Phí vận chuyển là chi phí dịch vụ logistics ngoại vi, độc lập với giá trị hàng hóa. Theo yêu cầu của nghiệp vụ, điều kiện miễn phí giao hàng dựa trên tổng giá trị hàng hóa sau mọi chiết khấu nhưng **trước thuế**. Do đó, bước này cần đứng độc lập ngay sau khi chốt giá trị hàng ròng.
- **Công thức:** Nếu $Subtotal_{Final} > 1,000,000 \implies ShippingFee = 0$. Ngược lại:

$$ShippingFee = 30,000 + \max(0, \lceil Distance - 10 \rceil) \times 5,000$$

### Bước 5: Tính Thuế Giá trị gia tăng (VAT)

- **Logic tài chính:** Theo quy định pháp luật về Thuế GTGT, thuế chỉ được đánh trên số tiền thực tế thu tiền từ khách hàng cho hàng hóa/dịch vụ đó sau khi đã trừ đi tất cả các khoản chiết khấu thương mại, giảm giá hợp pháp.
- **Công thức:**

$$Tax_{VAT} = Subtotal_{Final} \times 10\%$$

### Bước 6: Tổng số tiền cuối cùng cần thanh toán (Grand Total)

- **Công thức:**

$$GrandTotal = Subtotal_{Final} + Tax_{VAT} + ShippingFee$$

---

## 2. Kịch bản chạy thử nghiệm bằng tay (Dry-run)

Áp dụng đúng chuỗi suy luận trên để giải bài toán với dữ liệu đầu vào:

- **Bước 1: Tính tiền sản phẩm sau giảm giá**
- Sản phẩm A: $400,000 \times (1 - 0.10) \times 2 = 360,000 \times 2 = 720,000$ VND.
- Sản phẩm B: $300,000 \times (1 - 0.00) \times 1 = 300,000$ VND.
- $\implies Subtotal_{Item} = 720,000 + 300,000 = 1,020,000$ VND.

- **Bước 2: Áp dụng Coupon**
- Kiểm tra điều kiện: $Subtotal_{Item} = 1,020,000 \ge 500,000$ (Thỏa mãn).
- $\implies Subtotal_{Coupon} = 1,020,000 - 50,000 = 970,000$ VND.

- **Bước 3: Chiết khấu thành viên Gold (Giảm 5%)**
- $\implies Subtotal_{Final} = 970,000 \times (1 - 0.05) = 921,500$ VND.

- **Bước 4: Tính Phí vận chuyển (Khoảng cách 12km)**
- Kiểm tra Free Ship: Do $Subtotal_{Final} = 921,500 \le 1,000,000 \implies$ Không được Free Ship.
- Phí ship vượt quãng đường: $12km - 10km = 2km$ vượt mức.
- $\implies ShippingFee = 30,000 + (2 \times 5,000) = 40,000$ VND.

- **Bước 5: Tính thuế VAT (10%)**
- Tax được tính trên $Subtotal_{Final}$ là $921,500$ VND.
- $\implies Tax_{VAT} = 921,500 \times 0.10 = 92,150$ VND.

- **Bước 6: Grand Total**
- $\implies GrandTotal = 921,500 + 92,150 + 40,000 = 1,053,650$ VND.

---

## 3. Implementation: Mã nguồn Java `OrderCalculator`

Dưới đây là kiến trúc mã nguồn được thiết kế theo tư duy Clean Code, phân tách rõ ràng trách nhiệm (Single Responsibility Principle) và triệt tiêu lỗi làm tròn tiền tệ bằng `BigDecimal`.

### Các Domain Object (Data Transfer Objects)

```java
package com.speedycart.model;

import java.math.BigDecimal;
import java.util.List;

public record Order(
        List<CartItem> items,
        String couponCode,
        BigDecimal couponAmount,
        BigDecimal couponThreshold,
        String loyaltyRank,
        double shippingDistance
) {}

```

```java
package com.speedycart.model;

import java.math.BigDecimal;

public record CartItem(
        String productId,
        BigDecimal originalPrice,
        double productDiscountPct, // Ví dụ: 0.10 cho giảm 10%
        int quantity
) {}

```

### Lớp xử lý logic chính `OrderCalculator`

```java
package com.speedycart.service;

import com.speedycart.model.CartItem;
import com.speedycart.model.Order;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.math.RoundingMode;

@Component
public class OrderCalculator {

    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");
    private static final BigDecimal FREE_SHIP_SUBTOTAL_THRESHOLD = new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIPPING_FEE = new BigDecimal("30000");
    private static final BigDecimal EXTRA_SHIPPING_FEE_PER_KM = new BigDecimal("5000");
    private static final double BASE_SHIPPING_DISTANCE_LIMIT = 10.0;

    /**
     * Phương thức chính tính toán tổng chi phí của một đơn hàng.
     * Tất cả các bước tính toán trung gian được giữ độ chính xác cao và chỉ làm tròn số nguyên ở bước cuối cùng.
     */
    public BigDecimal calculateTotal(Order order) {
        if (order == null || order.items() == null || order.items().isEmpty()) {
            return BigDecimal.ZERO;
        }

        // Bước 1: Tính tổng tiền hàng sau khi đã trừ giảm giá trực tiếp trên từng Item
        BigDecimal subtotalAfterItemDiscount = calculateSubtotalAfterItemDiscount(order);

        // Bước 2: Áp dụng giảm giá cấp đơn hàng từ Coupon Code
        BigDecimal subtotalAfterCoupon = applyOrderCoupon(subtotalAfterItemDiscount, order);

        // Bước 3: Áp dụng chiết khấu hạng thành viên trung thành (Loyalty)
        BigDecimal subtotalFinal = applyLoyaltyDiscount(subtotalAfterCoupon, order.loyaltyRank());

        // Bước 4: Tính toán chi phí giao hàng (Shipping Fee)
        BigDecimal shippingFee = calculateShippingFee(subtotalFinal, order.shippingDistance());

        // Bước 5: Tính thuế giá trị gia tăng VAT (10%)
        BigDecimal vatTax = subtotalFinal.multiply(VAT_RATE);

        // Bước 6: Tổng hợp dòng tiền cuối cùng (Grand Total) và làm tròn về số nguyên VND
        BigDecimal grandTotal = subtotalFinal.add(vatTax).add(shippingFee);

        return grandTotal.setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateSubtotalAfterItemDiscount(Order order) {
        return order.items().stream()
                .map(item -> {
                    BigDecimal discountFactor = BigDecimal.ONE.subtract(BigDecimal.valueOf(item.productDiscountPct()));
                    BigDecimal discountedPrice = item.originalPrice().multiply(discountFactor);
                    return discountedPrice.multiply(BigDecimal.valueOf(item.quantity()));
                })
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    private BigDecimal applyOrderCoupon(BigDecimal currentSubtotal, Order order) {
        if (order.couponAmount() == null || order.couponAmount().compareTo(BigDecimal.ZERO) <= 0) {
            return currentSubtotal;
        }

        // Kiểm tra xem giá trị giỏ hàng hiện tại có đạt điều kiện tối thiểu áp dụng Coupon không
        BigDecimal threshold = order.couponThreshold() != null ? order.couponThreshold() : BigDecimal.ZERO;
        if (currentSubtotal.compareTo(threshold) >= 0) {
            BigDecimal subtotalAfterCoupon = currentSubtotal.subtract(order.couponAmount());
            // Tránh trường hợp giảm giá coupon lớn hơn cả giá trị đơn hàng hàng hóa
            return subtotalAfterCoupon.compareTo(BigDecimal.ZERO) < 0 ? BigDecimal.ZERO : subtotalAfterCoupon;
        }

        return currentSubtotal;
    }

    private BigDecimal applyLoyaltyDiscount(BigDecimal currentSubtotal, String loyaltyRank) {
        if (loyaltyRank == null) {
            return currentSubtotal;
        }

        BigDecimal loyaltyDiscountPct = switch (loyaltyRank.toUpperCase()) {
            case "GOLD" -> new BigDecimal("0.05");
            case "PLATINUM" -> new BigDecimal("0.10");
            default -> BigDecimal.ZERO;
        };

        BigDecimal loyaltyFactor = BigDecimal.ONE.subtract(loyaltyDiscountPct);
        return currentSubtotal.multiply(loyaltyFactor);
    }

    private BigDecimal calculateShippingFee(BigDecimal finalSubtotal, double distance) {
        // Kiểm tra điều kiện miễn phí vận chuyển toàn quốc
        if (finalSubtotal.compareTo(FREE_SHIP_SUBTOTAL_THRESHOLD) > 0) {
            return BigDecimal.ZERO;
        }

        BigDecimal shippingFee = BASE_SHIPPING_FEE;
        if (distance > BASE_SHIPPING_DISTANCE_LIMIT) {
            double extraDistance = distance - BASE_SHIPPING_DISTANCE_LIMIT;
            // Làm tròn lên số km tiếp theo nếu khoảng cách lẻ (ví dụ: 2.3 km tính thành 3 km nếu cần,
            // ở đây giữ nguyên phép tính tuyến tính chính xác theo yêu cầu đề bài)
            BigDecimal extraFee = EXTRA_SHIPPING_FEE_PER_KM.multiply(BigDecimal.valueOf(extraDistance));
            shippingFee = shippingFee.add(extraFee);
        }
        return shippingFee;
    }
}

```
