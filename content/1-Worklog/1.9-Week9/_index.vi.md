---
title: "Worklog Tuần 9"
date: 2026-11-26
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tìm hiểu hai tính năng mới của AWS từ tài liệu chính thức, gồm Lambda Metadata Endpoint và AWS Continuum.
* Viết bài chia sẻ và vẽ sơ đồ minh họa cho từng chủ đề.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | - Tìm hiểu AWS Lambda Metadata Endpoint, tính năng giúp hàm Lambda biết mình đang chạy ở Availability Zone nào.<br>- Viết bài chia sẻ và vẽ sơ đồ minh họa về Lambda Metadata Endpoint. | 24/11/2026 | 24/11/2026 | [AWS Compute Blog](https://aws.amazon.com/blogs/compute/reducing-cross-az-latency-with-the-aws-lambda-metadata-endpoint/); [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/configuration-metadata-endpoint.html) |
| 5 | - Tìm hiểu AWS Continuum for code vulnerabilities, dịch vụ của AWS tìm lỗ hổng bảo mật trong mã nguồn và đề xuất bản vá qua pull request.<br>- Viết bài chia sẻ và vẽ sơ đồ minh họa về AWS Continuum. | 26/11/2026 | 26/11/2026 | [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-continuum-for-code-vulnerabilities-is-now-generally-available/); [AWS Continuum User Guide](https://docs.aws.amazon.com/continuum/latest/userguide/code-vulnerabilities.html) |

### Kết quả đạt được tuần 9:

* Hiểu Lambda Metadata Endpoint cho hàm biết mình chạy ở Availability Zone nào để chọn tài nguyên cùng zone, giảm độ trễ và phí truyền dữ liệu giữa các zone, nhưng luôn cần phương án dự phòng.
* Hiểu AWS Continuum for code vulnerabilities kiểm tra lỗi có thật sự khai thác được không, xếp hạng theo ảnh hưởng tới hệ thống và đề xuất bản vá qua pull request, trong đó mọi bản vá vẫn cần người duyệt.
