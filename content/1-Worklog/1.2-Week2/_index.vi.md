
---
title: "Worklog Tuần 2"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Tuần 2: Tìm hiểu và triển khai hạ tầng mạng trên AWS

**Thời gian thực hiện: 19/10/2026 - 22/10/2026**

### 1. Mục tiêu tuần 2

* Tìm hiểu kiến thức nền tảng về mạng máy tính và phương thức tổ chức hạ tầng mạng trong môi trường điện toán đám mây.
* Nghiên cứu Amazon Virtual Private Cloud (VPC), hiểu cách tạo và quản lý một mạng riêng biệt để triển khai các tài nguyên AWS.
* Nắm vững cách sử dụng địa chỉ IP, CIDR và phân chia mạng thành các Subnet.
* Hiểu nguyên lý hoạt động và mối liên hệ giữa Internet Gateway, Route Table và các thành phần định tuyến mạng.
* Tìm hiểu cơ chế kiểm soát lưu lượng truy cập thông qua Security Group và Network ACL.
* Thực hành xây dựng, cấu hình và kiểm tra khả năng kết nối của một hệ thống mạng cơ bản trên AWS.

### 2. Nội dung công việc thực hiện trong tuần

| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu tổng quan về kiến trúc mạng trong môi trường Cloud Computing và vai trò của mạng trong việc kết nối các tài nguyên AWS. <br> - Nghiên cứu Amazon VPC, cách tạo một mạng riêng biệt và phạm vi hoạt động của VPC trong một AWS Region. <br> - Tìm hiểu địa chỉ IPv4, dải địa chỉ IP và ký hiệu CIDR (Classless Inter-Domain Routing). <br> - Nghiên cứu cách lựa chọn và phân bổ dải địa chỉ IP phù hợp khi thiết kế VPC. <br> - Tìm hiểu các khái niệm liên quan đến Subnet và nguyên tắc chia nhỏ một dải mạng thành nhiều mạng con. | 19/10/2026 | 19/10/2026 | [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/) |
| 2 | - Nghiên cứu cấu trúc và cách hoạt động của Public Subnet và Private Subnet. <br> - Tìm hiểu sự khác biệt giữa hai loại Subnet dựa trên cấu hình định tuyến và khả năng truy cập Internet. <br> - Tìm hiểu Internet Gateway (IGW), chức năng kết nối VPC với Internet và điều kiện để tài nguyên có thể giao tiếp với mạng bên ngoài. <br> - Nghiên cứu Route Table, các thành phần của một quy tắc định tuyến (Route) và cách xác định đích đến của lưu lượng mạng. <br> - Tìm hiểu Local Route và Default Route, phân biệt cách định tuyến nội bộ VPC với lưu lượng đi ra Internet. | 20/10/2026 | 20/10/2026 | [VPC Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html), [Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| 3 | - Tìm hiểu Security Group và cơ chế kiểm soát lưu lượng truy cập thông qua các quy tắc Inbound Rules và Outbound Rules. <br> - Nghiên cứu các giao thức mạng phổ biến như TCP, UDP, ICMP và các cổng kết nối thường dùng như HTTP (80), HTTPS (443), SSH (22). <br> - Tìm hiểu cơ chế hoạt động Stateful của Security Group và cách áp dụng quy tắc phân quyền truy cập cho tài nguyên. <br> - Nghiên cứu Network ACL (NACL), cách thiết lập quy tắc cho phép hoặc từ chối lưu lượng tại cấp Subnet. <br> - Phân biệt Security Group và Network ACL về phạm vi áp dụng, cơ chế xử lý lưu lượng và cách quản lý các quy tắc bảo mật. <br> - Tìm hiểu nguyên tắc giới hạn quyền truy cập mạng nhằm giảm thiểu các rủi ro bảo mật. | 21/10/2026 | 21/10/2026 | [VPC Security](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security.html), [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) |
| 4 | - **Thực hành xây dựng hạ tầng mạng trên AWS:** <br> &emsp; + Tạo một VPC và thiết lập dải địa chỉ IPv4 CIDR. <br> &emsp; + Tạo Public Subnet và Private Subnet trong VPC. <br> &emsp; + Khởi tạo Internet Gateway và gắn kết với VPC. <br> &emsp; + Tạo và cấu hình Route Table cho từng Subnet. <br> &emsp; + Thiết lập Default Route để định tuyến lưu lượng Internet thông qua Internet Gateway cho Public Subnet. <br> &emsp; + Cấu hình Security Group với các quy tắc Inbound và Outbound phù hợp. <br> &emsp; + Khám phá và thiết lập Network ACL để kiểm soát lưu lượng mạng ở cấp Subnet. <br> - Kiểm tra mối liên kết giữa các thành phần mạng và rà soát lại cấu hình sau khi triển khai. <br> - Đánh giá khả năng kết nối và mức độ an toàn của hệ thống mạng đã xây dựng. | 22/10/2026 | 22/10/2026 | [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |

### 3. Kết quả đạt được trong tuần

* Hiểu được vai trò của hạ tầng mạng trong Cloud Computing và cách AWS tổ chức các tài nguyên trong một môi trường mạng riêng biệt.

* Nắm được cấu trúc và nguyên lý hoạt động của Amazon VPC, hiểu cách lựa chọn dải địa chỉ IP và sử dụng CIDR để xác định phạm vi mạng.

* Hiểu được cách phân chia mạng thành các Subnet và phân biệt được Public Subnet với Private Subnet về chức năng cũng như khả năng kết nối Internet.

* Nắm được chức năng và cách phối hợp hoạt động của các thành phần định tuyến mạng:
  * Internet Gateway (IGW).
  * Route Table.
  * Local Route.
  * Default Route.

* Hiểu được cơ chế bảo mật mạng thông qua Security Group và Network ACL, biết cách sử dụng các quy tắc bảo mật để giới hạn quyền truy cập thông qua giao thức và cổng kết nối:
  * Security Group (Stateful).
  * Network ACL (Stateless).

* Hiểu được cách các thành phần VPC, Subnet, Internet Gateway và Route Table phối hợp với nhau để hình thành một hệ thống mạng có khả năng kết nối và định tuyến.

* Thực hành tạo và cấu hình các thành phần hạ tầng mạng cơ bản trên AWS thông qua AWS Management Console, bao gồm:
  * VPC.
  * Public Subnet.
  * Private Subnet.
  * Internet Gateway.
  * Route Table.
  * Security Group.

* Biết cách kiểm tra cấu hình định tuyến, các quy tắc bảo mật và khả năng kết nối mạng sau khi triển khai.

* Xây dựng được nền tảng kiến thức về AWS Networking, chuẩn bị cho việc triển khai và quản lý máy chủ EC2 cũng như các ứng dụng Backend trong những tuần tiếp theo.