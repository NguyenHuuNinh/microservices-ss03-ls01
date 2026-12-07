# Thiết kế kiến trúc phân rã (Decomposition) - Hệ thống TMĐT

## 1. Sơ đồ phân tách Service & Database (Bounded Contexts)

```mermaid
graph TD
    subgraph Customer_Bounded_Context [Customer Service - Port 8081]
        CS[CustomerController / Repository] --> CDB[(customer_db<br/>Table: customers)]
    end

    subgraph Product_Bounded_Context [Product Service - Port 8082]
        PS[ProductController / Repository] --> PDB[(product_db<br/>Table: products)]
    end

    subgraph Order_Bounded_Context [Order Service - Port 8083]
        OS[OrderController / Repository] --> ODB[(order_db<br/>Table: orders)]
    end

    OS -. "Tham chiếu gián tiếp qua customerId (API/Event)" .-> CS
```

## 2. Chi tiết các thực thể (Entities)

* **Customer Service (`customer_db`):**
    * `Customer`: `id`, `fullName`, `email`, `password`, `address`
* **Product Service (`product_db`):**
    * `Product`: `id`, `name`, `price`, `stockQuantity`, `description`
* **Order Service (`order_db`):**
    * `Order`: `id`, `customerId`, `orderDate`, `totalAmount`, `status`

## 3. Lý do Order chỉ lưu `customerId` thay vì lưu cả đối tượng `Customer`

1. **Đảm bảo tính độc lập dữ liệu (Database per Service):** Mỗi microservice sở hữu database vật lý riêng biệt. Việc không dùng đối tượng `Customer` giúp loại bỏ ràng buộc khóa ngoại (Foreign Key) giữa các database khác nhau.
2. **Giảm sự phụ thuộc chặt (Loose Coupling):** Nếu `Order` nhúng trực tiếp class `Customer`, bất kỳ thay đổi nào ở cấu trúc của `Customer` (ví dụ đổi tên trường hoặc thêm thuộc tính) sẽ làm ảnh hưởng và buộc phải biên dịch/triển khai lại `Order Service`.
3. **Độc lập về khả năng chịu lỗi và mở rộng (Fault Isolation & Scalability):** `Order Service` vẫn có thể tạo và lưu đơn hàng bình thường ngay cả khi `Customer Service` đang bảo trì hoặc quá tải, miễn là đã xác thực được `customerId`.
4. **Tránh dư thừa và sai lệch dữ liệu (Data Consistency):** Nếu lưu toàn bộ thông tin khách hàng vào bảng `orders`, khi khách hàng cập nhật địa chỉ hay email ở `Customer Service`, dữ liệu bên `Order Service` sẽ bị cũ và tốn công đồng bộ.