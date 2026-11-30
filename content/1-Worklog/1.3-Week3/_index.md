---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Compute: EC2, EBS, and Systems Manager

**Timeline:** 28/09/2026 – 02/10/2026

## Week 3 Objectives

- Understand the virtual machine lifecycle on EC2: instance families, AMIs, storage, networking, and access.
- Learn how pricing models change the cost of a running workload.
- Operate instances without a public IP through Systems Manager Session Manager.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about EC2, AMIs, instance families and types, vCPU/RAM, and shared tenancy | 28/09/2026 | 28/09/2026 | https://000004.awsfcaj.com/1-introduce/, https://000004.awsfcaj.com/3-launchwindowsinstance/ |
| 3 | - Learn about On-Demand, Savings Plans, Spot Instances, and the cost drivers of each model | 29/09/2026 | 29/09/2026 | https://000042.awsfcaj.com/1-what-is-savings-plan/1.1-saving-plan-types/, https://000032.awsfcaj.com/1-launch-ec2/ |
| 4 | - Learn about EBS volumes, snapshots, instance store, and data persistence | 30/09/2026 | 30/09/2026 | https://000004.awsfcaj.com/5-amazonec2basic/5.2-createec2snapshot/, https://000088.awsfcaj.com/3-singlepolicyschedule/ |
| 5 | - Learn about Security Groups, IAM instance profiles, SSH connection methods, and Elastic IP | 01/10/2026 | 01/10/2026 | https://000048.awsfcaj.com/3-iamroleec2/, https://000058.awsfcaj.com/3-accessibilitytoinstances/ |
| 6 | - Learn about the EC2 lifecycle: launch, reboot, stop, start, terminate, and the cost of a public IPv4 address | 02/10/2026 | 02/10/2026 | https://000004.awsfcaj.com/5-amazonec2basic/, https://000004.awsfcaj.com/8-costusagegovernance/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 3 Achievements

- Drew the relationships among EC2, AMI, EBS volume, Security Group, and IAM role with one diagram.
- Compared the three pricing models and could say which one fits a steady production workload and which one fits a fault-tolerant batch job.
- Explained what happens to data on the instance store versus EBS when an instance is stopped.
- Listed the common reasons an EC2 instance cannot be reached and how to check each one:
  - Security Group rules
  - Subnet routing and Network ACLs
  - Key pair mismatch
  - Missing IAM permissions for Session Manager
- Practised launching an instance, attaching a key pair, and connecting with Session Manager instead of SSH.
- Understood the difference between Stop, Reboot, and Terminate, including the cost consequences of each action.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
aws ec2 describe-instances --region ap-southeast-1
aws ec2 describe-volumes --region ap-southeast-1
aws ec2 describe-security-groups --region ap-southeast-1
aws ssm describe-instance-information --region ap-southeast-1
```

## Self-review questions

- Does EBS continue to incur cost when an EC2 instance is stopped?
- What does stateful mean for a Security Group?
- What prerequisites does Session Manager require?
- When does an Elastic IP stop being charged?

## Learning resources

- [Lab 4 - Compute Essentials with Amazon EC2](https://000004.awsfcaj.com/1-introduce/)
- [Lab 4 - Amazon EC2 Basic](https://000004.awsfcaj.com/5-amazonec2basic/)
- [Lab 32 - EC2 Resource Optimization](https://000032.awsfcaj.com/1-launch-ec2/)
- [Lab 42 - Savings Plans and Reserved Instances](https://000042.awsfcaj.com/1-what-is-savings-plan/)
- [Lab 48 - IAM Roles for EC2](https://000048.awsfcaj.com/3-iamroleec2/)
- [Lab 58 - Systems Manager Session Manager](https://000058.awsfcaj.com/3-accessibilitytoinstances/)
- [Lab 88 - EBS Data Lifecycle Manager](https://000088.awsfcaj.com/3-singlepolicyschedule/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

