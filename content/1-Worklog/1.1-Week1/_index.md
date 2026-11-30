---
title: "Week 1 Worklog"
date: 2026-09-15
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

# Cloud Fundamentals and AWS Global Infrastructure

**Timeline:** 15/09/2026 – 21/09/2026

## Week 1 Objectives

- Understand what AWS is, how the cloud service groups are organised, and how the global infrastructure is laid out.
- Get familiar with the AWS Management Console, the AWS CLI, and the way to read AWS documentation.
- Build the vocabulary needed for the rest of the programme: compute, storage, networking, database, and security.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Get acquainted with FCAJ members and take note of the internship unit rules and regulations | 15/09/2026 | 15/09/2026 | |
| 3 | - Learn about AWS and its types of services: Compute, Storage, Networking, Database, Security, and the shared responsibility model | 16/09/2026 | 16/09/2026 | https://000001.awsfcaj.com/, https://000009.awsfcaj.com/1-support-plans/ |
| 4 | - Learn about Regions, Availability Zones, Edge Locations, CapEx/OpEx, elasticity, scalability, and high availability | 17/09/2026 | 17/09/2026 | https://000007.awsfcaj.com/1-create-budget/, https://000009.awsfcaj.com/1-support-plans/ |
| 5 | - Open the AWS Console, select a Region, find services, and open the Billing dashboard; review the AWS Free Tier and pricing pages | 18/09/2026 | 18/09/2026 | https://000009.awsfcaj.com/2-access-support/2.1-support-types/, https://000007.awsfcaj.com/2-cost-budgets/ |
| 6 | - Draw a mind map of the AWS service groups and write a comparison table of on-premises versus cloud | 21/09/2026 | 21/09/2026 | https://cloudjourney.awsfcaj.com/1-explore/, https://000001.awsfcaj.com/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.

## Week 1 Achievements

- Understood what AWS is and mastered the basic service groups:
  - Compute
  - Storage
  - Networking
  - Database
  - Security
- Explained the difference between a Region and an Availability Zone, and how Edge Locations fit into the global infrastructure.
- Distinguished elasticity, scalability, and high availability with concrete examples.
- Became familiar with the AWS Management Console: how to switch Region, search for a service, and open the Billing dashboard.
- Learned how to read AWS documentation: what a service page, a user guide, and an API reference each answer.
- Created a comparison table of cloud and on-premises environments covering cost model, scaling, and operations.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
aws --version
aws configure list
aws configure --profile learning
aws sts get-caller-identity --profile learning
aws ec2 describe-regions --profile learning
```

## Self-review questions

- How is a Region different from an Availability Zone?
- Does high availability necessarily mean Auto Scaling?
- Who is responsible for patching the operating system on EC2?
- Why can a budget alert not be treated as a hard spending cap?

## Learning resources

- [Lab 1 - Creating Your First AWS Account](https://000001.awsfcaj.com/)
- [Lab 7 - Managing Costs with AWS Budgets](https://000007.awsfcaj.com/1-create-budget/)
- [Lab 9 - Getting Help with AWS Support](https://000009.awsfcaj.com/1-support-plans/)
- [Explore AWS Services (FCJ track 1)](https://cloudjourney.awsfcaj.com/1-explore/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

