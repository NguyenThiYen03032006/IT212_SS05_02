# BÀI 2: Tối ưu Prompt với kỹ thuật Multiple Options, Trade-offs và Phân tích giả định (What-if Scenario)

## 1. Nội dung Prompt sau khi tối ưu

```text
Bạn là một Software Architect và Senior Java Backend Developer có kinh nghiệm thiết kế các hệ thống phân tán có khả năng chịu tải cao.

Bối cảnh:
Tôi đang xây dựng Notification Service cho một hệ thống có khoảng 1 triệu người dùng. Khi có chương trình khuyến mãi, hệ thống cần gửi email và SMS đến toàn bộ người dùng.

Hiện tại, nếu thực hiện gửi thông báo theo cách đồng bộ (synchronous) ngay trong luồng xử lý API thì request sẽ bị chậm, có nguy cơ timeout và làm giảm trải nghiệm người dùng.

Nhiệm vụ:
Hãy phân tích và đề xuất nhiều phương án thiết kế kiến trúc xử lý bất đồng bộ (asynchronous processing) thay vì viết code ngay.

Yêu cầu:

1. Multiple Options:
- Đưa ra ít nhất 3 giải pháp kiến trúc khác nhau để xử lý gửi thông báo bất đồng bộ.
- Ví dụ: Spring @Async, Message Queue (RabbitMQ/Kafka), Job Scheduler hoặc Batch Processing.

2. Trade-offs:
- Lập bảng so sánh chi tiết giữa các giải pháp theo các tiêu chí:
  + Độ phức tạp triển khai.
  + Khả năng mở rộng (Scalability).
  + Độ tin cậy khi gửi thất bại (Retry, Dead Letter Queue).
  + Khả năng xử lý 1 triệu người dùng.
  + Chi phí vận hành hệ thống.
  + Trường hợp nên sử dụng.

3. What-if Scenario:
- Phân tích các tình huống giả định sau:
  a. Nếu số lượng người dùng tăng từ 1 triệu lên 10 triệu thì kiến trúc nào còn phù hợp?
  b. Nếu Message Queue bị lỗi hoặc đầy hàng đợi thì hệ thống cần xử lý như thế nào?
  c. Nếu dịch vụ Email hoặc SMS của bên thứ ba phản hồi chậm hoặc bị gián đoạn thì cần có cơ chế gì để bảo vệ hệ thống?

4. Đưa ra khuyến nghị cuối cùng:
- Chọn giải pháp phù hợp nhất cho hệ thống gửi thông báo quy mô lớn.
- Giải thích lý do lựa chọn.
- Nếu cần, cung cấp sơ đồ kiến trúc hoặc đoạn mã Java minh họa.

Định dạng đầu ra:
- Trình bày từng phương án riêng biệt.
- Có bảng so sánh Trade-offs.
- Phân tích các kịch bản What-if.
- Đưa ra kết luận kiến trúc cuối cùng.
```

---

# 2. Minh họa kết quả AI sinh ra sau khi sử dụng Prompt tối ưu

## 2.1 Các phương án kiến trúc

### Phương án 1: Sử dụng Spring `@Async`

Mô hình:

```
Client
  |
API Server
  |
@Async Thread Pool
  |
Email/SMS Provider
```

Ưu điểm:

* Triển khai đơn giản.
* Không cần thêm hạ tầng bên ngoài.
* Phù hợp với các hệ thống nhỏ hoặc lượng thông báo thấp.

Nhược điểm:

* Bị giới hạn bởi tài nguyên của một ứng dụng.
* Khó mở rộng theo chiều ngang.
* Dễ mất dữ liệu nếu ứng dụng bị crash khi tác vụ chưa hoàn thành.
* Không phù hợp với việc gửi hàng triệu thông báo cùng lúc.

---

### Phương án 2: Sử dụng Message Queue (RabbitMQ hoặc Kafka)

Mô hình:

```
                 +----------------+
                 | Notification API |
                 +----------------+
                          |
                          v
                  +----------------+
                  | Message Queue  |
                  | RabbitMQ/Kafka |
                  +----------------+
                          |
              +-----------+------------+
              |                        |
              v                        v
      Email Consumer            SMS Consumer
              |                        |
              v                        v
     Email Provider              SMS Provider
```

Ưu điểm:

* Tách biệt API và quá trình gửi thông báo.
* Có khả năng mở rộng bằng cách tăng số lượng Consumer.
* Hỗ trợ Retry, Queue, Dead Letter Queue.
* Xử lý tốt lượng dữ liệu rất lớn.

Nhược điểm:

* Cần vận hành thêm hệ thống Message Queue.
* Thiết kế phức tạp hơn `@Async`.
* Cần quản lý thứ tự xử lý, monitoring và lưu trữ message.

---

