---
title: "Week 5 Worklog"
date: 2026-10-10
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Networking: VPCs, Subnets, Routing, and Endpoints

**Timeline:** 10/10/2026 – 15/10/2026

## Week 5 Objectives

- Understand how addressing, routing, and access controls determine the flow of network traffic in AWS.
- Design a VPC with public and private subnets across two Availability Zones and explain why each design choice was made.
- Use VPC Endpoints to reach S3 and other AWS services without sending traffic through the internet.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about IPv4/CIDR, VPCs, subnets, address planning, and Availability Zones | 10/10/2026 | 10/10/2026 | https://000003.awsfcaj.com/1-introduce/1.1-subnets/, https://000003.awsfcaj.com/3-prerequisite/3.1-createvpc/, https://000092.awsfcaj.com/3-vpcs/ |
| 3 | - Learn about route tables, local routes, Internet Gateways, and NAT Gateways | 12/10/2026 | 12/10/2026 | https://000003.awsfcaj.com/1-introduce/1.2-routetable/, https://000003.awsfcaj.com/1-introduce/1.3-internetgateway/, https://000003.awsfcaj.com/1-introduce/1.4-natgateway/ |
| 4 | - Learn why a subnet is public or private because of routing, not because of its name | 13/10/2026 | 13/10/2026 | https://000092.awsfcaj.com/3-vpcs/, https://000003.awsfcaj.com/2-firewallinvpc/2.3-vpc-resource-map/ |
| 5 | - Learn about stateful Security Groups and stateless Network ACLs | 14/10/2026 | 14/10/2026 | https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/, https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/ |
| 6 | - Learn about VPC Endpoints: S3 Gateway and Interface Endpoints, their DNS behaviour, connectivity, and cost | 15/10/2026 | 15/10/2026 | https://000111.awsfcaj.com/3-s3-vpc/, https://000111.awsfcaj.com/4-s3-onprem/4.2-create-interface-enpoint/, https://000111.awsfcaj.com/5-policy/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 5 Achievements

- Completed an IP plan and drew a two-AZ VPC diagram with public and private subnets.
- Explained the packet flow from EC2 to S3 through a Gateway Endpoint, including where DNS resolves the endpoint.
- Compared Security Groups and Network ACLs and wrote down how each one handles return traffic.
- Explained what actually makes a subnet public: a route to an Internet Gateway, not the name or the CIDR range.
- Described the traffic paths for public and private subnets and explained why a private subnet cannot receive inbound traffic directly from the internet.
- Worked out when a VPC Endpoint can replace a NAT Gateway and what it costs in both cases.
- Reviewed the role of Network ACLs as a subnet-level, stateless second layer of filtering.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-route-tables
aws ec2 describe-vpc-endpoints
```

## Self-review questions

- What makes a subnet public?
- How do Security Groups and Network ACLs process traffic differently?
- When can a VPC Endpoint avoid the need for a NAT Gateway?
- Why does a Network ACL need explicit rules for return traffic?

## Learning resources

- [Lab 3 - Networking Essentials with Amazon VPC](https://000003.awsfcaj.com/1-introduce/)
- [Lab 3 - Firewall in VPC](https://000003.awsfcaj.com/2-firewallinvpc/)
- [Lab 92 - VPC Components Deep Dive](https://000092.awsfcaj.com/3-vpcs/)
- [Lab 92 - VPC Endpoints for AWS Services](https://000092.awsfcaj.com/6-vpcendpointaws/)
- [Lab 111 - Access S3 from a VPC](https://000111.awsfcaj.com/3-s3-vpc/)
- [Lab 111 - VPC Endpoint Policies](https://000111.awsfcaj.com/5-policy/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

