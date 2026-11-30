---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Finish the move-out settlement for RoomLedger and add monitoring to the project.
* Attend AWS Student Community Day Vietnam 2026.

### Tasks carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - Team work on the FCAJ project | 16/11/2026 | 16/11/2026 | |
| 3 | - RoomLedger settlement: <br>&emsp; + Final electricity and water readings are required before move-out can be submitted <br>&emsp; + Refund = deposit minus accepted charges minus unpaid invoices <br>&emsp; + A Lambda renders the settlement record as a PDF <br>&emsp; + Only the tenant can upload move-out photos <br> - Monitoring stack: SNS alarm topic, CloudWatch dashboard, alarms for API 5xx, Lambda throttles and RDS free storage, log retention for the workflow Lambdas | 17/11/2026 | 17/11/2026 | [PR #19](https://github.com/TuanRus/RoomLedger/pull/19) <br> [PR #30](https://github.com/TuanRus/RoomLedger/pull/30) |
| 4 | - Team work on the FCAJ project | 18/11/2026 | 18/11/2026 | |
| 5 | - Team work on the FCAJ project | 19/11/2026 | 19/11/2026 | |
| 6 | - Integration tests for JWT login on my own machine, through the real JwtBearer handler and the group policies <br> - All passed; kept them local, since the team didn't need them once they passed | 20/11/2026 | 20/11/2026 | |
| 7 | - Attend [AWS Student Community Day Vietnam 2026](../../4-eventparticipated/4.2-event2/): how the Student Builder Groups started, and the 5 layers of cloud security | 21/11/2026 | 21/11/2026 | [Event 2](../../4-eventparticipated/4.2-event2/) |
| Sun | - Team work on RoomLedger: RDS Multi-AZ for prod, an SQS queue for photo processing, a prod stage that follows architecture v8.5.2 <br> - Cut features: AI photo comparison at move-out and the unused contract-terms prompt | 22/11/2026 | 22/11/2026 | [PR #33](https://github.com/TuanRus/RoomLedger/pull/33) <br> [PR #34](https://github.com/TuanRus/RoomLedger/pull/34) <br> [PR #35](https://github.com/TuanRus/RoomLedger/pull/35) |

### Week 10 Achievements:

* Settlement works on the backend: the refund is calculated, the room goes back to vacant and a PDF record is created.
* RoomLedger now has its own CloudWatch dashboard and alarms that send to one SNS topic. This is the week 8 lab, but on a real project.
* At Student Community Day, the security talk matched what I was doing on RoomLedger: private subnets and security groups at the network layer, WAF at the edge, and logs and alarms at the monitoring layer.

### Difficulties & Solutions:

* On 22/11 the team cut scope, and the AI photo comparison I built in week 9 was removed. Move-out is now reviewed by hand.

### Plan for next week:

* Start on the RoomLedger web screens.
