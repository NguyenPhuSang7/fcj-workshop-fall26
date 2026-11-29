---
title: "Event 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “AWS Student Community Day Vietnam 2026”

### Mục Đích Của Sự Kiện

- Kết nối cộng đồng sinh viên đam mê **Cloud & AI** tại Việt Nam
- Giúp sinh viên tiếp cận kiến thức Cloud & AI thực chiến trực tiếp từ các diễn giả giàu kinh nghiệm
- Mở rộng kết nối giữa sinh viên và cộng đồng công nghệ tại TP.HCM
- Chia sẻ câu chuyện của các **AWS Student Builder Group** tại HUFLIT, HCMUTE, PTIT và SGU, bốn nhóm đồng tổ chức sự kiện

### Thông Tin Sự Kiện

- **Thời gian:** 09:00 – 12:00, Thứ Bảy, ngày 21/11/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh

### Danh Sách Diễn Giả

- **Leader của các AWS Student Builder Group** tại HUFLIT, HCMUTE, PTIT HCM và SGU
- **Diễn giả phiên** “Bảo mật môi trường điện toán đám mây doanh nghiệp”

### Nội Dung Nổi Bật

#### Câu chuyện thành lập các AWS Student Builder Group

- Leader của các nhóm tại HUFLIT, HCMUTE, PTIT HCM và SGU chia sẻ về những ngày đầu thành lập Student Builder Group tại trường của mình
- Các bạn kể thẳng thắn về những khó khăn gặp phải khi mới bắt đầu
- Các bạn khuyến khích mọi người tiếp tục theo đuổi con đường của một builder

#### Bảo mật môi trường điện toán đám mây doanh nghiệp

Phiên chia sẻ trình bày cách bảo vệ hệ thống theo **5 lớp**. Bảo mật hiệu quả cần nhiều lớp phối hợp với nhau và được kiểm chứng thường xuyên:

- **Lớp biên:** chống DDoS, bảo vệ website và kiểm soát truy cập từ Internet
- **Lớp mạng:** tách vùng mạng, định tuyến và chính sách phân đoạn
- **Lớp ứng dụng:** Security Group, chính sách mạng cho container và định danh
- **Lớp kiểm tra:** kiểm tra các lưu lượng cần thiết ở lớp mạng và lớp ứng dụng
- **Lớp giám sát:** network logs, phát hiện bất thường, kiểm tra kết nối và IaC

#### Các dịch vụ bảo mật mạng có sẵn trên AWS

- **Security Groups:** quy định kết nối nào được phép đến và đi từ EC2
- **Network ACLs:** lọc lưu lượng ở cấp subnet, có cả quy tắc cho phép và từ chối
- **Route Tables / Transit Gateway:** quyết định đường đi của lưu lượng và kết nối giữa các vùng mạng
- **AWS Network Firewall:** kiểm tra lưu lượng, lọc domain và phát hiện tấn công
- **AWS WAF / Shield:** bảo vệ ứng dụng web và giảm thiểu tấn công DDoS
- **Route 53 Resolver DNS Firewall:** kiểm soát các yêu cầu phân giải tên miền qua DNS

### Những Gì Học Được

- Một cộng đồng sinh viên có thể bắt đầu từ quy mô nhỏ. Điều giúp cộng đồng phát triển là những người sẵn sàng vượt qua khó khăn ban đầu
- Bảo mật không thể dựa vào một dịch vụ duy nhất. Mỗi lớp xử lý một loại rủi ro khác nhau và các lớp cần hỗ trợ lẫn nhau
- Mỗi dịch vụ bảo mật của AWS hoạt động ở một cấp cụ thể (instance, subnet, mạng, ứng dụng hoặc DNS), nên cần biết dịch vụ nào phù hợp với vấn đề nào

### Ứng Dụng Vào Công Việc

- Thiết kế bảo mật theo nhiều lớp ngay từ đầu dự án thay vì bổ sung ở giai đoạn cuối
- Kết hợp Security Groups và Network ACLs để kiểm soát lưu lượng ở cả cấp instance và cấp subnet
- Đặt AWS WAF trước các ứng dụng web công khai và bật network logs để phát hiện hoạt động bất thường
- Định nghĩa cấu hình bảo mật bằng IaC để đảm bảo tính nhất quán và dễ kiểm tra

### Trải nghiệm trong event

**AWS Student Community Day Vietnam 2026** là một sự kiện truyền nhiều động lực cho tôi. Tôi học được cả cách xây dựng một cộng đồng công nghệ sinh viên lẫn cách bảo mật hệ thống trên AWS. Một số điểm nổi bật:

#### Cảm hứng từ các leader sinh viên

- Nghe câu chuyện mỗi Student Builder Group bắt đầu từ con số không giúp tôi thấy rằng ai cũng có thể bắt đầu hành trình builder
- Những chia sẻ chân thật về khó khăn và lời động viên tiếp tục của các bạn đã tiếp thêm động lực để tôi tiếp tục học và xây dựng

#### Kiến thức bảo mật thực tế

- Mô hình bảo mật 5 lớp giúp tôi có cách nhìn rõ ràng về việc bảo vệ hệ thống, từ lớp biên đến lớp giám sát
- Việc gắn mỗi lớp với các dịch vụ AWS cụ thể giúp tôi hiểu khi nào nên dùng dịch vụ nào

#### Kết nối và trao đổi

- Tôi được gặp gỡ các bạn sinh viên từ nhiều trường khác cùng quan tâm đến Cloud & AI
- Các phần hỏi đáp và minigame (Quiz Quest và Word Quest) giúp sự kiện sôi nổi và dễ tham gia

#### Một số hình ảnh khi tham gia sự kiện

![Event2-Checkin](/images/4-EventParticipated/4.2.Event2/event2-checkin.jpg)

![Bảo vệ hệ thống theo 5 lớp](/images/4-EventParticipated/4.2.Event2/event2-security-layers.jpg)

![Các dịch vụ bảo mật mạng trên AWS](/images/4-EventParticipated/4.2.Event2/event2-aws-security-services.jpg)