### Phương án 3: Sử dụng Batch Processing hoặc Scheduler

Mô hình:

```
Database
    |
Scheduler (Cron / Spring Batch)
    |
Batch Worker
    |
Email/SMS Provider
```

Ưu điểm:

* Phù hợp với các chiến dịch gửi thông báo theo lịch.
* Có thể chia dữ liệu thành nhiều batch nhỏ.
* Dễ kiểm soát tiến độ xử lý.

Nhược điểm:

* Không phù hợp với yêu cầu gửi thông báo gần thời gian thực.
* Có độ trễ phụ thuộc vào lịch chạy của Scheduler.

---

# 2.2 Bảng so sánh Trade-offs

| Tiêu chí                 | Spring @Async | Message Queue                 | Batch Processing         |
| ------------------------ | ------------- | ----------------------------- | ------------------------ |
| Độ phức tạp triển khai   | Thấp          | Cao                           | Trung bình               |
| Khả năng mở rộng         | Thấp          | Rất cao                       | Cao                      |
| Độ tin cậy khi lỗi       | Thấp          | Rất cao (Retry, DLQ)          | Trung bình               |
| Xử lý 1 triệu người dùng | Không phù hợp | Rất phù hợp                   | Phù hợp nếu gửi theo đợt |
| Chi phí vận hành         | Thấp          | Cao                           | Trung bình               |
| Độ trễ                   | Thấp          | Thấp                          | Cao                      |
| Trường hợp sử dụng       | Ứng dụng nhỏ  | Hệ thống quy mô lớn, realtime | Gửi chiến dịch định kỳ   |

---

# 2.3 Phân tích What-if Scenario

## Trường hợp 1: Tăng từ 1 triệu lên 10 triệu người dùng

* `@Async` sẽ gặp giới hạn về số lượng Thread, CPU và RAM.
* Batch Processing có thể xử lý nếu chia nhỏ thành nhiều đợt, nhưng thời gian hoàn thành sẽ tăng đáng kể.
* Message Queue vẫn phù hợp nhờ khả năng mở rộng bằng cách thêm nhiều Consumer.

=> Giải pháp phù hợp nhất là Message Queue.

---

## Trường hợp 2: Message Queue bị đầy hoặc gặp lỗi

Cần áp dụng các cơ chế:

* Back-pressure để giới hạn tốc độ sinh message.
* Monitoring và cảnh báo khi Queue vượt ngưỡng.
* Dead Letter Queue (DLQ) để lưu các message xử lý thất bại.
* Retry với cơ chế exponential backoff.

---

## Trường hợp 3: Email/SMS Provider phản hồi chậm hoặc bị gián đoạn

Cần triển khai:

* Timeout để tránh Worker bị treo.
* Retry có giới hạn số lần thử.
* Circuit Breaker để tạm thời ngắt kết nối với dịch vụ lỗi.
* Rate Limiting để tránh vượt quá giới hạn của nhà cung cấp.

---

# 2.4 Khuyến nghị kiến trúc cuối cùng

Đối với hệ thống Notification Service có quy mô từ 1 triệu người dùng trở lên, giải pháp phù hợp nhất là **Message Queue (RabbitMQ hoặc Kafka) kết hợp với nhiều Consumer xử lý song song**.

Kiến trúc đề xuất:

```
Client
  |
Notification API
  |
Message Queue
  |
+------------------------+
| Multiple Consumers     |
| Email Worker           |
| SMS Worker             |
+------------------------+
  |
Email/SMS Provider
```

Lý do lựa chọn:

* API phản hồi nhanh vì chỉ cần ghi message vào Queue.
* Hệ thống dễ mở rộng bằng cách tăng số lượng Consumer.
* Có khả năng chịu lỗi tốt nhờ Retry và Dead Letter Queue.
* Có thể xử lý hàng triệu hoặc hàng chục triệu thông báo mà không làm nghẽn hệ thống.
* Phù hợp với các hệ thống phân tán và yêu cầu tải lớn trong thực tế.

---

# 3. Kết luận

Prompt tối ưu không yêu cầu AI viết code ngay mà buộc AI thực hiện tư duy ở mức kiến trúc hệ thống thông qua ba kỹ thuật:

* **Multiple Options:** So sánh nhiều hướng tiếp cận thay vì chỉ chọn `@Async`.
* **Trade-offs:** Đánh giá ưu điểm, nhược điểm và chi phí của từng giải pháp.
* **What-if Scenario:** Phân tích khả năng chịu tải và rủi ro khi hệ thống hoạt động ở quy mô lớn.

Cách thiết kế Prompt này giúp lựa chọn được kiến trúc phù hợp hơn cho hệ thống thực tế thay vì chỉ tạo ra một đoạn mã xử lý bất đồng bộ đơn giản.
