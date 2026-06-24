Dưới đây là toàn bộ thiết kế giải pháp cho bài toán xây dựng thuật toán tính toán khuyến mãi phức tạp dựa trên kỹ thuật **Chain-of-Thought (CoT)**, bao gồm phân tích nghiệp vụ kế toán, cấu trúc prompt tối ưu và log phản hồi từ AI.

---

## 1. Tầm Quan Trọng Của Thứ Tự Ưu Tiên Tính Toán Trong Nghiệp Vụ Kế Toán/Tài Chính

Trong các hệ thống E-commerce và ERP, thứ tự áp dụng các loại giảm giá, chiết khấu, thuế và phí không chỉ là bài toán logic lập trình, mà là **nghiệp vụ tài chính mang tính pháp lý**.

* **Rủi ro thất thoát tài chính:** Nếu áp dụng mã giảm giá (Coupon) hoặc chiết khấu thành viên *sau* khi tính thuế VAT, doanh nghiệp sẽ vô tình tự gánh một phần tiền thuế mà đáng ra khách hàng không phải trả (hoặc ngược lại).
* **Cam kết giá trị tối thiểu:** Các quy định như "đơn hàng tối thiểu đạt 500,000 VND mới được áp coupon" bắt buộc phải được kiểm tra sau khi đã trừ giảm giá trực tiếp trên sản phẩm (Product Discount). Nếu đảo lộn thứ tự, khách hàng có thể trục lợi bằng cách thêm các sản phẩm có giá gốc cao nhưng thực tế giá bán rất rẻ để "ăn gian" điều kiện coupon.
* **Sai lệch làm tròn số (Rounding Errors):** Trong tài chính, việc nhân các tỷ lệ phần trăm (10% VAT, 5% Loyalty) liên tiếp trên các kiểu dữ liệu không chuẩn (như `float` hay `double`) hoặc sai thứ tự sẽ gây ra sự lệch pha vài đồng trong hóa đơn, dẫn đến việc lệch sổ sách kế toán cuối tháng. Việc sử dụng `$BigDecimal$` và xác định rõ thứ tự trừ khấu hao là bắt buộc.

---

## 2. Thiết Kế Prompt Tối Ưu Sử Dụng Kỹ Thuật Chain-of-Thought (CoT)

Bạn hãy sao chép toàn bộ nội dung trong khung dưới đây để gửi cho AI nhằm nhận được kết quả phân tích từng bước chuẩn xác nhất:

```text
Chức danh: Senior Backend Engineer / Financial Systems Architect.
Nhiệm vụ: Thiết kế luồng xử lý và cài đặt thuật toán tính tổng tiền đơn hàng phức tạp cho hệ thống SpeedyCart, đảm bảo tính chính xác tuyệt đối về mặt tài chính và logic nghiệp vụ.

Bối cảnh nghiệp vụ: Hệ thống có các quy tắc tính tiền gồm:
- Tính tổng tiền gốc các mặt hàng.
- Giảm giá sản phẩm (Product Discount - giảm trực tiếp trên từng item).
- Mã giảm giá (Coupon Code - giảm 10% tổng đơn, tối đa 100,000 VND. Chỉ áp dụng nếu tổng tiền sau giảm giá sản phẩm đạt tối thiểu 500,000 VND). Trong trường hợp cụ thể của test case bên dưới, coupon có giá trị cố định là 50,000 VND.
- Chiết khấu thành viên (Loyalty Discount - hạng Gold giảm 5%, Platinum giảm 10% tính trên tổng tiền sau coupon).
- Thuế VAT (10% tính trên tổng tiền sau khi đã trừ tất cả các chiết khấu trên).
- Phí vận chuyển (Shipping Fee - dưới 10km giá 30,000 VND, mỗi km tiếp theo +5,000 VND. Miễn phí vận chuyển nếu tổng tiền đơn hàng sau chiết khấu và trước thuế lớn hơn 1,000,000 VND).

Hãy thực hiện từng bước theo tư duy Chain-of-Thought (CoT):

Bước 1: [Logic & Order Analysis] Phân tích và xác định thứ tự ưu tiên thực hiện đúng của các bước tính toán trên. Giải thích tại sao thứ tự đó lại hợp lý về mặt logic tài chính và thuế.

Bước 2: [Formulas] Liệt kê công thức toán học cụ thể áp dụng cho từng bước (Xác định rõ giá trị đầu vào của bước sau là kết quả của bước nào trước đó).

Bước 3: [Dry-run] Thực hiện tính toán thủ công bằng văn bản (từng bước một) với Test Case sau:
- Giỏ hàng: 
  + 2 sản phẩm A: Giá gốc 400,000 VND/sản phẩm, giảm giá trực tiếp 10%.
  + 1 sản phẩm B: Giá gốc 300,000 VND/sản phẩm, không giảm giá.
- Khách hàng áp mã Coupon: Giảm cố định 50,000 VND (điều kiện đơn hàng sau giảm giá sản phẩm tối thiểu 500,000 VND).
- Hạng khách hàng: Gold (Giảm 5%).
- Khoảng cách giao hàng: 12km.
(Yêu cầu hiển thị rõ kết quả trung gian của từng bước).

Bước 4: [Implementation] Viết class Java tên `OrderCalculator` chứa phương thức `calculateTotal(Order order)`.
Yêu cầu mã nguồn:
- Sử dụng hoàn toàn kiểu dữ liệu `BigDecimal` cho tất cả các phép tính tiền tệ để tránh sai số làm tròn.
- Định dạng làm tròn tiền tệ theo chuẩn HALF_UP (làm tròn lên từ 0.5) về hàng đơn vị (scale = 0).
- Tạo cấu trúc các class POJO giả định cần thiết như `Order`, `OrderItem`, `CustomerRank` ngắn gọn ngay trong cùng file/phản hồi để code có thể biên dịch được.

Hãy suy luận từng bước một thật cẩn thận trước khi đưa ra mã nguồn Java cuối cùng.

```

