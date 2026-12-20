---
title: "Sự kiện 3"
date: 2026-11-25
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Cloud Ops: Enterprise in Action

### 1. Giới thiệu về workshop

Workshop **Cloud Ops: Enterprise in Action** mang đến những góc nhìn thực tiễn về quá trình quản lý, triển khai và duy trì hệ thống điện toán đám mây trong môi trường doanh nghiệp. Thông qua các phần trình bày kỹ thuật và chia sẻ kinh nghiệm, người tham dự có cơ hội tìm hiểu những thách thức trong vận hành cũng như các phương pháp xây dựng cơ sở hạ tầng đám mây an toàn, có khả năng phục hồi và tự động hóa.

**Diễn giả tham gia:**

- Khiem
- Luc
- Khang
- Hao

---

### 2. Các nguyên tắc cốt lõi của Cloud Operations

#### Từ mã nguồn bảo mật đến triển khai an toàn

Phiên chia sẻ phân tích mối quan hệ giữa phát triển phần mềm, bảo mật triển khai và hiệu quả vận hành. Nội dung đặc biệt chú trọng đến việc duy trì khả năng kiểm soát các quy trình CloudOps tự động trong quá trình cập nhật hệ thống.

Ba rủi ro tiềm ẩn liên quan đến việc phát hành phần mềm được đề cập:

- Lỗ hổng bảo mật phát sinh từ các thư viện bên thứ ba.
- Giới hạn của hệ thống khi đáp ứng nhu cầu người dùng.
- Lỗi chức năng xuất hiện sau quá trình cập nhật phần mềm.

Phần trình bày cũng giới thiệu sáu lĩnh vực nền tảng của Cloud Operations:

| Lĩnh vực vận hành | Trách nhiệm chính |
| :--- | :--- |
| **Monitoring — Giám sát** | Theo dõi tình trạng cơ sở hạ tầng, hành vi ứng dụng và hiệu năng vận hành. |
| **Provisioning — Cấp phát tài nguyên** | Phân bổ và cấu hình tài nguyên đám mây nhằm đáp ứng các yêu cầu của hệ thống. |
| **Cost Management — Quản lý chi phí** | Kiểm soát mức tiêu thụ tài nguyên và tối ưu chi phí vận hành. |
| **Incident Response — Ứng phó sự cố** | Phát hiện, điều tra và xử lý những gián đoạn trong quá trình vận hành. |
| **Governance — Quản trị** | Duy trì các chính sách, tiêu chuẩn và sự tuân thủ trong vận hành. |
| **Security — Bảo mật** | Bảo vệ tài nguyên đám mây, ứng dụng và thông tin nhạy cảm. |

Bên cạnh đó, các diễn giả trình bày bốn phương pháp sử dụng Feature Flags, qua đó làm rõ vai trò của kỹ thuật này trong việc quản lý chức năng phần mềm và giảm thiểu rủi ro liên quan đến quá trình triển khai.

---

### 3. Kết nối cơ sở hạ tầng và khả năng phục hồi hệ thống

#### Kết nối các mạng đám mây

Phần chia sẻ chuyên môn **VPC Peering & Transit Gateway: Connecting the Sky** giúp người tham dự hiểu rõ hơn về các giải pháp kết nối mạng trên nền tảng AWS.

| Dịch vụ AWS | Chức năng chính |
| :--- | :--- |
| **AWS Transit Gateway** | Tập trung hóa kết nối mạng thông qua một trung tâm trung chuyển được quản lý, có khả năng kết nối nhiều mạng khác nhau. |
| **VPC Peering** | Thiết lập kết nối mạng riêng trực tiếp giữa các Virtual Private Cloud. |

Phiên chia sẻ giúp làm rõ những phương pháp kết nối môi trường đám mây khác nhau và tầm quan trọng của việc lựa chọn kiến trúc mạng phù hợp với yêu cầu cơ sở hạ tầng.

#### Quản lý tính sẵn sàng và sự cố hệ thống

Phần trình bày **Stay Alive or Crash** nhấn mạnh tầm quan trọng của việc dự đoán những gián đoạn cơ sở hạ tầng trước khi chúng ảnh hưởng đến tính sẵn sàng của hệ thống.

Các nội dung thảo luận tập trung vào:

