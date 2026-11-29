---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
draft: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Analyze the problem and prototype limitations.
* Select an Edge AI and AWS architecture.
* Identify facial features and temporal analysis methods.
* Design metadata flow, serverless backend and dashboard.
* Define security, monitoring and synchronization requirements.

### Tasks to be carried out this week:

The dates below follow the proposal schedule. Completion dates are target dates, not confirmation that the tasks were completed.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Analyze prolonged eye closure, yawning and head orientation changes.<br>- Define the scope of drowsiness and distraction detection.<br>- Distinguish candidate events from definitive judgments about driver state.<br>- Define the limitations of the research prototype. | 09/11/2026 | 09/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/> |
| 3 | - Compare on-device and cloud video processing.<br>- Analyze latency, bandwidth and privacy.<br>- Select metadata-only transmission instead of raw video.<br>- Define requirements for local analysis during connectivity loss. | 10/11/2026 | 10/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/> |
| 4 | - Design the webcam, OpenCV and MediaPipe pipeline.<br>- Define the roles of EAR, MAR, head pose and experimental gaze direction.<br>- Outline temporal feature analysis.<br>- Identify CSV logging needs for evaluation. | 11/11/2026 | 11/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.opencv.org/4.x/><br><https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker> |
| 5 | - Design the API Gateway HTTP API architecture.<br>- Separate Lambda Event Writer and Event Reader responsibilities.<br>- Define DynamoDB event storage.<br>- Outline the dashboard history-query flow. | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/apigateway/><br><https://docs.aws.amazon.com/lambda/><br><https://docs.aws.amazon.com/amazondynamodb/> |
| 6 | - Review authentication and authorization requirements.<br>- Define synchronization and duplicate-event prevention needs.<br>- Propose CloudWatch monitoring and IAM permissions.<br>- Consolidate the data flow and project architecture. | 13/11/2026 | 13/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://docs.aws.amazon.com/wellarchitected/> |

### Week 6 Achievements:

* Defined the scope of the drowsiness and distraction research prototype.
* Established an Edge AI and AWS Cloud architecture.
* Selected local video processing and metadata transmission.
* Separated backend and dashboard responsibilities.
* Consolidated privacy, authentication and monitoring requirements.
