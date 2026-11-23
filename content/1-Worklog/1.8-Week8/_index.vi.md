---
title: "Worklog Tuần 8"
date: 2026-11-20
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tìm hiểu Amazon ECS Gateway từ tài liệu chính thức của AWS.
* Chia sẻ kiến thức bằng bài viết tiếng Việt trên group Facebook AWS Study Group VN.
* Vẽ sơ đồ minh họa cho bài viết.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 6 | - Tìm hiểu Amazon ECS Gateway, tính năng AWS giúp tự động quản lý ingress (đường vào cho traffic từ bên ngoài) cho các service ECS, qua blog công bố của AWS và Developer Guide của Amazon ECS.<br>- Viết bài chia sẻ bằng tiếng Việt về ECS Gateway.<br>- Vẽ sơ đồ minh họa bằng draw.io với icon AWS.<br>- Đăng bài lên group AWS Study Group VN. | 20/11/2026 | 20/11/2026 | [Blog công bố của AWS](https://aws.amazon.com/blogs/aws/introducing-amazon-ecs-gateway-a-fully-managed-ingress-solution-for-ecs-services/); [Amazon ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/gateway-overview.html); [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |

### Kết quả đạt được tuần 8:

* Hiểu vấn đề ECS Gateway giải quyết: dựng ingress riêng cho từng service ECS vừa tốn thời gian vừa dễ làm cấu hình thiếu nhất quán.
* Nắm ý chính: ECS Gateway tự động hóa việc quản lý ingress; Platform team thiết lập một lần, Application team chỉ cần kết nối service vào.
* Nắm các giới hạn chính và trường hợp phù hợp, đồng thời phân biệt ECS Gateway là lớp tự động hóa chứ không phải một loại load balancer mới.
* Đăng bài lên group AWS Study Group VN kèm sơ đồ minh họa.
