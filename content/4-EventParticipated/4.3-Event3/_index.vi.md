---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “Cloud Mastery x FCAJ: CloudOps”

### Mục Đích Của Sự Kiện

- Cung cấp cái nhìn tổng quan về CloudOps tại các doanh nghiệp lớn
- Chia sẻ kinh nghiệm thực tế về vận hành, kết nối và giữ cho hệ thống chịu lỗi tốt trên AWS
- Kết nối cộng đồng FCAJ và các bạn sinh viên
- Khép lại chuỗi Cloud Mastery giữa Đại học FPT và FCAJ

### Danh Sách Diễn Giả

- **Duy Khánh** - NAB
- **Phuc Khang** - FCAJ Member
- **Lê Lực** - LPC Co., Ltd
- **Duy Khiêm** - Styl Solutions
- **Đỗ Hoàng Hiếu** - LPC Co., Ltd

### Nội Dung Nổi Bật

#### From Secure Code to Safe Release

- **Shift-Left Security**: Tích hợp quét lỗ hổng bảo mật (Snyk) ngay từ lúc viết code
- **Chiến lược phát hành**: Rolling, Blue/Green và Canary
- **Feature Flag**: Kết hợp với các chiến lược trên để đưa tính năng mới tới người dùng mượt mà, không downtime

#### Build, Heal, Break: Autonomous Cloud Operations on AWS

- **Nút thắt**: Đội CloudOps quá tải vì xử lý yêu cầu thủ công
- **Build**: Nền tảng tự phục vụ (Backstage) và môi trường tạm theo từng Pull Request
- **Break**: Chủ động thử phá có kiểm soát bằng Chaos Engineering trên AWS FIS
- **Heal**: Vòng lặp tự chữa lành khép kín, hướng tới Agentic Ops

#### VPC Peering & Transit Gateway

- **Bối cảnh**: Phân tách đa tài khoản khắt khe trong ngân hàng
- **Chọn cách kết nối**: VPC Peering trực tiếp hay Transit Gateway
- **Kết hợp**: Inspection VPC và Hybrid Cloud (VPN/Direct Connect) để tối ưu cả bảo mật lẫn chi phí vận hành

#### Collapse or Survive: Khi một Availability Zone sập

- **Vấn đề**: Kiến trúc Multi-AZ đúng lý thuyết nhưng vẫn sập ngoài thực tế
- **Gray Failure**: Lỗi ẩn sau các tín hiệu vẫn khỏe
- **Chỉ số và nguyên tắc**: RTO/RPO/SLO và Static Stability
- **Ứng cứu**: ARC Zonal Shift

### Những Gì Học Được

#### Tư Duy Vận Hành

- **Shift-Left Security**: Lỗi sửa ngay lúc viết code tốn ít công hơn lỗi phát hiện sát lúc phát hành, và quét ở khâu này biến bảo mật từ một cửa chặn cuối thành bước liên tục
- **Chiến lược phát hành và Feature Flag**: Mỗi chiến lược cân bằng giữa tốc độ quay lại, chi phí và phạm vi ảnh hưởng. Blue/Green quay lại nhanh nhất nhưng cần môi trường nhân đôi, Rolling rẻ nhất nhưng quay lại chậm, Canary chỉ cho một ít người dùng thử trước. Feature Flag tách việc triển khai khỏi việc bật tính năng nên có thể tắt tính năng lỗi mà không cần triển khai lại
- **Build, Break, Heal**: Yêu cầu thủ công là nút thắt. Nền tảng tự phục vụ và môi trường tạm theo Pull Request giúp hết phải chờ, Chaos Engineering tìm điểm yếu có kiểm soát trước khi người dùng gặp, còn vòng tự chữa lành giảm việc xử lý bằng tay

#### Kiến Trúc Kỹ Thuật

