
---
title: "Worklog Tuần 5"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Tuần 5: Tích hợp Database và phát triển Backend trên AWS

**Thời gian thực hiện: 09/11/2026 - 13/11/2026**

### 1. Mục tiêu tuần 5

* Tìm hiểu tổng quan về Amazon DynamoDB và vai trò của dịch vụ trong việc lưu trữ, quản lý dữ liệu trên nền tảng AWS.
* Nắm được các khái niệm cơ bản của NoSQL Database và sự khác biệt giữa cơ sở dữ liệu quan hệ (Relational Database) và cơ sở dữ liệu phi quan hệ (NoSQL Database).
* Tìm hiểu cấu trúc dữ liệu trong DynamoDB bao gồm Table, Item, Attribute và Primary Key.
* Nghiên cứu cách thiết kế DynamoDB Table thông qua Partition Key và Sort Key.
* Tìm hiểu các thao tác đọc, ghi, cập nhật và xóa dữ liệu trong DynamoDB.
* Nghiên cứu cách tích hợp AWS Lambda với Amazon DynamoDB thông qua AWS SDK for JavaScript.
* Tìm hiểu các phương thức thao tác dữ liệu như PutItem, GetItem, UpdateItem, DeleteItem và Scan.
* Thực hành xây dựng các API CRUD để quản lý dữ liệu thông qua Lambda và API Gateway.
* Tìm hiểu Amazon CloudWatch và cách sử dụng Logs để theo dõi hoạt động, kiểm tra và xử lý lỗi trong Lambda Function.

### 2. Nội dung công việc thực hiện trong tuần

| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | * Tìm hiểu tổng quan về Amazon DynamoDB và vai trò của dịch vụ trong hệ sinh thái AWS.<br> * Nghiên cứu khái niệm NoSQL Database và các đặc điểm của cơ sở dữ liệu phi quan hệ.<br> * Tìm hiểu sự khác biệt giữa Relational Database và NoSQL Database về cấu trúc dữ liệu, cách lưu trữ và truy vấn.<br> * Nghiên cứu các thành phần cơ bản trong DynamoDB như Table, Item và Attribute.<br> * Tìm hiểu Primary Key và hai loại khóa chính gồm Partition Key và Composite Primary Key.<br> * Nghiên cứu cách DynamoDB sử dụng Partition Key để phân phối và truy xuất dữ liệu.<br> * Tìm hiểu các kiểu dữ liệu được hỗ trợ trong DynamoDB như String, Number, Binary, Boolean, List và Map.<br> * Khám phá các trường hợp sử dụng DynamoDB trong ứng dụng Backend. | 09/11/2026 | 09/11/2026 | [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html), [Core Components of Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| 2 | * Tìm hiểu cách tạo và quản lý DynamoDB Table thông qua AWS Management Console.<br> * Nghiên cứu cách lựa chọn Partition Key và Sort Key phù hợp với cấu trúc dữ liệu của ứng dụng.<br> * Thực hành tạo một DynamoDB Table để lưu trữ thông tin các khoản chi tiêu (Expenses).<br> * Tìm hiểu cách thêm mới Item và quản lý các Attribute trong Table.<br> * Nghiên cứu các thao tác đọc dữ liệu thông qua GetItem, Query và Scan.<br> * Tìm hiểu cách thêm, cập nhật và xóa dữ liệu bằng các thao tác ghi của DynamoDB.<br> * Khám phá khái niệm Read Capacity, Write Capacity và các chế độ Capacity Mode của DynamoDB.<br> * Thực hành kiểm tra dữ liệu và các thao tác cơ bản trực tiếp trên AWS Management Console. | 10/11/2026 | 10/11/2026 | [Working with Tables and Data in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithTables.html), [DynamoDB Data Operations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html) |
| 3 | * Tìm hiểu AWS SDK for JavaScript và vai trò của SDK trong việc kết nối, thao tác với các dịch vụ AWS bằng Node.js.<br> * Nghiên cứu cách cài đặt và cấu hình AWS SDK trong môi trường Node.js.<br> * Tìm hiểu sự khác biệt giữa AWS SDK for JavaScript v2 và v3.<br> * Làm quen với các Package cần thiết như `@aws-sdk/client-dynamodb` và `@aws-sdk/lib-dynamodb`.<br> * Nghiên cứu cách sử dụng DynamoDBClient và DynamoDBDocumentClient để gửi các yêu cầu đến DynamoDB.<br> * Tìm hiểu các lệnh thao tác dữ liệu như PutCommand, GetCommand, UpdateCommand, DeleteCommand và ScanCommand.<br> * Nghiên cứu cơ chế cấp quyền IAM cho Lambda Function để truy cập DynamoDB thông qua IAM Execution Role.<br> * Thực hành tích hợp Lambda với DynamoDB và kiểm tra khả năng đọc, ghi dữ liệu từ Function. | 11/11/2026 | 11/11/2026 | [AWS SDK for JavaScript](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html), [DynamoDB Document Client](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/programming-with-javascript.html) |
| 4 | * Tìm hiểu cách xây dựng Backend API theo mô hình CRUD sử dụng AWS Lambda, API Gateway và DynamoDB.<br> * Nghiên cứu cách tổ chức các Lambda Function để xử lý từng nhóm chức năng của ứng dụng.<br> * Thực hành xây dựng API tạo khoản chi tiêu bằng phương thức POST và lưu dữ liệu vào DynamoDB.<br> * Xây dựng API GET để lấy danh sách khoản chi tiêu và truy xuất thông tin theo ID.<br> * Xây dựng API PUT để cập nhật thông tin của một khoản chi tiêu.<br> * Xây dựng API DELETE để xóa dữ liệu khỏi DynamoDB.<br> * Cấu hình các Routes và HTTP Methods trên API Gateway để kết nối với các Lambda Function tương ứng.<br> * Thực hành kiểm thử các API bằng Postman và kiểm tra dữ liệu được lưu trữ trong DynamoDB. | 12/11/2026 | 12/11/2026 | [DynamoDB CRUD Operations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html), [API Gateway with Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html) |
| 5 | * Tìm hiểu tổng quan về Amazon CloudWatch và vai trò của dịch vụ trong việc giám sát các tài nguyên AWS.<br> * Nghiên cứu CloudWatch Logs và cách lưu trữ nhật ký hoạt động của Lambda Function.<br> * Tìm hiểu cách sử dụng `console.log()` và `console.error()` để ghi nhận thông tin trong quá trình thực thi Function.<br> * Thực hành kiểm tra Log Groups, Log Streams và theo dõi các thông tin được ghi nhận trong CloudWatch.<br> * Tìm hiểu cách phát hiện và xử lý các lỗi thường gặp khi Lambda kết nối với DynamoDB.<br> * Kiểm tra các vấn đề liên quan đến IAM Permissions, dữ liệu đầu vào và cấu hình API Gateway.<br> * Tổng hợp kiến thức về DynamoDB, Lambda và API Gateway thông qua quá trình xây dựng Backend API CRUD.<br> * Đánh giá khả năng phối hợp giữa các dịch vụ AWS trong việc xây dựng một ứng dụng Backend theo mô hình Serverless. | 13/11/2026 | 13/11/2026 | [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS Lambda Logging](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |

### 3. Kết quả đạt được trong tuần

* Nắm được kiến thức cơ bản về Amazon DynamoDB, hiểu đặc điểm của cơ sở dữ liệu NoSQL và sự khác biệt so với cơ sở dữ liệu quan hệ. Làm quen với các thành phần chính:
  * Tables.
  * Items.
  * Attributes.
  * Partition Keys.
  * Sort Keys.

* Thực hành tạo Tables và thực hiện các thao tác quản lý dữ liệu cơ bản trên DynamoDB.

* Thực hành xây dựng Backend API theo mô hình CRUD để quản lý dữ liệu chi tiêu, kết hợp AWS Lambda, Amazon API Gateway và Amazon DynamoDB trong quá trình xử lý yêu cầu và lưu trữ dữ liệu.

* Tìm hiểu cách thêm, truy xuất, cập nhật và xóa dữ liệu thông qua SDK, đồng thời sử dụng IAM Execution Roles để cấp quyền truy cập DynamoDB cho Lambda Functions.

* Hiểu được cách tích hợp AWS Lambda với DynamoDB thông qua AWS SDK for JavaScript, sử dụng DynamoDBClient và DynamoDBDocumentClient để kết nối và thực hiện các thao tác dữ liệu.

* Sử dụng Postman để kiểm tra hoạt động của API thông qua các phương thức HTTP:
  * GET.
  * POST.
  * PUT.
  * DELETE.

* Làm quen với Amazon CloudWatch và vai trò giám sát các dịch vụ AWS, thực hành kiểm tra Logs để theo dõi quá trình thực thi Lambda Functions và xác định lỗi phát sinh khi tích hợp Backend.

* Hiểu được kiến trúc Serverless Backend trên AWS, trong đó API Gateway tiếp nhận HTTP Requests, Lambda xử lý logic ứng dụng và DynamoDB đảm nhiệm việc lưu trữ, truy xuất dữ liệu.

* Có cái nhìn tổng quan về quy trình xây dựng Backend API trên AWS, từ tiếp nhận yêu cầu, xử lý nghiệp vụ đến lưu trữ và quản lý dữ liệu.