---
title: "Sự kiện 1"
date: 2026-11-25
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# AI in Enterprise

### 1. Tổng quan về workshop

Workshop **AI in Enterprise** tập trung vào quá trình chuyển đổi từ phát triển AI thông thường sang triển khai thực tiễn trong môi trường doanh nghiệp. Sự kiện mang đến cơ hội tìm hiểu kiến trúc AI cấp doanh nghiệp, tích hợp điện toán đám mây, các yếu tố bảo mật và quá trình phát triển Agent thông minh.

**Diễn giả tham gia:**

- Khang
- Hiếu
- Bảo

**Các chủ đề thảo luận chính:**

- Tích hợp điện toán đám mây vào các giải pháp AI.
- Sử dụng trí tuệ nhân tạo hiệu quả và có trách nhiệm.
- Phát triển và cấu hình Agent bằng Amazon Bedrock AgentCore.
- Các yêu cầu bảo mật đối với ứng dụng AI doanh nghiệp.
- Sự khác biệt giữa nghiên cứu học thuật và triển khai AI trong hoạt động thương mại.

---

### 2. Kiến trúc và bảo mật AI doanh nghiệp

#### Hệ thống AI hướng đến môi trường thực tế

Khác với các mô hình AI được phát triển chủ yếu phục vụ nghiên cứu học thuật, giải pháp AI doanh nghiệp cần đảm bảo khả năng vận hành đáng tin cậy trong điều kiện kinh doanh thực tế.

Buổi thảo luận nhấn mạnh một số yêu cầu nền tảng:

| Yêu cầu | Nội dung cần xem xét |
| :--- | :--- |
| **Bảo mật** | Bảo vệ thông tin nhạy cảm và ngăn chặn các hoạt động truy cập trái phép. |
| **Khả năng mở rộng** | Đáp ứng khối lượng công việc và nhu cầu tài nguyên ngày càng tăng. |
| **Độ tin cậy** | Duy trì hoạt động nhất quán và ổn định của hệ thống. |
| **Data Pipelines** | Tổ chức và xử lý thông tin xuyên suốt quy trình hoạt động của AI. |
| **Quản lý chi phí** | Tối ưu mức tiêu thụ tài nguyên và chi phí vận hành. |
| **Giám sát** | Theo dõi hành vi hệ thống và phát hiện các vấn đề về hiệu năng. |

Việc hiểu rõ những yêu cầu này giúp hình thành góc nhìn cụ thể hơn về các bài toán kinh doanh mà hệ thống AI doanh nghiệp hướng đến giải quyết.

#### Bảo vệ dữ liệu và thiết kế hệ thống

Một nguyên tắc kiến trúc quan trọng được đề cập trong workshop là phân tách tập dữ liệu huấn luyện khỏi thông tin bí mật của người dùng, chẳng hạn như địa chỉ email, thông tin thanh toán và hồ sơ cá nhân.

Các ứng dụng AI cũng cần tích hợp những cơ chế bảo vệ trước dữ liệu đầu vào độc hại, hành vi khai thác lỗ hổng và các yêu cầu không phù hợp.

Xét về hiệu năng, cơ sở hạ tầng bộ nhớ cần đáp ứng được khối lượng công việc ngày càng tăng nhằm hạn chế nguy cơ xuất hiện các điểm nghẽn trong quá trình vận hành.

---

### 3. Tìm hiểu Amazon Bedrock AgentCore

#### Phát triển và vận hành AI Agent

Phần chia sẻ kỹ thuật trình bày cách các tổ chức quy mô lớn có thể sử dụng Amazon Bedrock AgentCore để phát triển AI Agent có khả năng đáp ứng những yêu cầu thực tế của doanh nghiệp.

Các nội dung kỹ thuật chính bao gồm:

