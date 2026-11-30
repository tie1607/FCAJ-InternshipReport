---
title: "Week 9 Worklog"
date: 2026-11-05
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Monitoring, Logging, and Auditing

**Timeline:** 05/11/2026 – 10/11/2026

## Week 9 Objectives

- Distinguish workload observability (metrics, logs, traces) from auditing API activity in an account.
- Read the CloudWatch metrics that matter for a serverless workload and set an alarm on them.
- Use CloudTrail to reconstruct what happened during an incident.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about metrics, logs, traces, events, and audit records, and when each one is needed | 05/11/2026 | 05/11/2026 | https://000008.awsfcaj.com/1-introduction/, https://000029.awsfcaj.com/1-introduce/ |
| 3 | - Learn about CloudWatch metrics, logs, dashboards, alarms, and log retention | 06/11/2026 | 06/11/2026 | https://000008.awsfcaj.com/3-cloud-watch-metric/, https://000008.awsfcaj.com/4-cloud-watch-logs/ |
| 4 | - Learn about Lambda and API Gateway metrics: invocations, errors, duration, latency, and throttles | 07/11/2026 | 07/11/2026 | https://000085.awsfcaj.com/2-cloudwatch-monitor/, https://000085.awsfcaj.com/3-x-ray-trace/ |
| 5 | - Learn about CloudTrail Event history, management events, data events, and trails | 09/11/2026 | 09/11/2026 | https://000033.awsfcaj.com/5-create-cloudtrail/, https://000140.awsfcaj.com/3-x-ray-trace/ |
| 6 | - Write a triage runbook for 5xx errors, authorization failures, timeouts, and root-cause analysis | 10/11/2026 | 10/11/2026 | https://000074.awsfcaj.com/3-createvpcflowlogs/, https://000074.awsfcaj.com/5-monitoring/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 9 Achievements

- Compared CloudWatch and CloudTrail and wrote one sentence describing the difference: the workload says what is happening, CloudTrail says who did what.
- Drew the observability flow for a request travelling through API Gateway and Lambda, marking the metric that is emitted at each hop.
- Reviewed the standard Lambda and API Gateway metrics and could name the four that matter most: errors, throttles, duration, and concurrent requests.
- Wrote a triage runbook for 5xx errors with the order of checks, the log groups to open, and the decision point for each branch.
- Explained management events and data events and listed the data events that are not recorded by default.
- Distinguished the default 90-day Event history from a trail that stores events in S3 for longer.
- Described how log retention settings control cost and how to set them sensibly per log group.

## Basic commands to understand

The commands below are for recognising syntax and purpose; they do not need to be run without a suitable environment and permissions.

```bash
aws logs describe-log-groups
aws cloudwatch describe-alarms
aws cloudtrail lookup-events --max-results 5
```

## Self-review questions

- Does CloudTrail replace application logs?
- Does Event history include S3 object-level events by default?
- How do metrics, logs, and traces answer different questions?
- Which CloudTrail data events require explicit configuration?

## Learning resources

- [Lab 8 - Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com/1-introduction/)
- [Lab 8 - CloudWatch Metrics](https://000008.awsfcaj.com/3-cloud-watch-metric/)
- [Lab 8 - CloudWatch Logs](https://000008.awsfcaj.com/4-cloud-watch-logs/)
- [Lab 29 - Monitoring with CloudWatch and Grafana](https://000029.awsfcaj.com/4-monitoringwithgrafana/)
- [Lab 74 - VPC Flow Logs](https://000074.awsfcaj.com/3-createvpcflowlogs/)
- [Lab 85 - Monitoring Serverless Applications](https://000085.awsfcaj.com/2-cloudwatch-monitor/)
- [Lab 85 - Tracing with X-Ray](https://000085.awsfcaj.com/3-x-ray-trace/)
- [Lab 140 - Distributed Tracing with X-Ray and CloudWatch](https://000140.awsfcaj.com/3-x-ray-trace/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

