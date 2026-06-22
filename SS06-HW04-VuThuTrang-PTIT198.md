## **Nội dung Prompt học tập kiến thức kỹ thuật nâng cao**

Bạn là Senior Java Architect và Spring WebFlux Expert có kinh nghiệm xây dựng hệ thống E-Commerce quy mô lớn.

### **Bối cảnh**

Tôi đang phát triển hệ thống SpeedyCart.

Sau khi khách hàng đặt hàng thành công, hệ thống cần gửi thông tin đơn hàng sang đối tác vận chuyển thông qua REST API.

Yêu cầu của Tech Lead:

* Không được làm chậm luồng xử lý chính.  
* API vận chuyển phải được gọi bất đồng bộ.  
* Sử dụng Spring WebFlux WebClient.  
* Có khả năng mở rộng cho hàng chục nghìn đơn hàng đồng thời.

Tôi chưa có kinh nghiệm sử dụng WebClient.

### **Nhiệm vụ 1: Level-based Explanation**

Hãy giải thích cơ chế hoạt động của WebClient theo 2 cấp độ.

#### **Cấp độ 1 – Beginner**

* Giải thích bằng ngôn ngữ đơn giản.  
* Sử dụng phép ẩn dụ thực tế như:  
  * Đặt món ăn tại nhà hàng.  
  * Gọi điện tổng đài.  
  * Đặt ship đồ ăn.

Trình bày:

* Blocking là gì.  
* Non-blocking là gì.  
* Vì sao WebClient nhanh hơn RestTemplate.

#### **Cấp độ 2 – Senior Developer**

Giải thích chuyên sâu:

* Event Loop  
* Reactive Programming  
* Reactive Streams  
* Publisher / Subscriber  
* Backpressure  
* Mono  
* Flux  
* Netty  
* Thread Utilization

Mô tả chi tiết luồng xử lý request từ lúc gửi API đến khi nhận response.

### **Nhiệm vụ 2: Comparative Analysis**

Lập bảng so sánh giữa:

* RestTemplate  
* WebClient

Theo các tiêu chí:

* Kiểu xử lý  
* Blocking / Non-blocking  
* Số lượng Thread tiêu thụ  
* Mức sử dụng RAM  
* Throughput  
* Độ trễ  
* Khả năng mở rộng  
* Hiệu năng khi xử lý 10.000 request đồng thời  
* Độ phù hợp cho Microservices

Đưa ra kết luận nên sử dụng công nghệ nào cho hệ thống E-Commerce lớn.

### **Nhiệm vụ 3: Practical Example**

Sinh mã nguồn Spring Boot hoàn chỉnh.

Tạo class:

DeliveryIntegrationService

Yêu cầu:

* Sử dụng Spring WebFlux WebClient.  
* Gửi POST Request tới API vận chuyển.  
* Body là DeliveryRequest.  
* Trả về DeliveryResponse.  
* Cấu hình Connection Timeout \= 5 giây.  
* Retry tối đa 3 lần khi:  
  * Timeout.  
  * Connection Error.  
  * Network Error.  
* Sau 3 lần vẫn lỗi thì ném Exception.  
* Sử dụng:  
  * Lombok  
  * @Slf4j  
* Ghi log:  
  * Request thành công.  
  * Retry.  
  * Thất bại hoàn toàn.  
* Áp dụng Clean Code.  
* Tương thích Spring Boot 3.x.

### **Định dạng đầu ra**

1. Beginner Explanation  
2. Senior Explanation  
3. Bảng so sánh RestTemplate vs WebClient  
4. Kiến trúc khuyến nghị  
5. DeliveryIntegrationService hoàn chỉnh  
6. Giải thích mã nguồn

# **Minh chứng phản hồi AI**

## **1\. Beginner Explanation**

### **Blocking là gì?**

Hãy tưởng tượng bạn đi nhà hàng.

Bạn gọi món

↓

Đứng chờ đầu bếp nấu

↓

Nhận món

↓

Mới được làm việc khác

Đó chính là Blocking.

Thread sẽ bị giữ lại trong suốt thời gian chờ phản hồi.

### **Non-blocking là gì?**

Bạn gọi món

↓

Nhận số thứ tự

↓

Đi làm việc khác

↓

Khi món ăn xong nhà hàng gọi bạn quay lại

Đó là Non-blocking.

Thread không bị giữ lại.

Có thể xử lý nhiều công việc khác trong lúc chờ.

### **Vì sao WebClient nhanh hơn?**

RestTemplate:

1 request

\= 1 thread chờ

WebClient:

1000 request

có thể dùng chỉ vài thread

Nên tiết kiệm tài nguyên hơn rất nhiều.

## **2\. Senior Developer Explanation**

### **Event Loop**

WebClient sử dụng Netty.

