---
title: "Week 6 Worklog"
date: 2026-10-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Databases: Amazon RDS and DynamoDB

**Timeline:** 16/10/2026 – 22/10/2026

## Week 6 Objectives

- Choose between a relational and a NoSQL database based on access patterns and system requirements.
- Understand how availability and read scaling are achieved differently in Amazon RDS and DynamoDB.
- Design a key schema and a capacity mode that match the expected workload.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about relational and NoSQL databases: schemas, transactions, ACID, and indexing | 16/10/2026 | 16/10/2026 | https://000060.awsfcaj.com/1-introduce/1.1-corecomponentsofamazondynamodb/, https://000005.awsfcaj.com/1-introduce/ |
| 3 | - Learn about RDS instances, storage types, backups, DB subnet groups, and connectivity | 19/10/2026 | 19/10/2026 | https://000005.awsfcaj.com/3-create-rds/, https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/ |
| 4 | - Learn about Multi-AZ deployments versus read replicas: high availability versus read scaling | 20/10/2026 | 20/10/2026 | https://000115.awsfcaj.com/5-scalability/, https://000115.awsfcaj.com/7-highavailability/ |
| 5 | - Learn about DynamoDB tables, items, partition keys, sort keys, Query, Scan, and GSIs | 21/10/2026 | 21/10/2026 | https://000060.awsfcaj.com/1-introduce/1.2-primarykey/, https://000060.awsfcaj.com/1-introduce/1.3-secondaryindexes/ |
| 6 | - Learn about on-demand and provisioned capacity, TTL, backups, cost, and build a decision matrix | 22/10/2026 | 22/10/2026 | https://000060.awsfcaj.com/1-introduce/1.6-readwritecapacitymode/, https://000060.awsfcaj.com/1-introduce/1.5-readconsistency/, https://000039.awsfcaj.com/1-lhol/1.4/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 6 Achievements

- Built a decision matrix for RDS and DynamoDB based on query patterns, data shape, and consistency needs.
- Drew a sample ERD for the relational side and listed the tables and relationships it needs.
- Designed a DynamoDB key using `(station_id, timestamp)` and explained why the partition key spreads data across partitions.
- Distinguished Query from Scan and wrote down when a Scan becomes too expensive.
- Distinguished Multi-AZ from read replicas and explained that a Multi-AZ standby is not a read-scaling mechanism.
- Explained how DB subnet groups, Security Groups, and endpoint connectivity differ between RDS and DynamoDB.
- Compared on-demand and provisioned capacity and identified which one fits an unpredictable workload and which fits a stable one.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
aws rds describe-db-instances
aws dynamodb list-tables
aws dynamodb describe-table --table-name TABLE_NAME
```

## Self-review questions

- Why is DynamoDB Query generally preferable to Scan?
- Is Multi-AZ a read replica for read scaling?
- How do access patterns affect partition-key design?
- What happens to a table's cost if TTL removes most of its items?

## Learning resources

- [Lab 5 - Database Essentials with Amazon RDS](https://000005.awsfcaj.com/1-introduce/)
- [Lab 5 - Backup and Restore](https://000005.awsfcaj.com/6-backup/)
- [Lab 60 - NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com/1-introduce/)
- [Lab 39 - Advanced Applications with Amazon DynamoDB](https://000039.awsfcaj.com/1-lhol/)
- [Lab 115 - Scalability](https://000115.awsfcaj.com/5-scalability/)
- [Lab 115 - High Availability](https://000115.awsfcaj.com/7-highavailability/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

