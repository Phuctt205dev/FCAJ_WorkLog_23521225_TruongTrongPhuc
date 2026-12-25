---
title: "Blog 2"
date: 2026-12-11
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS LAMBDA METADATA ENDPOINT: TỐI ƯU ĐỘ TRỄ KHI LAMBDA TRUY CẬP TÀI NGUYÊN Ở NHIỀU AVAILABILITY ZONE

AWS Lambda Metadata Endpoint là tính năng cho phép hàm Lambda biết mình đang chạy ở Availability Zone (AZ) nào, được AWS công bố gần đây. Lambda rải môi trường chạy ra nhiều AZ nhưng trước đây hàm không biết mình ở đâu, nên dễ gọi sang tài nguyên ở AZ khác, làm tăng độ trễ và phí truyền dữ liệu. Bài viết tổng hợp từ tài liệu chính thức của AWS cho những bạn mới tiếp cận serverless, chưa qua triển khai thực tế.

Các điểm chính cần nắm:

* Metadata endpoint là một API HTTP cục bộ trong môi trường chạy của Lambda, trả về AZ ID của hàm, ví dụ use1-az1.
* Nên so sánh bằng AZ ID thay vì tên AZ, vì AZ ID luôn trỏ đến đúng một vị trí vật lý trên mọi tài khoản AWS.
* Khi biết AZ ID, hàm chọn được tài nguyên cùng AZ để giảm độ trễ và phí truyền dữ liệu; tính năng này không tính thêm phí.
* Có một số điểm cần lưu ý, như luôn cần phương án dự phòng khi không có tài nguyên cùng AZ, và phải lấy lại AZ ID sau khi khôi phục từ SnapStart.

Phù hợp khi hàm gọi nhiều lần tới dịch vụ có địa chỉ riêng cho từng AZ, như ElastiCache hay RDS read replica. Metadata endpoint không đổi cách Lambda chạy mà bổ sung một thông tin còn thiếu là hàm đang ở AZ nào.

## Hình ảnh

![Sơ đồ Lambda Metadata Endpoint](/images/3-BlogsPosted/3.2-Blog2/lambda-metadata-endpoint.png)

## Link

* [Bài gốc trên group Facebook AWS Study Group VN](https://www.facebook.com/photo?fbid=1723250879595683&set=gm.2378887396209552&idorvanity=660548818043427)
* [AWS What's New - AWS Lambda now supports Availability Zone metadata](https://aws.amazon.com/about-aws/whats-new/2026/03/lambda-availability-zone-metadata/)
* [AWS Compute Blog - Reducing cross-AZ latency with the AWS Lambda metadata endpoint](https://aws.amazon.com/blogs/compute/reducing-cross-az-latency-with-the-aws-lambda-metadata-endpoint/)
* [AWS Lambda Developer Guide - Using the Lambda metadata endpoint](https://docs.aws.amazon.com/lambda/latest/dg/configuration-metadata-endpoint.html)

## Hướng dẫn

1. Chuẩn bị một hàm Lambda và một tài nguyên có bản ở nhiều AZ, ví dụ ElastiCache, rồi ghi lại AZ ID và địa chỉ của từng bản.
2. Thêm thư viện Powertools for AWS Lambda vào hàm. Thư viện có sẵn cho Python, TypeScript, Java và .NET.
3. Dùng tiện ích metadata của Powertools để lấy AZ ID của hàm. Thư viện tự lưu kết quả cho các lần gọi sau.
4. So AZ ID này với danh sách ở bước 1 để chọn bản cùng AZ, và đặt sẵn một bản dự phòng khi không có bản nào khớp.
5. Ghi AZ ID và địa chỉ đã chọn ra log, chạy thử vài lần để kiểm tra hàm chọn đúng.
