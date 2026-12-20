
---
title: "Worklog Tuần 11"
date: 2026-12-21
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Tuần 11: Tích hợp Amazon DynamoDB và phát triển cơ chế quản lý dữ liệu cho Web Game Multiplayer

**Thời gian thực hiện: 21/12/2026 - 25/12/2026**

### 1. Mục tiêu tuần 11

* Nghiên cứu phương pháp tích hợp cơ sở dữ liệu vào Backend của ứng dụng Web Game Multiplayer.
* Tìm hiểu vai trò của Amazon DynamoDB trong việc lưu trữ và quản lý dữ liệu ứng dụng trên nền tảng AWS.
* Củng cố kiến thức về mô hình NoSQL và cách tổ chức dữ liệu phù hợp với các nghiệp vụ Multiplayer.
* Nghiên cứu phương pháp thiết kế cấu trúc dữ liệu dựa trên nhu cầu truy xuất và cập nhật của hệ thống.
* Tìm hiểu cách sử dụng AWS SDK for JavaScript để kết nối Node.js Backend với Amazon DynamoDB.
* Thực hành xây dựng các chức năng truy xuất, thêm mới, cập nhật và xóa dữ liệu thông qua Backend Logic.
* Nghiên cứu cách quản lý dữ liệu liên quan đến người chơi, phiên chơi và kết quả hoạt động trong ứng dụng.
* Tìm hiểu phương pháp phối hợp giữa Socket.IO và DynamoDB để xử lý các thay đổi dữ liệu trong môi trường Multiplayer.
* Nghiên cứu cách phân biệt dữ liệu cần lưu trữ lâu dài với Game State được cập nhật liên tục trong bộ nhớ Server.
* Rèn luyện kỹ năng kiểm tra, xử lý lỗi và tổ chức mã nguồn khi tích hợp cơ sở dữ liệu vào hệ thống Backend.

### 2. Nội dung công việc thực hiện trong tuần

| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | * Tìm hiểu vai trò của cơ sở dữ liệu trong kiến trúc Web Game Multiplayer.<br> * Ôn tập nguyên lý hoạt động của Amazon DynamoDB và mô hình lưu trữ NoSQL.<br> * Nghiên cứu cách xác định các loại dữ liệu cần quản lý trong ứng dụng.<br> * Tìm hiểu phương pháp thiết kế dữ liệu dựa trên các nhu cầu truy xuất của Backend.<br> * Nghiên cứu cấu trúc Tables, Items, Attributes và Primary Keys trong DynamoDB.<br> * Tìm hiểu sự khác biệt giữa dữ liệu lưu trữ lâu dài và trạng thái trò chơi được quản lý trong bộ nhớ.<br> * Phân tích hướng tích hợp DynamoDB vào cấu trúc Backend hiện tại của dự án. | 21/12/2026 | 21/12/2026 | [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html), [DynamoDB Core Components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html), [DynamoDB Data Modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling.html) |
| 2 | * Nghiên cứu cách sử dụng AWS SDK for JavaScript trong ứng dụng Node.js.<br> * Tìm hiểu quy trình cấu hình kết nối giữa Backend và Amazon DynamoDB.<br> * Nghiên cứu phương pháp quản lý AWS Credentials và cấu hình truy cập dịch vụ.<br> * Tìm hiểu cách sử dụng DynamoDB Document Client để thao tác với dữ liệu.<br> * Thực hành tổ chức các thành phần kết nối và truy xuất dữ liệu trong Backend.<br> * Nghiên cứu các thao tác cơ bản như Put, Get, Update và Delete.<br> * Kiểm tra khả năng kết nối, truy xuất và xử lý phản hồi từ DynamoDB. | 22/12/2026 | 22/12/2026 | [AWS SDK for JavaScript v3](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html), [DynamoDB JavaScript Examples](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/javascript_dynamodb_code_examples.html), [AWS Credentials](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/setting-credentials-node.html) |
| 3 | * Tìm hiểu cách tổ chức các nghiệp vụ truy xuất và quản lý dữ liệu trong Node.js Backend.<br> * Nghiên cứu phương pháp phân chia Database Logic và Business Logic thành các thành phần riêng biệt.<br> * Thực hành xây dựng các thao tác lưu trữ và cập nhật dữ liệu phục vụ ứng dụng Multiplayer.<br> * Tìm hiểu cách quản lý thông tin liên quan đến người chơi và phiên chơi.<br> * Nghiên cứu phương pháp xử lý dữ liệu đầu vào trước khi thực hiện các thao tác với DynamoDB.<br> * Tìm hiểu cách sử dụng biểu thức điều kiện để hạn chế các thao tác cập nhật không hợp lệ.<br> * Kiểm tra kết quả truy xuất dữ liệu và xử lý những trường hợp không tìm thấy thông tin cần thiết. | 23/12/2026 | 23/12/2026 | [DynamoDB Read and Write Operations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html), [DynamoDB Condition Expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html), [Node.js Documentation](https://nodejs.org/en/docs) |
| 4 | * Nghiên cứu cách phối hợp giữa các nghiệp vụ Multiplayer và hệ thống lưu trữ dữ liệu.<br> * Tìm hiểu mối quan hệ giữa Socket.IO Events, Backend Logic và các thao tác với DynamoDB.<br> * Thực hành xử lý những thay đổi dữ liệu phát sinh trong quá trình tương tác giữa Client và Server.<br> * Nghiên cứu phương pháp duy trì Game State trong bộ nhớ Server và lưu trữ các thông tin cần thiết vào cơ sở dữ liệu.<br> * Tìm hiểu cách tổ chức luồng xử lý nhằm tránh thực hiện truy vấn cơ sở dữ liệu không cần thiết.<br> * Nghiên cứu phương pháp gửi phản hồi đến Client sau khi Backend hoàn tất các thao tác dữ liệu.<br> * Kiểm tra khả năng phối hợp giữa hệ thống giao tiếp thời gian thực và các chức năng quản lý dữ liệu. | 24/12/2026 | 24/12/2026 | [Socket.IO Documentation](https://socket.io/docs/v4/), [Socket.IO Emitting Events](https://socket.io/docs/v4/emitting-events/), [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 5 | * Tiếp tục kiểm tra các chức năng kết nối và thao tác dữ liệu giữa Node.js Backend với DynamoDB.<br> * Nghiên cứu cách xử lý lỗi phát sinh trong quá trình truy xuất, cập nhật và lưu trữ dữ liệu.<br> * Tìm hiểu các phương pháp cải thiện hiệu quả truy vấn và hạn chế thao tác không cần thiết.<br> * Kiểm tra cách hệ thống xử lý dữ liệu khi có nhiều yêu cầu được gửi từ Client.<br> * Rà soát quyền truy cập DynamoDB và nguyên tắc phân quyền thông qua IAM.<br> * Sử dụng công cụ kiểm tra và ghi Log để theo dõi hoạt động của Backend.<br> * Điều chỉnh cấu trúc mã nguồn nhằm cải thiện khả năng bảo trì và tích hợp các chức năng mới.<br> * Tổng hợp kết quả thực hành và đánh giá mức độ sẵn sàng của Backend cho các giai đoạn triển khai tiếp theo. | 25/12/2026 | 25/12/2026 | [DynamoDB Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html), [IAM for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/security-iam.html), [Node.js Debugging](https://nodejs.org/en/learn/getting-started/debugging) |

### 3. Kết quả đạt được trong tuần

* Việc ứng dụng Amazon DynamoDB vào Web Game giúp xác định cách lưu trữ và quản lý dữ liệu phù hợp với các nghiệp vụ Backend, đồng thời phân biệt dữ liệu lâu dài với Game State được cập nhật liên tục.

* Các kiến thức về thiết kế cơ sở dữ liệu NoSQL được vận dụng để tổ chức thông tin, lựa chọn khóa và xây dựng phương pháp truy xuất dữ liệu theo nhu cầu của ứng dụng.

* Hoạt động tích hợp cơ sở dữ liệu tập trung vào những công nghệ và thành phần kỹ thuật:
  * Amazon DynamoDB.
  * AWS SDK for JavaScript.
  * DynamoDB Document Client.
  * Node.js Backend.

* Thực hành xây dựng các thao tác lưu trữ, truy xuất và cập nhật dữ liệu giúp cải thiện khả năng xử lý nghiệp vụ, kiểm tra thông tin đầu vào và quản lý lỗi phía Backend.

* Sự phối hợp giữa Socket.IO và DynamoDB được nghiên cứu nhằm kết nối các sự kiện Multiplayer với quá trình quản lý dữ liệu, đồng thời hạn chế việc truy vấn cơ sở dữ liệu không cần thiết.

* Trong quá trình phát triển, một số cơ chế quản lý dữ liệu được chú trọng:
  * CRUD Operations.
  * Primary Keys.
  * Condition Expressions.
  * Data Validation.

* Công tác kiểm tra hệ thống giúp đánh giá khả năng xử lý nhiều yêu cầu, theo dõi hoạt động truy xuất dữ liệu và rà soát quyền truy cập thông qua IAM.

* Nền tảng Backend sau khi tích hợp cơ sở dữ liệu tạo điều kiện tiếp tục hoàn thiện các nghiệp vụ Multiplayer và chuẩn bị cho việc triển khai, vận hành ứng dụng trên AWS.
