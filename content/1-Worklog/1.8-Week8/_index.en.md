---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
draft: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Refine metadata design.
* Study buffering, retry and deduplication.
* Design event ingestion APIs.
* Define DynamoDB storage and queries.
* Prepare integration tests.

### Tasks to be carried out this week:

The dates below follow the proposal schedule. Completion dates are target dates, not confirmation that the tasks were completed.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review the temporal analysis flow.<br>- Define metadata fields including event_id, device_id, event type and timestamp.<br>- Distinguish derived features from raw imagery.<br>- Define event-duration representation. | 23/11/2026 | 23/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/> |
| 3 | - Design stable event identifiers.<br>- Study local buffering of unsynchronized metadata.<br>- Propose bounded retries and backoff.<br>- Analyze connectivity loss and retransmission. | 24/11/2026 | 24/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/> |
| 4 | - Design POST /events on the HTTP API.<br>- Define payload validation in Lambda Event Writer.<br>- Study response structures and HTTP status codes.<br>- Identify device authentication requirements. | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/apigateway/><br><https://docs.aws.amazon.com/lambda/> |
| 5 | - Study DynamoDB table design using event_id.<br>- Explore conditional PutItem to prevent duplicate records.<br>- Analyze acknowledgement of already-synchronized events.<br>- Review the proposed device-scope and timestamp index. | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/> |
| 6 | - Design GET /events and Lambda Event Reader.<br>- Define pagination and query-scope restrictions.<br>- Consolidate the Edge AI to API and database flow.<br>- List outstanding integration and synchronization tests. | 27/11/2026 | 27/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/apigateway/><br><https://docs.aws.amazon.com/amazondynamodb/> |

### Week 8 Achievements:

* Defined proposed event metadata and identifiers.
* Consolidated the HTTP API, Lambda Writer/Reader and DynamoDB backend design.
* Identified approaches for duplicates and network interruption.
* Defined authentication, query and synchronization test scope.
* End-to-end cloud deployment and retries remain to be verified.