- Phân tích kiến trúc AgentCore và mối quan hệ giữa các thành phần.
- Cấu hình và khởi tạo AI Agent.
- Giám sát kết quả thực thi và phát hiện các phản hồi ngoài mong đợi.
- Tìm hiểu cơ chế giao tiếp Inbound và Outbound.
- Ứng dụng AI Agent vào các bài toán cấp doanh nghiệp.

#### Các công nghệ và thành phần hỗ trợ

| Thành phần | Chức năng |
| :--- | :--- |
| **AgentCore Gateway** | Cung cấp quyền truy cập có kiểm soát vào các công cụ và dịch vụ bên ngoài thông qua cơ chế phân quyền. |
| **AgentCore Memory** | Lưu giữ và truy xuất thông tin ngữ cảnh phục vụ quá trình tương tác của Agent. |
| **Strands Agents** | Hỗ trợ điều phối có kiểm soát các quy trình hoạt động dựa trên Agent. |
| **AgentCore Observability** | Cung cấp khả năng quan sát hoạt động và hiệu năng thực thi của Agent. |
| **Langfuse** | Theo dõi trình tự thực thi, các lời gọi công cụ và luồng hoạt động của Agent. |
| **Human-in-the-Loop** | Tích hợp sự tham gia của con người thông qua các yêu cầu, đề xuất và bước phê duyệt. |

#### Những thách thức về bộ nhớ của Agent

Quản lý bộ nhớ hiệu quả là một yếu tố quan trọng trong quá trình phát triển các hệ thống dựa trên Agent. Workshop đã đề cập đến một số thách thức kỹ thuật hiện nay:

- Độ chính xác khi truy xuất thông tin.
- Độ phức tạp trong tích hợp hệ thống.
- Quyền riêng tư và bảo mật thông tin được lưu trữ.
- Dung lượng và khả năng mở rộng bộ nhớ.
- Tính nhất quán trong quá trình cập nhật bộ nhớ.
- Khả năng quan sát các hoạt động liên quan đến bộ nhớ.

---

### 4. Giao lưu chuyên môn và kết nối cộng đồng

#### Trao đổi kiến thức

Trong suốt workshop, em có cơ hội giao lưu với những cá nhân giàu kinh nghiệm trong ngành và tiếp thu các góc nhìn của họ về phát triển AI cũng như công nghệ doanh nghiệp.

Những cuộc trao đổi này tạo thêm động lực để em khám phá trí tuệ nhân tạo vượt ra ngoài phạm vi kiến thức lý thuyết.

#### Hoạt động cộng đồng

Bên cạnh các phần trình bày kỹ thuật, em còn tham gia một số mini-game tương tác. Những hoạt động này tạo môi trường giao tiếp gần gũi hơn và giúp em xây dựng thêm các mối quan hệ với những người tham dự khác.

#### Nguồn cảm hứng từ các diễn giả

Kiến thức thực tiễn và sự nhiệt huyết của các diễn giả đã khuyến khích em tìm hiểu sâu hơn về kiến trúc AI, đặc biệt là những công nghệ hỗ trợ các Agent thông minh.

---

### 5. Đánh giá và cảm nhận cá nhân

Thông qua việc tham gia workshop **AI in Enterprise**, em nhận ra rằng phát triển trí tuệ nhân tạo không chỉ đơn thuần là quá trình huấn luyện mô hình.

Một giải pháp AI doanh nghiệp thành công cần có sự cân nhắc kỹ lưỡng về cơ sở hạ tầng, quản trị dữ liệu, bảo mật hệ thống, chi phí vận hành và hiệu năng lâu dài.

Trải nghiệm này cũng khuyến khích em tiếp tục nghiên cứu quá trình phát triển và huấn luyện mô hình AI trong môi trường cục bộ, đồng thời củng cố hiểu biết về cách công nghệ điện toán đám mây hỗ trợ các ứng dụng thông minh.

---

### 6. Hình ảnh sự kiện

<img width="480" alt="Workshop AI in Enterprise" src="https://github.com/user-attachments/assets/b8867e27-e214-455e-af50-2942e764c1ac" />