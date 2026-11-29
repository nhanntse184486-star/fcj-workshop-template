---
title: "Week 9 Worklog"
date: 2026-11-25
weight: 9
chapter: false
draft: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Plan Cognito and JWT authentication.
* Design dashboard queries and interface.
* Study private S3 and CloudFront OAC.
* Review IAM permissions and CloudWatch monitoring.
* Prepare security tests.

### Tasks to be carried out this week:

The dates below follow the proposal schedule. Completion dates are target dates, not confirmation that the tasks were completed.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study Amazon Cognito user pools and sign-in.<br>- Define JWT issuance and use.<br>- Plan API Gateway JWT authorizer configuration.<br>- Distinguish identity authentication from data authorization. | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/cognito/><br><https://docs.aws.amazon.com/apigateway/> |
| 3 | - Design dashboard integration with GET /events.<br>- Define token transmission over HTTPS.<br>- Plan response, pagination and access-error handling.<br>- Define authorized history scope. | 01/12/2026 | 01/12/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 4 | - Design the event-history interface.<br>- Define timestamp, event type and duration fields.<br>- Consider empty states and connectivity errors.<br>- Prepare interface testing with sample data. | 02/12/2026 | 02/12/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/> |
| 5 | - Plan frontend storage in private S3.<br>- Study CloudFront Origin Access Control.<br>- Define HTTPS frontend delivery.<br>- Review Block Public Access and origin permissions. | 03/12/2026 | 03/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/> |
| 6 | - Review IAM least-privilege principles.<br>- Identify CloudWatch logs, metrics and alarms.<br>- Study CloudTrail and AWS Budgets.<br>- Plan access-control tests and logging without sensitive data. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/iam/><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/><br><https://docs.aws.amazon.com/awscloudtrail/> |

### Week 9 Expected Outcomes:

* Cognito sign-in and JWT flow configured and tested within authorized scope.
* Dashboard history-query and display approach established.
* Frontend delivered through private S3 and CloudFront OAC.
* IAM permissions and CloudWatch monitoring reviewed.
* Actual outcomes recorded after testing.
