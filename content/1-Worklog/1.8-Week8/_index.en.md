---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
draft: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Review HTTP API configuration.
* Study CORS configuration.
* Review application registration and login.
* Review six-digit Gmail SMTP OTP recovery.
* Trace metadata synchronization through HTTP API.

### Tasks to be carried out this week:

The table retains the report’s previously recorded schedule as planning milestones; actual daily completion dates are not independently recorded. Technical activities describe the group project and my review of its documentation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review HTTP API configuration.<br>- identify POST /events and GET /events.<br>- study Lambda integrations.<br>- examine request and response flow. | 23/11/2026 | 23/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 3 | - Study CORS configuration.<br>- examine GET, POST and OPTIONS.<br>- review approved origins and headers.<br>- consider browser integration failures. | 24/11/2026 | 24/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 4 | - Review application registration and login.<br>- study the documented SHA-256 credential hashing.<br>- examine session handling.<br>- distinguish authentication from authorization. | 25/11/2026 | 25/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 5 | - Review six-digit Gmail SMTP OTP recovery.<br>- examine DynamoDB account synchronization as documented.<br>- identify SMTP secret protection requirements.<br>- consider OTP expiration and abuse prevention. | 26/11/2026 | 26/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 6 | - Trace metadata synchronization through HTTP API.<br>- examine reconnect and retry cases.<br>- review API failure handling.<br>- consolidate the integration documentation. | 27/11/2026 | 27/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |

### Week 8 Outcomes:

* The current group proposal documents HTTP API routes, CORS and application-level authentication rather than the earlier Cognito/JWT design.
* The documented recovery mechanism uses Gmail SMTP OTP.
* Password storage and server-side access control remain important security review topics.
