---
title: "Worklog Tuần 10"
date: 2026-06-22
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Theo dõi hoạt động của hệ thống bằng Amazon CloudWatch.
* Thiết lập Amazon SNS để gửi cảnh báo khi có sự cố.
* Tối ưu hiệu năng ứng dụng bằng Amazon ElastiCache (Redis).

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------ | --------------- | ----------------------------------------- |
| Thứ 2 | - Cấu hình Amazon CloudWatch.<br>&emsp;+ Thu thập Metrics.<br>&emsp;+ Theo dõi Log của ứng dụng và hệ thống. | 22/06/2026 | 22/06/2026 | https://docs.aws.amazon.com/cloudwatch/ |
| Thứ 3 | - Thiết lập CloudWatch Alarm.<br>&emsp;+ Xây dựng điều kiện cảnh báo.<br>&emsp;+ Kiểm thử hoạt động của Alarm. | 23/06/2026 | 23/06/2026 | AWS Documentation |
| Thứ 4 | - Cấu hình Amazon SNS.<br>&emsp;+ Tạo Topic.<br>&emsp;+ Đăng ký Email nhận cảnh báo.<br>&emsp;+ Kiểm thử gửi thông báo. | 24/06/2026 | 24/06/2026 | https://docs.aws.amazon.com/sns/ |
| Thứ 5 | - Triển khai Amazon ElastiCache (Redis).<br>&emsp;+ Thiết lập Cache Cluster.<br>&emsp;+ Kết nối ứng dụng với Redis để lưu dữ liệu tạm thời. | 25/06/2026 | 25/06/2026 | https://docs.aws.amazon.com/elasticache/ |
| Thứ 6 | - Đánh giá hiệu quả sau khi tối ưu.<br>&emsp;+ Kiểm tra tốc độ phản hồi.<br>&emsp;+ Tổng hợp kết quả và ghi nhận các cải tiến đạt được. | 26/06/2026 | 26/06/2026 | AWS Documentation |

### Kết quả đạt được trong tuần

* Hoàn thành việc giám sát hệ thống bằng Amazon CloudWatch và thu thập đầy đủ các chỉ số hoạt động.
* Thiết lập Amazon SNS để gửi cảnh báo khi hệ thống phát sinh sự kiện hoặc lỗi bất thường.
* Triển khai Redis trên Amazon ElastiCache nhằm giảm thời gian truy xuất dữ liệu và cải thiện hiệu năng ứng dụng.
* Đánh giá được hiệu quả của việc sử dụng bộ nhớ đệm trong việc giảm tải cho cơ sở dữ liệu.
* Nâng cao kỹ năng theo dõi, giám sát và tối ưu hiệu suất hệ thống trên nền tảng AWS.

> Sau tuần thứ mười, hệ thống đã được bổ sung cơ chế giám sát, cảnh báo và tối ưu hiệu năng, góp phần nâng cao tính ổn định cũng như khả năng vận hành của ứng dụng trong môi trường thực tế.