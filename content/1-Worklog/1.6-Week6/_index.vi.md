
---
title: "Worklog Tuần 6"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Tuần 6: Tìm hiểu và triển khai lưu trữ, phân phối nội dung trên AWS

**Thời gian thực hiện: 16/11/2026 - 20/11/2026**

### 1. Mục tiêu tuần 6

* Tìm hiểu tổng quan về Amazon S3 và vai trò của dịch vụ trong việc lưu trữ dữ liệu trên nền tảng AWS.
* Nắm được khái niệm Object Storage và sự khác biệt so với File Storage và Block Storage.
* Tìm hiểu các thành phần cơ bản của Amazon S3 như Buckets, Objects, Object Keys và Storage Classes.
* Nghiên cứu cách tạo, cấu hình và quản lý S3 Buckets thông qua AWS Management Console.
* Tìm hiểu các thao tác upload, download, quản lý và xóa dữ liệu trên Amazon S3.
* Nghiên cứu các cơ chế bảo mật dữ liệu trên S3 thông qua IAM Policies, Bucket Policies và Block Public Access.
* Tìm hiểu tổng quan về Content Delivery Network (CDN) và vai trò của CDN trong việc phân phối nội dung.
* Nghiên cứu Amazon CloudFront, cách hoạt động của Edge Locations, Origins, Distributions và Cache.
* Tìm hiểu cách tích hợp Amazon S3 với CloudFront để phân phối nội dung tĩnh.
* Thực hành cấu hình Origin Access Control (OAC), kiểm tra khả năng truy cập và quản lý Cache trên CloudFront.

### 2. Nội dung công việc thực hiện trong tuần

| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | * Tìm hiểu tổng quan về Amazon S3 và các trường hợp sử dụng trong hệ sinh thái AWS.<br> * Nghiên cứu khái niệm Object Storage và cách dữ liệu được lưu trữ dưới dạng Objects.<br> * Phân biệt Object Storage, File Storage và Block Storage.<br> * Tìm hiểu các thành phần của S3 như Buckets, Objects, Object Keys và Metadata.<br> * Nghiên cứu các loại S3 Storage Classes và sự khác biệt về chi phí, khả năng truy cập dữ liệu.<br> * Tìm hiểu cách Amazon S3 tổ chức và quản lý dữ liệu theo Buckets và Object Keys.<br> * Khám phá các ứng dụng của S3 trong lưu trữ hình ảnh, tài liệu, dữ liệu sao lưu và nội dung website. | 16/11/2026 | 16/11/2026 | [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Amazon S3 Storage Classes](https://aws.amazon.com/s3/storage-classes/) |
| 2 | * Tìm hiểu cách tạo và quản lý S3 Buckets thông qua AWS Management Console.<br> * Nghiên cứu các tùy chọn cấu hình Bucket như AWS Region, Object Ownership và Block Public Access.<br> * Thực hành tạo S3 Bucket để lưu trữ hình ảnh và tài liệu.<br> * Thực hiện các thao tác upload, download, sao chép và xóa Objects.<br> * Tìm hiểu cách tổ chức dữ liệu bằng Prefixes và Object Keys.<br> * Nghiên cứu tính năng S3 Versioning và cách quản lý các phiên bản của Object.<br> * Tìm hiểu các cơ chế bảo mật thông qua IAM Policies và Bucket Policies.<br> * Thực hành kiểm tra quyền truy cập và quản lý dữ liệu trong Bucket. | 17/11/2026 | 17/11/2026 | [Creating S3 Buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html), [S3 Access Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-management.html) |
| 3 | * Tìm hiểu tổng quan về Content Delivery Network (CDN) và vai trò trong việc phân phối nội dung trên Internet.<br> * Nghiên cứu Amazon CloudFront và cách dịch vụ hỗ trợ phân phối nội dung với độ trễ thấp.<br> * Tìm hiểu các thành phần chính của CloudFront như Distributions, Origins và Edge Locations.<br> * Nghiên cứu cách CloudFront tiếp nhận yêu cầu từ người dùng và truy xuất nội dung từ Origin.<br> * Tìm hiểu cơ chế Caching và vai trò của Cache trong việc giảm số lượng yêu cầu đến Origin.<br> * Làm quen với Cache Behavior, Cache Policy và Time to Live (TTL).<br> * Tìm hiểu sự khác biệt giữa truy cập nội dung trực tiếp từ S3 và thông qua CloudFront.<br> * Nghiên cứu các trường hợp sử dụng CloudFront trong phân phối hình ảnh, tài liệu và website tĩnh. | 18/11/2026 | 18/11/2026 | [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), [How CloudFront Works](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html) |
| 4 | * Tìm hiểu quy trình tích hợp Amazon S3 với CloudFront để phân phối nội dung tĩnh.<br> * Thực hành tạo CloudFront Distribution và lựa chọn S3 Bucket làm Origin.<br> * Nghiên cứu Origin Access Control (OAC) và vai trò trong việc bảo vệ dữ liệu trên S3.<br> * Cấu hình quyền truy cập Bucket để CloudFront có thể đọc các Objects cần phân phối.<br> * Tìm hiểu cách sử dụng CloudFront Domain Name để truy cập nội dung.<br> * Thực hành upload các file HTML, CSS và hình ảnh lên S3.<br> * Kiểm tra khả năng truy cập nội dung thông qua CloudFront URL.<br> * Tìm hiểu cách cấu hình Default Root Object để phục vụ trang chủ của website tĩnh. | 19/11/2026 | 19/11/2026 | [CloudFront with Amazon S3](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.SimpleDistribution.html), [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| 5 | * Tìm hiểu cách CloudFront lưu trữ nội dung trong Cache và cập nhật dữ liệu khi Origin thay đổi.<br> * Nghiên cứu Cache Invalidation và cách xóa nội dung cũ khỏi CloudFront Cache.<br> * Thực hành cập nhật file trên S3 và kiểm tra nội dung được phân phối qua CloudFront.<br> * Tìm hiểu các thiết lập HTTPS và cách CloudFront hỗ trợ kết nối bảo mật.<br> * Kiểm tra cấu hình Block Public Access và quyền truy cập S3 thông qua CloudFront.<br> * Thực hành kiểm tra hoạt động của website tĩnh được lưu trữ trên S3 và phân phối bằng CloudFront.<br> * Tổng hợp kiến thức về Object Storage, CDN và các cơ chế bảo mật dữ liệu.<br> * Đánh giá vai trò của S3 và CloudFront trong việc lưu trữ, bảo vệ và phân phối nội dung trên AWS. | 20/11/2026 | 20/11/2026 | [CloudFront Cache Invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html), [CloudFront HTTPS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https.html) |

### 3. Kết quả đạt được trong tuần

* Nắm được cách Amazon S3 lưu trữ và quản lý dữ liệu theo mô hình Object Storage, đồng thời làm quen với các thành phần chính:
  * Buckets.
  * Objects.
  * Object Keys.
  * Storage Classes.

* Hiểu được sự khác biệt giữa Object Storage, File Storage và Block Storage, cũng như các trường hợp sử dụng phù hợp.

* Thực hành tạo và quản lý S3 Buckets:
  * Upload, download và xóa Objects.
  * Tổ chức dữ liệu thông qua Object Keys và Prefixes.
  * Làm quen với S3 Versioning để quản lý các phiên bản dữ liệu.

* Tìm hiểu các cơ chế bảo mật và kiểm soát quyền truy cập trên Amazon S3:
  * IAM Policies và Bucket Policies.
  * Block Public Access.
  * Object Ownership.

* Nắm được cách hoạt động của CDN và Amazon CloudFront thông qua các thành phần:
  * Distributions.
  * Origins.
  * Edge Locations.
  * Cache và TTL.

* Thực hành tích hợp Amazon S3 với CloudFront:
  * Sử dụng S3 Bucket làm Origin để lưu trữ nội dung tĩnh.
  * Cấu hình Origin Access Control (OAC) để giới hạn truy cập trực tiếp vào S3.
  * Kiểm tra nội dung thông qua CloudFront URL.

* Làm quen với cơ chế Caching và Cache Invalidation, biết cách cập nhật nội dung khi dữ liệu trên S3 thay đổi.

* Hiểu được cách kết hợp Amazon S3 và CloudFront để lưu trữ, bảo vệ và phân phối nội dung website tĩnh trên nền tảng AWS.
