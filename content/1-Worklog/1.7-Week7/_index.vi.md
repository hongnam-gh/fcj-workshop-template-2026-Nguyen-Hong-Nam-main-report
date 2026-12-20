
---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Tuần 7: Khởi tạo dự án và phát triển nền tảng Frontend cho Web Game

**Thời gian thực hiện: 23/11/2026 - 27/11/2026**

### 1. Mục tiêu tuần 7

* Tìm hiểu quy trình xây dựng và tổ chức một dự án Web Game theo hướng Full Stack Development.
* Nghiên cứu cấu trúc dự án và cách phân chia các thành phần Frontend, Backend.
* Tìm hiểu cách sử dụng Node.js và npm để khởi tạo, quản lý các thư viện trong dự án.
* Củng cố kiến thức HTML5 và CSS3 trong việc xây dựng giao diện ứng dụng web.
* Tìm hiểu tổng quan về Phaser 4 và vai trò của Game Engine trong phát triển trò chơi trên trình duyệt.
* Nghiên cứu các thành phần cơ bản của Phaser như Game Configuration, Scenes, Game Objects và Asset Loading.
* Tìm hiểu cách xử lý tương tác người dùng thông qua Input Events trong Phaser.
* Thực hành xây dựng các thành phần giao diện và thiết lập cơ chế điều hướng trong ứng dụng.
* Làm quen với Git và GitHub để quản lý Source Code và theo dõi quá trình phát triển dự án.
* Tìm hiểu cách tổ chức mã nguồn nhằm hỗ trợ việc mở rộng và tích hợp các chức năng trong những giai đoạn tiếp theo.

### 2. Nội dung công việc thực hiện trong tuần

| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | * Tìm hiểu tổng quan về quy trình phát triển Web Game theo mô hình Full Stack.<br> * Nghiên cứu cách tổ chức và phân chia mã nguồn giữa Frontend và Backend.<br> * Tìm hiểu vai trò của HTML5, CSS3, Phaser 4 và Node.js trong kiến trúc dự án.<br> * Thực hành khởi tạo dự án và thiết lập môi trường phát triển bằng Node.js và npm.<br> * Tìm hiểu cách quản lý Dependencies thông qua file `package.json`.<br> * Thiết lập Git Repository và làm quen với quy trình quản lý Source Code trên GitHub.<br> * Xây dựng cấu trúc thư mục ban đầu để thuận tiện cho việc phát triển và mở rộng ứng dụng. | 2026-11-23 | 2026-11-23 | [Node.js Documentation](https://nodejs.org/en/docs), [npm Documentation](https://docs.npmjs.com/), [Git Documentation](https://git-scm.com/doc) |
| 2 | * Ôn tập các kiến thức HTML5 và CSS3 phục vụ việc xây dựng giao diện Web Game.<br> * Tìm hiểu cách tổ chức bố cục và quản lý các thành phần giao diện trên trình duyệt.<br> * Nghiên cứu tổng quan về Phaser 4 và các chức năng chính của Game Engine.<br> * Tìm hiểu Game Configuration và cách khởi tạo Game Instance.<br> * Làm quen với hệ thống Scenes và vòng đời hoạt động của một Scene.<br> * Nghiên cứu cách Phaser quản lý Canvas và hiển thị các Game Objects.<br> * Thực hành cấu hình Phaser và kiểm tra khả năng hiển thị nội dung trên trình duyệt. | 2026-11-24 | 2026-11-24 | [HTML Documentation](https://developer.mozilla.org/en-US/docs/Web/HTML), [CSS Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS), [Phaser Documentation](https://docs.phaser.io/) |
| 3 | * Tìm hiểu cách xây dựng và tổ chức các thành phần giao diện trong Web Game.<br> * Nghiên cứu cách sử dụng HTML5 và CSS3 để thiết kế bố cục và các thành phần tương tác.<br> * Tìm hiểu hệ thống Asset Loading trong Phaser để quản lý hình ảnh và tài nguyên trò chơi.<br> * Làm quen với các Game Objects như Image, Text và Sprite.<br> * Nghiên cứu cách quản lý vị trí, kích thước và thứ tự hiển thị của các đối tượng.<br> * Thực hành phát triển một số thành phần giao diện cơ bản dựa trên thiết kế dự án.<br> * Kiểm tra khả năng hiển thị và điều chỉnh bố cục giao diện trên trình duyệt. | 2026-11-25 | 2026-11-25 | [Phaser Game Objects](https://docs.phaser.io/phaser/concepts/gameobjects), [Phaser Loader](https://docs.phaser.io/phaser/concepts/loader) |
| 4 | * Tìm hiểu cách xử lý tương tác người dùng trong Phaser thông qua Input Events.<br> * Nghiên cứu cách tiếp nhận và xử lý các thao tác chuột, bàn phím.<br> * Tìm hiểu cơ chế chuyển đổi và quản lý các Scenes trong Phaser.<br> * Thực hành xây dựng các sự kiện tương tác cho thành phần giao diện.<br> * Nghiên cứu cách tổ chức mã nguồn để tách biệt phần hiển thị và xử lý logic.<br> * Thiết lập cơ chế điều hướng giữa các thành phần và màn hình trong ứng dụng.<br> * Kiểm tra hoạt động của các sự kiện và xử lý một số lỗi cơ bản trong quá trình phát triển. | 2026-11-26 | 2026-11-26 | [Phaser Input](https://docs.phaser.io/phaser/concepts/input), [Phaser Scenes](https://docs.phaser.io/phaser/concepts/scenes) |
| 5 | * Tiếp tục hoàn thiện cấu trúc Frontend và các thành phần giao diện đã xây dựng.<br> * Kiểm tra khả năng phối hợp giữa HTML5, CSS3 và Phaser trong ứng dụng.<br> * Tìm hiểu cách tổ chức và tái sử dụng các thành phần mã nguồn.<br> * Thực hành kiểm tra các thao tác tương tác và điều hướng trong trò chơi.<br> * Sử dụng công cụ Developer Tools của trình duyệt để theo dõi và xử lý lỗi.<br> * Tìm hiểu tổng quan về cách kết nối Frontend với Node.js Backend trong các giai đoạn tiếp theo.<br> * Nghiên cứu khả năng triển khai nội dung Frontend thông qua Amazon S3 và CloudFront.<br> * Tổng hợp kiến thức và đánh giá cấu trúc dự án để chuẩn bị cho việc phát triển các chức năng tiếp theo. | 2026-11-27 | 2026-11-27 | [Chrome DevTools](https://developer.chrome.com/docs/devtools/), [Phaser Documentation](https://docs.phaser.io/), [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |

### 3. Kết quả đạt được trong tuần

* Nắm được quy trình khởi tạo và tổ chức một dự án Web Game theo hướng Full Stack:
  * Phân chia cấu trúc Frontend và Backend.
  * Sử dụng Node.js và npm để quản lý môi trường phát triển.
  * Làm quen với Git và GitHub để quản lý Source Code.

* Củng cố kiến thức HTML5 và CSS3 trong việc xây dựng giao diện:
  * Tổ chức bố cục và các thành phần giao diện.
  * Điều chỉnh cách hiển thị và tương tác trên trình duyệt.

* Hiểu được cách Phaser 4 hỗ trợ phát triển Web Game thông qua các thành phần:
  * Game Configuration.
  * Scenes.
  * Game Objects.
  * Asset Loading.

* Thực hành phát triển các thành phần giao diện cơ bản:
  * Sử dụng HTML5, CSS3 và Phaser để hiển thị nội dung.
  * Thiết lập các sự kiện tương tác thông qua Input Events.
  * Xây dựng cơ chế điều hướng giữa các màn hình.

* Làm quen với cách tổ chức và quản lý mã nguồn:
  * Phân chia các thành phần theo chức năng.
  * Tái sử dụng mã nguồn và hạn chế trùng lặp.
  * Sử dụng Developer Tools để kiểm tra và xử lý lỗi.

* Tìm hiểu vai trò của Node.js Backend và khả năng sử dụng Amazon S3, CloudFront trong quá trình phát triển, triển khai ứng dụng.

* Xây dựng được nền tảng Frontend ban đầu, tạo cơ sở để tiếp tục phát triển các chức năng và tích hợp Backend trong những tuần tiếp theo.
