---
title: "Worklog Tuần 10"
date: 2026-12-04
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Tìm hiểu AWS Lambda Web Functions từ tài liệu chính thức của AWS.
* Viết bài chia sẻ cho group AWS Study Group VN.
* Vẽ sơ đồ minh họa cho bài viết.
* Tìm hiểu cấu trúc báo cáo thực tập của trường và của công ty.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 4 | - Tìm hiểu AWS Lambda Web Functions, hình thức mới của Lambda cho phép chạy ứng dụng HTTP Node.js không cần adapter, qua blog công bố và tài liệu của AWS. | 02/12/2026 | 02/12/2026 | [Blog công bố của AWS](https://aws.amazon.com/blogs/aws/announcing-aws-lambda-web-functions-for-fast-consistent-web-app-performance-anywhere/); [AWS Compute Blog](https://aws.amazon.com/blogs/compute/exploring-aws-lambda-web-functions-for-building-web-applications/); [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/web-functions.html); [Bảng giá Lambda](https://aws.amazon.com/lambda/pricing/) |
| 6 | - Tìm hiểu cấu trúc báo cáo thực tập của trường và của công ty.<br>- Lập bản nháp và mẫu theo cấu trúc đó. | 04/12/2026 | 04/12/2026 | |
| 6 | - Viết bài chia sẻ về Lambda Web Functions.<br>- Vẽ sơ đồ minh họa.<br>- Đăng bài lên group AWS Study Group VN. | 04/12/2026 | 04/12/2026 | |

### Kết quả đạt được tuần 10:

* Hiểu vấn đề được giải quyết: web app là server mở cổng chờ request, còn Lambda truyền thống chạy theo sự kiện nên phải viết lại thành event handler hoặc dùng adapter.
* Nắm ý chính: Web Functions chạy thẳng server HTTP trên Lambda, nhiều request dùng chung một môi trường và tự mở rộng theo lưu lượng.
* Nắm các giới hạn chính và trường hợp phù hợp, đồng thời phân biệt Web Functions bổ sung thêm một cách chạy chứ không thay thế Event Functions.
* Hiểu cấu trúc báo cáo thực tập của trường gồm giới thiệu công ty, công việc thực tập kèm bảng nhật ký, nội dung chi tiết theo từng mục nhật ký và kết luận, đồng thời hoàn thành bản nháp và mẫu theo cấu trúc đó.
* Hoàn thành bài viết chia sẻ kèm sơ đồ minh họa và đã đăng lên group AWS Study Group VN; bài đang chờ admin duyệt.
