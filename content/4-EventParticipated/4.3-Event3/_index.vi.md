---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “Cloud Mastery – AI in Enterprise”

### Mục Đích Của Sự Kiện

- Giải thích vì sao một prototype AI chạy được trên máy cá nhân vẫn chưa sẵn sàng cho doanh nghiệp
- Giới thiệu các trụ cột mà một hệ thống AI doanh nghiệp cần có: bảo mật, khả năng mở rộng, độ tin cậy và chi phí
- Chia sẻ cách các doanh nghiệp thực tế đưa AI agent từ prototype lên production trên AWS
- Giới thiệu **Amazon Bedrock AgentCore** và các thành phần chính

### Thông Tin Sự Kiện

- **Thời gian:** 09:00 – 12:00, ngày 14/11/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
- **Hình thức:** workshop Cloud Mastery về chủ đề AI in Enterprise, tổ chức cùng Đại học FPT

### Danh Sách Diễn Giả

- **Khang Duong** – Thành viên FCAJ
- **Phuong Huyen** – AI Engineer Fresher, FPT Software
- **Nguyen Lam Anh** – AI Engineer, FCAJ
- **Huynh An Khuong** – AI Engineer, FPT Software
- **Nguyen Quoc Bao** – Cloud Engineer, AWS First Cloud AI Journey

### Nội Dung Nổi Bật

#### Từ prototype đến production (Khang Duong)

- Bài chia sẻ dùng hình ảnh nhà hàng: prototype là căn bếp ở nhà, AI doanh nghiệp là một chuỗi nhà hàng, còn cloud là bếp trung tâm
- **AI học thuật và AI doanh nghiệp:** AI học thuật hướng đến độ chính xác trên bộ dữ liệu sạch, cố định và chỉ vài người sử dụng. AI doanh nghiệp phải tạo ra giá trị kinh doanh trên dữ liệu thực luôn thay đổi, phục vụ hàng triệu người dùng 24/7
- **Một hệ thống AI không chỉ có model.** Hệ thống còn cần data pipeline, bảo mật, khả năng mở rộng, giám sát, độ tin cậy và kiểm soát chi phí
- **Bảo mật:** KMS để bảo vệ dữ liệu, IAM để kiểm soát truy cập và Guardrails để xử lý rủi ro riêng của AI, như người dùng lừa model đưa ra câu trả lời sai
- **Khả năng mở rộng:** Lambda, Auto Scaling và Load Balancer giúp tài nguyên thay đổi theo nhu cầu của khách hàng thay vì cố định
- **Độ tin cậy và chi phí:** health check, retry, failover và alarm cho độ tin cậy; trả theo mức sử dụng, chọn đúng kích thước tài nguyên và caching để tối ưu chi phí
- **Dùng AI hợp lý:** chỉ dùng model lớn làm orchestrator, giao các tác vụ đơn giản cho model nhỏ, rẻ và cache các câu hỏi lặp lại

#### Case study: từ prototype đến production (Phuong Huyen)

Bài chia sẻ chia các thách thức của doanh nghiệp thành ba nhóm: **Security & Scalability**, **Integration & Context** và **Observability & Evaluation**.

- **Cox Automotive (Security & Scalability):** agent cần truy cập dữ liệu nhạy cảm của nhiều thương hiệu nhưng chưa có cách chuẩn để vận hành. Cox chuẩn hóa nền tảng bằng AgentCore Runtime, Identity, Memory, Observability và Bedrock Guardrails. Kết quả: 17 giải pháp agent lên production từ 57 ý tưởng, thời gian ước tính sửa chữa đội xe giảm từ 8–48 giờ xuống khoảng 30 phút, và có ứng dụng sẵn sàng cho production chỉ sau 1 tháng
- **Mobileye (Integration & Context):** 66% ticket hỗ trợ là câu hỏi trạng thái thông thường, mỗi ticket cần khoảng 15 lần click qua nhiều hệ thống backend. Thiết kế hybrid giữ hệ thống ticket ở on-premises, còn agent trên AgentCore Runtime đọc dữ liệu trực tiếp qua MCP và lưu thông tin xác thực trong Secrets Manager. Kết quả: tỷ lệ thành công 98% so với mục tiêu 95%, thời gian phản hồi ticket giảm từ vài giờ xuống khoảng 1 phút, và 66% lượng ticket được tự động hóa
- **Observability & Evaluation:** agent không báo lỗi như phần mềm thông thường, nên cần trace và chấm điểm mọi lần chạy bằng code check, LLM-as-a-judge và red teaming. AgentCore Evaluations có thể chạy các bước kiểm tra này trong CI/CD hoặc trên lưu lượng thực

#### Thách thức doanh nghiệp và Amazon Bedrock AgentCore (Nguyen Lam Anh)

- **Case study Duolingo:** khi mỗi team tự dựng lại cùng một bộ setup cho agent, công sức bị lặp lại. Một nền tảng agent dùng chung giúp loại bỏ việc lặp lại này
- **Strands Agents SDK** dùng để xây dựng agent bên trong ứng dụng, kết nối model với các tool (ví dụ tool tra cứu đơn hàng)
- **AgentCore Runtime** vận hành agent với compute được quản lý, session tách biệt và khả năng mở rộng
- **Phần bạn vẫn phải tự lo:** business rule, dữ liệu và tool, cùng với việc kiểm thử. Ví dụ, agent vẫn cần biết phải làm gì khi không tìm thấy đơn hàng
- **Bản đồ AgentCore:** Runtime, Identity, Gateway, Memory và Observability

