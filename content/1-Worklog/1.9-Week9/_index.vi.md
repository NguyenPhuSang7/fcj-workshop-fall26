---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Làm luồng trả phòng và chỉ số đồng hồ lúc nhận phòng cho dự án nhóm RoomLedger.
* Viết và đăng chuỗi ba bài blog về hiện đại hóa ứng dụng .NET trên AWS.
* Tham gia workshop Cloud Mastery – AI in Enterprise.

### Các công việc đã triển khai trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Ôn lại CloudWatch <br> - Làm việc nhóm: tiếp tục dự án | 09/11/2026 | 09/11/2026 | [PR #4](https://github.com/TuanRus/RoomLedger/pull/4) <br> [PR #8](https://github.com/TuanRus/RoomLedger/pull/8) <br> [PR #2](https://github.com/TuanRus/RoomLedger/pull/2) |
| 3 | - RoomLedger trả phòng (MD-06): <br>&emsp; + Mở biên bản trả phòng và gửi đi so sánh <br>&emsp; + Dùng perceptual hash để bỏ qua các cặp ảnh gần như không đổi <br>&emsp; + So sánh ảnh bằng Bedrock, Sonnet lỗi thì chuyển sang Haiku <br>&emsp; + Chủ nhà duyệt các phát hiện, người thuê đồng ý hoặc khiếu nại <br> - Viết và đăng Blog 1: [Tổng quan hiện đại hóa .NET monolith trên AWS](../../3-blogsposted/3.1-blog1/) | 10/11/2026 | 10/11/2026 | [PR #19](https://github.com/TuanRus/RoomLedger/pull/19) <br> [PR #9](https://github.com/TuanRus/RoomLedger/pull/9) <br> [Blog 1](../../3-blogsposted/3.1-blog1/) |
| 4 | - RoomLedger nhận phòng (MD-04): phải nhập chỉ số điện, nước ban đầu thì mới xác nhận được biên bản <br> - Sửa các trường hợp reviewer chỉ ra ở PR #15 <br> - Viết và đăng Blog 2: [Bảo mật ứng dụng .NET legacy trên AWS](../../3-blogsposted/3.2-blog2/) | 11/11/2026 | 11/11/2026 | [PR #15](https://github.com/TuanRus/RoomLedger/pull/15) <br> [PR #15 review fixes](https://github.com/TuanRus/RoomLedger/pull/15#issuecomment-6792150529) <br> [Blog 2](../../3-blogsposted/3.2-blog2/) |
| 5 | - Làm việc nhóm: tiếp tục dự án <br> - Viết và đăng Blog 3: [Tối ưu chi phí ứng dụng .NET sau khi lên AWS](../../3-blogsposted/3.3-blog3/) | 12/11/2026 | 12/11/2026 | [Blog 3](../../3-blogsposted/3.3-blog3/) |
| 7 | - Tham gia [Cloud Mastery – AI in Enterprise](../../4-eventparticipated/4.3-event3/): đưa AI từ prototype lên production, và Amazon Bedrock AgentCore | 14/11/2026 | 14/11/2026 | [Event 3](../../4-eventparticipated/4.3-event3/) |
| CN | - Từ chối ảnh gửi tới sau khi biên bản đã khoá <br> - Chuyển phần so sánh trả phòng thành state machine Step Functions, có DLQ và alarm <br> - Merge PR #15 và #18 | 15/11/2026 | 15/11/2026 | [PR #18](https://github.com/TuanRus/RoomLedger/pull/18) <br> [PR #15](https://github.com/TuanRus/RoomLedger/pull/15) <br> [PR #19](https://github.com/TuanRus/RoomLedger/pull/19) |

### Kết quả đạt được tuần 9:

* Luồng trả phòng chạy được trọn vẹn ở backend, từ lúc mở biên bản tới lúc người thuê phản hồi.
* Lần đầu mình dùng Bedrock, và bài lab Step Functions ở tuần 6 giúp ích nhiều khi dựng state machine so sánh ảnh.
* Đăng ba bài blog trong AWS Study Group thành một chuỗi về .NET monolith trên AWS: lộ trình hiện đại hóa, rồi bảo mật, rồi chi phí.
* Ở Cloud Mastery, mình hiểu một AI agent cần gì ngoài model để chạy được trên production: định danh, bộ nhớ, observability và đánh giá.

### Khó khăn & cách giải quyết:

* Review ở PR #15 chỉ ra những trường hợp mình chưa nghĩ tới, ví dụ hợp đồng thuê đã quyết toán hoặc chỉ số đồng hồ đã được xác nhận. Mình sửa và bổ sung test ngay trong ngày.

### Kế hoạch tuần tới:

* Làm phần quyết toán trả phòng cho RoomLedger.
