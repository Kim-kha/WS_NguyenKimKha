---
title : " Các bước chuẩn bị "
date :  "2025-08-02" 
weight : 2 
chapter : false
pre : " <b> 2. </b> "
---

## Yêu Cầu Trước Khi Bắt Đầu & Thiết Lập

Trước khi bắt đầu workshop Triển Khai Zero Trust Network Security, hãy đảm bảo bạn có đầy đủ các yêu cầu và thiết lập sau đây.

**Kiến Thức AWS Cần Thiết:**
- Hiểu biết cơ bản về các khái niệm mạng AWS (VPC, subnet, security group)
- Quen thuộc với IAM user, role và policy
- Hiểu biết về các nguyên tắc bảo mật cơ bản
- Kinh nghiệm điều hướng AWS Management Console

**Trình Duyệt và Công Cụ:**
- Trình duyệt web hiện đại (Chrome, Firefox, Safari - phiên bản mới nhất)
- Kết nối internet ổn định
- Trình soạn thảo văn bản để sao chép các giá trị cấu hình

**Thiết Lập Môi Trường Workshop**

**Lựa Chọn Region:**
- Sử dụng region **Asia Pacific (Singapore) - ap-southeast-1** cho tất cả tài nguyên
- Đảm bảo nhất quán trên tất cả các dịch vụ AWS
- Một số dịch vụ có thể có giới hạn theo region

**Cân Nhắc Chi Phí:**
- Chi phí workshop ước tính: **$10-15 USD**
- Chi phí NAT Gateway: ~$0.045/giờ mỗi gateway
- GuardDuty: $2-3 cho thời gian workshop
- VPC Endpoint: $0.01/giờ mỗi endpoint
- WAF: Chi phí tối thiểu cho rule và request

**Yêu Cầu Thời Gian:**
- **Tổng thời gian:** 3 giờ
- Lên kế hoạch cho khối thời gian không bị gián đoạn
- Dành thêm thời gian để học hỏi và khám phá
- Bao gồm thời gian cleanup để tránh chi phí phát sinh

**Danh Sách Kiểm Tra Trước Workshop**

**Xác Minh Tài Khoản:**
- [ ] Đăng nhập thành công vào AWS Management Console
- [ ] Xác minh quyền truy cập quản trị
- [ ] Xác nhận region được đặt thành ap-southeast-1
- [ ] Kiểm tra phương thức thanh toán hợp lệ đã được đính kèm

**Chuẩn Bị Môi Trường:**
- [ ] Trình duyệt được cấu hình với khả năng đa tab
- [ ] Trình soạn thảo văn bản sẵn sàng cho các giá trị cấu hình
- [ ] Kết nối mạng ổn định
- [ ] Máy tính sẵn sàng để ước tính chi phí

**Xác Thực Kiến Thức:**
- [ ] Hiểu các khái niệm VPC cơ bản
- [ ] Quen thuộc với sự khác biệt giữa security group và NACL
- [ ] Biết cấu trúc cơ bản của IAM policy
- [ ] Thoải mái với việc điều hướng AWS Console

**Cảnh Báo Quan Trọng**

**Cân Nhắc Bảo Mật:**
- Không bao giờ chia sẻ thông tin đăng nhập AWS hoặc access key
- Sử dụng tài khoản học tập chuyên dụng, không phải production
- Tuân theo quy trình cleanup để tránh cấu hình sai
- Giám sát bảng điều khiển billing trong suốt workshop

**Quản Lý Chi Phí:**
- NAT Gateway phát sinh chi phí theo giờ ngay lập tức
- GuardDuty có giá theo GB cho việc phân tích log
- Cleanup không hoàn chỉnh dẫn đến chi phí phát sinh
- Thiết lập cảnh báo billing trước khi bắt đầu

**Tài Nguyên Hỗ Trợ**

Nếu bạn gặp vấn đề trong workshop:
- Tham khảo tài liệu AWS cho từng dịch vụ
- Sử dụng tài liệu trợ giúp AWS Console
- Kiểm tra giới hạn dịch vụ trong tài khoản của bạn
- Xác minh tính sẵn có của dịch vụ theo region

**Tiêu Chí Thành Công**

Bạn sẵn sàng bắt đầu khi:
- Quyền truy cập tài khoản AWS được xác minh với quyền admin
- Region được đặt nhất quán thành ap-southeast-1
- Tác động chi phí được hiểu và chấp nhận
- Cam kết thời gian 3 giờ được xác nhận
- Trình duyệt và công cụ được chuẩn bị cho công việc thực hành

**Các Bước Tiếp Theo:**

Khi tất cả các yêu cầu trước đã được xác nhận, hãy tiến hành giai đoạn đầu tiên của việc triển khai: thiết lập VPC và Network Security.