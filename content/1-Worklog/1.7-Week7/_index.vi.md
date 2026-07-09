---
title: "Worklog Tuần 7"
date: 2026-06-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Thiết kế kiến trúc tổng thể cho hệ thống thương mại điện tử trên nền tảng AWS.
* Triển khai xác thực người dùng bằng Amazon Cognito.
* Tìm hiểu và sử dụng AWS Systems Manager Parameter Store để quản lý các thông số cấu hình của ứng dụng một cách an toàn.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| Thứ 2 | - Xây dựng kiến trúc tổng thể của hệ thống thương mại điện tử.<br>&emsp;+ Xác định các dịch vụ AWS sẽ sử dụng.<br>&emsp;+ Thiết kế luồng giao tiếp giữa các thành phần trong hệ thống. | 01/06/2026 | 01/06/2026 | AWS Well-Architected Framework |
| Thứ 3 | - Cấu hình Amazon Cognito.<br>&emsp;+ Tạo User Pool.<br>&emsp;+ Thiết lập App Client và các phương thức xác thực người dùng. | 02/06/2026 | 02/06/2026 | https://docs.aws.amazon.com/cognito/ |
| Thứ 4 | - Thực hành kiểm thử chức năng xác thực.<br>&emsp;+ Đăng ký tài khoản.<br>&emsp;+ Đăng nhập và khôi phục mật khẩu.<br>&emsp;+ Kiểm tra quyền truy cập của người dùng. | 03/06/2026 | 03/06/2026 | https://docs.aws.amazon.com/cognito/ |
| Thứ 5 | - Nghiên cứu AWS Systems Manager Parameter Store.<br>&emsp;+ Lưu trữ các biến môi trường.<br>&emsp;+ Quản lý thông tin nhạy cảm như API Key và chuỗi kết nối cơ sở dữ liệu. | 04/06/2026 | 04/06/2026 | https://docs.aws.amazon.com/systems-manager/ |
| Thứ 6 | - Tích hợp Amazon Cognito và Parameter Store vào ứng dụng.<br>&emsp;+ Kiểm tra quá trình xác thực và khả năng truy xuất các thông số cấu hình trong môi trường thực tế. | 05/06/2026 | 05/06/2026 | AWS Documentation |

### Kết quả đạt được trong tuần

* Hoàn thành bản thiết kế kiến trúc tổng thể cho hệ thống thương mại điện tử trên AWS, làm cơ sở cho các giai đoạn triển khai tiếp theo.
* Thiết lập thành công Amazon Cognito để quản lý đăng ký, đăng nhập và xác thực người dùng.
* Hiểu được quy trình kiểm soát quyền truy cập thông qua User Pool và App Client.
* Sử dụng AWS Systems Manager Parameter Store để lưu trữ và quản lý các thông số cấu hình của ứng dụng, góp phần tăng cường tính bảo mật.
* Củng cố kiến thức về thiết kế hệ thống, xác thực người dùng và quản lý cấu hình trong môi trường điện toán đám mây.

> Kết thúc tuần thứ bảy, tôi đã xây dựng được nền tảng kiến trúc cho hệ thống thương mại điện tử, đồng thời triển khai thành công cơ chế xác thực người dùng và quản lý cấu hình an toàn trên AWS. Đây là bước chuẩn bị quan trọng trước khi triển khai các dịch vụ backend và container ở những tuần tiếp theo.