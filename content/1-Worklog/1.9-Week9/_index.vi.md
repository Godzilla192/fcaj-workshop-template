---
title: "Worklog Tuần 9"
date: 2026-06-15
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Xây dựng các chức năng xử lý nghiệp vụ bằng AWS Lambda.
* Tích hợp Amazon SES để gửi email thông báo.
* Kết nối Amazon DynamoDB nhằm lưu trữ và quản lý dữ liệu của hệ thống.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------ | --------------- | ----------------------------------------- |
| Thứ 2 | - Nghiên cứu AWS Lambda.<br>&emsp;+ Kiến trúc Serverless.<br>&emsp;+ Cơ chế kích hoạt Function.<br>&emsp;+ Quy trình thực thi. | 15/06/2026 | 15/06/2026 | https://docs.aws.amazon.com/lambda/ |
| Thứ 3 | - Phát triển các Lambda Function.<br>&emsp;+ Xử lý nghiệp vụ của hệ thống.<br>&emsp;+ Kiểm thử thông qua API. | 16/06/2026 | 16/06/2026 | AWS Documentation |
| Thứ 4 | - Cấu hình Amazon SES.<br>&emsp;+ Xác thực địa chỉ gửi email.<br>&emsp;+ Gửi email xác nhận và thông báo từ ứng dụng. | 17/06/2026 | 17/06/2026 | https://docs.aws.amazon.com/ses/ |
| Thứ 5 | - Kết nối Amazon DynamoDB.<br>&emsp;+ Thiết kế bảng dữ liệu.<br>&emsp;+ Thực hiện lưu trữ và truy xuất dữ liệu. | 18/06/2026 | 18/06/2026 | https://docs.aws.amazon.com/dynamodb/ |
| Thứ 6 | - Kiểm thử toàn bộ luồng xử lý.<br>&emsp;+ Đánh giá khả năng gửi email.<br>&emsp;+ Kiểm tra tính chính xác của dữ liệu trên DynamoDB. | 19/06/2026 | 19/06/2026 | AWS Documentation |

### Kết quả đạt được trong tuần

* Hoàn thiện các chức năng nghiệp vụ bằng AWS Lambda và đưa vào kiểm thử.
* Tích hợp thành công Amazon SES để gửi email xác nhận và thông báo cho người dùng.
* Thiết lập Amazon DynamoDB làm nơi lưu trữ dữ liệu cho các chức năng của hệ thống.
* Đảm bảo quá trình trao đổi dữ liệu giữa Lambda và DynamoDB diễn ra ổn định.
* Củng cố kỹ năng phát triển ứng dụng theo mô hình Serverless trên nền tảng AWS.

> Kết thúc tuần thứ chín, tôi đã hoàn thành việc xây dựng các chức năng xử lý nghiệp vụ bằng AWS Lambda, đồng thời tích hợp thành công Amazon SES và DynamoDB để hỗ trợ vận hành hệ thống thương mại điện tử.