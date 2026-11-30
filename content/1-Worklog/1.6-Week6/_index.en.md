---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
draft: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Review the local AI data flow.
* Review Vietnamese MP3 alert assets.
* Study the Edge Watchdog.
* Review data/driver_events.json.
* Review offline operation scenarios.

### Tasks to be carried out this week:

The table retains the report’s previously recorded schedule as planning milestones; actual daily completion dates are not independently recorded. Technical activities describe the group project and my review of its documentation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review the local AI data flow.<br>- study EAR, MAR and head pose.<br>- examine temporal thresholds.<br>- distinguish local alerts from cloud synchronization. | 09/11/2026 | 09/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://fastapi.tiangolo.com/> |
| 3 | - Review Vietnamese MP3 alert assets.<br>- study Base64 audio integration.<br>- examine alert activation and stopping logic.<br>- consider browser audio permissions. | 10/11/2026 | 10/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://fastapi.tiangolo.com/> |
| 4 | - Study the Edge Watchdog.<br>- identify webcam disconnection scenarios.<br>- examine local FastAPI availability.<br>- document fault-handling cases. | 11/11/2026 | 11/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://fastapi.tiangolo.com/> |
| 5 | - Review data/driver_events.json.<br>- distinguish synced and pending events.<br>- study ERR-08 and background retry.<br>- examine metadata-only storage. | 12/11/2026 | 12/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://fastapi.tiangolo.com/> |
| 6 | - Review offline operation scenarios.<br>- trace reconnection and event synchronization.<br>- document privacy constraints.<br>- consolidate the Edge AI workflow. | 13/11/2026 | 13/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/en/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/en/2-proposal/><br><https://fastapi.tiangolo.com/> |

### Week 6 Outcomes:

* The group design combines Vietnamese audio alerts with local AI inference and an Edge Watchdog.
* The documented offline queue separates immediate safety alerts from later cloud delivery.
* The report explains why raw camera frames are not uploaded.