#### The Core of Agent: tìm hiểu sâu AgentCore (Huynh An Khuong & Nguyen Quoc Bao)

- **AgentCore Identity:** tách inbound auth (người dùng này có được gọi agent không?) và outbound auth (agent này có được truy cập tài nguyên thay mặt người dùng không?). Quy trình gồm 5 bước: inbound, ghi nhận danh tính, agent chạy, outbound, gọi tool. **Workload Access Token (WAT)** chứa cả danh tính của agent và của người dùng mà agent đang phục vụ
- **AgentCore Gateway:** kết nối nhiều agent với nhiều tool thông qua Model Context Protocol (MCP), hỗ trợ tìm kiếm tool, lọc tool, kiểm soát truy cập chi tiết và kết nối private
- **AgentCore Memory:** short-term memory lưu các tương tác gốc, còn long-term memory trích xuất thông tin như sở thích người dùng, bản tóm tắt và kiến thức ngữ nghĩa. Memory chạy serverless, được mã hóa, tổ chức theo namespace, và sự kiện short-term có thể lưu tối đa 365 ngày
- **AgentCore Observability:** "Không thể sửa thứ mà bạn không nhìn thấy." Dịch vụ trace workflow của agent, chi phí, độ trễ, token và các lần gọi tool, hỗ trợ ẩn thông tin cá nhân (PII), và tương thích OpenTelemetry nên dùng được với Strands, LangGraph và các framework khác
- **Các mẫu multi-agent:** routing/supervisor, sequential, parallel và evaluator–optimizer
- **Các thành phần của một ứng dụng thực tế:** vòng lặp ReAct (suy luận, hành động, quan sát), tool bên ngoài và nội bộ, RAG để trả lời có dẫn nguồn, human-in-the-loop để con người duyệt, và Langfuse để quan sát agent
- **AI doanh nghiệp không chỉ là model:** xây dựng (Strands, RAG, tool calling), kiểm soát (con người duyệt, validation, least privilege) và vận hành (bảo mật, mở rộng, độ tin cậy, chi phí)

### Những Gì Học Được

- Một prototype chạy được chỉ là bước đầu. AI trên production còn cần bảo mật, khả năng mở rộng, độ tin cậy, giám sát và kiểm soát chi phí
- Đưa bảo mật và khả năng mở rộng vào nền tảng ngay từ đầu thay vì vá lại sau
- Agent chỉ tạo ra giá trị khi kết nối được với hệ thống thực và dữ liệu trực tiếp
- Không đo được agent thì không thể tin tưởng agent: đặt mục tiêu trước khi xây dựng và ghi log mọi lần chạy
- Một nền tảng agent dùng chung như AgentCore giúp các team không phải dựng lại cùng một bộ setup

### Ứng Dụng Vào Công Việc

- Chọn model phù hợp với tác vụ: model lớn để điều phối, model nhỏ cho các bước đơn giản, và cache cho câu hỏi lặp lại
- Cấp cho mỗi agent danh tính riêng với quyền tối thiểu, và lưu thông tin xác thực trong vault như Secrets Manager
- Kết nối agent với tool qua MCP để tool được chia sẻ và quản lý tập trung
- Trace và đánh giá mọi lần chạy của agent, với mục tiêu thành công được đặt trước khi phát triển
- Thêm bước con người duyệt cho các hành động có rủi ro thực sự của agent

### Trải nghiệm trong event

**Cloud Mastery** giúp tôi hiểu rõ những gì cần có để vận hành AI trong doanh nghiệp, từ các trụ cột cơ bản đến từng dịch vụ cụ thể của AgentCore. Một số điểm nổi bật:

#### Học hỏi từ các diễn giả

- Hình ảnh nhà hàng giúp tôi dễ dàng hiểu khoảng cách giữa một prototype và một hệ thống doanh nghiệp
- Case study của Cox Automotive và Mobileye đưa ra số liệu thực tế từ production, giúp lợi ích trở nên cụ thể

#### Hiểu nền tảng AgentCore

- Việc giải thích lần lượt từng thành phần (Runtime, Identity, Gateway, Memory và Observability) giúp tôi hiểu cách chúng kết hợp với nhau
- Quy trình inbound/outbound auth và Workload Access Token giúp tôi hiểu cách agent hành động thay người dùng một cách an toàn

#### Bài học rút ra

- AI doanh nghiệp phụ thuộc vào vận hành và bảo mật không kém gì bản thân model
- Evaluation và observability cần được lên kế hoạch từ đầu, không phải đợi đến khi có sự cố

#### Một số hình ảnh khi tham gia sự kiện

![Tôi tại workshop Cloud Mastery](/images/4-EventParticipated/4.3.Event3/event3-selfie.jpg)

![Khán giả trong phiên chia sẻ về Strands Agents](/images/4-EventParticipated/4.3.Event3/event3-audience.jpg)

![Use AI Wisely: chọn đúng model cho đúng tác vụ](/images/4-EventParticipated/4.3.Event3/event3-use-ai-wisely.jpg)

![Ba bài học rút ra từ các case study](/images/4-EventParticipated/4.3.Event3/event3-three-takeaways.jpg)

![Cơ chế phân quyền trong Bedrock AgentCore Gateway](/images/4-EventParticipated/4.3.Event3/event3-gateway-authorization.jpg)

![AgentCore Memory: xây dựng agent hiểu ngữ cảnh](/images/4-EventParticipated/4.3.Event3/event3-agentcore-memory.jpg)

![Kiến trúc AgentCore Memory](/images/4-EventParticipated/4.3.Event3/event3-memory-architecture.jpg)