- **VPC Peering và Transit Gateway**: Peering là kết nối trực tiếp, rẻ và đơn giản nhưng không chuyển tiếp lưu lượng qua VPC thứ ba nên mỗi cặp cần một kết nối riêng. Transit Gateway là một trung tâm cho nhiều VPC và còn nối được VPN, Direct Connect
- **Phân tách đa tài khoản**: Phân tách càng chặt thì số kết nối càng nhiều, nên một trung tâm dễ quản lý hơn nhiều liên kết rời rạc
- **Inspection VPC và Hybrid Cloud**: Lưu lượng giữa các mạng đi qua một điểm kiểm tra tập trung, còn kết nối hybrid phải cân bằng giữa bảo mật và chi phí vận hành

#### Chiến Lược Chịu Lỗi

- **Gray Failure**: Thành phần báo khỏe nhưng người dùng vẫn gặp lỗi, giải thích vì sao thiết kế Multi-AZ đúng lý thuyết vẫn có thể sập, nên cần quan sát từ góc nhìn người dùng
- **Static Stability**: Khi một Availability Zone lỗi, hệ thống tiếp tục chạy mà không cần tạo thêm tài nguyên giữa lúc sự cố. Đánh đổi là phải để sẵn năng lực dư ở mỗi zone
- **ARC Zonal Shift**: Chuyển lưu lượng khỏi Availability Zone gặp sự cố sang các zone khỏe để ứng cứu nhanh
- **RTO, RPO và SLO**: RTO là thời gian gián đoạn tối đa, RPO là lượng dữ liệu mất tối đa, SLO là mục tiêu dịch vụ đo được. Mục tiêu càng thấp càng tốn kém nên chúng cho biết thiết kế đã đủ cho mục đích sử dụng hay chưa

### Ứng Dụng Vào Công Việc

- **Quét bảo mật từ khâu viết code**: Đưa quét lỗ hổng vào lúc viết code và pull request thay vì chờ đến sát lúc phát hành
- **Chọn chiến lược phát hành theo rủi ro**: Dùng Canary hoặc Blue/Green cho thay đổi lớn và kết hợp Feature Flag để bật tắt tính năng
- **Giảm việc thủ công và chủ động thử lỗi**: Dùng môi trường tạm theo Pull Request, và nâng kiểm thử tải đã làm cho dự án đăng ký sự kiện thành thử lỗi có kiểm soát
- **Chọn kết nối mạng theo quy mô**: VPC Peering khi có ít VPC, Transit Gateway khi nhiều VPC hoặc tài khoản cần kết nối, Inspection VPC khi cần kiểm tra lưu lượng
- **Thiết kế cho sự cố Availability Zone**: Không xem Multi-AZ là đủ, đặt RTO, RPO, SLO cho từng chức năng, chuẩn bị Static Stability và biết cách dùng ARC Zonal Shift

### Trải nghiệm trong event

Tham gia workshop **“Cloud Mastery x FCAJ: CloudOps”** vào buổi sáng ngày 12/12/2026 tại tầng 26, Bitexco Financial Tower, với vai trò người tham dự. Một số trải nghiệm nổi bật:

#### Học từ hệ thống thực tế
- Nội dung đến từ vận hành thực tế tại doanh nghiệp, từ phân tách đa tài khoản khắt khe trong ngân hàng đến sự cố của cả một Availability Zone.

#### Một vòng CloudOps đầy đủ
- Bốn chủ đề đi theo một mạch, từ bảo mật khi viết code và phát hành an toàn, qua vận hành tự động và kết nối mạng, đến khả năng chịu lỗi khi một zone gặp sự cố.

#### Trò chơi tương tác
- Workshop khép lại với trò chơi **“Đồng lòng diệt boss”** trên nền tảng do đội ngũ FCAJ tự phát triển, gần 200 bạn sinh viên cùng trả lời câu hỏi.

#### Một số hình ảnh khi tham gia sự kiện
![Ảnh tập thể tại Cloud Mastery x FCAJ: CloudOps](/images/4-EventParticipated/4.3-Event3/event-3-group.jpg)

![Hình ảnh tại Cloud Mastery x FCAJ: CloudOps](/images/4-EventParticipated/4.3-Event3/event-3-talk.jpg)

> Tổng thể, workshop cung cấp cái nhìn đầy đủ về vòng CloudOps, từ viết code an toàn và phát hành an toàn đến vận hành và chịu lỗi.
