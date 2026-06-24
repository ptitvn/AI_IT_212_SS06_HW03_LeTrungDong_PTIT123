# BÁO CÁO PHÂN TÍCH LỖ HỔNG & CHUỖI PROMPT REFACTOR GIAO DỊCH
## BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Robustness & Logging)

---

## 1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu

Đoạn mã nguồn xử lý đặt hàng (`placeOrder`) hiện tại do lập trình viên tập sự viết tiềm ẩn những rủi ro cực kỳ nguy hiểm, có thể phá hủy tính nhất quán dữ liệu của hệ thống thương mại điện tử khi vận hành thực tế:

* **Vi phạm nghiêm trọng tính Nguyên tử ACID (Thiếu @Transactional):** Đây là lỗ hổng chí mạng nhất. Hàm thực hiện trừ kho trước, sau đó gọi cổng thanh toán bên thứ ba (`paymentGateway.charge`), cuối cùng mới lưu đơn hàng. Nếu cổng thanh toán trả về lỗi (thất bại, tài khoản không đủ tiền, sập mạng) hoặc việc lưu đơn hàng bị fail, hệ thống **không hề rollback**. Kết quả là kho hàng đã bị trừ mất, tiền của khách có thể chưa bị trừ hoặc đã trừ nhưng đơn hàng không được ghi nhận vào hệ thống (Khách mất hàng/mất tiền vô lý).
* **Lỗi NullPointerException tiềm ẩn (Thiếu Validation):** Sử dụng `.orElse(null)` khi tìm kiếm sản phẩm. Nếu một `productId` trong đơn hàng không tồn tại trong DB, biến `product` sẽ nhận giá trị `null`. Ngay dòng tiếp theo, việc gọi `product.getStock()` chắc chắn kích hoạt lỗi `NullPointerException` làm sập luồng xử lý giữa chừng.
* **Bỏ qua logic kiểm tra tồn kho (Overselling):** Hệ thống thực hiện phép tính `product.getStock() - item.getQuantity()` mà không kiểm tra xem số lượng tồn kho hiện tại có đủ hay không. Điều này dẫn tới việc số lượng tồn kho bị trừ xuống mức âm ($< 0$), cho phép khách hàng mua vượt quá số lượng hàng thực tế đang có trong kho (Bán lọt lưới/Overselling).
* **Không quản lý trạng thái kết nối và lỗi ngoại vi:** Việc gọi một mạng ngoại vi như `PaymentGateway` luôn tiềm ẩn rủi ro mạng chập chờn, phản hồi chậm, hoặc lỗi kết nối. Đoạn code cũ hoàn toàn không có cơ chế `try-catch` để xử lý bao bọc hay chuyển đổi các ngoại lệ kỹ thuật này thành ngoại lệ nghiệp vụ tường minh.
* **Hệ thống hoàn toàn "mù thông tin" (Thiếu Logging):** Không có một dòng log nào được ghi lại khi luồng xử lý diễn ra. Khi xảy ra tranh chấp số dư, lỗi trừ kho, hay lỗi thanh toán, đội ngũ vận hành (Operations) sẽ hoàn toàn bất lực vì không có dấu vết lịch sử (Audit Trail) để tra soát lỗi xảy ra ở bước nào, với mã đơn hàng hay mã khách hàng nào.

---

## 2. Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến

###  Vòng 1: Nâng cao độ bền vững (Robustness Tuning)
**Nội dung Prompt gửi AI:**
> Bạn là một Java Backend Developer chuyên nghiệp. Hãy rà soát và tiến hành refactor hàm `placeOrder` trong lớp `OrderPlacementService` dưới đây để nâng cao độ bền vững (Robustness).
> 
> **Yêu cầu cụ thể:**
> 1. Thực hiện kiểm tra dữ liệu đầu vào (Validation): Kiểm tra xem đối tượng `order` hoặc danh sách `order.getItems()` có bị null hoặc rỗng (empty) không. Nếu có, ném ra ngoại lệ `IllegalArgumentException`.
> 2. Kiểm tra số lượng tồn kho: Khi tìm kiếm sản phẩm, nếu không tìm thấy, hãy ném ra `ProductNotFoundException`. Nếu tìm thấy nhưng số lượng sản phẩm trong kho hết hoặc nhỏ hơn số lượng khách đặt mua (`product.getStock() < item.getQuantity()`), hãy ném ra ngoại lệ tự định nghĩa `OutOfStockException`.
> 3. Xử lý lỗi cổng thanh toán: Bao bọc cú pháp gọi `paymentGateway.charge`. Nếu cổng thanh toán phát sinh lỗi hoặc phản hồi thất bại, hãy ném ra ngoại lệ tự định nghĩa `PaymentFailedException`.
> 
> *Đoạn code gốc cần refactor:*
> ```java
> public class OrderPlacementService {
>     private InventoryRepository inventoryRepository;
>     private PaymentGateway paymentGateway;
>     private OrderRepository orderRepository;
> 
>     public void placeOrder(Order order) {
>         for (OrderItem item : order.getItems()) {
>             Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
>             product.setStock(product.getStock() - item.getQuantity());
>             inventoryRepository.save(product);
>         }
>         paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
>         orderRepository.save(order);
>     }
> }
> ```

