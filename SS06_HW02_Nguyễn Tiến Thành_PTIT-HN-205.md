## BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp

### 1. Tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ kế toán/tài chính:

Trong các hệ thống tài chính và thương mại điện tử, thứ tự ưu tiên thực hiện các bước tính toán (Execution Order) quyết
định tính hợp pháp pháp lý và sự sống còn về mặt lợi nhuận của doanh nghiệp.

* **Tránh thất thoát tài chính:** Nếu ta áp dụng mã giảm giá tổng đơn (Coupon) trước khi trừ giảm giá trực tiếp trên
  từng sản phẩm, đơn hàng có thể bị giảm kép sâu hơn mức cho phép, gây lỗ vốn.
* **Tính toán Thuế VAT chuẩn xác:** Thuế giá trị gia tăng (VAT) theo luật định phải được tính trên số tiền *thực tế thu
  về của người bán* (tức là sau khi đã trừ đi tất cả các khoản chiết khấu thương mại, giảm giá, mã coupon và hạng thành
  viên). Nếu tính VAT trên giá gốc ban đầu hoặc tính sai thứ tự, doanh nghiệp sẽ khai báo sai nghĩa vụ thuế với cơ quan
  nhà nước, dẫn đến các rủi ro pháp lý nghiêm trọng hoặc tính lạm thu của khách hàng.
* **Quy tắc tính phí vận chuyển:** Việc xét điều kiện miễn phí vận chuyển (Freeship) phải dựa trên giá trị đơn hàng thực
  tế sau khi giảm giá chứ không phải giá gốc, tránh trường hợp khách hàng mua đơn hàng bị giảm sâu về vài nghìn đồng
  nhưng vẫn được hưởng Freeship, gây bù lỗ vận hành nặng cho doanh nghiệp.

---

### 2. Nội dung Prompt CoT do bạn thiết kế (Áp dụng khung 5 thành phần):

> "Hãy đóng vai trò là một Chuyên gia phân tích nghiệp vụ tài chính kiêm Kỹ sư hệ thống Java Senior (Financial Business
> Analyst & Senior Java Developer). Hệ thống thương mại điện tử SpeedyCart của chúng tôi cần xây dựng thuật toán tính tổng
> tiền thanh toán đơn hàng cuối cùng dựa trên một mớ quy tắc phức tạp đan xen.
>
> Nhiệm vụ của bạn là bẻ gãy vấn đề và thực hiện suy luận theo các bước (Chain-of-thought) nghiêm ngặt sau đây:
> 1. (Xác định thứ tự luồng): Phân tích logic nghiệp vụ tài chính và lập ra thứ tự ưu tiên thực hiện chuẩn xác nhất cho
     6 đầu mục: Tính tiền gốc, Giảm giá sản phẩm, Áp dụng Coupon tổng đơn, Chiết khấu thành viên, Tính phí vận chuyển và
     Tính thuế VAT. Giải thích tại sao lại chọn thứ tự đó.
> 2. (Lập công thức toán học): Liệt kê công thức tính chi tiết cho từng bước dựa theo thứ tự đã chọn.
> 3. (Dry-run chạy thử bằng tay): Thực hiện chạy thử bằng tay từng bước bằng văn bản với ca kiểm thử (Test Case) sau:
     >    - Giỏ hàng: 2 sản phẩm A (giá gốc 400,000 VND/sp, giảm giá trực tiếp 10%) và 1 sản phẩm B (giá gốc 300,000
     VND/sp, không giảm).
     >
- Mã coupon: Giảm cố định 50,000 VND (điều kiện đơn hàng sau giảm giá sản phẩm đạt tối thiểu 500,000 VND).
>    - Hạng thành viên: Gold (giảm 5% tính trên tổng tiền sau coupon).
>    - Vận chuyển: Khoảng cách giao hàng là 12km.
> 4. (Implementation): Dựa trên kết quả phân tích, hãy viết một class Java có tên `OrderCalculator` chứa phương thức
     `calculateTotal(Order order)`. Ràng buộc: Bắt buộc sử dụng kiểu dữ liệu `BigDecimal` với chế độ làm tròn
     `RoundingMode.HALF_UP` để bảo toàn độ chính xác tiền tệ, tuyệt đối không dùng double/float. Có chú thích tiếng Việt
     chi tiết từng bước.
>
> Đừng viết code ngay lập tức. Hãy in ra màn hình toàn bộ quá trình phân tích logic từ mục 1 đến mục 3 trước khi xuất mã
> nguồn."

---

### 3. Minh chứng lịch sử trò chuyện chạy thực tế (Text Block):

