
---
title: "Worklog Tuần 9"
date: 2026-12-07
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Tuần 9: Phát triển Backend và tích hợp giao tiếp thời gian thực với Node.js và Socket.IO

**Thời gian thực hiện: 07/12/2026 - 11/12/2026**

### 1. Mục tiêu tuần 9

* Nghiên cứu kiến trúc Backend trong quá trình phát triển Web Game và vai trò của Node.js trong việc xử lý các nghiệp vụ phía Server.
* Tìm hiểu cách xây dựng và tổ chức cấu trúc Backend để hỗ trợ việc giao tiếp với Frontend.
* Nghiên cứu nguyên lý hoạt động của mô hình Client-Server và các phương thức trao đổi dữ liệu giữa hai phía.
* Tìm hiểu cơ chế giao tiếp thời gian thực và sự khác biệt so với mô hình HTTP Request-Response truyền thống.
* Nghiên cứu Socket.IO và cách thư viện hỗ trợ thiết lập, duy trì kết nối giữa Client và Server.
* Tìm hiểu mô hình Event-driven Communication và cơ chế truyền nhận dữ liệu thông qua Socket Events.
* Thực hành tích hợp Socket.IO với Node.js Backend và kết nối với Frontend của trò chơi.
* Nghiên cứu cách quản lý kết nối, phiên làm việc và trạng thái của người chơi trong ứng dụng Multiplayer.
* Tìm hiểu các phương pháp xử lý ngắt kết nối, kết nối lại và quản lý dữ liệu trong quá trình giao tiếp thời gian thực.
* Nghiên cứu cách tổ chức Backend Logic và đồng bộ Game State nhằm chuẩn bị cho việc phát triển các chức năng Multiplayer trong những giai đoạn tiếp theo.

### 2. Nội dung công việc thực hiện trong tuần

| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | * Nghiên cứu vai trò của Backend trong kiến trúc tổng thể của một Web Game.<br> * Tìm hiểu cách Node.js vận hành và xử lý các tác vụ phía Server.<br> * Nghiên cứu mô hình Client-Server và quá trình trao đổi dữ liệu giữa Frontend và Backend.<br> * Tìm hiểu cách khởi tạo và cấu hình một Node.js Server phục vụ ứng dụng.<br> * Nghiên cứu cách tổ chức cấu trúc thư mục, phân chia các thành phần xử lý Backend Logic.<br> * Thực hành thiết lập môi trường Backend và kiểm tra khả năng tiếp nhận yêu cầu từ Client.<br> * Xem xét cách tổ chức mã nguồn để hỗ trợ việc mở rộng các chức năng trong quá trình phát triển dự án. | 07/12/2026 | 07/12/2026 | [Node.js Documentation](https://nodejs.org/en/docs), [Node.js HTTP](https://nodejs.org/api/http.html), [Node.js Modules](https://nodejs.org/api/modules.html) |
| 2 | * Tìm hiểu nguyên lý hoạt động của giao tiếp thời gian thực trong ứng dụng Web Game.<br> * Nghiên cứu sự khác biệt giữa HTTP Request-Response và giao tiếp hai chiều thông qua WebSocket.<br> * Khám phá Socket.IO và các thành phần cơ bản trong kiến trúc Client-Server của thư viện.<br> * Tìm hiểu cơ chế Event-driven Communication và cách xử lý sự kiện thông qua Socket Events.<br> * Nghiên cứu các phương thức `emit()` và `on()` trong quá trình gửi, nhận dữ liệu.<br> * Tìm hiểu cách thiết lập kết nối và quản lý sự kiện kết nối giữa Socket.IO Client và Server.<br> * Thực hành xây dựng một số sự kiện giao tiếp đơn giản để quan sát quá trình truyền nhận dữ liệu. | 08/12/2026 | 08/12/2026 | [Socket.IO Documentation](https://socket.io/docs/v4/), [Socket.IO Server API](https://socket.io/docs/v4/server-api/), [Socket.IO Client API](https://socket.io/docs/v4/client-api/) |
| 3 | * Nghiên cứu quy trình tích hợp Socket.IO vào Node.js Backend của dự án.<br> * Tìm hiểu cách khởi tạo Socket.IO Server và thiết lập kết nối từ Frontend.<br> * Thực hành cấu hình giao tiếp giữa Client và Server trong môi trường phát triển.<br> * Xây dựng các sự kiện cơ bản để gửi và nhận dữ liệu giữa hai phía.<br> * Nghiên cứu cách truyền dữ liệu dưới dạng Objects và xử lý thông tin nhận được từ Socket Events.<br> * Tìm hiểu các phương thức truyền sự kiện đến một hoặc nhiều Client đang kết nối.<br> * Kiểm tra quá trình trao đổi dữ liệu và sử dụng Developer Tools để theo dõi các sự kiện phát sinh. | 09/12/2026 | 09/12/2026 | [Socket.IO Server Initialization](https://socket.io/docs/v4/server-initialization/), [Socket.IO Emitting Events](https://socket.io/docs/v4/emitting-events/), [Socket.IO Broadcasting Events](https://socket.io/docs/v4/broadcasting-events/) |
| 4 | * Nghiên cứu cách quản lý các kết nối đang hoạt động trên Socket.IO Server.<br> * Tìm hiểu phương pháp nhận diện và theo dõi trạng thái của Client trong phiên kết nối.<br> * Nghiên cứu cơ chế Socket Rooms và khả năng tổ chức các nhóm kết nối trong ứng dụng Multiplayer.<br> * Tìm hiểu cách quản lý thông tin và trạng thái người chơi thông qua Backend Logic.<br> * Thực hành xử lý các sự kiện tương tác giữa Client và Server theo mô hình Event-driven.<br> * Nghiên cứu cách phân chia các thành phần quản lý kết nối, xử lý sự kiện và dữ liệu trạng thái.<br> * Kiểm tra khả năng truyền nhận thông tin giữa nhiều Client trong môi trường thử nghiệm. | 10/12/2026 | 10/12/2026 | [Socket.IO Rooms](https://socket.io/docs/v4/rooms/), [Socket.IO Server API](https://socket.io/docs/v4/server-api/), [Socket.IO Emitting Events](https://socket.io/docs/v4/emitting-events/) |
| 5 | * Kiểm tra hoạt động của hệ thống giao tiếp thời gian thực giữa Frontend và Node.js Backend.<br> * Nghiên cứu các sự kiện ngắt kết nối và cơ chế tự động kết nối lại của Socket.IO.<br> * Thực hành mô phỏng một số tình huống kết nối không ổn định để quan sát phản hồi của hệ thống.<br> * Tìm hiểu phương pháp xử lý và kiểm tra dữ liệu được truyền từ Client nhằm hạn chế các trường hợp dữ liệu không hợp lệ.<br> * Nghiên cứu cơ chế đồng bộ Game State và vai trò của Server trong việc quản lý trạng thái trò chơi.<br> * Xem xét cách kết hợp Node.js, Socket.IO và Game Logic để hỗ trợ các chức năng Multiplayer trong tương lai.<br> * Rà soát cách tổ chức Backend, kiểm tra các sự kiện và xử lý lỗi trong quá trình chạy thử.<br> * Tổng hợp kết quả nghiên cứu, thực hành và xác định hướng phát triển cho những giai đoạn tiếp theo. | 11/12/2026 | 11/12/2026 | [Socket.IO Disconnections](https://socket.io/docs/v4/tutorial/handling-disconnections), [Socket.IO Connection State Recovery](https://socket.io/docs/v4/connection-state-recovery), [Node.js Documentation](https://nodejs.org/en/docs) |


### 3. Kết quả đạt được trong tuần

* Việc thiết lập Node.js Backend giúp hiểu rõ cách tổ chức các thành phần Server, tiếp nhận yêu cầu từ Client và phân chia mã nguồn để xử lý nghiệp vụ Web Game.

* Nghiên cứu giao tiếp thời gian thực giúp phân biệt HTTP Request-Response với giao tiếp hai chiều và xác định vai trò của Socket.IO trong kết nối Frontend và Backend.

* Các hoạt động thực hành với Socket.IO tập trung vào những thành phần và cơ chế giao tiếp cơ bản:
  * Socket.IO Client và Server.
  * Event-driven Communication.
  * Socket Events.
  * `emit()` và `on()`.

* Thực hành thiết lập kết nối Client-Server, gửi nhận dữ liệu và kiểm tra cách truyền sự kiện đến các Client đang hoạt động.

* Tìm hiểu Socket Rooms, phiên kết nối và trạng thái người chơi nhằm hỗ trợ quản lý dữ liệu và xử lý tương tác trong môi trường Multiplayer.

* Quá trình chạy thử giúp cải thiện kỹ năng theo dõi kết nối, xử lý ngắt kết nối, kết nối lại và các lỗi truyền nhận dữ liệu.

* Hướng tổ chức Backend Logic được xác định rõ hơn thông qua việc tìm hiểu cơ chế đồng bộ Game State và khả năng phối hợp giữa các công nghệ:
  * Node.js.
  * Socket.IO.
  * Phaser 4.
  * Matter.js.

* Các hoạt động trong tuần tạo nền tảng giao tiếp thời gian thực, hỗ trợ phát triển nghiệp vụ Multiplayer và quản lý Game State ở những giai đoạn tiếp theo.