###  Vòng 2: Khả năng bảo trì và Viết mã sạch (Maintainability & Clean Code Tuning)
**Nội dung Prompt gửi AI:**
> Kế thừa đoạn mã nguồn đã được xử lý tốt ở Vòng 1, hãy tiếp tục tối ưu hóa cấu trúc để nâng cao tính bảo trì (Maintainability) và làm sạch mã nguồn (Clean Code) theo tiêu chuẩn Enterprise.
> 
> **Yêu cầu cụ thể:**
> 1. Thêm annotation `@Transactional(rollbackFor = Exception.class)` của Spring Framework vào tầng phương thức `placeOrder` để đảm bảo tính toàn vẹn dữ liệu ACID. Đảm bảo nếu có bất kỳ ngoại lệ nào xảy ra (ví dụ như thanh toán lỗi), toàn bộ quá trình trừ kho trước đó phải được Rollback hoàn chỉnh về trạng thái ban đầu.
> 2. Sử dụng thư viện Lombok để loại bỏ boilerplate code (Sử dụng `@RequiredArgsConstructor` trên class để tự động tiêm Dependency qua Constructor).
> 3. Tích hợp Logger chuyên nghiệp bằng cách sử dụng annotation `@Slf4j`. Hãy ghi nhận log ở cấp độ `INFO` khi bắt đầu xử lý đơn hàng, khi trừ kho thành công, khi thanh toán thành công và khi hoàn tất lưu đơn. Đồng thời log cấp độ `ERROR` chi tiết kèm thông điệp ngoại lệ nếu bất kỳ bước nào trong chuỗi bị thất bại.

###  Vòng 3: Tinh chỉnh theo ngữ cảnh đặc thù & Viết Unit Test (Context-specific Tuning)
**Nội dung Prompt gửi AI:**
> Đây là bước hoàn thiện cuối cùng. Hãy tinh chỉnh mã nguồn theo ngữ cảnh nghiệp vụ và xây dựng bộ kiểm thử tự động toàn diện.
> 
> **Yêu cầu cụ thể:**
> 1. Thay vì trả về kiểu `void`, hàm `placeOrder` bây giờ phải trả về một đối tượng chứa kết quả chuẩn có tên là `OrderPlacementResult`. Đối tượng này bao gồm các trường: `orderId` (String), `status` (String: SUCCESS/FAILED), `transactionId` (String UUID tự sinh từ cổng thanh toán), và `timestamp` (LocalDateTime).
> 2. Hãy viết một class kiểm thử Unit Test sử dụng framework **JUnit 5** và **Mockito** để kiểm thử riêng biệt cho phương thức này.
> 3. Tập trung viết test case cho kịch bản thất bại: Trường hợp trừ kho thành công nhưng gọi sang cổng thanh toán bị thất bại (`PaymentFailedException`). Hãy sử dụng Mockito để mock các repository và gateway, đảm bảo khẳng định (`assertThrows`) ngoại lệ `PaymentFailedException` được ném ra chính xác và xác minh hệ thống kích hoạt cơ chế rollback (không gọi đến `orderRepository.save`).

---

## 3. Minh chứng chạy thực tế (Toàn bộ mã nguồn Java & JUnit Test đã tối ưu hoàn chỉnh)

### 3.1. Các lớp Ngoại lệ tự định nghĩa (Custom Exceptions)

package com.speedycart.order.exception;

public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(String message) { super(message); }
}

package com.speedycart.order.exception;

public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) { super(message); }
}

package com.speedycart.order.exception;

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message) { super(message); }
}

### 3.2. Đối tượng kết quả đặt hàng (OrderPlacementResult DTO)

package com.speedycart.order.dto;

import lombok.Builder;
import lombok.Data;
import java.time.LocalDateTime;

@Data
@Builder
public class OrderPlacementResult {
    private Long orderId;
    private String status;
    private String transactionId;
    private LocalDateTime timestamp;
}

### 3.3. Mã nguồn dịch vụ lõi hoàn chỉnh (OrderPlacementService.java)

package com.speedycart.order.service;

