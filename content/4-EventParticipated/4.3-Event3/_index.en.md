---
title: "AWS Cloud and AI Day Hanoi 2026 – HCMC Watch Party"
date: 2026-09-29
weight: 3
chapter: false
draft: false
pre: " <b>4.3.</b> "
---

## 1. Event information

| Information | Details |
|---|---|
| Event name | AWS Cloud and AI Day Hanoi 2026 – HCMC Watch Party |
| Date | September 29, 2026 |
| Attendance location | AWS Office, Ho Chi Minh City |
| Main event venue | JW Marriott Hotel Hanoi |
| Organizer | Amazon Web Services (AWS) |
| Format | Live-streamed sessions from Hanoi and local networking in HCMC |
| Role | Attendee – First Cloud AI Journey (FCAJ) |
| Topics | Cloud Computing, Generative AI, Agentic AI, application development and modernization |

## 2. Background and learning objectives

During my FCAJ internship, I attended the Watch Party to explore the relationship between cloud technologies and AI in software engineering. The format allowed participants in Ho Chi Minh City to follow technical sessions from Hanoi without traveling to the main venue.

As an Artificial Intelligence student, I am interested in the gap between a model that works in an experimental environment and an application that operates reliably. My learning objectives were to understand application architecture, the role of AI in software engineering, and the requirements for incorporating AI capabilities into practical systems.

## 3. Program highlights

### 3.1. Keynote: Cloud and the evolution of Agentic AI

Keynote sessions streamed from Hanoi addressed AI-enabled innovation, automation, and modernization. Dr. Werner Vogels, Amazon's CTO, was among the speakers at the main event. A significant theme was the progression from content generation toward systems designed to carry out multi-step tasks.

### 3.2. Builders x AI: software engineering in the AI era

The Builders x AI track focused on AI-assisted approaches to application development. Relevant topics included coding support, tool use, testing, and cloud-native application design.

![Builders x AI watch party venue](https://raw.githubusercontent.com/duythien1303/fcj-workshop-template/main/static/images/Event/AIday.jpg)

*Figure 1. Watch Party venue displaying the Builders x AI track. Event photograph from Duy Thien's report.*

### 3.3. AI agent platforms and enterprise automation

The presentation photograph showing Amazon Quick illustrates a unified AI agent platform that connects enterprise data and supports workflow automation. This highlights the challenge of integrating tools, data, and governance mechanisms within a single system.

![Amazon Quick presentation slide](https://raw.githubusercontent.com/duythien1303/fcj-workshop-template/main/static/images/Event/AIday1.jpg)

*Figure 2. Amazon Quick – Unified AI Agent Platform slide at the Watch Party. Event photograph from Duy Thien's report.*

### 3.4. Application modernization and community engagement

The program also addressed cloud migration, data foundations, operational efficiency, and scalability. The Watch Party provided a setting in which the technology community in HCMC could explore these developments and exchange learning experiences.

## 4. Technical analysis and lessons learned

The following analysis is my synthesis of technical concepts and their implications, rather than a transcript of the presentations.

### 4.1. Distinguishing Generative AI from Agentic AI

| Criterion | Generative AI | Agentic AI |
|---|---|---|
| Focus | Producing content or responses | Performing goal-oriented tasks |
| Execution flow | Receives input and generates output | May plan, call tools, and evaluate results |
| Integration | Models, context, and data | Models combined with APIs, tools, and execution state |
| Controls | Output quality evaluation | Additional control over permissions, errors, and stopping conditions |
| Illustrative example | Drafting a report from supplied data | Retrieving data, synthesizing results, and proposing an action for approval |

The important distinction concerns workflow design rather than model size alone. An agent may interact with several components to solve a task, so permissions, output validation, and permitted actions need to be defined. Not every problem requires Agentic AI; fixed workflows are often easier to test and predict.

### 4.2. AI across the software development lifecycle

I organize the potential uses of AI according to development stages:

| Stage | Potential AI assistance | Engineering responsibilities |
|---|---|---|
| Analysis | Suggest requirements and use cases | Validate actual requirements |
| Design | Propose architectural alternatives | Evaluate cost, security, and complexity |
| Coding | Suggest code and explain errors | Review logic, code, and dependencies |
| Testing | Suggest edge cases | Run tests and verify results |
| Operations | Assist with log analysis | Confirm root causes before making changes |

AI can reduce time spent on repetitive tasks, but it does not replace engineering accountability for product quality. Generated code still requires review before deployment.

### 4.3. Cloud-native design and incremental modernization

Modernization does not necessarily require rewriting an entire application. An incremental approach can identify bottlenecks, separate responsibilities, standardize data interfaces, and select services based on operational needs.

When designing an application, I need to consider scalability, availability, security, and cost. Managed services may reduce infrastructure administration, but they still require error monitoring, appropriately scoped access, and resource usage controls.

### 4.4. Data governance and AI reliability

Trustworthy AI applications depend on data quality, verifiability, and access boundaries. Systems that use external tools should distinguish input data from instructions, avoid unnecessarily broad permissions, and record important actions for traceability.

When AI outputs can affect users, evaluation criteria, failure handling, and appropriate oversight are necessary. These requirements should be considered during system design rather than added only after deployment.

## 5. Application to my internship project

My internship project, **Driver Drowsiness & Distraction Detection**, explores computer vision at the edge combined with AWS Cloud services for managing event data. The Watch Party topics suggest the following directions for evaluating and improving the proposed architecture:

| Area | Potential application to the project |
|---|---|
| AI processing | Use OpenCV and MediaPipe at the edge to analyze images and limit video transmission to the cloud |
| Application integration | Design API Gateway and Lambda components to receive and validate event metadata |
| Data management | Consider DynamoDB for event history and event identifiers for duplicate prevention |
| Security | Apply Cognito, JWT, and appropriately scoped IAM permissions in the proposed architecture |
| Monitoring | Use CloudWatch to monitor failures and evaluate backend reliability |
| Testing | Consider lighting, camera angles, network interruptions, and false detections |
| Future extension | Explore AI agents for report summarization, not as replacements for detection logic or safety alerts |

These are architectural connections and improvement directions, not claims that every component was deployed or tested at the event. In particular, driver safety assistance systems require independent validation; AI predictions should not be treated as guarantees of safety.

## 6. Reflection and future learning

The Watch Party helped me view cloud computing and AI as components of a complete software system. Agentic AI broadens the possibilities for automation, while application development topics emphasize architecture, data, and quality control.

My next learning priorities are API design, application testing, cloud security, and model evaluation. I also intend to explore controlled AI integration that fits the actual requirements of each project.

## 7. Evidence of participation

![AWS Cloud and AI Day Hanoi attendee badge](/fcj-workshop-template/images/4-EventParticipated/Event3/attendee-badge.png)

*Figure 3. My personal AWS Cloud and AI Day Hanoi badge, showing my role as an FCAJ attendee.*
