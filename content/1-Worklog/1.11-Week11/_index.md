---
title: "Week 11 Worklog"
date: 2026-11-18
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Security, Cost Optimization, and Well-Architected

**Timeline:** 18/11/2026 – 23/11/2026

## Week 11 Objectives

- Evaluate an architecture against the six pillars of the AWS Well-Architected Framework.
- Reason about reliability requirements using RTO, RPO, backups, and failover behaviour.
- Identify the main cost drivers and turn them into concrete optimisation decisions.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about the six pillars of the AWS Well-Architected Framework and the questions each one asks | 18/11/2026 | 18/11/2026 | https://000101.awsfcaj.com/5-well-architected-integration/, https://000033.awsfcaj.com/3-create-kms/, https://000013.awsfcaj.com/3-createbackupplan/ |
| 3 | - Learn about defense in depth, least privilege, and encryption at rest and in transit | 19/11/2026 | 19/11/2026 | https://000026.awsfcaj.com/3-useawswaf/, https://000044.awsfcaj.com/1-iam-intro/1.2-authenrequest/ |
| 4 | - Learn about availability, durability, fault tolerance, backups, RTO, and RPO | 20/11/2026 | 20/11/2026 | https://000013.awsfcaj.com/3-createbackupplan/, https://000101.awsfcaj.com/3-run-a-scan/ |
| 5 | - Learn about cost drivers: compute, storage, requests, data transfer, NAT, and logs | 21/11/2026 | 21/11/2026 | https://000064.awsfcaj.com/1-preparation/, https://000042.awsfcaj.com/1-what-is-savings-plan/ |
| 6 | - Learn about trade-offs, Architecture Decision Records, and reference architectures | 23/11/2026 | 23/11/2026 | https://000034.awsfcaj.com/2-filter-and-group/, https://000040.awsfcaj.com/3-costandusageanalysis/3.3-taggingandcost/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 11 Achievements

- Completed a sample Well-Architected checklist and identified the pillar that was weakest in the reviewed design.
- Prepared a risk-and-mitigation table covering public exposure, unencrypted storage, and single points of failure.
- Wrote two ADRs, one for the database choice and one for the network pattern, following the ADR structure.
- Identified the main cost drivers of the architecture and explained which ones scale with traffic and which ones are fixed.
- Distinguished high availability from disaster recovery and wrote one sentence describing the difference.
- Explained what RTO and RPO each answer, and used them to write a recovery requirement for one component.
- Listed the costs that continue while an EC2 instance is stopped and explained why.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
aws ce get-cost-and-usage --time-period Start=2026-10-01,End=2026-11-01 --granularity MONTHLY --metrics BlendedCost
aws compute-optimizer get-recommendations
aws health describe-events
```

## Self-review questions

- What costs can remain while EC2 is stopped?
- How does high availability differ from disaster recovery?
- What different questions do RTO and RPO answer?
- Which pillar of the Well-Architected Framework does a NAT Gateway usually conflict with?

## Learning resources

- [Lab 13 - Data Protection with AWS Backup](https://000013.awsfcaj.com/3-createbackupplan/)
- [Lab 26 - Application Protection with AWS WAF](https://000026.awsfcaj.com/3-useawswaf/)
- [Lab 33 - Encryption with AWS KMS](https://000033.awsfcaj.com/3-create-kms/)
- [Lab 34 - Cost Visualization and Analytics](https://000034.awsfcaj.com/1-cost-explorer/)
- [Lab 40 - Tagging and Cost Allocation](https://000040.awsfcaj.com/3-costandusageanalysis/3.3-taggingandcost/)
- [Lab 42 - Savings Plans and Reserved Instances](https://000042.awsfcaj.com/1-what-is-savings-plan/)
- [Lab 44 - Introduction about IAM](https://000044.awsfcaj.com/1-iam-intro/)
- [Lab 64 - Cost and Usage Governance](https://000064.awsfcaj.com/1-preparation/)
- [Lab 101 - Well-Architected Integration](https://000101.awsfcaj.com/5-well-architected-integration/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