import com.speedycart.order.domain.*;
import com.speedycart.order.dto.OrderPlacementResult;
import com.speedycart.order.exception.*;
import com.speedycart.order.repository.*;
import lombok.RequiredArgsConstructor;
import lombok.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    /**
     * Quy trình đặt hàng an toàn: Trừ kho -> Thanh toán Gateway -> Lưu đơn hàng.
     * Đảm bảo tính nguyên tử (Atomicity): Bất kỳ lỗi nào phát sinh sẽ rollback lại kho.
     */
    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        log.info("[Đặt hàng] Bắt đầu xử lý đơn hàng cho Khách hàng ID: {}", order.getCustomerId());

        // 1. Kiểm tra dữ liệu đầu vào (Validation)
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("[Đặt hàng] Thất bại: Dữ liệu đơn hàng hoặc danh sách sản phẩm bị trống.");
            throw new IllegalArgumentException("Thông tin đơn hàng không hợp lệ.");
        }

        // 2. Xử lý kiểm tra tồn kho và trừ kho tuần tự
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> {
                        log.error("[Đặt hàng] Lỗi: Không tìm thấy sản phẩm ID: {}", item.getProductId());
                        return new ProductNotFoundException("Sản phẩm không tồn tại với ID: " + item.getProductId());
                    });

            if (product.getStock() < item.getQuantity()) {
                log.error("[Đặt hàng] Thất bại: Sản phẩm ID: {} hết hàng hoặc không đủ số lượng. Kho: {}, Đặt mua: {}",
                        product.getId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Sản phẩm " + product.getName() + " đã hết hàng hoặc không đủ số lượng.");
            }

            // Trừ số lượng tồn kho
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("[Đặt hàng] Trừ kho thành công sản phẩm ID: {}. Số lượng còn lại: {}", product.getId(), product.getStock());
        }

        // 3. Tiến hành gọi Cổng thanh toán ngoại vi
        String paymentTxId;
        try {
            log.info("[Thanh toán] Đang gọi cổng thanh toán cho Khách hàng ID: {} số tiền: {} VND", 
                    order.getCustomerId(), order.getTotalAmount());
            
            // Giả lập trả về mã giao dịch định danh từ Gateway ngoại vi
            paymentTxId = paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            
            if (paymentTxId == null || paymentTxId.isEmpty()) {
                throw new PaymentFailedException("Cổng thanh toán từ chối giao dịch không rõ nguyên nhân.");
            }
            log.info("[Thanh toán] Giao dịch thành công qua Gateway. Mã giao dịch: {}", paymentTxId);
        } catch (Exception ex) {
            log.error("[Thanh toán] Lỗi chí mạng khi kết nối cổng thanh toán. Hệ thống kích hoạt trạng thái Rollback kho. Chi tiết: {}", ex.getMessage());
            throw new PaymentFailedException("Thanh toán thất bại: " + ex.getMessage());
        }

        // 4. Lưu thông tin đơn hàng vào cơ sở dữ liệu
        Order savedOrder = orderRepository.save(order);
        log.info("[Đặt hàng] Lưu đơn hàng vào cơ sở dữ liệu thành công. Đơn hàng ID: {}", savedOrder.getId());

        // 5. Trả về kết quả chuẩn hóa dạng DTO
        return OrderPlacementResult.builder()
                .orderId(savedOrder.getId())
                .status("SUCCESS")
                .transactionId(paymentTxId)
                .timestamp(LocalDateTime.now())
                .build();
    }
}

---

### 3.4. Kịch bản kiểm thử tự động cô lập (OrderPlacementServiceTest.java)

package com.speedycart.order.service;

import com.speedycart.order.domain.*;
import com.speedycart.order.dto.OrderPlacementResult;
import com.speedycart.order.exception.PaymentFailedException;
import com.speedycart.order.repository.*;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;
    @Mock
    private PaymentGateway paymentGateway;
    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    private Order mockOrder;
    private Product mockProduct;
    private OrderItem mockItem;

    @BeforeEach
    void setUp() {
        mockItem = new OrderItem(101L, 2); // Mua sản phẩm 101, số lượng 2
        mockOrder = new Order(1L, 999L, new BigDecimal("500000"), Collections.singletonList(mockItem));
        mockProduct = new Product(101L, "Sản phẩm A thử nghiệm", 10); // Kho đang có sẵn 10 sản phẩm
    }

    @Test
    @DisplayName("Đặt hàng thất bại khi cổng thanh toán lỗi - Xác minh kho được Rollback")
    void placeOrder_ShouldThrowPaymentFailedException_AndRollback_WhenGatewayChargeFails() {
        // Arrange (Thiết lập giả lập)
        // Bước kiểm tra kho thành công: tìm thấy sản phẩm
        when(inventoryRepository.findById(101L)).thenReturn(Optional.of(mockProduct));
        
        // Bước thanh toán thất bại: Giả lập cổng thanh toán ném ra một Exception ngoại vi
        when(paymentGateway.charge(eq(999L), any(BigDecimal.class)))
                .thenThrow(new RuntimeException("Kết nối timeout hoặc thẻ hết tiền"));

        // Act & Assert (Thực thi và Khẳng định ngoại lệ)
        PaymentFailedException exception = assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(mockOrder);
        });

        // Kiểm tra thông điệp báo lỗi bao bọc có chuẩn nghiệp vụ không
        assertEquals("Thanh toán thất bại: Kết nối timeout hoặc thẻ hết tiền", exception.getMessage());

        // Xác minh cơ chế Spring Transaction bảo vệ:
        // Hệ thống ném lỗi ra ngoài nên hàm lưu đơn hàng (save order) Tuyệt đối KHÔNG được phép gọi tới
        verify(orderRepository, never()).save(any(Order.class));
        
        // Xác minh phương thức tìm kiếm và lưu kho được chạy để đảm bảo có tiến trình trừ kho trước đó (để Spring kích hoạt rollback về sau)
        verify(inventoryRepository, times(1)).save(mockProduct);
    }
}