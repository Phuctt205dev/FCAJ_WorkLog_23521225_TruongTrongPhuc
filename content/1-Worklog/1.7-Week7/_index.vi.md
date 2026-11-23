---
title: "Worklog Tuần 7"
date: 2026-11-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Kiểm tra ứng dụng và cấu hình hạ tầng sau khi triển khai thử.
* Bổ sung công cụ giám sát và kiểm thử ứng dụng trên AWS.
* Đánh giá khả năng đáp ứng và tính chính xác của việc đặt vé khi có nhiều người truy cập.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 4 | - Kiểm tra các chức năng backend trên môi trường local.<br>- Kiểm tra định dạng và tính hợp lệ của cấu hình Terraform. | 11/11/2026 | 11/11/2026 | [Python unittest](https://docs.python.org/3/library/unittest.html); [Terraform](https://developer.hashicorp.com/terraform/cli/run) |
| 6 | - Xây dựng và triển khai bảng theo dõi cùng cảnh báo về lỗi và thời gian phản hồi trên CloudWatch.<br>- Cập nhật công cụ kiểm thử để kết nối với ứng dụng trên AWS, chuẩn bị dữ liệu thử và giao diện theo dõi kết quả.<br>- Kiểm thử các tình huống đọc dữ liệu và đặt vé với số lượng người truy cập khác nhau; đối chiếu kết quả với dữ liệu và chỉ số giám sát. | 13/11/2026 | 13/11/2026 | [CloudWatch Dashboard](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html); [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html); [Theo dõi Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [Grafana k6](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-vus/) |

### Kết quả đạt được tuần 7:

* Kiểm tra local với 63 bài kiểm thử backend thành công; 12 bài kiểm thử tích hợp chưa chạy. Cấu hình Terraform vượt qua kiểm tra định dạng và tính hợp lệ.
* Xây dựng bảng giám sát CloudWatch và hai cảnh báo cho lỗi và thời gian phản hồi; quan sát được chỉ số khi thử đăng ký, đăng nhập.
* Nâng cấp công cụ kiểm thử để làm việc với ứng dụng trên AWS, hỗ trợ chuẩn bị người dùng và sự kiện thử, theo dõi tiến độ và kiểm tra dữ liệu sau mỗi lượt.
* Kiểm thử đọc dữ liệu với 100 người dùng đồng thời thành công. Lượt thử với 500 người dùng chưa đạt do một số yêu cầu gặp lỗi khi hệ thống chạm giới hạn xử lý.
* Kiểm thử đặt vé với các nhóm nhỏ và đối chiếu số vé, số chỗ còn lại. Một số lượt có nhiều người tranh vé gặp lỗi kỹ thuật dù dữ liệu được kiểm tra vẫn chính xác.
* Xác định giới hạn xử lý đồng thời của Lambda là 10 và sử dụng kết quả giám sát để phân tích các lỗi phát sinh trong quá trình thử tải.
