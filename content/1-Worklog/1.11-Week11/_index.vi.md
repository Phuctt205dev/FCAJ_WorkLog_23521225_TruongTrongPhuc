---
title: "Worklog Tuần 11"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Tìm hiểu ba tính năng mới của AWS từ tài liệu chính thức, gồm Lambda Metadata Endpoint, AWS Continuum và IAM Role Manager.
* Viết bài chia sẻ và vẽ sơ đồ minh họa cho từng chủ đề.
* Tham dự workshop CloudOps để biết cách doanh nghiệp vận hành hệ thống.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 6 | - Tìm hiểu AWS Lambda Metadata Endpoint, tính năng giúp hàm Lambda biết mình đang chạy ở Availability Zone nào.<br>- Viết bài chia sẻ và vẽ sơ đồ minh họa về Lambda Metadata Endpoint. | 11/12/2026 | 11/12/2026 | [AWS Compute Blog](https://aws.amazon.com/blogs/compute/reducing-cross-az-latency-with-the-aws-lambda-metadata-endpoint/); [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/configuration-metadata-endpoint.html) |
| 6 | - Tìm hiểu AWS Continuum for code vulnerabilities, dịch vụ của AWS tìm lỗ hổng bảo mật trong mã nguồn và đề xuất bản vá qua pull request.<br>- Viết bài chia sẻ và vẽ sơ đồ minh họa về AWS Continuum. | 11/12/2026 | 11/12/2026 | [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-continuum-for-code-vulnerabilities-is-now-generally-available/); [AWS Continuum User Guide](https://docs.aws.amazon.com/continuum/latest/userguide/code-vulnerabilities.html) |
| 7 | - Tham dự workshop Cloud Mastery x FCAJ về CloudOps, gồm viết code và phát hành an toàn, vận hành cloud tự động, kết nối VPC và sự cố Availability Zone. | 12/12/2026 | 12/12/2026 | |
| CN | - Tìm hiểu AWS IAM Role Manager, tính năng tự động tạo các IAM role mà dịch vụ AWS cần.<br>- Viết bài chia sẻ và vẽ sơ đồ minh họa về IAM Role Manager. | 13/12/2026 | 13/12/2026 | [AWS Security Blog](https://aws.amazon.com/blogs/security/how-aws-iam-role-manager-rethinks-the-starting-point-for-iam-roles/); [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_role-manager.html) |

### Kết quả đạt được tuần 11:

* Hiểu Lambda Metadata Endpoint cho hàm biết mình chạy ở Availability Zone nào để chọn tài nguyên cùng zone, giảm độ trễ và phí truyền dữ liệu giữa các zone, nhưng luôn cần phương án dự phòng.
* Hiểu AWS Continuum for code vulnerabilities kiểm tra lỗi có thật sự khai thác được không, xếp hạng theo ảnh hưởng tới hệ thống và đề xuất bản vá qua pull request, trong đó mọi bản vá vẫn cần người duyệt.
* Hiểu IAM Role Manager tạo hoặc dùng lại IAM role mà dịch vụ cần khi tạo tài nguyên, nhưng role ban đầu có thể rộng nên vẫn phải thu hẹp quyền.
* Hiểu qua workshop CloudOps rằng mỗi kỹ thuật như quét bảo mật sớm, phát hành Canary, thử phá có kiểm soát hay Static Stability đều giải một rủi ro cụ thể trong vòng vận hành và đều có đánh đổi về chi phí hoặc độ phức tạp.
* Hoàn thành ba bài viết chia sẻ kèm sơ đồ minh họa.
