---
title: "Worklog Tuần 8"
date: 2026-06-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Triển khai backend của hệ thống bằng Amazon ECS.
* Quản lý Docker Image thông qua Amazon ECR.
* Cấu hình Application Load Balancer để phân phối lưu lượng truy cập.
* Thiết lập tên miền với Amazon Route 53 và chứng chỉ bảo mật bằng AWS Certificate Manager.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| Thứ 2 | - Nghiên cứu kiến trúc Amazon ECS.<br>&emsp;+ ECS Cluster.<br>&emsp;+ Task Definition.<br>&emsp;+ ECS Service và quy trình triển khai container. | 08/06/2026 | 08/06/2026 | https://docs.aws.amazon.com/ecs/ |
| Thứ 3 | - Tạo Amazon ECR Repository.<br>&emsp;+ Build Docker Image cho ứng dụng.<br>&emsp;+ Đẩy Image lên Amazon ECR để phục vụ triển khai. | 09/06/2026 | 09/06/2026 | https://docs.aws.amazon.com/ecr/ |
| Thứ 4 | - Triển khai backend lên Amazon ECS.<br>&emsp;+ Cấu hình Task Definition và ECS Service.<br>&emsp;+ Kiểm tra khả năng hoạt động của ứng dụng sau khi triển khai. | 10/06/2026 | 10/06/2026 | AWS Documentation |
| Thứ 5 | - Thiết lập Application Load Balancer.<br>&emsp;+ Tạo Target Group.<br>&emsp;+ Cấu hình chuyển tiếp lưu lượng truy cập đến các ECS Task. | 11/06/2026 | 11/06/2026 | https://docs.aws.amazon.com/elasticloadbalancing/ |
| Thứ 6 | - Cấu hình Amazon Route 53.<br>&emsp;+ Tạo Hosted Zone.<br>&emsp;+ Đăng ký chứng chỉ SSL/TLS bằng AWS Certificate Manager (ACM).<br>&emsp;+ Liên kết tên miền với Application Load Balancer. | 12/06/2026 | 12/06/2026 | https://docs.aws.amazon.com/route53/ |

### Kết quả đạt được trong tuần

* Hoàn thành việc đóng gói backend thành Docker Image và lưu trữ trên Amazon ECR để phục vụ quá trình triển khai.
* Triển khai thành công ứng dụng backend trên Amazon ECS, đồng thời hiểu rõ quy trình quản lý container trong môi trường AWS.
* Cấu hình Application Load Balancer để phân phối lưu lượng truy cập đến các container đang hoạt động, góp phần nâng cao khả năng mở rộng và tính ổn định của hệ thống.
* Thiết lập tên miền bằng Amazon Route 53 và tích hợp chứng chỉ SSL/TLS thông qua AWS Certificate Manager, giúp ứng dụng có thể truy cập an toàn qua giao thức HTTPS.
* Củng cố kỹ năng triển khai ứng dụng theo mô hình container hóa và hiểu rõ hơn về kiến trúc triển khai hiện đại trên nền tảng AWS.

> Kết thúc tuần thứ tám, tôi đã hoàn thiện quy trình triển khai backend bằng Amazon ECS kết hợp với Amazon ECR, đồng thời cấu hình thành công hệ thống cân bằng tải, tên miền và chứng chỉ bảo mật. Đây là nền tảng quan trọng để tiếp tục phát triển các chức năng nghiệp vụ của hệ thống ở những tuần tiếp theo.