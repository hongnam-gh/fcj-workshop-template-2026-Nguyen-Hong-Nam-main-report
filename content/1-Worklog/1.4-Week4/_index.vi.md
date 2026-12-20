
---
title: "Worklog Tuần 4"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Tuần 4: Triển khai Backend và tích hợp các dịch vụ AWS

**Thời gian thực hiện: 02/11/2026 - 05/11/2026**

### 1. Mục tiêu tuần 4

- Tìm hiểu các phương pháp triển khai và vận hành ứng dụng Backend trên nền tảng AWS.
- Nghiên cứu cách quản lý cấu hình ứng dụng thông qua Environment Variables và các biến môi trường.
- Tìm hiểu cách duy trì hoạt động của Node.js Server trên EC2 và quản lý tiến trình ứng dụng.
- Nắm được tổng quan về kiến trúc Serverless Computing và sự khác biệt giữa mô hình Server-based và Serverless.
- Tìm hiểu AWS Lambda, nguyên lý thực thi Function và các trường hợp sử dụng trong phát triển Backend.
- Nghiên cứu Amazon API Gateway và vai trò của dịch vụ trong việc tiếp nhận, quản lý và định tuyến HTTP requests đến Backend.
- Hiểu cách tích hợp API Gateway với Lambda để xây dựng các API có khả năng xử lý yêu cầu mà không cần quản lý máy chủ.
- Thực hành xây dựng và kiểm tra một API đơn giản sử dụng AWS Lambda và API Gateway.

### 2. Nội dung công việc thực hiện trong tuần

| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Ôn tập quy trình triển khai Node.js Backend trên Amazon EC2 và cách Client gửi HTTP requests đến Server. <br> - Tìm hiểu các vấn đề cần quan tâm trong quá trình vận hành ứng dụng Backend như quản lý cấu hình, bảo mật thông tin và duy trì hoạt động của Server. <br> - Nghiên cứu Environment Variables và vai trò của biến môi trường trong việc lưu trữ các thông tin cấu hình ứng dụng. <br> - Tìm hiểu cách sử dụng thư viện dotenv trong Node.js để đọc và quản lý các biến môi trường từ file `.env`. <br> - Nghiên cứu cách quản lý các thông tin nhạy cảm như API Keys, Database Credentials và các thông số kết nối. <br> - Tìm hiểu cách quản lý tiến trình Node.js Server, cơ chế khởi động lại ứng dụng và duy trì hoạt động của Backend trong môi trường triển khai. <br> - Khám phá PM2 và vai trò của công cụ trong việc quản lý, giám sát các tiến trình Node.js. | 02/11/2026 | 02/11/2026 | [Node.js Environment Variables](https://nodejs.org/docs/latest/api/environment_variables.html), [PM2 Documentation](https://pm2.keymetrics.io/docs/usage/quick-start/) |
| 2 | - Tìm hiểu tổng quan về Serverless Computing và cách mô hình này hỗ trợ triển khai ứng dụng mà không cần trực tiếp quản lý máy chủ. <br> - Nghiên cứu AWS Lambda và các thành phần cơ bản của một Lambda Function. <br> - Tìm hiểu cơ chế hoạt động của Lambda Function thông qua Event, Handler và Execution Environment. <br> - Nghiên cứu các Runtime được AWS Lambda hỗ trợ và tìm hiểu cách sử dụng Node.js Runtime để thực thi JavaScript. <br> - Tìm hiểu các thành phần đầu vào của Lambda Function như Event Object và Context Object. <br> - Nghiên cứu cấu trúc dữ liệu JSON được truyền vào Function và cách xây dựng kết quả trả về. <br> - Tìm hiểu các giới hạn thực thi, Timeout và Memory Configuration của Lambda. <br> - Thực hành tạo một Lambda Function đơn giản bằng Node.js trên AWS Management Console và kiểm tra kết quả thông qua Test Event. | 03/11/2026 | 03/11/2026 | [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html), [Lambda Node.js](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html) |
| 3 | - Tìm hiểu tổng quan về Amazon API Gateway và vai trò của dịch vụ trong việc xây dựng, quản lý các API trên AWS. <br> - Nghiên cứu kiến trúc hoạt động của API Gateway và cách dịch vụ tiếp nhận HTTP requests từ Client. <br> - Tìm hiểu các thành phần cơ bản của API Gateway như API, Resource, Method, Integration và Stage. <br> - Nghiên cứu sự khác biệt giữa REST API và HTTP API trên Amazon API Gateway. <br> - Tìm hiểu cơ chế tích hợp API Gateway với AWS Lambda để chuyển tiếp yêu cầu đến Function xử lý. <br> - Nghiên cứu cách cấu hình các phương thức HTTP như GET, POST và cách truyền dữ liệu từ Client đến Lambda thông qua Request Payload. <br> - Tìm hiểu cơ chế trả về HTTP Status Code, Response Headers và Response Body từ Lambda đến Client. <br> - Khám phá cách triển khai API lên Stage và sử dụng Invoke URL để truy cập từ bên ngoài. | 04/11/2026 | 04/11/2026 | [Amazon API Gateway Documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html), [API Gateway with Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html) |
| 4 | - **Thực hành xây dựng và tích hợp API bằng AWS Lambda và API Gateway:** <br> &emsp; + Tạo một Lambda Function sử dụng Node.js Runtime. <br> &emsp; + Xây dựng Handler để tiếp nhận dữ liệu từ Event Object và xử lý các thông tin được gửi lên. <br> &emsp; + Thực hành xử lý dữ liệu đầu vào và trả về kết quả dưới định dạng JSON. <br> &emsp; + Tạo HTTP API trên Amazon API Gateway. <br> &emsp; + Thiết lập Integration để kết nối API Gateway với Lambda Function. <br> &emsp; + Cấu hình các phương thức HTTP phù hợp để tiếp nhận yêu cầu từ Client. <br> &emsp; + Deploy API lên Stage và lấy Invoke URL để kiểm tra khả năng truy cập. <br> &emsp; + Sử dụng trình duyệt hoặc cURL để gửi HTTP requests và kiểm tra phản hồi từ API. <br> - Tìm hiểu cách các dịch vụ Lambda và API Gateway phối hợp để tiếp nhận, xử lý và trả về dữ liệu cho Client. <br> - So sánh cơ bản giữa việc triển khai Backend trên EC2 và xây dựng API theo mô hình Serverless. <br> - Đánh giá ưu điểm và phạm vi ứng dụng của từng phương pháp trong quá trình phát triển Backend. | 05/11/2026 | 05/11/2026 | [Build an HTTP API with Lambda](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html), [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |

### 3. Kết quả đạt được trong tuần

* Nắm được cách cấu hình và quản lý tiến trình ứng dụng Node.js, bao gồm việc sử dụng Environment Variables và thư viện dotenv để lưu trữ thông tin cấu hình, đồng thời sử dụng PM2 để quản lý và duy trì hoạt động của ứng dụng Backend.

* Có kiến thức cơ bản về AWS Lambda và mô hình Serverless Computing, hiểu cách thực thi mã nguồn mà không cần trực tiếp quản lý máy chủ. Làm quen với các thành phần chính của Lambda Function:
  * Handler.
  * Event.
  * Context.

* Thực hành tạo và kiểm tra Lambda Function sử dụng Node.js.

* Hiểu được vai trò của Amazon API Gateway trong việc tiếp nhận HTTP Requests và chuyển tiếp đến Lambda để xử lý. Làm quen với các thành phần và quy trình triển khai API:
  * HTTP API.
  * Routes.
  * Methods.
  * API Deployment.

* Thực hành tích hợp AWS Lambda với API Gateway, xây dựng Lambda Function để xử lý yêu cầu và trả về dữ liệu JSON, cấu hình kết nối giữa hai dịch vụ và sử dụng cURL để kiểm tra phản hồi từ API.

* Phân biệt được hai mô hình triển khai Backend trên AWS như EC2 và Serverless

* Hiểu được sự khác biệt giữa việc trực tiếp quản lý máy chủ và môi trường thực thi ứng dụng trên EC2 so với việc sử dụng Lambda để xử lý yêu cầu mà không cần quản lý máy chủ.