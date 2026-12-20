
---
title: "Worklog Tuần 3"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Tuần 3: Tìm hiểu và triển khai máy chủ EC2 với Node.js Backend

**Thời gian thực hiện: 26/10/2026 - 29/10/2026**

### 1. Mục tiêu tuần 3

- Tìm hiểu Amazon Elastic Compute Cloud (EC2) và vai trò của máy chủ ảo trong việc triển khai, vận hành các ứng dụng trên nền tảng AWS.
- Nghiên cứu các thành phần cơ bản của EC2 như Instance, AMI, Instance Type, Key Pair và Public IPv4 Address.
- Nắm được quy trình khởi tạo, cấu hình và quản lý EC2 Instance thông qua AWS Management Console.
- Tìm hiểu giao thức SSH và thực hành kết nối, quản lý máy chủ EC2 từ xa.
- Làm quen với môi trường Linux và các lệnh cơ bản phục vụ quá trình quản lý máy chủ.
- Tìm hiểu Node.js và Express.js, nắm được cách xây dựng REST API bằng JavaScript.
- Thực hành triển khai một ứng dụng Backend đơn giản lên EC2 và kiểm tra khả năng xử lý HTTP requests.

### 2. Nội dung công việc thực hiện trong tuần

| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu tổng quan về Amazon Elastic Compute Cloud (EC2) và vai trò của dịch vụ trong việc cung cấp tài nguyên máy chủ ảo trên AWS. <br> - Nghiên cứu các thành phần cơ bản của EC2 như Instance, Amazon Machine Image (AMI), Instance Type và Key Pair. <br> - Tìm hiểu các loại EC2 Instance phổ biến, đặc điểm tài nguyên CPU, RAM và cách lựa chọn cấu hình phù hợp với nhu cầu triển khai ứng dụng. <br> - Nghiên cứu sự khác biệt giữa Public IPv4 Address và Private IPv4 Address trong quá trình kết nối máy chủ. <br> - Tìm hiểu các trạng thái hoạt động của EC2 Instance và cách quản lý vòng đời máy chủ. <br> - Thực hành khởi tạo EC2 Instance, lựa chọn hệ điều hành Amazon Linux 2023 và cấu hình các thông số cơ bản trên AWS Management Console. | 26/10/2026 | 26/10/2026 | [Amazon EC2 Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html), [EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/) |
| 2 | - Tìm hiểu giao thức SSH (Secure Shell) và nguyên lý kết nối, quản lý máy chủ từ xa. <br> - Nghiên cứu cơ chế xác thực bằng Key Pair, vai trò của Private Key và Public Key trong quá trình thiết lập kết nối. <br> - Tìm hiểu cách cấu hình quyền truy cập và sử dụng tệp Private Key khi kết nối đến EC2 Instance. <br> - Thực hành kết nối SSH đến máy chủ EC2 thông qua Terminal trên macOS. <br> - Làm quen với các lệnh Linux cơ bản như ls, cd, pwd, mkdir, touch, cat, sudo và dnf. <br> - Tìm hiểu cách cập nhật hệ điều hành và cài đặt các phần mềm cần thiết trên Amazon Linux 2023. <br> - Thực hành cài đặt Node.js và npm, kiểm tra phiên bản sau khi hoàn tất cấu hình môi trường. <br> - Tìm hiểu cách sử dụng Security Group để kiểm soát các kết nối SSH và lưu lượng truy cập đến máy chủ. | 27/10/2026 | 27/10/2026 | [Connect to Your Linux Instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html), [Amazon Linux 2023 User Guide](https://docs.aws.amazon.com/linux/al2023/ug/) |
| 3 | - Tìm hiểu tổng quan về Node.js và vai trò của môi trường thực thi JavaScript trong phát triển ứng dụng phía Backend. <br> - Nghiên cứu Express.js và cách sử dụng framework để xây dựng các ứng dụng web, REST API. <br> - Tìm hiểu các phương thức HTTP phổ biến gồm GET, POST, PUT và DELETE, hiểu cách chúng được sử dụng trong quá trình trao đổi dữ liệu giữa Client và Server. <br> - Nghiên cứu cấu trúc cơ bản của một dự án Node.js, cách tổ chức các thư mục Routes và Controllers. <br> - Tìm hiểu cách sử dụng npm để khởi tạo dự án và quản lý các thư viện thông qua file package.json. <br> - Thực hành cài đặt Express.js và xây dựng một REST API đơn giản. <br> - Tìm hiểu cách sử dụng Middleware để xử lý dữ liệu JSON từ HTTP requests. <br> - Xây dựng các API cơ bản sử dụng phương thức GET và POST, trả về dữ liệu dưới định dạng JSON. <br> - Kiểm tra hoạt động của API thông qua cURL hoặc công cụ gửi HTTP requests. | 28/10/2026 | 28/10/2026 | [Node.js Documentation](https://nodejs.org/docs/latest/api/), [Express.js Documentation](https://expressjs.com/en/5x/api.html), [MDN HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods) |
| 4 | - **Thực hành xây dựng và triển khai Node.js Backend trên EC2:** <br> &emsp; + Chuẩn bị mã nguồn dự án Backend với Node.js và Express.js. <br> &emsp; + Tổ chức cấu trúc thư mục dự án thành các thành phần Routes, Controllers và Server. <br> &emsp; + Xây dựng API kiểm tra trạng thái hoạt động của hệ thống (Health Check API). <br> &emsp; + Xây dựng API GET để nhận tham số từ URL và API POST để tiếp nhận dữ liệu JSON từ Client. <br> &emsp; + Kết nối SSH đến EC2 Instance và chuẩn bị môi trường triển khai ứng dụng. <br> &emsp; + Đưa mã nguồn lên máy chủ, cài đặt các dependencies và khởi chạy Node.js Server. <br> &emsp; + Cấu hình Security Group cho phép truy cập vào cổng ứng dụng phù hợp. <br> &emsp; + Sử dụng Public IPv4 Address để truy cập và kiểm tra các API từ bên ngoài máy chủ. <br> - Thực hiện gửi HTTP requests bằng cURL để kiểm tra khả năng tiếp nhận và phản hồi dữ liệu của Backend. <br> - Kiểm tra kết quả trả về, đánh giá khả năng hoạt động và xử lý các lỗi phát sinh trong quá trình triển khai. | 29/10/2026 | 29/10/2026 | [Deploy Node.js Applications](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs.html), [Express.js Getting Started](https://expressjs.com/en/starter/installing.html) |

### 3. Kết quả đạt được trong tuần

* Hiểu được cách Amazon EC2 cung cấp máy chủ ảo và hỗ trợ triển khai ứng dụng trên nền tảng AWS.

* Biết cách khởi tạo, cấu hình và quản lý EC2 Instance, đồng thời thực hành kết nối đến máy chủ thông qua SSH.

* Làm quen với môi trường Linux và sử dụng một số lệnh cơ bản để quản lý thư mục, cài đặt phần mềm và thao tác trên máy chủ.

* Nắm được cách sử dụng các công nghệ để xây dựng ứng dụng Backend:
  * Node.js.
  * Express.js.
  * npm.

* Thực hành tổ chức cấu trúc dự án theo Routes và Controllers, xây dựng các REST API cơ bản với phương thức GET và POST.

* Hiểu cách sử dụng Security Group để kiểm soát kết nối đến EC2 và cấu hình cổng truy cập cho ứng dụng.

* Hoàn thành việc triển khai Node.js Backend lên EC2, sử dụng Public IPv4 Address và cURL để kiểm tra hoạt động của API.

* Có thêm kiến thức và kinh nghiệm thực hành về EC2, Linux và Node.js, làm nền tảng cho việc tìm hiểu các dịch vụ AWS nâng cao trong những tuần tiếp theo.