---

## 3. Minh Chứng Chạy Thực Tế (Bản Log Phản Hồi Từ AI)

*Dưới đây là toàn bộ nội dung phản hồi logic, các phép tính dry-run và mã nguồn Java được sinh ra hoàn chỉnh bởi AI:*

---

# PHẢN HỒI TỪ AI: THUẬT TOÁN TÍNH TOÁN KHUYẾN MÃI SPEEDYCART

Để giải quyết bài toán tính toán dòng tiền phức tạp này một cách chính xác, tôi sẽ tiến hành bóc tách logic theo từng bước dưới đây.

## Bước 1: Phân Tích Thứ Tự Ưu Tiên Tính Toán (Logic & Order Analysis)

Thứ tự xử lý chính xác và hợp pháp về mặt tài chính - kế toán phải tuân theo luồng sau:

1. **Tính tổng tiền gốc (Gross Subtotal):** Gom tổng giá trị niêm yết của toàn bộ mặt hàng.
2. **Trừ giảm giá trực tiếp trên sản phẩm (Product Discounted Subtotal):** Đây là giá bán thực tế của sản phẩm tại thời điểm mua. Giá trị này dùng làm căn cứ để xét các điều kiện khuyến mãi ở tầng đơn hàng (như điều kiện tối thiểu áp Coupon).
3. **Trừ mã giảm giá đơn hàng (Coupon Discount):** Áp dụng trên tổng tiền sản phẩm đã giảm.
4. **Trừ chiết khấu thành viên (Loyalty Discount):** Áp dụng trên số tiền khách hàng thực tế phải trả cho hàng hóa sau khi đã hưởng mọi ưu đãi chung (Coupon).
5. **Tính Phí vận chuyển (Shipping Fee):** Phí vận chuyển phụ thuộc vào tổng giá trị hàng hóa thực tế khách mua (sau chiết khấu, trước thuế). Do đó, nó phải được xét điều kiện miễn phí (Free Ship) tại bước này.
6. **Tính thuế VAT:** Thuế suất VAT (10%) được tính trên tổng giá trị dịch vụ/hàng hóa mà khách hàng tiêu dùng (Tổng tiền sau chiết khấu). *Lưu ý: Phí vận chuyển thông thường không chịu thuế VAT của đơn hàng thương mại điện tử trực tiếp này hoặc đã bao gồm thuế dịch vụ vận chuyển riêng, do đó VAT chỉ tính trên tổng tiền hàng sau chiết khấu.*
7. **Tổng tiền cuối cùng (Final Total):** Bằng tổng tiền hàng sau chiết khấu + Thuế VAT + Phí vận chuyển.

---

## Bước 2: Công Thức Tính Toán Chi Tiết (Formulas)

Gọi các biến số qua các bước:

* $T_0$: Tổng tiền gốc.
* $T_1$: Tổng tiền sau giảm giá sản phẩm.
* $T_2$: Tổng tiền sau áp Coupon.
* $T_3$: Tổng tiền sau chiết khấu thành viên.
* $V$: Tiền thuế VAT.
* $S$: Phí vận chuyển.
* $T_{final}$: Tổng số tiền khách thanh toán cuối cùng.

