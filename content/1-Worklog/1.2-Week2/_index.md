---
title: "Week 2 Worklog"
date: 2026-09-22
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# AWS Account, IAM, STS, CLI, and Budgets

**Timeline:** 22/09/2026 – 26/09/2026

## Week 2 Objectives

- Understand how AWS identifies and authorises principals: the root user, IAM users, groups, roles, and temporary credentials.
- Read an IAM policy JSON document and predict the result of a policy evaluation.
- Use the AWS CLI and AWS STS to check which identity is calling AWS and from where.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about the root user, MFA, IAM users, groups, roles, and IAM Identity Center | 22/09/2026 | 22/09/2026 | https://000002.awsfcaj.com/1-introduction/1.1-group-user/, https://000002.awsfcaj.com/1-introduction/1.3-iam-role/ |
| 3 | - Study the JSON policy structure: Version, Statement, Effect, Action, Resource, and Condition | 23/09/2026 | 23/09/2026 | https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/, https://000030.awsfcaj.com/1-introduce/ |
| 4 | - Learn about allow, implicit deny, explicit deny, identity-based and resource-based policies, and permissions boundaries | 24/09/2026 | 24/09/2026 | https://000044.awsfcaj.com/1-iam-intro/, https://000044.awsfcaj.com/4-configure-iam-role-with-condition/3-condition/, https://000030.awsfcaj.com/2-createpolicy/ |
| 5 | - Install AWS CLI v2, configure a profile, and use STS AssumeRole to obtain temporary credentials | 25/09/2026 | 25/09/2026 | https://000011.awsfcaj.com/1-introduce/, https://000011.awsfcaj.com/3-installcli/, https://000012.awsfcaj.com/2-aws-cli-access/ |
| 6 | - Create an AWS Budget, review Cost Explorer, and write an account-security checklist | 26/09/2026 | 26/09/2026 | https://000007.awsfcaj.com/1-create-budget/, https://000034.awsfcaj.com/1-cost-explorer/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 2 Achievements

- Mapped the relationships among the root user, IAM users, groups, roles, and policies with a diagram.
- Explained every field of an IAM policy document and wrote a policy from scratch with a `Condition` block.
- Understood the evaluation order: explicit deny, implicit deny, then allow, and where permissions boundaries fit.
- Distinguished identity-based policies from resource-based policies and explained when each one applies.
- Installed and configured AWS CLI v2 on the computer, including:
  - Access Key
  - Secret Key
  - Default Region
  - Named profiles
- Used AWS CLI and AWS STS to perform basic operations such as:
  - Check account and configuration information
  - Retrieve the list of regions
  - Confirm the calling identity with `get-caller-identity`
  - Assume a role and read the returned session credentials
- Acquired the ability to switch between the web interface and the CLI to manage AWS resources in parallel.
- Created a monthly budget with a cost threshold and explained why budget alerts are notifications rather than hard caps.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
aws --version
aws configure list
aws configure sso --profile learning
aws sso login --profile learning
aws sts get-caller-identity --profile learning
aws ec2 describe-regions --profile learning
```

## Self-review questions

- When should an IAM role be used instead of an IAM user?
- How does an explicit deny affect an allow?
- Why is `iam:PassRole` different from `iam:CreateRole`?
- What happens to a session token after `AssumeRole` expires?

## Learning resources

- [Lab 2 - IAM Group and IAM User](https://000002.awsfcaj.com/1-introduction/1.1-group-user/)
- [Lab 2 - IAM Policy](https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/)
- [Lab 2 - IAM Role](https://000002.awsfcaj.com/1-introduction/1.3-iam-role/)
- [Lab 11 - Command Line Operations with AWS CLI](https://000011.awsfcaj.com/1-introduce/)
- [Lab 12 - AWS CLI Access with IAM Identity Center](https://000012.awsfcaj.com/2-aws-cli-access/)
- [Lab 30 - IAM Permission Boundaries](https://000030.awsfcaj.com/2-createpolicy/)
- [Lab 44 - IAM Policies and Conditions](https://000044.awsfcaj.com/4-configure-iam-role-with-condition/3-condition/)
- [Lab 34 - Cost Visualization and Analytics](https://000034.awsfcaj.com/1-cost-explorer/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

