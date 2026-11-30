---
title: "Week 8 Worklog"
date: 2026-10-29
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Infrastructure as Code: CloudFormation and AWS SAM

**Timeline:** 29/10/2026 – 04/11/2026

## Week 8 Objectives

- Learn to read Infrastructure as Code templates and understand the lifecycle of managed infrastructure.
- Understand what a change set does before a stack update is applied.
- Recognise the resources that survive a stack deletion and the drift that appears when someone edits the console.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about Infrastructure as Code: declarative, imperative, and idempotent approaches | 29/10/2026 | 29/10/2026 | https://000037.awsfcaj.com/1-introduce/, https://000102.awsfcaj.com/1-introduction/ |
| 3 | - Learn about CloudFormation template anatomy: Resources, Parameters, Outputs, and Conditions | 30/10/2026 | 30/10/2026 | https://000037.awsfcaj.com/3-cloudformationbasic/3.2-createcloudformationtemplate/ |
| 4 | - Learn about stacks, change sets, updates, rollback, and drift detection | 02/11/2026 | 02/11/2026 | https://000037.awsfcaj.com/4-cloudformationadvance/4.3-driftdetection/, https://000102.awsfcaj.com/5-threetierweb/ |
| 5 | - Learn about SAM templates, the Transform property, Lambda and API resources, build, package, and deploy | 03/11/2026 | 03/11/2026 | https://000080.awsfcaj.com/3-deploy-lambda-function/, https://000080.awsfcaj.com/4-config-api-gw/ |
| 6 | - Learn about DeletionPolicy, Retain and Snapshot, stack cleanup, and reviewing a template for security issues | 04/11/2026 | 04/11/2026 | https://000037.awsfcaj.com/5-cleanup/, https://000102.awsfcaj.com/6-cleanup/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 8 Achievements

- Annotated a CloudFormation and a SAM YAML template, marking every section with its purpose.
- Drew the CloudFormation stack lifecycle from create through update, rollback, and delete.
- Explained idempotency and wrote a short note on why a declarative template is safer than a script of imperative calls.
- Created and reviewed a change set, identifying which resources would be replaced or deleted before applying it.
- Explained how drift appears and what a stack update does to a resource changed outside the template.
- Identified the cases where resources remain after a stack is deleted, and what `DeletionPolicy: Retain` and `Snapshot` change.
- Reviewed a template for security concerns such as wildcard permissions, public buckets, and unencrypted storage.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
sam --version
sam validate
sam build
aws cloudformation list-stacks
aws cloudformation describe-stacks --stack-name STACK_NAME
```

## Self-review questions

- What does idempotency mean?
- Why does `DeletionPolicy: Retain` require attention?
- How does a change set help before a stack update?
- When should `DeletionPolicy: Snapshot` be used instead of `Retain`?

## Learning resources

- [Lab 37 - Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/1-introduce/)
- [Lab 37 - Basic CloudFormation](https://000037.awsfcaj.com/3-cloudformationbasic/)
- [Lab 37 - Drift Detection](https://000037.awsfcaj.com/4-cloudformationadvance/4.3-driftdetection/)
- [Lab 38 - AWS CDK Essentials](https://000038.awsfcaj.com/2-cdkbasic/)
- [Lab 76 - AWS CDK Advanced](https://000076.awsfcaj.com/)
- [Lab 80 - Deployment Automation with AWS SAM](https://000080.awsfcaj.com/3-deploy-lambda-function/)
- [Lab 102 - Infrastructure as Code Workshop Series](https://000102.awsfcaj.com/1-introduction/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

