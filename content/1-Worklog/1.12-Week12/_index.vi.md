---
title: "Worklog Tuần 12"
date: 2026-11-24
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Capstone: Student Flae Market

**Thời gian:** 24/11/2026 – 29/11/2026

## Mục tiêu tuần 12

- Tổng hợp toàn bộ chương trình bằng cách phân tích, giải thích và rà soát kiến trúc AWS của **Student Flae Market** — một chợ đồ cũ dành cho sinh viên (sách giáo trình, tài liệu học tập, đồ đã dùng) với frontend Next.js và REST API ASP.NET Core (.NET 8).
- Ánh xạ từng thành phần của dự án về lại các nhóm dịch vụ AWS đã học trong 12 tuần.
- Xác định phần nào của dự án sẽ tiếp tục phát triển trong vòng lặp tiếp theo và điều gì cần thay đổi.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Xác định yêu cầu chức năng và phi chức năng; ánh xạ từng thành phần về nơi nó chạy (AWS, Vercel, Supabase) và lý do | 24/11/2026 | 24/11/2026 | https://000050.awsfcaj.com/1-introduction/, https://000052.awsfcaj.com/1-prerequisites/ |
| 3 | - Rà soát luồng API: Client → CloudFront (AWS WAF) → API Gateway HTTP API → Lambda (.NET 8) → PostgreSQL; secret lấy từ SSM Parameter Store (SecureString/KMS) | 25/11/2026 | 25/11/2026 | https://000078.awsfcaj.com/3-write-data-to-dynaomodb/, https://000135.awsfcaj.com/2-config-api-gw/ |
| 4 | - Rà soát media pipeline: upload bằng presigned URL vào S3 private `raw/` → S3 event → ImageProcessor Lambda (WebP) → `processed/` → CloudFront với OAC; lỗi đẩy sang SQS | 26/11/2026 | 26/11/2026 | https://000078.awsfcaj.com/2-resize-image-function/, https://000133.awsfcaj.com/2-create-lambda-functions/, https://000137.awsfcaj.com/4-create-cloud-front/, https://000083.awsfcaj.com/2-create-sqs-and-sns/ |
| 5 | - Rà soát bảo mật và vận hành: IAM role least-privilege, rule WAF, CloudWatch alarm → SNS, CloudTrail, IAM Access Analyzer | 27/11/2026 | 27/11/2026 | https://000026.awsfcaj.com/3-useawswaf/3.1-createswebacl/, https://000085.awsfcaj.com/2-cloudwatch-monitor/, https://000139.awsfcaj.com/2-build-sam-pipeline/ |
| 6 | - Rà soát IaC với AWS SAM/CloudFormation (4 stack), chi phí với Budgets/Cost Explorer, và viết kế hoạch dọn dẹp, sơ đồ cuối cùng, ADR và phần suy nghiệm | 29/11/2026 | 29/11/2026 | https://000080.awsfcaj.com/4-config-api-gw/, https://000035.awsfcaj.com/4-createdatacatalog/, https://000072.awsfcaj.com/1-introduce/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 12

- Hoàn thành sơ đồ kiến trúc Student Market và phần giải thích luồng dữ liệu cho cả luồng API và luồng upload ảnh.
- Lập được bảng mô tả từng dịch vụ AWS và lý do chọn nó thay vì các phương án khác (Lambda vs. EC2/Fargate, Supabase vs. RDS, Vercel vs. Amplify).
- Phân tích được các rủi ro chính của dự án:
  - Rò rỉ secret
  - Bucket bị mở public
  - Lạm dụng API
  - Xử lý ảnh thất bại
  - Supabase tạm dừng sau 7 ngày không hoạt động
  - Chi phí của realtime stack
- Ánh xạ được dự án về lại các track của portal: kiến trúc serverless, pipeline event-driven và bước CI/CD nằm ở đâu.
- Phác thảo được vòng lặp tiếp theo: pipeline Glue/Athena trên log sự kiện S3 để phân tích hành vi, và một dịch vụ AI/ML của AWS sẽ nằm ở đâu.
- Viết được phần suy nghiệm cuối cùng và kế hoạch học tiếp theo.

## Các dịch vụ AWS được dùng trong Student Market

| Nhóm | Dịch vụ | Vai trò trong Student Market |
|---|---|---|
| Compute | AWS Lambda | API Lambda chạy toàn bộ backend ASP.NET Core (auth/JWT, danh sách sản phẩm, danh mục, REST chat, presigned upload link); ImageProcessor Lambda tạo `large.webp` (1600px) và `thumbnail.webp` (480px). |
| API | Amazon API Gateway (HTTP API) | Cổng HTTPS công khai cho API, có CORS cho origin của frontend. |
| Storage | Amazon S3 | Bucket media private, có versioning và mã hóa: `raw/` cho ảnh gốc, `processed/` cho ảnh WebP. |
| Delivery | Amazon CloudFront | CDN cho ảnh `processed/` qua Origin Access Control; đồng thời định tuyến `/api/*` về API Gateway kèm header `X-Origin-Verify`. |
| Security | AWS WAF | Web ACL trên CloudFront: giới hạn tần suất `/api` theo IP, IP reputation, common rule set, known bad inputs. |
| Security | AWS Systems Manager Parameter Store + AWS KMS | Secret dạng SecureString (chuỗi kết nối DB, JWT key, SMTP password, origin-verify secret) được nạp lúc cold start. |
| Security | AWS IAM, IAM Access Analyzer | Một role least-privilege cho mỗi Lambda, một user/policy deployer, và một analyzer cho external access của tài khoản. |
| Messaging | Amazon SQS, Amazon SNS | SQS failure queue cho xử lý ảnh; SNS topic gửi email cảnh báo. |
| Observability | Amazon CloudWatch | Log có cấu trúc kèm retention và alarm cho lỗi, throttle, duration và độ sâu queue. |
| Audit | AWS CloudTrail | Management event ở mọi Region, ghi vào một bucket S3 riêng. |
| Realtime (tùy chọn) | Amazon ECS (Fargate), Elastic Load Balancing (ALB) | Một task ARM64 phục vụ SignalR hub `/hubs/chat`; ALB chỉ nhận traffic từ CloudFront. Chỉ bật cho demo (~$1.3/ngày). |
| Build (tùy chọn) | AWS CodeBuild, Amazon ECR | Build image API `linux/arm64` trên AWS và lưu vào ECR. |
| IaC | AWS CloudFormation, AWS SAM | Các stack `media-pipeline`, `api`, `edge-waf` (us-east-1), `realtime` + `build`. |
| Cost | AWS Budgets, Cost Explorer | Theo dõi chi phí so với khoản credit $170. |

