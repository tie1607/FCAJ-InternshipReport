---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Amazon S3 and Object Storage

**Timeline:** 05/10/2026 – 09/10/2026

## Week 4 Objectives

- Understand how objects are organised in Amazon S3 and how access to them is controlled.
- Choose the right storage class and understand what each request, storage, and retrieval charge represents.
- Protect data with Block Public Access, versioning, encryption, lifecycle rules, and presigned URLs.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about buckets, objects, keys, namespaces, consistency, and the difference between object, block, and file storage | 05/10/2026 | 05/10/2026 | https://000057.awsfcaj.com/1-introduce/, https://000057.awsfcaj.com/2-prerequiste/2.1-creates3bucket/ |
| 3 | - Learn about S3 storage classes and how storage, request, and retrieval charges are calculated | 06/10/2026 | 06/10/2026 | https://000057.awsfcaj.com/12-notes/, https://000069.awsfcaj.com/1-introduce/ |
| 4 | - Learn about IAM policies, bucket policies, S3 Block Public Access, and presigned URLs | 07/10/2026 | 07/10/2026 | https://000069.awsfcaj.com/3-requirehttps/, https://000069.awsfcaj.com/5-blockpublicacls/, https://000069.awsfcaj.com/6-s3pba/ |
| 5 | - Learn about versioning, delete markers, noncurrent versions, SSE-S3, and SSE-KMS | 08/10/2026 | 08/10/2026 | https://000057.awsfcaj.com/8-versioning/, https://000033.awsfcaj.com/3-create-kms/ |
| 6 | - Learn about lifecycle transitions and expiration, replication, and cost control | 09/10/2026 | 09/10/2026 | https://000057.awsfcaj.com/9-moveobject/, https://000057.awsfcaj.com/10-s3ccr/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 4 Achievements

- Compared the S3 storage classes and could say when each one fits, based on access frequency and retrieval time.
- Drew the request flow to a private bucket, from the client through the authorisation check to the object response.
- Explained versioning, delete markers, and noncurrent versions, and showed that deleting an object does not remove every version.
- Distinguished IAM policies from bucket policies and identified which one wins when both apply to the same request.
- Configured Block Public Access, default encryption, and lifecycle rules on a test bucket, then inspected the effective settings.
- Explained what a presigned URL is for, and how its expiry limits the access window without exposing the bucket publicly.
- Wrote a cost-control note covering storage class transitions, request charges, and data transfer.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
aws s3 ls
aws s3 ls s3://BUCKET_NAME
aws s3 cp sample.txt s3://BUCKET_NAME/sample.txt
aws s3 sync ./data s3://BUCKET_NAME/data/
aws s3api get-bucket-versioning --bucket BUCKET_NAME
```

## Self-review questions

- Why does deleting an object not necessarily delete every version?
- How is a bucket policy different from an IAM policy?
- When should a presigned URL be used?
- Which lifecycle transition is usually the cheapest way to keep rarely accessed data?

## Learning resources

- [Lab 57 - Static Website Hosting with Amazon S3](https://000057.awsfcaj.com/1-introduce/)
- [Lab 57 - Bucket Versioning](https://000057.awsfcaj.com/8-versioning/)
- [Lab 57 - Notes and Best Practices](https://000057.awsfcaj.com/12-notes/)
- [Lab 69 - S3 Security Best Practices](https://000069.awsfcaj.com/1-introduce/)
- [Lab 69 - Block Public ACLs](https://000069.awsfcaj.com/5-blockpublicacls/)
- [Lab 33 - Encryption with AWS KMS](https://000033.awsfcaj.com/3-create-kms/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.