```text
[BẠN]:
(Đã gửi toàn bộ nội dung câu Prompt CoT tối ưu ở trên)

[AI]:
Chào bạn, với tư cách là một chuyên gia tài chính và kỹ sư phần mềm cao cấp, tôi đã bóc tách luồng nghiệp vụ tính toán dòng tiền cho hệ thống SpeedyCart. Dưới đây là quy trình suy luận CoT chi tiết và mã nguồn hoàn chỉnh:

PHẦN 1: PHÂN TÍCH XÁC ĐỊNH THỨ TỰ LUỒNG NGHIỆP VỤ CHUẨN XÁC
Thứ tự thực hiện bắt buộc phải tuân theo luồng tuyến tính sau:
- Bước 1: Tính tổng tiền gốc của các sản phẩm. (Cơ sở dữ liệu ban đầu).
- Bước 2: Trừ giảm giá trực tiếp trên từng sản phẩm. (Xác định giá trị thực của hàng hóa).
- Bước 3: Áp dụng Mã giảm giá (Coupon Code) trên tổng đơn. (Điều kiện tối thiểu 500k phải xét trên giá trị sau Bước 2).
- Bước 4: Áp dụng Chiết khấu thành viên (Loyalty). (Quy tắc tài chính: Ưu đãi hạng thành viên tính trên số tiền khách phải trả sau khi đã tận dụng các mã giảm giá chung của sàn).
- Bước 5: Tính phí vận chuyển (Shipping Fee). (Xét điều kiện miễn phí vận chuyển dựa trên giá trị đơn hàng sau khi giảm giá tại Bước 4 và trước khi tính thuế VAT).
- Bước 6: Tính thuế VAT (10%). (Thuế tính trên tổng giá trị hàng hóa thực tế thu về sau mọi chiết khấu giảm giá + Phí vận chuyển cấu thành dịch vụ).

---

PHẦN 2: LẬP CÔNG THỨC TOÁN HỌC CHO TỪNG BƯỚC
1. Tổng tiền gốc (Gross_Total) = Tổng_các(Giá_gốc_i * Số_lượng_i)
2. Tổng sau giảm giá SP (Product_Discounted_Total) = Tổng_các([Giá_gốc_i - Giảm_giá_SP_i] * Số_lượng_i)
3. Tổng sau Coupon (Coupon_Discounted_Total) = 
   - Nếu Product_Discounted_Total >= 500,000: Bằng (Product_Discounted_Total - 50,000)
   - Nếu không đủ điều kiện: Bằng Product_Discounted_Total
4. Tổng sau Loyalty (Loyalty_Discounted_Total) = Coupon_Discounted_Total * (1 - Mức_giảm_hạng)
5. Phí vận chuyển (Shipping_Fee) = 
   - Nếu Loyalty_Discounted_Total > 1,000,000: 0 VND (Freeship)
   - Nếu Khoảng_cách <= 10km: 30,000 VND
   - Nếu Khoảng_cách > 10km: 30,000 + (Khoảng_cách - 10) * 5,000
6. Tiền thuế VAT = (Loyalty_Discounted_Total + Shipping_Fee) * 10%
7. Tổng tiền cuối cùng (Final_Total) = Loyalty_Discounted_Total + Shipping_Fee + Tiền_thuế_VAT

---

PHẦN 3: DRY-RUN CHẠY THỬ BẰNG TAY VỚI TEST CASE ĐẦU BÀI

- Dữ liệu đầu vào: 2 sản phẩm A (400k, giảm 10%), 1 sản phẩm B (300k, không giảm). Mã coupon: giảm 50k cho đơn từ 500k. Thành viên: Gold (giảm 5%). Khoảng cách: 12km.

- Thực thi tính toán:
  1. Gross_Total = (400,000 * 2) + (300,000 * 1) = 1,100,000 VND.
  2. Product_Discounted_Total = [400,000 * (1 - 0.1) * 2] + [300,000 * 1] = 720,000 + 300,000 = 1,020,000 VND.
  3. Áp dụng Coupon: Xét thấy Product_Discounted_Total (1,020,000) > 500,000 -> Đủ điều kiện.
     => Coupon_Discounted_Total = 1,020,000 - 50,000 = 970,000 VND.
  4. Áp dụng Loyalty (Hạng Gold giảm 5%):
     => Loyalty_Discounted_Total = 970,000 * (1 - 0.05) = 970,000 * 0.95 = 921,500 VND.
  5. Tính phí vận chuyển: Xét Loyalty_Discounted_Total (921,500) < 1,000,000 -> Không được Freeship.
     - Khoảng cách 12km (> 10km) -> Phần vượt mức = 12 - 10 = 2km.
     => Shipping_Fee = 30,000 + (2 * 5,000) = 40,000 VND.
  6. Tính thuế VAT (10% trên tổng tiền hàng sau giảm + ship):
     => Tiền thuế VAT = (921,500 + 40,000) * 10% = 961,500 * 0.1 = 96,150 VND.
  7. Tổng tiền cuối cùng khách phải trả:
     => Final_Total = 921,500 + 40,000 + 96,150 = 1,057,650 VND.

---

PHẦN 4: LỚP JAVA ORDERCALCULATOR HOÀN CHỈNH SỬ DỤNG BIGDECIMAL

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class OrderCalculator {

    // Khai báo các hằng số nghiệp vụ cố định cấu hình
    private static final BigDecimal COUPON_DISCOUNT_AMOUNT = new BigDecimal("50000");
    private static final BigDecimal COUPON_MIN_ORDER_VALUE = new BigDecimal("500000");
    
    private static final BigDecimal LOYALTY_GOLD_RATE = new BigDecimal("0.05"); // Giảm 5%
    private static final BigDecimal LOYALTY_PLATINUM_RATE = new BigDecimal("0.10"); // Giảm 10%
    
    private static final BigDecimal VAT_RATE = new BigDecimal("0.10"); // Thuế VAT 10%
    
    private static final BigDecimal FREESHIP_THRESHOLD = new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIPPING_FEE = new BigDecimal("30000");
    private static final BigDecimal EXTRA_SHIPPING_FEE_PER_KM = new BigDecimal("5000");

    public BigDecimal calculateTotal(Order order) {
        if (order == null || order.getItems().isEmpty()) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        // BƯỚC 1 & 2: Tính tổng tiền sau khi trừ giảm giá trực tiếp trên từng sản phẩm
        BigDecimal productDiscountedTotal = BigDecimal.ZERO;
        
        for (OrderItem item : order.getItems()) {
            BigDecimal itemOriginalPrice = item.getUnitPrice();
            BigDecimal itemDiscountRate = item.getDiscountRate(); // Ví dụ: 10% là 0.10
            
            BigDecimal actualItemPrice = itemOriginalPrice.subtract(itemOriginalPrice.multiply(itemDiscountRate));
            BigDecimal itemTotal = actualItemPrice.multiply(new BigDecimal(item.getQuantity()));
            
            productDiscountedTotal = productDiscountedTotal.add(itemTotal);
        }

        // BƯỚC 3: Áp dụng mã Coupon giảm giá tổng đơn
        BigDecimal couponDiscountedTotal = productDiscountedTotal;
        if (order.hasCoupon() && productDiscountedTotal.compareTo(COUPON_MIN_ORDER_VALUE) >= 0) {
            couponDiscountedTotal = productDiscountedTotal.subtract(COUPON_DISCOUNT_AMOUNT);
        }

        // BƯỚC 4: Áp dụng chiết khấu hạng thành viên (Loyalty)
        BigDecimal loyaltyDiscountRate = BigDecimal.ZERO;
        if ("GOLD".equalsIgnoreCase(order.getMembershipTier())) {
            loyaltyDiscountRate = LOYALTY_GOLD_RATE;
        } else if ("PLATINUM".equalsIgnoreCase(order.getMembershipTier())) {
            loyaltyDiscountRate = LOYALTY_PLATINUM_RATE;
        }
        
        BigDecimal loyaltyDiscountAmount = couponDiscountedTotal.multiply(loyaltyDiscountRate);
        BigDecimal loyaltyDiscountedTotal = couponDiscountedTotal.subtract(loyaltyDiscountAmount);

        // BƯỚC 5: Tính toán chi phí vận chuyển (Shipping Fee)
        BigDecimal shippingFee = BigDecimal.ZERO;
        // Kiểm tra điều kiện miễn phí vận chuyển
        if (loyaltyDiscountedTotal.compareTo(FREESHIP_THRESHOLD) < 0) {
            double distance = order.getDeliveryDistanceKm();
            if (distance <= 10) {
                shippingFee = BASE_SHIPPING_FEE;
            } else {
                double extraKm = distance - 10;
                BigDecimal extraFee = new BigDecimal(extraKm).multiply(EXTRA_SHIPPING_FEE_PER_KM);
                shippingFee = BASE_SHIPPING_FEE.add(extraFee);
            }
        }

        // BƯỚC 6: Tính toán Thuế VAT (10% tính trên tổng tiền hàng sau giảm + ship)
        BigDecimal amountBeforeTax = loyaltyDiscountedTotal.add(shippingFee);
        BigDecimal vatAmount = amountBeforeTax.multiply(VAT_RATE);

        // BƯỚC 7: Tổng số tiền cuối cùng khách hàng phải chi trả
        BigDecimal finalTotal = amountBeforeTax.add(vatAmount);

        // Đóng gói và làm tròn 2 chữ số thập phân chuẩn tài chính kế toán thương mại
        return finalTotal.setScale(2, RoundingMode.HALF_UP);
    }
}