# IT212_HW03

## Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

---

## 1. Giải thích lý do prompt cũ thất bại

### Prompt cũ

```text
Tìm lỗi và sửa code giúp tôi
```

### Lý do thất bại

* Prompt cũ quá chung chung, không cung cấp **ngữ cảnh nghiệp vụ** cho AI.
* AI chỉ nhìn đoạn code dưới góc độ kỹ thuật, nên có thể nghĩ đoạn code không sai cú pháp và vẫn chạy bình thường.
* Lỗi trong bài này là **lỗi logic nghiệp vụ**, không phải lỗi cú pháp.
* Nếu không nói rõ Business Rule là **“Đơn hàng từ 500.000 VNĐ trở lên (>=) mới được freeship”**, AI khó biết toán tử `>` đang sai.
* AI có thể chỉ tập trung vào việc làm code gọn hơn, ví dụ rút gọn:

```java
return order.getTotalAmount() > 500000;
```

* Tuy nhiên, cách sửa này vẫn giữ nguyên lỗi nghiệp vụ vì đơn hàng đúng **500.000 VNĐ** vẫn không được freeship.
* Vì vậy, việc giao phó hoàn toàn cho AI tìm lỗi mà không cung cấp context nghiệp vụ dễ khiến AI bỏ qua lỗi quan trọng.

---

## 2. Prompt nâng cao đã thiết kế

````markdown
Đóng vai Senior Java Developer có kinh nghiệm review code và phát hiện lỗi logic nghiệp vụ trong hệ thống E-commerce.

Mục tiêu:
Phân tích đoạn code Java bên dưới, đối chiếu với Business Rule được cung cấp, chỉ ra lỗi logic nếu có và refactor lại hàm theo tiêu chuẩn Clean Code.

Ngữ cảnh nghiệp vụ:
Hệ thống TechShop có tính năng kiểm tra điều kiện freeship cho đơn hàng. Khách hàng đang khiếu nại vì một số đơn hàng đủ điều kiện nhưng vẫn bị thu phí vận chuyển.

Business Rule bắt buộc:
- Đơn hàng từ 500.000 VNĐ trở lên được freeship.
- Điều kiện đúng phải là tổng tiền đơn hàng >= 500000.
- Đơn hàng đúng 500.000 VNĐ cũng phải được freeship.

Ràng buộc:
- Không thay đổi tên class nếu không cần thiết.
- Không thêm database, API, thư viện ngoài hoặc logic không liên quan.
- Phải chỉ ra rõ lỗi toán tử logic nếu có.
- Refactor lại hàm để loại bỏ if-else thừa.
- Tránh magic number bằng cách đưa ngưỡng freeship thành constant.
- Code sau refactor phải rõ ràng, dễ bảo trì và đúng Business Rule.

Định dạng đầu ra:
- Phần 1: Giải thích lỗi logic đang tồn tại.
- Phần 2: Mã nguồn Java sau khi refactor, đặt trong code block Java.

Đoạn code cần phân tích:

```java
public class ShippingService {
    public boolean isFreeShipping(Order order) {
        if (order.getTotalAmount() > 500000) {
            return true;
        } else {
            return false;
        }
    }
}
````

````

---

## 3. Kết quả AI trả về sau khi chạy Prompt

### Phần 1: Giải thích lỗi logic

- Lỗi nằm ở điều kiện:

```java
order.getTotalAmount() > 500000
````

* Theo Business Rule, đơn hàng **từ 500.000 VNĐ trở lên** sẽ được freeship.
* Điều này có nghĩa là điều kiện đúng phải dùng toán tử `>=`, không phải `>`.
* Với code hiện tại, đơn hàng có tổng tiền đúng **500.000 VNĐ** sẽ không được freeship vì `500000 > 500000` trả về `false`.
* Đây là lỗi logic nghiệp vụ, không phải lỗi cú pháp.
* Ngoài ra, khối `if-else` đang thừa vì điều kiện đã trả về giá trị boolean.

---

## 4. Mã nguồn Java sau khi Refactor

```java
public class ShippingService {

    private static final long FREE_SHIPPING_THRESHOLD = 500_000L;

    public boolean isFreeShipping(Order order) {
        return order.getTotalAmount() >= FREE_SHIPPING_THRESHOLD;
    }
}
```

---

## 5. Giải thích phần Refactor

* Đã sửa toán tử từ `>` thành `>=` để đúng với Business Rule.
* Đơn hàng đúng **500.000 VNĐ** hiện đã được freeship.
* Đã loại bỏ khối `if-else` thừa vì biểu thức so sánh đã trả về boolean.
* Đã đưa số `500000` thành constant `FREE_SHIPPING_THRESHOLD` để tránh magic number.
* Tên constant giúp code dễ hiểu hơn và dễ bảo trì nếu sau này ngưỡng freeship thay đổi.

---

## 6. Kết luận

* Prompt cũ thất bại vì không cung cấp Business Rule rõ ràng cho AI.
* Với lỗi logic nghiệp vụ, AI cần có ngữ cảnh để đối chiếu giữa code và yêu cầu thực tế.
* Prompt nâng cao đã cung cấp đầy đủ:

  * Vai trò.
  * Mục tiêu.
  * Ngữ cảnh.
  * Business Rule.
  * Ràng buộc.
  * Định dạng đầu ra.
* Nhờ đó, AI có thể phát hiện đúng lỗi toán tử `>` thay vì `>=`, đồng thời refactor code sạch hơn theo tiêu chuẩn Clean Code.
