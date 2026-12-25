---
title: "Blog 3"
date: 2026-12-13
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS IAM ROLE MANAGER: TỰ ĐỘNG TẠO IAM ROLE CHO DỊCH VỤ AWS VÀ NHỮNG ĐIỀU CẦN LƯU Ý

AWS IAM Role Manager là khả năng trong AWS Identity and Access Management (IAM) giúp tự động thiết lập các IAM role mà dịch vụ AWS cần, đã ra mắt chính thức gần đây. Nhiều dịch vụ hành động thay người dùng nên cần một IAM role, và trước đây người dùng phải tự viết trust policy, chọn quyền rồi gắn vào role. Bài viết tổng hợp từ tài liệu chính thức của AWS cho những bạn mới làm quen với IAM, chưa qua triển khai thực tế.

Các điểm chính cần nắm:

* Role manager là cài đặt tùy chọn ở cấp tài khoản: khi tạo tài nguyên trong console của dịch vụ được hỗ trợ, nó tạo role mặc định hoặc dùng lại role đã có nếu đã đủ quyền cần thiết.
* Role được tạo từ role template do AWS quản lý, vẫn là IAM role bình thường, có thể xem, sửa, xóa.
* Role ban đầu có thể rộng hơn mức cần, ví dụ role của Lambda mang PowerUserAccess, nên cần thu hẹp quyền sau đó; AWS khuyến nghị bật role manager ở tài khoản phát triển và tắt ở production.
* Có một số giới hạn cần kiểm tra trước, như chỉ hoạt động trong console của các dịch vụ được hỗ trợ, và role đã bị sửa sẽ rời khỏi sự quản lý của role manager.

Phù hợp khi muốn bắt đầu nhanh hoặc làm việc ở tài khoản phát triển. Role manager không thay việc phân quyền cẩn thận mà chuyển bước tạo role sang AWS, còn việc thu hẹp quyền vẫn là của người dùng.

## Hình ảnh

![Sơ đồ IAM Role Manager](/images/3-BlogsPosted/3.3-Blog3/aws-iam-role-manager.png)

## Link

* [Bài gốc trên group Facebook AWS Study Group VN](https://www.facebook.com/photo?fbid=1714617953792309&set=gm.2370311737067118&idorvanity=660548818043427)
* [AWS What's New - AWS IAM now provides role manager](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-iam-role-manager/)
* [AWS Security Blog - How AWS IAM role manager rethinks the starting point for IAM roles](https://aws.amazon.com/blogs/security/how-aws-iam-role-manager-rethinks-the-starting-point-for-iam-roles/)
* [IAM User Guide - Create roles automatically with role manager](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_role-manager.html)

## Hướng dẫn

1. Dùng một tài khoản phát triển hoặc thử nghiệm, đăng nhập bằng người dùng có quyền thay đổi cài đặt IAM của tài khoản.
2. Mở IAM console, vào Account settings, tìm mục role manager và chọn Enable.
3. Mở Lambda console và tạo một hàm mới, giữ nguyên lựa chọn role mặc định do role manager cung cấp.
4. Mở role vừa tạo trong IAM console để xem trust policy, các quyền và role template nguồn. Có thể tìm sự kiện AcquireRole trong CloudTrail để biết role được tạo lúc nào.
5. Thu hẹp quyền của role về đúng những gì hàm cần, rồi chạy lại hàm để kiểm tra vẫn hoạt động.
