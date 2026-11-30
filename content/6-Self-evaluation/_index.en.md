---
title: "Self-Assessment"
date: 2026-11-25
weight: 6
chapter: false
pre: " <b> 6. </b> "
draft: false
---

## 1. Reflection on my internship

Over the ten weeks documented in my **First Cloud AI Journey (FCAJ)** report, my understanding of artificial intelligence has expanded from model-level development to the design of a complete application. As an IT student specializing in AI at FPT University, I was particularly interested in how an intelligent system can continue to serve users when network connectivity, security and operating costs become practical constraints.

Our group project, **Driver Drowsiness & Distraction Detection**, gave me a concrete context for this learning. The shared solution combines local computer vision with AWS cloud services: the Edge component analyzes facial features using OpenCV, MediaPipe and MobileNetV3-Small, while the cloud component receives event metadata through API Gateway and Lambda, stores records in DynamoDB and supports a React dashboard delivered through S3 and CloudFront. CloudWatch and IAM provide important foundations for monitoring and access control.

My focus in this report has been understanding the interaction between these components, consolidating the group's technical materials and maintaining the bilingual internship website. The project architecture represents the collective work of our team, not an individual implementation that I claim to have completed alone. The weekly logs, three technical blog entries and three event reports also help me connect technical learning with professional development.

## 2. Self-assessment criteria

The following table reflects my current abilities and the areas where I still need to improve.

| No. | Criterion | Personal reflection | Good | Fair | Average |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | **Professional knowledge and skills** | I can explain how local AI inference, event APIs, cloud storage and a monitoring dashboard fit into one system, rather than treating them as separate technologies. | ✅ | ☐ | ☐ |
| 2 | **Learning ability** | I use technical documentation, practical exercises and project materials to build my understanding of unfamiliar services and review what I have learned. | ✅ | ☐ | ☐ |
| 3 | **Initiative** | I actively revisit architectural decisions and identify gaps in the report, including outdated service descriptions, image paths and bilingual content. | ✅ | ☐ | ☐ |
| 4 | **Responsibility** | I take responsibility for my internship report, including ten weekly logs, three blog entries, three event reports and the presentation of our shared project. | ✅ | ☐ | ☐ |
| 5 | **Discipline and time management** | I need to distribute review and documentation tasks more evenly throughout the internship instead of concentrating revisions near the submission deadline. | ☐ | ✅ | ☐ |
| 6 | **Willingness to improve** | I am willing to revise the report when the group architecture changes and use inconsistencies as an opportunity to strengthen my understanding. | ✅ | ☐ | ☐ |
| 7 | **Communication** | Writing technical explanations in both languages has improved my ability to organize ideas. I still need to practice concise explanations and live demonstrations. | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | I contribute to shared technical documentation and compare my report with the agreed project design while respecting the division of responsibilities. | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | I recognize the importance of protecting user information, documenting work accurately and using cloud resources responsibly. | ✅ | ☐ | ☐ |
| 10 | **Problem-solving** | I can investigate documentation and publishing problems step by step; I need more practice tracing application failures through logs and reproducible tests. | ☐ | ✅ | ☐ |
| 11 | **Contribution to the project and team** | My contribution includes consolidating the shared technical materials, reviewing the system workflow and maintaining my bilingual internship website. | ✅ | ☐ | ☐ |
| 12 | **Overall assessment** | I have built a stronger foundation for continued study in AI and cloud computing, while recognizing the need for deeper independent deployment and testing experience. | ✅ | ☐ | ☐ |

## 3. What I learned from the project

### 3.1. Design around the user's needs

For driver monitoring, a timely warning is more valuable than simply collecting a large amount of data. Keeping detection and voice alerts at the Edge allows the core monitoring workflow to be designed independently of a continuous cloud connection. Cloud synchronization can then support historical analysis and centralized monitoring. This division of responsibilities is an important lesson for future AI applications.

### 3.2. Understand the complete data journey

Following the architecture from event creation to the dashboard helped me understand why API contracts, data formats, access permissions and monitoring must be considered together. DynamoDB, Lambda and API Gateway each serve a different purpose. A change in one component can affect the other components, so technical documentation should reflect the same agreed version of the system.

### 3.3. Treat cost and privacy as design requirements

The group's architecture uses event metadata instead of uploading raw camera footage to the cloud. This approach illustrates how privacy and bandwidth requirements can influence technical choices. Reviewing the cost estimate also helped me understand that serverless services are not automatically free: requests, stored data, logging and other usage can still generate charges.

### 3.4. Make technical work understandable to others

Maintaining the report with Hugo, Git and GitHub Pages required attention to language versions, folder structure, links and images. I learned that a useful technical report must be consistent with the project itself and allow readers to follow the reasoning behind each component. Documentation is part of engineering work, not merely an administrative task at the end.

## 4. Personal development priorities

| Area | Next action | How I will evaluate progress |
| --- | --- | --- |
| Independent deployment | Build a small serverless event-processing lab and document the configuration. | Reproduce the deployment and cleanup from my own instructions. |
| AI evaluation | Design test cases for lighting, camera angle and different driver behaviors. | Record false alerts and missed detections instead of relying only on visual impressions. |
| Troubleshooting | Practice following an event through API responses, Lambda logs and DynamoDB records. | Explain the cause of a failure and verify the fix with a repeatable test. |
| Time management | Review tasks and supporting evidence at the end of each week. | Reduce incomplete documentation and last-minute corrections. |
| Technical communication | Prepare a short architecture explanation and demo in English. | Present the system clearly without relying on a full written script. |

## 5. Overall reflection

FCAJ has helped me identify the direction in which I want to develop: combining AI engineering with practical cloud infrastructure. My most important progress is the ability to consider an application as a complete system with technical, operational and user-facing requirements. I intend to build on this foundation by improving independent implementation, measurement-based testing and professional communication.
