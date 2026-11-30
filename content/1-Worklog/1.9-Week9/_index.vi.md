---
title: "Worklog Tuần 9"
date: 2026-11-05
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Monitoring, Logging, and Auditing

**Thời gian:** 05/11/2026 – 10/11/2026

## Mục tiêu tuần 9

- Phân biệt observability của workload (metric, log, trace) với việc kiểm toán hoạt động API trong tài khoản.
- Đọc các metric CloudWatch quan trọng cho một workload serverless và thiết lập alarm trên đó.
- Dùng CloudTrail để dựng lại chuyện gì đã xảy ra trong một sự cố.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về metric, log, trace, event và audit record, và khi nào cần tới loại nào | 05/11/2026 | 05/11/2026 | https://000008.awsfcaj.com/1-introduction/, https://000029.awsfcaj.com/1-introduce/ |
| 3 | - Học về CloudWatch metric, log, dashboard, alarm và log retention | 06/11/2026 | 06/11/2026 | https://000008.awsfcaj.com/3-cloud-watch-metric/, https://000008.awsfcaj.com/4-cloud-watch-logs/ |
| 4 | - Học về metric của Lambda và API Gateway: invocation, error, duration, latency và throttle | 07/11/2026 | 07/11/2026 | https://000085.awsfcaj.com/2-cloudwatch-monitor/, https://000085.awsfcaj.com/3-x-ray-trace/ |
| 5 | - Học về CloudTrail Event history, management event, data event và trail | 09/11/2026 | 09/11/2026 | https://000033.awsfcaj.com/5-create-cloudtrail/, https://000140.awsfcaj.com/3-x-ray-trace/ |
| 6 | - Viết runbook xử lý sự cố cho lỗi 5xx, lỗi phân quyền, timeout và phân tích nguyên nhân gốc | 10/11/2026 | 10/11/2026 | https://000074.awsfcaj.com/3-createvpcflowlogs/, https://000074.awsfcaj.com/5-monitoring/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 9

- So sánh được CloudWatch và CloudTrail và viết được một câu tóm tắt khác biệt: workload cho biết đang xảy ra gì, CloudTrail cho biết ai đã làm gì.
- Vẽ được luồng observability của một request đi qua API Gateway và Lambda, đánh dấu metric phát sinh ở từng điểm.
- Xem lại các metric tiêu chuẩn của Lambda và API Gateway và nêu tên bốn metric quan trọng nhất: error, throttle, duration và số request đồng thời.
- Viết runbook xử lý lỗi 5xx với thứ tự các bước kiểm tra, log group cần mở và điểm quyết định cho từng nhánh.
- Giải thích management event và data event, liệt kê các data event mặc định không được ghi.
- Phân biệt Event history mặc định 90 ngày với trail lưu event vào S3 lâu hơn.
- Mô tả cách thiết lập log retention kiểm soát chi phí và cách đặt hợp lý theo từng log group.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
aws logs describe-log-groups
aws cloudwatch describe-alarms
aws cloudtrail lookup-events --max-results 5
```

## Câu hỏi tự kiểm tra

- CloudTrail có thay thế được application log không?
- Event history có bao gồm event ở mức object của S3 không?
- Metric, log và trace trả lời những câu hỏi khác nhau thế nào?
- Những data event nào của CloudTrail cần được cấu hình tường minh?

## Nguồn học

- [Lab 8 - Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com/1-introduction/)
- [Lab 8 - CloudWatch Metrics](https://000008.awsfcaj.com/3-cloud-watch-metric/)
- [Lab 8 - CloudWatch Logs](https://000008.awsfcaj.com/4-cloud-watch-logs/)
- [Lab 29 - Monitoring with CloudWatch and Grafana](https://000029.awsfcaj.com/4-monitoringwithgrafana/)
- [Lab 74 - VPC Flow Logs](https://000074.awsfcaj.com/3-createvpcflowlogs/)
- [Lab 85 - Monitoring Serverless Applications](https://000085.awsfcaj.com/2-cloudwatch-monitor/)
- [Lab 85 - Tracing with X-Ray](https://000085.awsfcaj.com/3-x-ray-trace/)
- [Lab 140 - Distributed Tracing with X-Ray and CloudWatch](https://000140.awsfcaj.com/3-x-ray-trace/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

