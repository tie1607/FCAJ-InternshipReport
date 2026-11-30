---
title: "Week 7 Worklog"
date: 2026-10-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Serverless: Lambda, API Gateway, and Event-Driven Architecture

**Timeline:** 23/10/2026 – 28/10/2026

## Week 7 Objectives

- Understand how an HTTP API architecture is assembled from API Gateway, Lambda, and DynamoDB without managing servers.
- Configure the execution role of a Lambda function and grant it only the permissions it needs.
- Handle errors, retries, and idempotency in an event-driven design.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about serverless, event-driven systems, and the Lambda execution environment | 23/10/2026 | 23/10/2026 | https://000022.awsfcaj.com/1-introduce/, https://000054.awsfcaj.com/2-messaging-options/ |
| 3 | - Learn about Lambda handlers, event and context objects, timeout, memory, cold starts, and concurrency | 24/10/2026 | 24/10/2026 | https://000022.awsfcaj.com/5-createlambdafunction/, https://000022.awsfcaj.com/4-createroleforlambda/ |
| 4 | - Learn about API Gateway HTTP APIs: routes, integrations, authentication, authorization, and CORS | 26/10/2026 | 26/10/2026 | https://000135.awsfcaj.com/2-config-api-gw/, https://000066.awsfcaj.com/3-deployapp/3.2-backend/ |
| 5 | - Learn about Lambda execution roles, least privilege, and using the AWS SDK with DynamoDB | 27/10/2026 | 27/10/2026 | https://000078.awsfcaj.com/2-resize-image-function/2-3-create-policy-access-s3/ |
| 6 | - Learn about error handling, retries, idempotency, and synchronous versus asynchronous invocation | 28/10/2026 | 28/10/2026 | https://000047.awsfcaj.com/5-error-handling/, https://000083.awsfcaj.com/2-create-sqs-and-sns/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 7 Achievements

- Drew the sequence `Client → API Gateway → Lambda → DynamoDB` and labelled the role of each component.
- Distinguished 4xx and 5xx errors and identified who is responsible for each: the caller or the service.
- Explained what `dynamodb:PutItem` and `dynamodb:Query` permissions allow, and why the execution role needs both.
- Distinguished a Lambda calling DynamoDB from a DynamoDB Stream invoking Lambda, including the different retry behaviour.
- Explained what problem CORS solves in the browser and why the API Gateway response needs the right headers.
- Wrote an idempotency note explaining how retries can create duplicate records and which key condition prevents that.
- Reviewed cold-start behaviour and how memory configuration trades cost against duration.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
aws lambda list-functions
aws lambda get-function --function-name FUNCTION_NAME
aws apigatewayv2 get-apis
```

## Self-review questions

- Why does Lambda need an execution role?
- What problem does CORS address?
- Can retries create duplicate records?
- How does an asynchronous invocation handle a failed function execution?

## Learning resources

- [Lab 22 - Serverless Automation with AWS Lambda](https://000022.awsfcaj.com/1-introduce/)
- [Lab 22 - Create a Lambda Function](https://000022.awsfcaj.com/5-createlambdafunction/)
- [Lab 47 - Workflow Orchestration with Step Functions](https://000047.awsfcaj.com/3-orchestration/)
- [Lab 47 - Handle Errors](https://000047.awsfcaj.com/5-error-handling/)
- [Lab 54 - Exploring Messaging Options](https://000054.awsfcaj.com/2-messaging-options/)
- [Lab 66 - Building Serverless APIs](https://000066.awsfcaj.com/3-deployapp/)
- [Lab 78 - Serverless Backend with Lambda, S3, DynamoDB](https://000078.awsfcaj.com/1-introduce/)
- [Lab 83 - Event Processing with SQS and SNS](https://000083.awsfcaj.com/2-create-sqs-and-sns/)
- [Lab 135 - Frontend Integration with API Gateway](https://000135.awsfcaj.com/2-config-api-gw/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

