---
title: "Week 10 Worklog"
date: 2026-11-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# AWS IoT Core, MQTT, and Data Pipelines

**Timeline:** 11/11/2026 – 17/11/2026

## Week 10 Objectives

- Understand how telemetry moves from a device into AWS storage and processing services.
- Register a device identity with certificates and policies, and restrict topic access.
- Store raw telemetry in S3 in a way that can later be catalogued and queried.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about IoT concepts: MQTT, brokers, publish/subscribe, topics, and QoS | 11/11/2026 | 11/11/2026 | https://000054.awsfcaj.com/2-messaging-options/8-mqtt-pub-sub/, https://000035.awsfcaj.com/1-introduce/ |
| 3 | - Learn about AWS IoT Things, X.509 certificates, IoT policies, client IDs, and topic authorization | 12/11/2026 | 12/11/2026 | https://000054.awsfcaj.com/2-messaging-options/8-mqtt-pub-sub/, https://000070.awsfcaj.com/1-prepare/ |
| 4 | - Learn about IoT Rules, rule actions, IAM roles, and telemetry flows into S3 or Lambda | 13/11/2026 | 13/11/2026 | https://000035.awsfcaj.com/3-ingestandstore/3.2-createdeliverystream/, https://000022.awsfcaj.com/5-createlambdafunction/ |
| 5 | - Learn about raw data in S3, object-key design, retries and idempotency, and the small-files problem | 16/11/2026 | 16/11/2026 | https://000035.awsfcaj.com/3-ingestandstore/, https://000070.awsfcaj.com/2-datapre/2.2-profiling/ |
| 6 | - Learn about the Glue Data Catalog, crawlers, ETL, and how Glue differs from S3 storage | 17/11/2026 | 17/11/2026 | https://000035.awsfcaj.com/4-createdatacatalog/, https://000040.awsfcaj.com/3-costandusageanalysis/ |

This week focuses on theory. The reference material links point to the conceptual sections of each FCJ lab; the hands-on steps are read to understand the workflow rather than executed.







## Week 10 Achievements

- Drew the flow `Device → IoT Core → Rule → S3` and the flow `Device → IoT Core → Rule → Lambda → DynamoDB`.
- Explained what an IoT policy is used for and how it differs from an IAM policy.
- Explained why publish and subscribe permissions should be restricted by topic, and what an unrestricted policy exposes.
- Designed a topic naming scheme and a JSON payload for a weather station, and explained the design choices.
- Explained the role of the IAM role that a rule uses to write into S3 or invoke Lambda.
- Described how the S3 object key determines the partitioning of the raw data, and why a small-files problem appears at high event rates.
- Explained what a Glue crawler does: it stores metadata in the Data Catalog, not the data itself.

## Reference model

```text
weather/station-01/telemetry

{
  "station_id": "station-01",
  "timestamp": "2026-11-12T07:00:00Z",
  "temperature_c": 29.4,
  "humidity_percent": 74
}
```

## Self-review questions

- How is an IoT policy different from an IAM policy?
- Why should publish/subscribe permissions be restricted by topic?
- Does a Glue crawler store data or metadata?
- How does the S3 object key affect the way raw telemetry is partitioned?

## Learning resources

- [Lab 35 - Data Lake Fundamentals on AWS](https://000035.awsfcaj.com/1-introduce/)
- [Lab 35 - Create Data Catalog](https://000035.awsfcaj.com/4-createdatacatalog/)
- [Lab 40 - Cost Data Analysis with Glue and Athena](https://000040.awsfcaj.com/3-costandusageanalysis/)
- [Lab 54 - MQTT Publish and Subscribe](https://000054.awsfcaj.com/2-messaging-options/8-mqtt-pub-sub/)
- [Lab 70 - Building a Data Lake with Your Own Data](https://000070.awsfcaj.com/2-datapre/)
- [Lab 72 - Data Analytics Services Overview](https://000072.awsfcaj.com/1-introduce/)
- [Lab 105 - Data Engineering Immersion Day](https://000105.awsfcaj.com/4-transformingdatawithglue/)

The labs above are the official FCJ materials; the conceptual sections are read first, then the hands-on steps.