Trạng thái: Student Market đã được triển khai lên production — API, media pipeline và WAF chạy trên AWS, frontend đã live trên Vercel. Realtime stack chỉ bật cho các buổi demo.

Ngoài AWS: frontend host trên **Vercel** (Hobby) và PostgreSQL chạy trên **Supabase** (Free, Singapore, qua transaction pooler). Vì vậy dự án không dùng RDS, VPC/NAT Gateway, EC2, Cognito hay Amplify.


## Mô hình tham chiếu

```text
               Users (browser)
                     |
                     | HTTPS
        +------------+--------------+
        v                           v
 Vercel (Next.js)        Amazon CloudFront  <--  AWS WAF
                            |            |
                  /api/*    |            |  processed/* (OAC)
                            v            v
                 API Gateway HTTP API   S3 media bucket (private)
                            |             raw/        processed/
                            v              |              ^
                Lambda API (.NET 8)        | ObjectCreated| write WebP
                 |    |      |             v              |
   SSM Parameter |    |      |       Lambda ImageProcessor+
   Store (KMS) <-+    |      |             |
                      |      |             +--> SQS (failures)
       presigned URL -+      v
                       Supabase PostgreSQL (pooler :6543)

 CloudWatch logs/alarms --> SNS (email)   CloudTrail + IAM Access Analyzer
 Optional: CloudFront /hubs/* --> ALB --> ECS Fargate (SignalR), image from CodeBuild -> ECR
```

## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
sam validate --lint --template-file template.yaml
sam build
sam deploy --guided
aws lambda get-function --function-name FUNCTION_NAME
aws lambda invoke --function-name FUNCTION_NAME --payload file://event.json out.json
aws apigatewayv2 get-apis
aws s3 presign POST --bucket MEDIA_BUCKET --key raw/image.jpg --expires-in 900
aws wafv2 get-web-acl --name WEB_ACL_NAME --scope CLOUDFRONT --id WEB_ACL_ID
aws sqs send-message --queue-url QUEUE_URL --message-body "{\"key\":\"raw/image.jpg\"}"
aws cloudwatch put-metric-alarm --alarm-name ALARM_NAME --metric-name Errors --namespace AWS/Lambda --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold --evaluation-periods 1 --period 300
aws logs filter-log-events --log-group-name LOG_GROUP --filter-pattern "ERROR"
```

## Câu hỏi tự kiểm tra

- Vì sao trình duyệt upload thẳng vào S3 bằng presigned URL thay vì gửi ảnh qua API?
- OAC và bucket policy đảm bảo chỉ `processed/*` được đọc public qua CloudFront ra sao?
- Vì sao Lambda API bắt buộc dùng pooler của Supabase (port 6543) thay vì kết nối trực tiếp?
- Vì sao secret lưu trong SSM Parameter Store thay vì CloudFormation parameter hay `appsettings`?
- Nếu ImageProcessor thất bại, hệ thống quan sát ra sao (CloudWatch alarm, SQS queue, SNS email) và khôi phục thế nào?
- Phần nào của dự án nên chuyển sang ECS/EKS, phần nào nên giữ ở Lambda? Vì sao?

## Nguồn học

- [Lab 26 - Application Protection with AWS WAF](https://000026.awsfcaj.com/3-useawswaf/)
- [Lab 35 - Create Data Catalog](https://000035.awsfcaj.com/4-createdatacatalog/)
- [Lab 50 - Monolith to Microservices Migration](https://000050.awsfcaj.com/1-introduction/)
- [Lab 52 - Building Microservices](https://000052.awsfcaj.com/1-prerequisites/)
- [Lab 72 - Data Analytics Services Overview](https://000072.awsfcaj.com/1-introduce/)
- [Lab 78 - Serverless Backend with Lambda, S3, DynamoDB](https://000078.awsfcaj.com/1-introduce/)
- [Lab 80 - Configure API Gateway with SAM](https://000080.awsfcaj.com/4-config-api-gw/)
- [Lab 83 - Event Processing with SQS and SNS](https://000083.awsfcaj.com/2-create-sqs-and-sns/)
- [Lab 85 - Monitoring Serverless Applications](https://000085.awsfcaj.com/2-cloudwatch-monitor/)
- [Lab 133 - Building Serverless CRUD with Lambda and DynamoDB](https://000133.awsfcaj.com/2-create-lambda-functions/)
- [Lab 135 - Frontend Integration with API Gateway](https://000135.awsfcaj.com/2-config-api-gw/)
- [Lab 137 - Content Delivery Setup with CloudFront](https://000137.awsfcaj.com/4-create-cloud-front/)
- [Lab 139 - DevOps for Document Management System](https://000139.awsfcaj.com/2-build-sam-pipeline/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