**Các công thức:**

1. $$T_0 = \sum (\text{Giá gốc Item} \times \text{Số lượng})$$


2. $$T_1 = \sum ((\text{Giá gốc Item} - \text{Giảm giá Item}) \times \text{Số lượng})$$


3. Nếu $T_1 \ge 500,000 \rightarrow T_2 = T_1 - 50,000$ (Ngược lại $T_2 = T_1$).
4. Hạng Gold:
   $$T_3 = T_2 \times (1 - 0.05)$$


5. Xét Shipping Fee ($S$):
* Nếu $T_3 > 1,000,000 \rightarrow S = 0$
* Nếu $T_3 \le 1,000,000 \rightarrow S = 30,000 + (\text{Số km} - 10) \times 5,000$ (nếu số km > 10).


6. Thuế VAT:
   $$V = T_3 \times 0.10$$


7. Tổng số tiền cuối cùng:
   $$T_{final} = T_3 + V + S$$



---

## Bước 3: Chạy Thử Bằng Tay (Dry-run với Test Case)

**Thông tin đầu vào:**

* Sản phẩm A: 2 item $\times$ 400,000 VND, giảm 10%.
* Sản phẩm B: 1 item $\times$ 300,000 VND, không giảm.
* Coupon: Giảm 50,000 VND (đơn tối thiểu 500,000 VND).
* Khách hàng: Gold (Giảm 5%).
* Khoảng cách: 12km.

**Tiến trình tính toán:**

* **Bước 3.1: Tính tổng tiền gốc ($T_0$)**
* $T_0 = (400,000 \times 2) + (300,000 \times 1) = 800,000 + 300,000 = 1,100,000$ VND.


* **Bước 3.2: Tính tổng tiền sau giảm giá sản phẩm ($T_1$)**
* Sản phẩm A giảm 10%: $400,000 \times 0.10 = 40,000$ VND $\rightarrow$ Giá mới: 360,000 VND.
* $T_1 = (360,000 \times 2) + (300,000 \times 1) = 720,000 + 300,000 = 1,020,000$ VND.


* **Bước 3.3: Áp dụng Mã giảm giá ($T_2$)**
* Kiểm tra điều kiện: $T_1 = 1,020,000 \ge 500,000$ VND (Thỏa mãn điều kiện).
* $T_2 = 1,020,000 - 50,000 = 970,000$ VND.


* **Bước 3.4: Áp dụng Chiết khấu thành viên Gold ($T_3$)**
* Hạng Gold giảm 5%: $970,000 \times 0.05 = 48,500$ VND.
* $T_3 = 970,000 - 48,500 = 921,500$ VND.


* **Bước 3.5: Tính Phí vận chuyển ($S$)**
* Kiểm tra điều kiện miễn phí ship: $T_3 = 921,500$ VND. Vì $921,500 \le 1,000,000$ VND nên **Không được miễn phí ship**.
* Tính phí ship với khoảng cách 12km: Khoảng cách vượt mức = $12 - 10 = 2$ km.
* $S = 30,000 + (2 \times 5,000) = 30,000 + 10,000 = 40,000$ VND.


* **Bước 3.6: Tính Thuế VAT ($V$)**
* $V = T_3 \times 10\% = 921,500 \times 0.10 = 92,150$ VND.


* **Bước 3.7: Tính Tổng tiền cuối cùng ($T_{final}$)**
* $T_{final} = T_3 + V + S = 921,500 + 92,150 + 40,000 = 1,053,650$ VND.



**Kết quả Dry-run:** Khách hàng cần thanh toán **1,053,650 VND**.

---

## Bước 4: Triển Khai Mã Nguồn Java (OrderCalculator)

Dưới đây là toàn bộ mã nguồn Java được thiết kế chuẩn cấu trúc, sử dụng `BigDecimal` độc lập phục vụ mục đích tính toán tiền tệ chính xác:

