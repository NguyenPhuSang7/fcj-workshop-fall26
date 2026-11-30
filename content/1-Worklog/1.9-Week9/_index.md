---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Build the move-out flow and the move-in meter readings for our team project, RoomLedger.
* Write and post a three-part blog series on modernizing a .NET application on AWS.
* Attend the Cloud Mastery – AI in Enterprise workshop.

### Tasks carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - Go back over CloudWatch <br> - Team work on the project | 09/11/2026 | 09/11/2026 | [PR #4](https://github.com/TuanRus/RoomLedger/pull/4) <br> [PR #8](https://github.com/TuanRus/RoomLedger/pull/8) <br> [PR #2](https://github.com/TuanRus/RoomLedger/pull/2) |
| 3 | - RoomLedger move-out (MD-06): <br>&emsp; + Open a move-out inspection and submit it for comparison <br>&emsp; + Perceptual hash to skip photo pairs that barely changed <br>&emsp; + Compare photos with Bedrock, falling back from Sonnet to Haiku <br>&emsp; + Landlord reviews the findings, tenant accepts or disputes them <br> - Write and post Blog 1: [Overview of modernizing a .NET monolith on AWS](../../3-blogsposted/3.1-blog1/) | 10/11/2026 | 10/11/2026 | [PR #19](https://github.com/TuanRus/RoomLedger/pull/19) <br> [PR #9](https://github.com/TuanRus/RoomLedger/pull/9) <br> [Blog 1](../../3-blogsposted/3.1-blog1/) |
| 4 | - RoomLedger move-in (MD-04): opening electricity and water readings are required before the inspection can be confirmed <br> - Fix the cases the reviewer found on PR #15 <br> - Write and post Blog 2: [Securing a legacy .NET application on AWS](../../3-blogsposted/3.2-blog2/) | 11/11/2026 | 11/11/2026 | [PR #15](https://github.com/TuanRus/RoomLedger/pull/15) <br> [PR #15 review fixes](https://github.com/TuanRus/RoomLedger/pull/15#issuecomment-6792150529) <br> [Blog 2](../../3-blogsposted/3.2-blog2/) |
| 5 | - Team work on the project <br> - Write and post Blog 3: [Cost optimization for a .NET application on AWS](../../3-blogsposted/3.3-blog3/) | 12/11/2026 | 12/11/2026 | [Blog 3](../../3-blogsposted/3.3-blog3/) |
| 7 | - Attend [Cloud Mastery – AI in Enterprise](../../4-eventparticipated/4.3-event3/): taking AI from prototype to production, and Amazon Bedrock AgentCore | 14/11/2026 | 14/11/2026 | [Event 3](../../4-eventparticipated/4.3-event3/) |
| Sun | - Reject photos that arrive after an inspection is locked <br> - Move-out compare as a Step Functions state machine, with a DLQ and alarms <br> - Merge PRs #15 and #18 | 15/11/2026 | 15/11/2026 | [PR #18](https://github.com/TuanRus/RoomLedger/pull/18) <br> [PR #15](https://github.com/TuanRus/RoomLedger/pull/15) <br> [PR #19](https://github.com/TuanRus/RoomLedger/pull/19) |

### Week 9 Achievements:

* The move-out flow works end to end on the backend, from opening the inspection to the tenant's answer.
* I used Bedrock for the first time, and the Step Functions lab from week 6 helped a lot when I built the compare state machine.
* I posted three blogs in the AWS Study Group as one series about a .NET monolith on AWS: the modernization path, then security, then cost.
* At Cloud Mastery I learned what an AI agent needs beyond the model to run in production: identity, memory, observability and evaluation.

### Difficulties & Solutions:

* The review on PR #15 found cases I hadn't thought about, such as a tenancy that is already settled or a meter reading that is already confirmed. I fixed them and added tests the same day.

### Plan for next week:

* Build the move-out settlement for RoomLedger.
