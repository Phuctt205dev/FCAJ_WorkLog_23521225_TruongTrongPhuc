---
title: "Event 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “First Cloud AI Journey Meet Up”

### Mục Đích Của Sự Kiện

- Nghe các Tech Lead và kỹ sư từ doanh nghiệp chia sẻ về Cloud và AI Agent trên AWS
- Giao lưu, kết nối với cộng đồng và các bạn sinh viên

### Danh Sách Diễn Giả

- **Kiệt Trần** - Revve AI
- **Long Huỳnh** - Styl Solution
- **Thịnh Nguyễn** - Styl Solution
- **Xuân An** - Leader AWS Student Builder Group HCMUTE
- **Khoa Kiều** - Tech Lead ACB
- **Nghi Danh** - AWS Community Builder

### Nội Dung Nổi Bật

#### Hear, Think, Speak: Building a Vietnamese voice-AI contact center on AWS

- **Kiến trúc**: Kiến trúc Voice AI giảm độ trễ xuống ~1.8s để hội thoại mượt mà
- **Live demo**: AI gọi điện trực tiếp phỏng vấn sơ tuyển vị trí Cloud Engineer bằng tiếng Việt

#### AWS Resource Access Manager

- **Chia sẻ tài nguyên**: An toàn giữa các tài khoản trong AWS Organization
- **Lợi ích**: Tiết kiệm chi phí và gom cụm quản trị mạng
- **Kiểm soát quyền**: Kết hợp chặt chẽ IAM policy với SCP để không ai vượt quá trần quyền hạn

#### AWS Pentest với AWS Continuum / Security Agent

- **Đánh giá từ sớm**: Review code Terraform, gắn trực tiếp vào PR trên GitLab/GitHub để bắt lỗi
- **Pentest tự động**: Security Agent đóng vai người dùng thực trên môi trường SIT/UAT trước khi deploy thật

#### Amazon Bedrock AgentCore

- **Agent Runtime**: Chạy MicroVM trên EC2 Spot, rất tiết kiệm
- **Memory**: Phân tầng Short-term đồng bộ và Long-term bất đồng bộ để Agent hiểu sâu ngữ cảnh người dùng

#### Kiro Crew

- **AI Agent chạy 24/7**: Hỗ trợ review code và kiểm tra hệ thống
- **Artifacts**: Thu thập dữ liệu việc làm thực tế và dựng biểu đồ ngay trong khung chat
- **Context Window**: Auto Compact khi ngữ cảnh chạm ngưỡng 70-90% và Break down context để xem lượng token của từng thành phần
- **Memory và Guardrails**: Dọn memory cũ để tránh phình chi phí, cùng lớp chặn bảo mật không cho AI tự ý xóa hạ tầng hay làm lộ secret, credential

### Những Gì Học Được

#### AI Trong Dự Án Thực Tế

- **Độ trễ của Voice AI**: Độ trễ là tổng của nhận dạng giọng nói, mô hình, tổng hợp giọng nói và mạng, và khoảng 2s là ngưỡng để hội thoại còn mượt. Các khâu nên chạy chồng lên nhau bằng streaming thay vì chờ đủ cả câu, và cần đo cả những lượt chậm nhất chứ không chỉ mức trung bình
- **AgentCore Runtime và Memory**: Mỗi phiên làm việc chạy trong một MicroVM riêng nên được cách ly và bị xóa sạch khi kết thúc. Vì môi trường đó chỉ là tạm thời, ngữ cảnh cần giữ lâu được lưu ở Memory, gồm short-term cho cuộc hội thoại hiện tại và long-term được trích xuất ngầm. Năng lực Spot có thể bị thu hồi nên workload phải chịu được gián đoạn
- **Kiro Crew**: Agent chạy lâu có context window giới hạn nên cần Auto Compact, nhưng mỗi lần nén đều mất bớt chi tiết. Vì vậy quy tắc quan trọng nên được Guardrails thực thi bên ngoài mô hình thay vì chỉ dựa vào trí nhớ

#### Kiểm Soát Quyền Và Chia Sẻ Tài Nguyên

- **Resource Access Manager**: Tạo tài nguyên một lần rồi chia sẻ thay vì nhân bản ở từng tài khoản, và subnet dùng chung cho phép nhiều nhóm dùng chung một mạng. Riêng việc chia sẻ còn thô nên dùng SCP làm hàng rào
- **IAM policy và SCP**: SCP là trần quyền chứ không cấp quyền. Quyền hiệu lực là phần giao của cả hai và explicit deny luôn thắng, nhờ vậy không ai vượt quá trần

#### Kiểm Thử Trước Khi Triển Khai

- **Review sớm**: Kiểm tra code Terraform ở mỗi pull request giúp bắt lỗi hạ tầng trước khi lên môi trường
- **Pentest tự động**: Kiểm thử như người dùng thực trên SIT/UAT giúp xác nhận hệ thống trước khi deploy thật, bổ sung chứ không thay thế việc đánh giá của chuyên viên bảo mật
- **An toàn cho Agent**: Chặn thao tác phá hoại và lộ secret giúp AI Agent chạy liên tục mà vẫn an toàn

### Ứng Dụng Vào Công Việc

- **Ứng dụng AI agent từ Amazon Bedrock** vào dự án: Dùng Runtime để chạy cách ly và Memory để giữ ngữ cảnh
- **Áp dụng kinh nghiệm làm test**: Kiểm tra dự án trước khi triển khai, gồm review code hạ tầng ở pull request và kiểm thử trên môi trường thử
- **Đo độ trễ theo từng khâu**: Khi làm tính năng hội thoại, đo từng khâu và cả những lượt chậm nhất
- **Đặt guardrails cho AI agent**: Giới hạn những gì agent được xóa hoặc để lộ, và thực thi quy tắc bên ngoài mô hình
- **Kiểm soát quyền giữa nhiều tài khoản**: Kết hợp IAM policy với SCP và chia sẻ tài nguyên thay vì nhân bản

### Trải nghiệm trong event

Tham gia buổi meet up **“First Cloud AI Journey Meet Up”** diễn ra từ 09:00 đến 12:00 ngày 24/10/2026 tại tầng 26, Bitexco Financial Tower, với vai trò người tham dự. Một số trải nghiệm nổi bật:

#### Live demo và hỏi đáp kỹ thuật
- Live demo AI gọi điện phỏng vấn sơ tuyển bằng tiếng Việt, và phần hỏi đáp kỹ thuật cuối giờ về context, memory và guardrails.

#### Giao lưu và trao đổi
- Có cơ hội **giao lưu trực tiếp** với các anh và các bạn khác để hiểu rõ hơn **quy trình và dự án thực tế** trong doanh nghiệp.

#### Quy mô dự án thực tế
- Nhìn thấy **mức độ quy mô** của một dự án thực tế thông qua các sản phẩm mà các anh trình bày.

#### Một số hình ảnh khi tham gia sự kiện
![Ảnh tập thể tại First Cloud AI Journey Meet Up](/images/4-EventParticipated/4.2-Event2/event-2-group.jpg)

![Hình ảnh tại First Cloud AI Journey Meet Up](/images/4-EventParticipated/4.2-Event2/event-2-fcaj.jpg)

> Tổng thể, sự kiện giúp tiếp thu kinh nghiệm thực tế về AI và kiểm thử, đồng thời thấy rõ hơn quy mô của dự án thực tế trong doanh nghiệp.