```java
package com.speedycart.finance;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

// --- DOMAIN MODELS (POJO Giả định) ---
enum CustomerRank {
    NORMAL, GOLD, PLATINUM
}

class OrderItem {
    private BigDecimal originalPrice;
    private BigDecimal productDiscountAmount; // Số tiền giảm trực tiếp trên 1 sản phẩm
    private int quantity;

    public OrderItem(double originalPrice, double productDiscountAmount, int quantity) {
        this.originalPrice = BigDecimal.valueOf(originalPrice);
        this.productDiscountAmount = BigDecimal.valueOf(productDiscountAmount);
        this.quantity = quantity;
    }

    public BigDecimal getOriginalPrice() { return originalPrice; }
    public BigDecimal getProductDiscountAmount() { return productDiscountAmount; }
    public int getQuantity() { return quantity; }
}

class Order {
    private List<OrderItem> items;
    private boolean hasCoupon;
    private BigDecimal couponAmount;
    private CustomerRank customerRank;
    private double shippingDistanceKm;

    public Order(List<OrderItem> items, boolean hasCoupon, double couponAmount, CustomerRank customerRank, double shippingDistanceKm) {
        this.items = items;
        this.hasCoupon = hasCoupon;
        this.couponAmount = BigDecimal.valueOf(couponAmount);
        this.customerRank = customerRank;
        this.shippingDistanceKm = shippingDistanceKm;
    }

    public List<OrderItem> getItems() { return items; }
    public boolean isHasCoupon() { return hasCoupon; }
    public BigDecimal getCouponAmount() { return couponAmount; }
    public CustomerRank getCustomerRank() { return customerRank; }
    public double getShippingDistanceKm() { return shippingDistanceKm; }
}

// --- CORE CALCULATOR SERVICE ---
public class OrderCalculator {

    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");
    private static final BigDecimal COUPON_MIN_ORDER = new BigDecimal("500000");
    private static final BigDecimal FREE_SHIP_MIN_ORDER = new BigDecimal("1000000");

    public BigDecimal calculateTotal(Order order) {
        // Bước 3.1 & 3.2: Tính tổng tiền sau giảm giá sản phẩm
        BigDecimal productDiscountedSubtotal = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {
            BigDecimal finalItemPrice = item.getOriginalPrice().subtract(item.getProductDiscountAmount());
            BigDecimal itemTotal = finalItemPrice.multiply(BigDecimal.valueOf(item.getQuantity()));
            productDiscountedSubtotal = productDiscountedSubtotal.add(itemTotal);
        }

        // Bước 3.3: Áp dụng mã Coupon giảm giá đơn hàng
        BigDecimal subtotalAfterCoupon = productDiscountedSubtotal;
        if (order.isHasCoupon() && productDiscountedSubtotal.compareTo(COUPON_MIN_ORDER) >= 0) {
            subtotalAfterCoupon = productDiscountedSubtotal.subtract(order.getCouponAmount());
        }

        // Bước 3.4: Áp dụng Chiết khấu thành viên (Loyalty Discount)
        BigDecimal loyaltyDiscountRate = BigDecimal.ZERO;
        if (order.getCustomerRank() == CustomerRank.GOLD) {
            loyaltyDiscountRate = new BigDecimal("0.05");
        } else if (order.getCustomerRank() == CustomerRank.PLATINUM) {
            loyaltyDiscountRate = new BigDecimal("0.10");
        }
        
        BigDecimal loyaltyDiscountAmount = subtotalAfterCoupon.multiply(loyaltyDiscountRate);
        BigDecimal subtotalAfterLoyalty = subtotalAfterCoupon.subtract(loyaltyDiscountAmount);

        // Bước 3.5: Tính Phí vận chuyển (Shipping Fee)
        BigDecimal shippingFee = BigDecimal.ZERO;
        if (subtotalAfterLoyalty.compareTo(FREE_SHIP_MIN_ORDER) <= 0) {
            BigDecimal baseShipFee = new BigDecimal("30000");
            double distance = order.getShippingDistanceKm();
            if (distance > 10) {
                double extraKm = Math.ceil(distance - 10);
                BigDecimal extraShipFee = BigDecimal.valueOf(extraKm).multiply(new BigDecimal("5000"));
                shippingFee = baseShipFee.add(extraShipFee);
            } else {
                shippingFee = baseShipFee;
            }
        }

        // Bước 3.6: Tính thuế VAT (10% trên tổng tiền sau chiết khấu)
        BigDecimal vatAmount = subtotalAfterLoyalty.multiply(VAT_RATE);

        // Bước 3.7: Tính tổng tiền cuối cùng phải thanh toán
        BigDecimal finalTotal = subtotalAfterLoyalty.add(vatAmount).add(shippingFee);

        // Làm tròn số về hàng đơn vị theo chuẩn kế toán HALF_UP
        return finalTotal.setScale(0, RoundingMode.HALF_UP);
    }
}

```