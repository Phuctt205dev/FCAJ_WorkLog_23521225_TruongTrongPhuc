---
title: "Blog 1"
date: 2026-11-20
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AMAZON ECS GATEWAY: AWS TỰ ĐỘNG HÓA "LỐI VÀO" CHO CONTAINER NHƯ THẾ NÀO?

Amazon ECS Gateway là tính năng được AWS công bố gần đây, giúp tự động quản lý ingress (lối vào cho traffic từ bên ngoài) cho các service chạy trên Amazon ECS. Khi chưa có Gateway, mỗi service đều phải tự dựng load balancer, chứng chỉ HTTPS, tường lửa và quy tắc định tuyến, vừa chậm vừa dễ làm cấu hình giữa các nơi bị lệch nhau. Bài viết tổng hợp từ tài liệu chính thức của AWS cho những bạn mới tiếp cận container, chưa qua triển khai thực tế.

Các điểm chính cần nắm:

* ECS Gateway là resource cấp account, tự động dựng và quản lý hạ tầng ingress cho các service ECS.
* Trách nhiệm chia hai vai: Platform team tạo Gateway và đặt chuẩn mạng, bảo mật một lần; Application team chỉ cần thêm gateway connector vào service.
* Nhiều service có thể dùng chung hạ tầng, và tài nguyên được dọn khi xóa service.
* Có một số giới hạn cần kiểm tra trước, như chỉ hỗ trợ HTTPS và một số thiết lập không đổi được sau khi tạo.

Phù hợp khi có nhiều service web hoặc API và đã tách vai giữa hai team. ECS Gateway không phải một loại load balancer mới, mà là lớp tự động hóa việc quản lý ingress cho ECS.

## Hình ảnh

![Sơ đồ ECS Gateway](/images/3-BlogsPosted/3.1-Blog1/ecs-gateway.jpg)

## Link

* [Bài gốc trên group Facebook AWS Study Group VN](https://www.facebook.com/photo?fbid=1687701069817331&set=gm.2343508083080817&idorvanity=660548818043427)
* [AWS News Blog - Introducing Amazon ECS Gateway](https://aws.amazon.com/blogs/aws/introducing-amazon-ecs-gateway-a-fully-managed-ingress-solution-for-ecs-services/)
* [Amazon ECS Developer Guide - Amazon ECS Gateway](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/gateway-overview.html)

## Hướng dẫn

1. Chuẩn bị một cluster ECS có service dùng chế độ mạng awsvpc, và một IAM role cho phép ECS tạo load balancer, chứng chỉ và security group.
2. Trong ECS console, tạo Gateway với tên, IAM role ở trên, loại truy cập từ internet hoặc chỉ trong mạng nội bộ, và các subnet. Nên kiểm tra kỹ vì tên, loại truy cập và subnet không đổi được sau khi tạo.
3. Gắn Gateway vào cluster chứa service.
4. Tạo hoặc cập nhật service, thêm gateway connector và chỉ ra cổng của container sẽ nhận request.
5. Chờ gateway route chuyển sang trạng thái ACTIVE, rồi mở địa chỉ HTTPS của service để kiểm tra.
