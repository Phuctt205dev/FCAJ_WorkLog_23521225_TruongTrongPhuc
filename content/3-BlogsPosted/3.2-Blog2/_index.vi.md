---
title: "Blog 2"
date: 2026-12-04
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS LAMBDA WEB FUNCTIONS: CHẠY ỨNG DỤNG HTTP NODE.JS TRÊN LAMBDA KHÔNG CẦN ADAPTER

AWS Lambda Web Functions là hình thức mới của Lambda, được AWS công bố ngày 12/10/2026. Web app là một server mở cổng chờ request, còn Lambda truyền thống chạy theo sự kiện, nên trước đây phải viết lại server thành event handler hoặc dùng adapter. Web Functions cho phép chạy thẳng server HTTP trên Lambda. Bài viết tổng hợp từ tài liệu chính thức của AWS cho những bạn mới tiếp cận serverless, chưa qua triển khai thực tế.

Các điểm chính cần nắm:

* Giữ nguyên server và framework đang dùng như Express hay Hono, không cần adapter.
* Ba khái niệm cần nhớ: Web Function chứa ứng dụng, Revision là ảnh chụp bất biến của code và cấu hình, Endpoint là địa chỉ HTTPS nhận request.
* Nhiều request dùng chung một môi trường chạy, Lambda tự mở rộng theo lưu lượng và về 0 khi rảnh.
* Có một số giới hạn cần kiểm tra trước, như cold start sau khi về 0 và endpoint luôn truy cập được từ internet.

Phù hợp cho web app, API và microservices; xử lý theo sự kiện vẫn nên dùng Lambda truyền thống (Event Functions). Web Functions bổ sung thêm một cách chạy trên Lambda chứ không thay thế cách cũ.

## Hình ảnh

![Sơ đồ Lambda Web Functions](/images/3-BlogsPosted/3.2-Blog2/lambda-web-functions.png)

## Link

* Đã đăng lên group Facebook AWS Study Group VN ngày 04/12/2026, đang chờ admin duyệt.
* [AWS News Blog - Announcing AWS Lambda Web Functions](https://aws.amazon.com/blogs/aws/announcing-aws-lambda-web-functions-for-fast-consistent-web-app-performance-anywhere/)
* [AWS Lambda Developer Guide - Web Functions](https://docs.aws.amazon.com/lambda/latest/dg/web-functions.html)

## Hướng dẫn

1. Viết server như bình thường và cho server lắng nghe đúng địa chỉ do Lambda cung cấp.
2. Đóng gói code rồi deploy; Lambda tạo function và trả về một URL HTTPS.
3. Khi có request, Lambda tạo môi trường chạy, tự thêm hoặc bớt theo lưu lượng.
