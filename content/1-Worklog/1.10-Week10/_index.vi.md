---
title: "Worklog Tuần 10"
date: 2026-11-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# AWS IoT Core, MQTT, and Data Pipelines

**Thời gian:** 11/11/2026 – 17/11/2026

## Mục tiêu tuần 10

- Hiểu telemetry di chuyển từ thiết bị vào các dịch vụ lưu trữ và xử lý của AWS như thế nào.
- Đăng ký danh tính thiết bị bằng certificate và policy, đồng thời giới hạn quyền truy cập theo topic.
- Lưu telemetry thô trong S3 theo cách sau này có thể catalogue và truy vấn được.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về khái niệm IoT: MQTT, broker, publish/subscribe, topic và QoS | 11/11/2026 | 11/11/2026 | https://000054.awsfcaj.com/2-messaging-options/8-mqtt-pub-sub/, https://000035.awsfcaj.com/1-introduce/ |
| 3 | - Học về AWS IoT Things, X.509 certificate, IoT policy, client ID và phân quyền theo topic | 12/11/2026 | 12/11/2026 | https://000054.awsfcaj.com/2-messaging-options/8-mqtt-pub-sub/, https://000070.awsfcaj.com/1-prepare/ |
| 4 | - Học về IoT Rule, rule action, IAM role và luồng telemetry vào S3 hoặc Lambda | 13/11/2026 | 13/11/2026 | https://000035.awsfcaj.com/3-ingestandstore/3.2-createdeliverystream/, https://000022.awsfcaj.com/5-createlambdafunction/ |
| 5 | - Học về dữ liệu thô trong S3, thiết kế object key, retry và idempotency, và vấn đề nhiều file nhỏ | 16/11/2026 | 16/11/2026 | https://000035.awsfcaj.com/3-ingestandstore/, https://000070.awsfcaj.com/2-datapre/2.2-profiling/ |
| 6 | - Học về Glue Data Catalog, crawler, ETL và Glue khác S3 storage như thế nào | 17/11/2026 | 17/11/2026 | https://000035.awsfcaj.com/4-createdatacatalog/, https://000040.awsfcaj.com/3-costandusageanalysis/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 10

- Vẽ được luồng `Device → IoT Core → Rule → S3` và luồng `Device → IoT Core → Rule → Lambda → DynamoDB`.
- Giải thích được IoT policy dùng để làm gì và khác IAM policy như thế nào.
- Giải thích vì sao quyền publish và subscribe nên được giới hạn theo topic, và một policy không giới hạn để lộ những gì.
- Thiết kế được cách đặt tên topic và một payload JSON cho trạm thời tiết, kèm giải thích lý do chọn.
- Giải thích được vai trò của IAM role mà rule dùng để ghi vào S3 hoặc gọi Lambda.
- Mô tả được cách object key của S3 quyết định việc dữ liệu thô được phân vùng ra sao, và vì sao bài toán file nhỏ xuất hiện khi tần suất event cao.
- Giải thích được Glue crawler làm gì: nó lưu metadata trong Data Catalog, không phải dữ liệu.


## Mô hình tham chiếu

```text
weather/station-01/telemetry

{
  "station_id": "station-01",
  "timestamp": "2026-11-12T07:00:00Z",
  "temperature_c": 29.4,
  "humidity_percent": 74
}
```

## Câu hỏi tự kiểm tra

- IoT policy khác IAM policy như thế nào?
- Vì sao quyền publish/subscribe nên được giới hạn theo topic?
- Glue crawler lưu dữ liệu hay lưu metadata?
- Object key của S3 ảnh hưởng thế nào đến cách telemetry thô được phân vùng?

## Nguồn học

- [Lab 35 - Data Lake Fundamentals on AWS](https://000035.awsfcaj.com/1-introduce/)
- [Lab 35 - Create Data Catalog](https://000035.awsfcaj.com/4-createdatacatalog/)
- [Lab 40 - Cost Data Analysis with Glue and Athena](https://000040.awsfcaj.com/3-costandusageanalysis/)
- [Lab 54 - MQTT Publish and Subscribe](https://000054.awsfcaj.com/2-messaging-options/8-mqtt-pub-sub/)
- [Lab 70 - Building a Data Lake with Your Own Data](https://000070.awsfcaj.com/2-datapre/)
- [Lab 72 - Data Analytics Services Overview](https://000072.awsfcaj.com/1-introduce/)
- [Lab 105 - Data Engineering Immersion Day](https://000105.awsfcaj.com/4-transformingdatawithglue/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