- Nhận diện những kịch bản sự cố tiềm ẩn trong một Availability Zone (AZ).
- Đánh giá các rủi ro liên quan đến sự gián đoạn cơ sở hạ tầng.
- Thiết lập các biện pháp phòng ngừa nhằm hạn chế gián đoạn dịch vụ.
- Áp dụng các chiến lược giảm thiểu tác động của những sự cố ngoài dự kiến.

Những kiến thức này làm nổi bật giá trị của việc lập kế hoạch phục hồi khi thiết kế và vận hành hệ thống điện toán đám mây doanh nghiệp.

---

### 4. Cải tiến vận hành thông qua Build, Break và Heal

Phiên chia sẻ **Build, Break, Heal** giới thiệu phương pháp tăng cường chất lượng cơ sở hạ tầng đám mây thông qua sự kết hợp giữa phát triển hệ thống, đánh giá sự cố và thực hành phục hồi.

| Giai đoạn | Mục tiêu vận hành |
| :--- | :--- |
| **Build — Xây dựng** | Thiết lập cơ sở hạ tầng đám mây và chuẩn bị hệ thống sẵn sàng vận hành. |
| **Break — Kiểm thử sự cố** | Đánh giá hành vi của hệ thống trong các điều kiện xảy ra lỗi nhằm xác định những điểm yếu. |
| **Heal — Phục hồi** | Khôi phục chức năng hệ thống và cải thiện khả năng phục hồi trong vận hành. |

Phần trình bày cũng nhấn mạnh ba phương pháp hỗ trợ:

- **Standardize:** Thiết lập các quy trình vận hành và cấu hình hệ thống nhất quán.
- **Prove:** Xác thực hành vi hệ thống và hiệu quả của các phương pháp vận hành.
- **Automate:** Giảm thiểu những công việc thủ công lặp lại thông qua tự động hóa có kiểm soát.

Khi được kết hợp, các phương pháp này tạo nền tảng để nâng cao tính nhất quán, độ tin cậy và hiệu quả của Cloud Operations.

---

### 5. Tiếp thu kiến thức và phát triển bản thân

#### Áp dụng tư duy ưu tiên bảo mật

Workshop giúp em củng cố nhận thức về tầm quan trọng của việc tích hợp các yếu tố bảo mật xuyên suốt vòng đời phát triển và vận hành hệ thống đám mây.

Em hiểu rõ hơn về cách các dịch vụ tích hợp sẵn của AWS có thể hỗ trợ thiết kế cơ sở hạ tầng an toàn, giảm thiểu rủi ro và nâng cao hiệu quả quản lý vận hành.

#### Góc nhìn từ các chuyên gia trong ngành

Việc lắng nghe những chuyên gia giàu kinh nghiệm giúp em mở rộng hiểu biết về CloudOps vượt ra ngoài kiến thức lý thuyết, đặc biệt trong các lĩnh vực triển khai an toàn, khả năng phục hồi hệ thống và tự động hóa cơ sở hạ tầng.

Các phần trình bày cũng mang đến những góc nhìn hữu ích về các phương pháp và xu hướng mới trong lĩnh vực Cloud Operations.

#### Trải nghiệm tương tác cộng đồng

Song song với các phiên chia sẻ kỹ thuật, ban tổ chức triển khai trò chơi trắc nghiệm tương tác xoay quanh lịch sử hình thành và phát triển của AWS Study Group.

Em tích cực tham gia hoạt động, phối hợp cùng những người tham dự khác để vượt qua các thử thách, đánh bại trùm cuối của trò chơi và tranh cơ hội nhận những phần thưởng độc quyền.

#### Cảm nhận cá nhân

Workshop giúp em nhận ra rằng vận hành đám mây hiệu quả đòi hỏi sự kết hợp cân bằng giữa kiến thức kỹ thuật, nhận thức về bảo mật, quản lý rủi ro và cải tiến hệ thống liên tục.

Trải nghiệm này tạo động lực để em tiếp tục nâng cao hiểu biết về cơ sở hạ tầng đám mây và áp dụng những phương pháp vận hành hiệu quả vào các dự án trong tương lai.

---

### 6. Hình ảnh sự kiện

![Workshop Cloud Ops: Enterprise in Action](event3.jpg?width=480px)