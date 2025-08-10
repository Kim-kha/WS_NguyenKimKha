---
title : "Giới thiệu"
date :  "2025-08-02" 
weight : 1 
chapter : false
pre : " <b> 1. </b> "
---

## Workshop Triển Khai Zero Trust Network Security

**Zero Trust Security** là một mô hình bảo mật dựa trên nguyên tắc "không bao giờ tin tưởng, luôn luôn xác minh". Cách tiếp cận này giả định rằng các mối đe dọa có thể tồn tại cả bên trong và bên ngoài chu vi mạng, đòi hỏi xác minh cho mỗi người dùng, thiết bị và giao dịch.

**Tổng quan Workshop**
Workshop thực hành này hướng dẫn bạn triển khai kiến trúc bảo mật Zero Trust toàn diện trên AWS sử dụng các dịch vụ native. Bạn sẽ xây dựng hạ tầng bảo mật đa tầng với phân đoạn mạng phù hợp, kiểm soát danh tính và giám sát.

**Zero Trust Architecture là gì?**

Zero Trust Architecture (ZTA) là một phương pháp tiếp cận an ninh mạng yêu cầu xác minh danh tính nghiêm ngặt cho mọi người và thiết bị cố gắng truy cập tài nguyên trên mạng riêng, bất kể họ đang ở trong hay ngoài chu vi mạng.

Các nguyên tắc chính của Zero Trust:

- **Không bao giờ tin tưởng, luôn xác minh**: Xác thực và ủy quyền dựa trên tất cả các điểm dữ liệu có sẵn
- **Giả định vi phạm**: Giảm thiểu bán kính tổn thất và phân đoạn quyền truy cập
- **Quyền truy cập tối thiểu**: Giới hạn quyền truy cập người dùng với Just-In-Time và Just-Enough-Access

**Các Dịch Vụ AWS Được Sử Dụng Trong Workshop:**

**Amazon VPC**
Amazon Virtual Private Cloud (VPC) cung cấp khả năng cách ly và phân đoạn mạng cần thiết cho việc triển khai Zero Trust.

Với việc sử dụng Amazon VPC, bạn sẽ có được những ưu điểm sau:
- **Phân đoạn mạng**: Tạo môi trường mạng cách ly cho các tầng khác nhau
- **Kiểm soát bảo mật**: Triển khai kiểm soát truy cập chi tiết bằng Security Groups và NACLs
- **Kết nối riêng tư**: Sử dụng VPC Endpoints để giao tiếp an toàn với các dịch vụ AWS

Ứng dụng trong Zero Trust:
VPC đóng vai trò là nền tảng cho việc phân đoạn mạng, đảm bảo không có sự tin tưởng ngầm định giữa các vùng mạng khác nhau.

**AWS Identity and Access Management (IAM)**
IAM cho phép bạn quản lý quyền truy cập vào các dịch vụ và tài nguyên AWS một cách an toàn với quyền hạn chi tiết.

Với việc sử dụng AWS IAM, bạn sẽ có được những ưu điểm sau:
- **Quyền truy cập tối thiểu**: Chỉ cấp quyền cần thiết để thực hiện các tác vụ cụ thể
- **Truy cập dựa trên vai trò**: Sử dụng roles cho xác thực service-to-service
- **Truy cập có điều kiện**: Triển khai kiểm soát truy cập nhận biết ngữ cảnh

Ứng dụng trong Zero Trust:
Các chính sách IAM thực thi nguyên tắc quyền hạn tối thiểu và đảm bảo mọi yêu cầu truy cập đều được xác thức và ủy quyền.

**AWS WAF (Web Application Firewall)**
AWS WAF bảo vệ các ứng dụng web khỏi các khai thác web phổ biến và lỗ hổng bảo mật.

Với việc sử dụng AWS WAF, bạn sẽ có được những ưu điểm sau:
- **Bảo vệ tầng ứng dụng**: Lọc lưu lượng web độc hại trước khi đến ứng dụng
- **Nhóm quy tắc được quản lý**: Sử dụng quy tắc được quản lý của AWS và bên thứ ba cho các mối đe dọa phổ biến
- **Quy tắc tùy chỉnh**: Tạo quy tắc cụ thể cho yêu cầu ứng dụng của bạn

Ứng dụng trong Zero Trust:
WAF hoạt động như tuyến phòng thủ đầu tiên cho các ứng dụng web, chặn lưu lượng độc hại và bảo vệ chống lại lỗ hổng OWASP Top 10.

**Amazon GuardDuty**
GuardDuty là dịch vụ phát hiện mối đe dọa thông minh sử dụng machine learning để xác định hoạt động độc hại.

Với việc sử dụng Amazon GuardDuty, bạn sẽ có được những ưu điểm sau:
- **Phát hiện được hỗ trợ AI**: Sử dụng machine learning và threat intelligence để xác định mối đe dọa
- **Giám sát liên tục**: Phân tích VPC Flow Logs, DNS logs và CloudTrail events
- **Phản hồi tự động**: Tích hợp với các dịch vụ AWS khác để phản hồi sự cố tự động

Ứng dụng trong Zero Trust:
GuardDuty cung cấp giám sát liên tục và phát hiện mối đe dọa, cần thiết cho nguyên tắc "giả định vi phạm" của Zero Trust.

**Amazon CloudWatch**
CloudWatch cung cấp giám sát và khả năng quan sát toàn diện cho các tài nguyên và ứng dụng AWS.

Với việc sử dụng Amazon CloudWatch, bạn sẽ có được những ưu điểm sau:
- **Giám sát tập trung**: Bảng điều khiển duy nhất cho tất cả metrics và logs
- **Cảnh báo thời gian thực**: Thông báo chủ động về các sự kiện bảo mật và bất thường
- **Báo cáo tuân thủ**: Tạo báo cáo cho các yêu cầu bảo mật và tuân thủ

Ứng dụng trong Zero Trust:
CloudWatch cho phép giám sát liên tục và cung cấp khả năng hiển thị tất cả lưu lượng mạng và sự kiện bảo mật.

**Tổng hợp luồng hoạt động Zero Trust Architecture**

1. **Lưu lượng mạng** đi vào thông qua AWS WAF để lọc tầng ứng dụng
2. **VPC Security Groups và NACLs** thực thi kiểm soát truy cập cấp mạng
3. **Chính sách IAM** xác minh và ủy quyền cho mọi yêu cầu truy cập
4. **GuardDuty** liên tục giám sát các mối đe dọa và bất thường
5. **CloudWatch** cung cấp ghi log và cảnh báo tập trung
6. **VPC Flow Logs** ghi lại tất cả lưu lượng mạng để phân tích và tuân thủ

Kiến trúc này triển khai phòng thủ theo chiều sâu trong khi duy trì các nguyên tắc cốt lõi của Zero Trust về xác minh, quyền hạn tối thiểu và giám sát liên tục.

**Thời gian Workshop**: 3 giờ
**Chi phí ước tính**: $10-15 USD
**Mức độ khó**: Trung cấp đến Nâng cao


