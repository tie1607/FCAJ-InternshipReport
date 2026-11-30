---
title: "Worklog Tuần 7"
date: 2026-10-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Serverless: Lambda, API Gateway, and Event-Driven Architecture

**Thời gian:** 23/10/2026 – 28/10/2026

## Mục tiêu tuần 7

- Hiểu cách dựng một kiến trúc HTTP API từ API Gateway, Lambda và DynamoDB mà không phải quản lý server.
- Cấu hình execution role của Lambda và chỉ cấp đúng các quyền cần thiết.
- Xử lý lỗi, retry và idempotency trong thiết kế event-driven.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về serverless, hệ thống event-driven và môi trường thực thi của Lambda | 23/10/2026 | 23/10/2026 | https://000022.awsfcaj.com/1-introduce/, https://000054.awsfcaj.com/2-messaging-options/ |
| 3 | - Học về Lambda handler, event và context, timeout, memory, cold start và concurrency | 24/10/2026 | 24/10/2026 | https://000022.awsfcaj.com/5-createlambdafunction/, https://000022.awsfcaj.com/4-createroleforlambda/ |
| 4 | - Học về API Gateway HTTP API: route, integration, authentication, authorization và CORS | 26/10/2026 | 26/10/2026 | https://000135.awsfcaj.com/2-config-api-gw/, https://000066.awsfcaj.com/3-deployapp/3.2-backend/ |
| 5 | - Học về Lambda execution role, least privilege và dùng AWS SDK với DynamoDB | 27/10/2026 | 27/10/2026 | https://000078.awsfcaj.com/2-resize-image-function/2-3-create-policy-access-s3/ |
| 6 | - Học về xử lý lỗi, retry, idempotency và gọi đồng bộ so với bất đồng bộ | 28/10/2026 | 28/10/2026 | https://000047.awsfcaj.com/5-error-handling/, https://000083.awsfcaj.com/2-create-sqs-and-sns/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 7

- Vẽ được chuỗi `Client → API Gateway → Lambda → DynamoDB` và ghi rõ vai trò của từng thành phần.
- Phân biệt lỗi 4xx và 5xx, xác định lỗi thuộc phía người gọi hay phía dịch vụ.
- Giải thích được quyền `dynamodb:PutItem` và `dynamodb:Query` cho phép điều gì, và vì sao execution role cần cả hai.
- Phân biệt Lambda gọi DynamoDB với DynamoDB Stream kích hoạt Lambda, gồm cả khác biệt về hành vi retry.
- Giải thích được vấn đề CORS giải quyết trong trình duyệt và vì sao response của API Gateway cần có header đúng.
- Viết được ghi chú về idempotency, giải thích retry có thể tạo bản ghi trùng và điều kiện khóa nào ngăn được điều đó.
- Xem lại hành vi cold start và cách cấu hình memory đánh đổi giữa chi phí và thời gian thực thi.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
aws lambda list-functions
aws lambda get-function --function-name FUNCTION_NAME
aws apigatewayv2 get-apis
```

## Câu hỏi tự kiểm tra

- Vì sao Lambda cần execution role?
- CORS giải quyết vấn đề gì?
- Retry có thể tạo bản ghi trùng không?
- Gọi bất đồng bộ xử lý trường hợp function thất bại ra sao?

## Nguồn học

- [Lab 22 - Serverless Automation with AWS Lambda](https://000022.awsfcaj.com/1-introduce/)
- [Lab 22 - Create a Lambda Function](https://000022.awsfcaj.com/5-createlambdafunction/)
- [Lab 47 - Workflow Orchestration with Step Functions](https://000047.awsfcaj.com/3-orchestration/)
- [Lab 47 - Handle Errors](https://000047.awsfcaj.com/5-error-handling/)
- [Lab 54 - Exploring Messaging Options](https://000054.awsfcaj.com/2-messaging-options/)
- [Lab 66 - Building Serverless APIs](https://000066.awsfcaj.com/3-deployapp/)
- [Lab 78 - Serverless Backend with Lambda, S3, DynamoDB](https://000078.awsfcaj.com/1-introduce/)
- [Lab 83 - Event Processing with SQS and SNS](https://000083.awsfcaj.com/2-create-sqs-and-sns/)
- [Lab 135 - Frontend Integration with API Gateway](https://000135.awsfcaj.com/2-config-api-gw/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