Netty hoạt động dựa trên Event Loop.

Một thread Event Loop có thể quản lý rất nhiều kết nối cùng lúc.

### **Reactive Streams**

Reactive Streams gồm:

Publisher

↓

Subscriber

Publisher phát dữ liệu.

Subscriber nhận dữ liệu.

### **Mono**

Dùng khi:

0 hoặc 1 kết quả

Ví dụ:

Mono\<User\>

### **Flux**

Dùng khi:

0..N kết quả

Ví dụ:

Flux\<Order\>

### **Backpressure**

Cho phép Subscriber điều tiết tốc độ nhận dữ liệu.

Ngăn tràn bộ nhớ khi Publisher gửi quá nhanh.

### **Luồng xử lý**

Client

 ↓

WebClient

 ↓

Netty Event Loop

 ↓

Remote API

 ↓

Response

 ↓

Mono

 ↓

Subscriber

Không cần giữ một thread riêng cho mỗi request.

## **3\. So sánh RestTemplate và WebClient**

### **RestTemplate**

* Kiểu xử lý: Synchronous  
* Blocking: Có  
* Thread tiêu thụ: 10.000 request ≈ 10.000 thread  
* RAM tiêu thụ: Rất cao  
* Throughput: Trung bình  
* Độ trễ: Cao khi tải lớn  
* Khả năng mở rộng: Hạn chế  
* Microservices: Không khuyến nghị cho hệ thống lớn

### **WebClient**

* Kiểu xử lý: Asynchronous  
* Blocking: Không  
* Thread tiêu thụ: Chỉ vài chục thread  
* RAM tiêu thụ: Thấp  
* Throughput: Rất cao  
* Độ trễ: Thấp  
* Khả năng mở rộng: Rất tốt  
* Microservices: Khuyến nghị sử dụng

## **4\. Kiến trúc khuyến nghị**

Order Service

     |

     v

WebClient

     |

     v

Delivery API

     |

     v

Mono\<Response\>

Luồng đặt hàng không phải chờ API vận chuyển hoàn thành.

## **5\. DeliveryIntegrationService**

import io.netty.channel.ChannelOption;

import lombok.RequiredArgsConstructor;

import lombok.extern.slf4j.Slf4j;

import org.springframework.http.client.reactive.ReactorClientHttpConnector;

import org.springframework.stereotype.Service;

import org.springframework.web.reactive.function.client.WebClient;

import reactor.core.publisher.Mono;

import reactor.util.retry.Retry;

import java.time.Duration;

@Service

@RequiredArgsConstructor

@Slf4j

public class DeliveryIntegrationService {

    private final WebClient webClient;

    public Mono\<DeliveryResponse\> sendOrder(

            DeliveryRequest request) {

        return webClient

                .post()

                .uri("/api/orders")

                .bodyValue(request)

                .retrieve()

                .bodyToMono(DeliveryResponse.class)

                .doOnSuccess(response \-\>

                        log.info(

                                "Delivery request success. orderId={}",

                                request.getOrderId()

                        ))

                .retryWhen(

                        Retry.fixedDelay(3,

                                Duration.ofSeconds(1))

                                .doBeforeRetry(signal \-\>

                                        log.warn(

                                                "Retry delivery API. Attempt={}",

                                                signal.totalRetries() \+ 1

                                        ))

                )

                .doOnError(error \-\>

                        log.error(

                                "Delivery API failed after retries",

                                error

                        ));

    }

}

## **6\. WebClient Configuration**

import io.netty.channel.ChannelOption;

import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;

import org.springframework.http.client.reactive.ReactorClientHttpConnector;

import org.springframework.web.reactive.function.client.WebClient;

import reactor.netty.http.client.HttpClient;

import java.time.Duration;

@Configuration

public class WebClientConfig {

    @Bean

    public WebClient webClient() {

        HttpClient httpClient \=

                HttpClient.create()

                        .option(

                                ChannelOption.CONNECT\_TIMEOUT\_MILLIS,

                                5000

                        )

                        .responseTimeout(

                                Duration.ofSeconds(5)

                        );

        return WebClient.builder()

                .baseUrl("https://delivery-api.com")

                .clientConnector(

                        new ReactorClientHttpConnector(

                                httpClient

                        )

                )

                .build();

    }

}

## **Kết luận**

* RestTemplate sử dụng Blocking I/O nên không phù hợp cho hệ thống tải lớn.  
* WebClient sử dụng Non-blocking I/O dựa trên Netty Event Loop nên tối ưu tài nguyên hơn rất nhiều.  
* Với hệ thống xử lý hàng nghìn hoặc hàng chục nghìn đơn hàng đồng thời, WebClient là lựa chọn phù hợp để tích hợp API vận chuyển bất đồng bộ trong Spring Boot 3.x.

