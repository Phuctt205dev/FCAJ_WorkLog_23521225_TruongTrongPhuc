---
title: "Worklog Tuần 12"
date: 2026-12-18
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Rà soát lại các dịch vụ AWS của dự án sau giai đoạn triển khai và kiểm thử.
* Làm rõ lý do mỗi dịch vụ phù hợp với vai trò đang đảm nhận.
* Hệ thống lại kiến trúc và luồng đặt vé của dự án bằng sơ đồ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | - So sánh cách vận hành và tính phí của EC2 trong kiến trúc ban đầu với Lambda đang dùng.<br>- Xem lại cách S3 và CloudFront phối hợp để lưu trữ và phân phối giao diện website.<br>- Xem lại vai trò của DynamoDB trong lưu trữ dữ liệu và của CloudWatch trong giám sát. | 17/12/2026 | 17/12/2026 | [Amazon EC2](https://aws.amazon.com/ec2/); [AWS Lambda](https://aws.amazon.com/lambda/); [Amazon S3](https://aws.amazon.com/s3/); [Amazon CloudFront](https://aws.amazon.com/cloudfront/); [Amazon DynamoDB](https://aws.amazon.com/dynamodb/); [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) |
| 6 | - Vẽ sơ đồ kiến trúc của dự án theo cấu hình Terraform hiện tại, thể hiện vai trò của từng dịch vụ.<br>- Đối chiếu mã nguồn phần đặt vé và vẽ sơ đồ luồng xử lý của một lượt đặt vé. | 18/12/2026 | 18/12/2026 | [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |

### Kết quả đạt được tuần 12:

* Hiểu EC2 tính phí theo thời gian máy chủ chạy còn Lambda chỉ tính phí khi có xử lý, nên Lambda hợp hơn với website đăng ký sự kiện có lượng truy cập không đều.
* Hiểu S3 chỉ giữ các tệp giao diện, còn CloudFront là địa chỉ truy cập duy nhất, giúp website dùng HTTPS và tải nhanh hơn.
* Hiểu DynamoDB không cần quản lý máy chủ nên đi cùng Lambda mà không thêm phần hạ tầng phải vận hành.
* Hiểu CloudWatch không phục vụ người dùng trực tiếp mà cho biết các dịch vụ còn lại đang hoạt động ra sao.
* Nắm thứ tự xử lý một lượt đặt vé, từ nhận diện yêu cầu gửi lại, kiểm tra vé đã có và số chỗ còn lại đến bước ghi dữ liệu.
