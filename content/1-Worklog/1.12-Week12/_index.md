---
title: "Week 12 Worklog"
date: 2026-11-24
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Capstone: Student Flae Market

**Timeline:** 24/11/2026 – 29/11/2026

## Week 12 Objectives

- Consolidate the whole programme by analysing, explaining, and reviewing the AWS architecture of **Student Flae Market** — a second-hand marketplace for students (textbooks, study materials, used items) with a Next.js frontend and an ASP.NET Core (.NET 8) REST API.
- Map every component of the project back to the AWS service groups studied during the twelve weeks.
- Identify where the next iteration of the project would grow, and what would need to change.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Define functional and non-functional requirements; map each component to where it runs (AWS, Vercel, Supabase) and why | 24/11/2026 | 24/11/2026 | https://000050.awsfcaj.com/1-introduction/, https://000052.awsfcaj.com/1-prerequisites/ |
| 3 | - Review the API flow: Client → CloudFront (AWS WAF) → API Gateway HTTP API → Lambda (.NET 8) → PostgreSQL; secrets from SSM Parameter Store (SecureString/KMS) | 25/11/2026 | 25/11/2026 | https://000078.awsfcaj.com/3-write-data-to-dynaomodb/, https://000135.awsfcaj.com/2-config-api-gw/ |
| 4 | - Review the media pipeline: presigned upload to private S3 `raw/` → S3 event → ImageProcessor Lambda (WebP) → `processed/` → CloudFront with OAC; failures to SQS | 26/11/2026 | 26/11/2026 | https://000078.awsfcaj.com/2-resize-image-function/, https://000133.awsfcaj.com/2-create-lambda-functions/, https://000137.awsfcaj.com/4-create-cloud-front/, https://000083.awsfcaj.com/2-create-sqs-and-sns/ |
| 5 | - Review security and operations: least-privilege IAM roles, WAF rules, CloudWatch alarms → SNS, CloudTrail, IAM Access Analyzer | 27/11/2026 | 27/11/2026 | https://000026.awsfcaj.com/3-useawswaf/3.1-createswebacl/, https://000085.awsfcaj.com/2-cloudwatch-monitor/, https://000139.awsfcaj.com/2-build-sam-pipeline/ |
| 6 | - Review IaC with AWS SAM/CloudFormation (4 stacks), cost with Budgets/Cost Explorer, and write the cleanup plan, final diagrams, ADRs, and reflection | 29/11/2026 | 29/11/2026 | https://000080.awsfcaj.com/4-config-api-gw/, https://000035.awsfcaj.com/4-createdatacatalog/, https://000072.awsfcaj.com/1-introduce/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 12 Achievements

- Completed the Student Market architecture diagram and the data-flow explanation for both the API flow and the image upload flow.
- Prepared a table describing every AWS service and why it was selected over the alternatives (Lambda vs. EC2/Fargate, Supabase vs. RDS, Vercel vs. Amplify).
- Analysed the main risks of the project:
  - Leaked secrets
  - Public bucket exposure
  - API abuse
  - Image-processing failures
  - Supabase pausing after 7 idle days
  - The cost of the realtime stack
- Mapped the project back to the portal tracks: where a serverless architecture, an event-driven pipeline, and a CI/CD stage each appear.
- Sketched the next iteration: a Glue/Athena pipeline over the S3 event logs for usage analytics, and where an AWS AI/ML service would fit.
- Wrote a final reflection and next-learning plan.

## AWS services used by Student Market

| Group | Service | Role in Student Market |
|---|---|---|
| Compute | AWS Lambda | API Lambda runs the whole ASP.NET Core backend (auth/JWT, listings, categories, REST chat, presigned upload links); ImageProcessor Lambda creates `large.webp` (1600px) and `thumbnail.webp` (480px). |
| API | Amazon API Gateway (HTTP API) | Public HTTPS entry for the API, with CORS for the frontend origin. |
| Storage | Amazon S3 | Private, versioned, encrypted media bucket: `raw/` for original uploads, `processed/` for WebP images. |
| Delivery | Amazon CloudFront | CDN for `processed/` images through Origin Access Control; also routes `/api/*` to API Gateway with an `X-Origin-Verify` header. |
| Security | AWS WAF | Web ACL on CloudFront: per-IP `/api` rate limit, IP reputation, common rule set, known bad inputs. |
| Security | AWS Systems Manager Parameter Store + AWS KMS | SecureString secrets (DB connection string, JWT key, SMTP password, origin-verify secret) loaded at cold start. |
| Security | AWS IAM, IAM Access Analyzer | One least-privilege role per Lambda, a deployer user/policy, and an account analyzer for external access. |
| Messaging | Amazon SQS, Amazon SNS | SQS failure queue for image processing; SNS topic sending alarm emails. |
| Observability | Amazon CloudWatch | Structured logs with retention and alarms for errors, throttles, duration, and queue depth. |
| Audit | AWS CloudTrail | Management events in all Regions, logged to a dedicated S3 bucket. |
| Realtime (optional) | Amazon ECS (Fargate), Elastic Load Balancing (ALB) | One ARM64 task serving the SignalR hub `/hubs/chat`; the ALB only accepts traffic from CloudFront. Enabled only for demos (~$1.3/day). |
| Build (optional) | AWS CodeBuild, Amazon ECR | Build the `linux/arm64` API image on AWS and store it in ECR. |
| IaC | AWS CloudFormation, AWS SAM | Stacks `media-pipeline`, `api`, `edge-waf` (us-east-1), `realtime` + `build`. |
| Cost | AWS Budgets, Cost Explorer | Track spending against the $170 credit. |

Status: Student Market is deployed to production — the API, media pipeline, and WAF run on AWS, and the frontend is live on Vercel. The realtime stack is enabled only for demos.

Outside AWS: the frontend is hosted on **Vercel** (Hobby) and PostgreSQL runs on **Supabase** (Free, Singapore, through the transaction pooler). Because of that, the project does **not** use RDS, VPC/NAT Gateway, EC2, Cognito, or Amplify.

## Reference model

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

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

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

## Self-review questions

- Why does the browser upload directly to S3 with a presigned URL instead of sending the image through the API?
- How do OAC and the bucket policy ensure only `processed/*` is publicly readable through CloudFront?
- Why must the Lambda API use the Supabase pooler (port 6543) instead of a direct connection?
- Why are secrets stored in SSM Parameter Store instead of CloudFormation parameters or `appsettings`?
- If ImageProcessor fails, how does the system observe it (CloudWatch alarm, SQS queue, SNS email) and recover?
- Which part of this project would you move to ECS/EKS, and which part would stay on Lambda? Why?

## Learning resources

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

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

