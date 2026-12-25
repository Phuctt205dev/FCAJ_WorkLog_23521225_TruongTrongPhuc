---
title: "Worklog Tuần 13"
date: 2026-12-25
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### Mục tiêu tuần 13:

* Xác định các phần dự án còn thiếu so với yêu cầu workshop.
* Khắc phục các điểm còn thiếu của phần cảnh báo đã xây dựng trước đó.
* Đo lại mức tải mà bản đang chạy trên AWS đáp ứng được.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | - Đối chiếu dự án với yêu cầu workshop của chương trình để xác định các phần còn thiếu.<br>- Rà soát hai cảnh báo hiện có và cách Lambda, API Gateway ghi nhận lỗi để tìm các trường hợp bị bỏ sót. | 24/12/2026 | 24/12/2026 | [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html); [API Gateway Metrics](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-metrics.html) |
| 6 | - Đo lại tải trên AWS với các tình huống đọc sự kiện, đặt vé khi đủ chỗ và tranh vé cuối cùng.<br>- Thêm hai cảnh báo về lỗi API và quá tải, đồng thời gửi mọi cảnh báo qua email.<br>- Giới hạn API trên AWS chỉ nhận yêu cầu ghi từ website của dự án.<br>- Sửa lỗi báo sạch sai của công cụ kiểm tra tài nguyên và soạn hướng dẫn tự triển khai từ đầu. | 25/12/2026 | 25/12/2026 | [API Gateway CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html); [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html); [Grafana k6](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-vus/) |

### Kết quả đạt được tuần 13:

* Hiểu chỉ số lỗi của Lambda không tính lỗi đã được ứng dụng tự xử lý và yêu cầu bị từ chối vì quá tải, nên hai cảnh báo ban đầu bỏ sót các trường hợp này.
* Mở rộng lên bốn cảnh báo có gửi email và đã kiểm tra được đường gửi thông báo, còn khả năng tự phát hiện quá tải thật thì chưa thử.
* Hiểu website và API dùng chung tên miền qua CloudFront nên không cần mở CORS, nhờ đó API từ chối được yêu cầu ghi từ nguồn lạ.
* Đo lại cho thấy mức 100 người đọc vẫn ổn định, còn đặt vé đạt với 20 người chia nhóm và chưa đạt với 100 người, trong khi số vé và số chỗ vẫn chính xác.
