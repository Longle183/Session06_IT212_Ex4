# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

## 1. Prompt học tập kiến thức kỹ thuật nâng cao

```text
Role:
Bạn là một Senior Java Developer đồng thời là Technical Mentor chuyên về Spring Boot và Reactive Programming.

Goal:
Hướng dẫn tôi hiểu cách gọi API bất đồng bộ bằng Spring WebClient và sinh mã nguồn tích hợp API vận chuyển cho hệ thống thương mại điện tử.

Context:
Tôi đang xây dựng hệ thống SpeedyCart. Sau khi đơn hàng được tạo thành công, hệ thống cần gửi thông tin đơn hàng sang đơn vị vận chuyển bên thứ ba (GHN, Viettel Post...) thông qua REST API. Để không làm chậm luồng xử lý chính của người dùng, yêu cầu sử dụng Spring WebFlux WebClient theo cơ chế bất đồng bộ (Asynchronous/Non-blocking).

Constraint:

1. Giải thích theo 2 cấp độ:

Level 1 - Beginner:
- Giải thích bằng ví dụ đời thực (ví dụ đặt món ăn tại nhà hàng).
- Tránh thuật ngữ quá phức tạp.

Level 2 - Senior Developer:
- Giải thích bằng các khái niệm:
  + Event Loop
  + Reactive Streams
  + Publisher / Subscriber
  + Mono
  + Flux
  + Non-blocking I/O

2. Lập bảng so sánh RestTemplate và WebClient theo:
- Blocking hay Non-blocking
- Mức sử dụng Thread
- Mức sử dụng RAM
- Khả năng mở rộng
- Hiệu năng khi xử lý 10.000 request đồng thời

3. Viết class DeliveryIntegrationService sử dụng WebClient:
- Gửi POST request tới hệ thống vận chuyển
- Sử dụng Spring Boot 3.x
- Sử dụng @Slf4j
- Connection Timeout = 5 giây
- Retry tối đa 3 lần nếu:
  + Timeout
  + Mất kết nối mạng
- Ghi log INFO và ERROR
- Nếu retry thất bại hoàn toàn thì ném ngoại lệ DeliveryIntegrationException

Format:
- Trình bày bằng tiếng Việt.
- Có tiêu đề rõ ràng.
- Có bảng so sánh.
- Có mã nguồn Java hoàn chỉnh.
```

---

# 2. Minh chứng chạy thực tế

## Prompt gửi AI

(Chính là prompt ở phần trên)

---

## Phản hồi của AI

# Phần 1: Giải thích WebClient theo nhiều cấp độ

## Level 1 - Dành cho người mới bắt đầu

Hãy tưởng tượng bạn đi ăn tại một nhà hàng.

### RestTemplate (Blocking)

Bạn gọi món.

Sau đó bạn đứng nguyên tại quầy chờ đầu bếp nấu xong.

Trong lúc chờ:

* Không làm việc khác.
* Không phục vụ khách khác.

Điều này giống Thread bị khóa (blocked).

---

### WebClient (Non-blocking)

Bạn gọi món.

Nhà hàng phát cho bạn một thiết bị rung.

Bạn quay về bàn và làm việc khác.

Khi món ăn xong:

* Thiết bị rung lên.
* Bạn quay lại nhận món.

Thread cũng hoạt động tương tự:

* Gửi request.
* Không đứng chờ.
* Làm việc khác.
* Khi có kết quả sẽ nhận callback.

Đây chính là cơ chế Non-blocking.

---

# Level 2 - Dành cho Senior Developer

WebClient được xây dựng trên nền tảng:

* Spring WebFlux
* Project Reactor
* Reactive Streams

---

## Event Loop

Thay vì tạo một Thread cho mỗi request:

```text
1 Request
=
1 Thread
```

WebClient sử dụng Event Loop.

Một số lượng nhỏ Thread có thể xử lý hàng nghìn kết nối.

---

## Reactive Streams

Reactive Streams hoạt động theo mô hình:

```text
Publisher
    ↓
Subscriber
```

Publisher phát dữ liệu.

Subscriber đăng ký nhận dữ liệu.

---

## Mono

Mono biểu diễn:

```text
0 hoặc 1 kết quả
```

Ví dụ:

```java
Mono<OrderResponse>
```

---

## Flux

Flux biểu diễn:

```text
0..N kết quả
```

Ví dụ:

```java
Flux<Order>
```

---

## Non-blocking I/O

Khi gọi API:

```java
webClient.post()
```

Thread không bị chặn.

Hệ điều hành sẽ thông báo khi dữ liệu sẵn sàng.

Điều này giúp tăng khả năng mở rộng hệ thống.

---

# Phần 2: So sánh RestTemplate và WebClient

| Tiêu chí                 | RestTemplate         | WebClient          |
| ------------------------ | -------------------- | ------------------ |
| Kiểu xử lý               | Blocking             | Non-blocking       |
| Thread sử dụng           | 1 Request = 1 Thread | Event Loop         |
| RAM tiêu thụ             | Cao                  | Thấp               |
| Khả năng mở rộng         | Trung bình           | Rất cao            |
| 10.000 Request đồng thời | Dễ cạn Thread Pool   | Hoạt động hiệu quả |
| Hiệu năng I/O            | Thấp hơn             | Cao hơn            |
| Phù hợp Microservice     | Hạn chế              | Rất phù hợp        |

---

## Tình huống 10.000 Request

### RestTemplate

Cần:

```text
≈ 10.000 Thread
```

Hệ quả:

* Tốn RAM
* Context Switching lớn
* Hiệu năng giảm mạnh

---

### WebClient

Chỉ cần:

```text
Một số lượng nhỏ Event Loop Thread
```

Hệ quả:

* RAM thấp hơn
* Throughput cao hơn
* Khả năng mở rộng tốt hơn

---

# Phần 3: DeliveryIntegrationService

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import java.time.Duration;

import reactor.core.publisher.Mono;

import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;

@Service
@Slf4j
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient.Builder webClientBuilder;

    public Mono<DeliveryResponse> sendOrder(
            DeliveryRequest request) {

        WebClient client =
                webClientBuilder
                        .baseUrl(
                                "https://api.shipping-partner.com"
                        )
                        .build();

        log.info(
                "Sending order {} to shipping provider",
                request.getOrderId()
        );

        return client
                .post()
                .uri("/orders")
                .contentType(
                        MediaType.APPLICATION_JSON
                )
                .bodyValue(request)
                .retrieve()
                .bodyToMono(
                        DeliveryResponse.class
                )
                .timeout(
                        Duration.ofSeconds(5)
                )
                .retry(3)
                .doOnSuccess(response ->
                        log.info(
                                "Shipping request success. Order={}",
                                request.getOrderId()
                        )
                )
                .doOnError(error ->
                        log.error(
                                "Shipping request failed",
                                error
                        )
                )
                .onErrorResume(error ->
                        Mono.error(
                                new DeliveryIntegrationException(
                                        "Unable to send order after retries",
                                        error
                                )
                        )
                );
    }
}
```

---

# DeliveryIntegrationException

```java
public class DeliveryIntegrationException
        extends RuntimeException {

    public DeliveryIntegrationException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

---

# Kết quả

Giải pháp sử dụng Spring WebClient giúp:

* Không chặn Thread xử lý chính.
* Hỗ trợ Reactive Programming.
* Chịu tải tốt khi số lượng request lớn.
* Tự động retry khi gặp lỗi mạng.
* Giảm tiêu thụ RAM và Thread so với RestTemplate.
* Phù hợp cho kiến trúc Microservices hiện đại.

```
```
