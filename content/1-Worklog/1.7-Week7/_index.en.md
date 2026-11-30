---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
draft: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Review the serverless architecture in Singapore.
* Study the DriverMonitoringEvents table.
* Review DriverEventWriter in Python 3.12.
* Review DriverEventReader.
* Study Lambda execution roles.

### Tasks to be carried out this week:

The table retains the report’s previously recorded schedule as planning milestones; actual daily completion dates are not independently recorded. Technical activities describe the group project and my review of its documentation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review the serverless architecture in Singapore.<br>- study DynamoDB on-demand capacity.<br>- identify driver_id and timestamp keys.<br>- examine event metadata structure. | 16/11/2026 | 16/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |
| 3 | - Study the DriverMonitoringEvents table.<br>- review partition and sort key usage.<br>- examine event retrieval patterns.<br>- document storage considerations. | 17/11/2026 | 17/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |
| 4 | - Review DriverEventWriter in Python 3.12.<br>- trace payload validation.<br>- examine numeric conversion to Decimal.<br>- study DynamoDB write operations. | 18/11/2026 | 18/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |
| 5 | - Review DriverEventReader.<br>- examine history retrieval.<br>- study response serialization.<br>- consider error handling. | 19/11/2026 | 19/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |
| 6 | - Study Lambda execution roles.<br>- distinguish writer and reader permissions.<br>- review CloudWatch log access.<br>- document least-privilege design. | 20/11/2026 | 20/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |

### Week 7 Outcomes:

* The group architecture defines the DynamoDB composite key and separate writer/reader Lambda functions.
* The workshop documents the database, compute and IAM configuration.
* I can explain how event ingestion and history retrieval are separated.
