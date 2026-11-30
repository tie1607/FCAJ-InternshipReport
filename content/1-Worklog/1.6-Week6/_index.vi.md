---
title: "Worklog Tuần 6"
date: 2026-10-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Databases: Amazon RDS and DynamoDB

**Thời gian:** 16/10/2026 – 22/10/2026

## Mục tiêu tuần 6

- Chọn giữa cơ sở dữ liệu quan hệ và NoSQL dựa trên access pattern và yêu cầu của hệ thống.
- Hiểu khả năng high availability và read scaling được đạt khác nhau thế nào trong Amazon RDS và DynamoDB.
- Thiết kế key schema và capacity mode khớp với workload dự kiến.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về cơ sở dữ liệu quan hệ và NoSQL: schema, transaction, ACID và index | 16/10/2026 | 16/10/2026 | https://000060.awsfcaj.com/1-introduce/1.1-corecomponentsofamazondynamodb/, https://000005.awsfcaj.com/1-introduce/ |
| 3 | - Học về RDS instance, storage type, backup, DB subnet group và cách kết nối | 19/10/2026 | 19/10/2026 | https://000005.awsfcaj.com/3-create-rds/, https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/ |
| 4 | - Học về Multi-AZ và read replica: high availability khác read scaling | 20/10/2026 | 20/10/2026 | https://000115.awsfcaj.com/5-scalability/, https://000115.awsfcaj.com/7-highavailability/ |
| 5 | - Học về DynamoDB table, item, partition key, sort key, Query, Scan và GSI | 21/10/2026 | 21/10/2026 | https://000060.awsfcaj.com/1-introduce/1.2-primarykey/, https://000060.awsfcaj.com/1-introduce/1.3-secondaryindexes/ |
| 6 | - Học về on-demand và provisioned capacity, TTL, backup, chi phí và lập bảng quyết định | 22/10/2026 | 22/10/2026 | https://000060.awsfcaj.com/1-introduce/1.6-readwritecapacitymode/, https://000060.awsfcaj.com/1-introduce/1.5-readconsistency/, https://000039.awsfcaj.com/1-lhol/1.4/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 6

- Lập được bảng quyết định giữa RDS và DynamoDB dựa trên query pattern, hình dạng dữ liệu và yêu cầu nhất quán.
- Vẽ một ERD mẫu cho phần quan hệ và liệt kê các bảng cùng quan hệ giữa chúng.
- Thiết kế DynamoDB key dùng `(station_id, timestamp)` và giải thích vì sao partition key đó phân tán dữ liệu tốt.
- Phân biệt Query với Scan và ghi lại trường hợp Scan trở nên quá tốn kém.
- Phân biệt Multi-AZ với read replica và giải thích rằng standby Multi-AZ không phải cơ chế read scaling.
- Giải thích sự khác nhau giữa DB subnet group, Security Group và cách kết nối endpoint của RDS so với DynamoDB.
- So sánh on-demand và provisioned capacity, xác định cái nào hợp với workload không ổn định và cái nào hợp với workload ổn định.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
aws rds describe-db-instances
aws dynamodb list-tables
aws dynamodb describe-table --table-name TABLE_NAME
```

## Câu hỏi tự kiểm tra

- Vì sao DynamoDB Query thường được ưu tiên hơn Scan?
- Multi-AZ có phải là read replica dùng để scale việc đọc không?
- Access pattern ảnh hưởng thế nào đến thiết kế partition key?
- Nếu TTL xoá phần lớn item của một table thì chi phí sẽ thay đổi ra sao?

## Nguồn học

- [Lab 5 - Database Essentials with Amazon RDS](https://000005.awsfcaj.com/1-introduce/)
- [Lab 5 - Backup and Restore](https://000005.awsfcaj.com/6-backup/)
- [Lab 60 - NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com/1-introduce/)
- [Lab 39 - Advanced Applications with Amazon DynamoDB](https://000039.awsfcaj.com/1-lhol/)
- [Lab 115 - Scalability](https://000115.awsfcaj.com/5-scalability/)
- [Lab 115 - High Availability](https://000115.awsfcaj.com/7-highavailability/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

