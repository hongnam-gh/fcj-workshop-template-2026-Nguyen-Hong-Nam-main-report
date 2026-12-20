
---
title: "Worklog Tuần 12"
date: 2026-12-28
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Tuần 12: Triển khai và kiểm thử hệ thống Web Game trên nền tảng AWS

**Thời gian thực hiện: 26/12/2026 - 30/12/2026**

### 1. Mục tiêu tuần 12

* Nghiên cứu quy trình triển khai và vận hành ứng dụng Web Game theo kiến trúc Full Stack trên nền tảng AWS.
* Tìm hiểu Docker và phương pháp đóng gói ứng dụng Node.js Backend thành Container.
* Nghiên cứu Amazon ECS và AWS Fargate trong việc quản lý, triển khai và vận hành các ứng dụng Container.
* Tìm hiểu cách cấu hình môi trường triển khai Backend và quản lý các thành phần cần thiết để duy trì hoạt động của Server.
* Nghiên cứu phương pháp sử dụng Amazon S3 và CloudFront để lưu trữ và phân phối nội dung Frontend.
* Tìm hiểu cách thiết lập kết nối giữa Frontend và Backend trong môi trường triển khai thực tế.
* Nghiên cứu phương pháp quản lý Environment Variables, cấu hình bảo mật và quyền truy cập các dịch vụ AWS.
* Thực hành kiểm tra khả năng phối hợp giữa Gameplay, Socket.IO và Amazon DynamoDB trong hệ thống Multiplayer.
* Tìm hiểu Amazon CloudWatch và cách theo dõi hoạt động, ghi Log và phát hiện lỗi của ứng dụng.
* Nghiên cứu phương pháp đánh giá hiệu suất, chi phí tài nguyên AWS và tổng hợp kết quả triển khai hệ thống.

### 2. Nội dung công việc thực hiện trong tuần

| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | * Tìm hiểu tổng quan về quy trình triển khai ứng dụng Full Stack trên nền tảng AWS.<br> * Nghiên cứu kiến trúc triển khai Frontend và Backend trong môi trường Cloud Computing.<br> * Tìm hiểu Docker và vai trò của Containerization trong quá trình triển khai ứng dụng.<br> * Nghiên cứu các thành phần cơ bản của Docker như Images, Containers và Dockerfile.<br> * Tìm hiểu phương pháp đóng gói Node.js Backend thành Docker Image.<br> * Thực hành xây dựng Dockerfile và kiểm tra quá trình chạy ứng dụng trong Container.<br> * Nghiên cứu cách quản lý Dependencies, cấu hình môi trường và các cổng kết nối của ứng dụng.<br> * Đánh giá khả năng sử dụng Docker để chuẩn bị triển khai Backend lên môi trường AWS. | 28/12/2026 | 28/12/2026 | [Docker Documentation](https://docs.docker.com/), [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/), [Node.js Documentation](https://nodejs.org/en/docs) |
| 2 | * Nghiên cứu tổng quan về Amazon Elastic Container Service (ECS) và AWS Fargate.<br> * Tìm hiểu sự khác biệt giữa việc vận hành ứng dụng trên EC2 và triển khai Container bằng AWS Fargate.<br> * Nghiên cứu các thành phần của Amazon ECS như Clusters, Task Definitions, Tasks và Services.<br> * Tìm hiểu cách cấu hình tài nguyên CPU, Memory và Networking cho ứng dụng Container.<br> * Nghiên cứu quy trình sử dụng Amazon Elastic Container Registry (ECR) để lưu trữ Docker Images.<br> * Tìm hiểu cách cấu hình ECS Task Definition và triển khai Node.js Backend trên AWS Fargate.<br> * Nghiên cứu phương pháp quản lý Environment Variables, Security Groups và quyền truy cập IAM.<br> * Kiểm tra các yêu cầu về kết nối mạng và khả năng duy trì hoạt động của Backend trong môi trường triển khai. | 29/12/2026 | 29/12/2026 | [Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html), [AWS Fargate Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html), [Amazon ECR Documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| 3 | * Tìm hiểu phương pháp triển khai Frontend của Web Game thông qua Amazon S3 và CloudFront.<br> * Nghiên cứu cách chuẩn bị và tổ chức các file HTML, CSS, JavaScript và Game Assets phục vụ triển khai.<br> * Tìm hiểu quy trình đưa nội dung Frontend lên Amazon S3 để lưu trữ.<br> * Nghiên cứu cách sử dụng CloudFront Distribution để phân phối nội dung đến người dùng.<br> * Tìm hiểu phương pháp cấu hình Origin Access Control (OAC) nhằm giới hạn quyền truy cập trực tiếp vào S3.<br> * Nghiên cứu cách cấu hình địa chỉ kết nối giữa Frontend và Node.js Backend sau khi triển khai.<br> * Tìm hiểu các yêu cầu về HTTPS, CORS và kết nối Socket.IO trong môi trường Web.<br> * Kiểm tra khả năng tải nội dung Frontend và xác định những vấn đề có thể phát sinh khi tích hợp với Backend. | 30/12/2026 | 30/12/2026 | [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), [Socket.IO Documentation](https://socket.io/docs/v4/) |
| 4 | * Nghiên cứu quy trình kiểm thử hệ thống Web Game sau khi tích hợp các thành phần Frontend và Backend.<br> * Tìm hiểu cách kiểm tra hoạt động của Gameplay được phát triển bằng Phaser 4 và Matter.js.<br> * Thực hành kiểm tra quá trình thiết lập và duy trì kết nối giữa Client và Node.js Server thông qua Socket.IO.<br> * Nghiên cứu phương pháp kiểm tra các sự kiện Multiplayer và quá trình đồng bộ Game State.<br> * Tìm hiểu cách xác minh các thao tác truy xuất và cập nhật dữ liệu trên Amazon DynamoDB.<br> * Kiểm tra khả năng xử lý các tình huống ngắt kết nối, phản hồi lỗi và dữ liệu không hợp lệ.<br> * Nghiên cứu cách theo dõi các yêu cầu, sự kiện và kết quả xử lý giữa các thành phần của hệ thống.<br> * Đánh giá khả năng phối hợp giữa Frontend, Backend và cơ sở dữ liệu trong môi trường thử nghiệm. | 31/12/2026 | 31/12/2026 | [Phaser Documentation](https://docs.phaser.io/), [Matter.js Documentation](https://brm.io/matter-js/docs/), [Socket.IO Documentation](https://socket.io/docs/v4/), [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 5 | * Tìm hiểu tổng quan về Amazon CloudWatch và vai trò trong việc giám sát ứng dụng trên AWS.<br> * Nghiên cứu các thành phần như CloudWatch Metrics, Logs và Alarms.<br> * Tìm hiểu cách theo dõi Logs và trạng thái hoạt động của Backend triển khai trên Amazon ECS.<br> * Nghiên cứu phương pháp phát hiện và phân tích các lỗi phát sinh trong quá trình vận hành.<br> * Tìm hiểu cách sử dụng AWS Billing và Cost Explorer để theo dõi chi phí tài nguyên.<br> * Nghiên cứu các yếu tố ảnh hưởng đến chi phí vận hành của ECS, Fargate, S3 và CloudFront.<br> * Đánh giá cấu trúc triển khai và xác định những điểm cần cải thiện về hiệu suất, bảo mật và khả năng mở rộng.<br> * Tổng hợp kết quả nghiên cứu, kiểm thử và định hướng hoàn thiện hệ thống trong các giai đoạn tiếp theo. | 01/01/2027 | 01/01/2027 | [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html), [Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) |

### 3. Kết quả đạt được trong tuần

* Quy trình triển khai ứng dụng Full Stack trên AWS được tìm hiểu thông qua việc nghiên cứu kiến trúc hệ thống, đóng gói Node.js Backend bằng Docker và chuẩn bị môi trường vận hành Container.

* Các giải pháp triển khai Backend được xem xét dựa trên những dịch vụ và thành phần kỹ thuật:
  * Docker.
  * Amazon ECR.
  * Amazon ECS.
  * AWS Fargate.

* Phương pháp phân phối Frontend được nghiên cứu thông qua Amazon S3 và CloudFront, kết hợp cấu hình truy cập, bảo mật và kết nối đến Backend.

* Công tác kiểm thử tập trung vào khả năng phối hợp giữa Gameplay, giao tiếp thời gian thực và hệ thống lưu trữ dữ liệu, qua đó đánh giá hoạt động của các thành phần trong ứng dụng Multiplayer.

* Những công nghệ được sử dụng trong quá trình kiểm tra tích hợp bao gồm:
  * Phaser 4 và Matter.js.
  * Node.js và Socket.IO.
  * Amazon DynamoDB.
  * Amazon S3 và CloudFront.

* Hoạt động giám sát hệ thống được tiếp cận thông qua Amazon CloudWatch, hỗ trợ theo dõi Logs, Metrics và xác định các vấn đề phát sinh trong quá trình vận hành.

* Việc đánh giá tài nguyên AWS giúp nhận diện những yếu tố ảnh hưởng đến chi phí, hiệu suất và bảo mật, đồng thời đề xuất hướng điều chỉnh phù hợp với quy mô dự án.

* Các nội dung nghiên cứu và kiểm thử trong tuần góp phần hoàn thiện định hướng triển khai hệ thống Web Game trên AWS, tạo cơ sở cho việc tiếp tục tối ưu và mở rộng ứng dụng.
